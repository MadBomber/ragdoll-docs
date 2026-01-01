# Circuit Breaker Pattern

Ragdoll implements the circuit breaker pattern to protect against cascading failures when calling external LLM APIs. This ensures system resilience when embedding services, tag extraction, or proposition extraction experience issues.

## Overview

The circuit breaker prevents repeated failed calls to external services by "tripping" after a threshold of failures. Instead of waiting for timeouts on known-failing services, requests fail fast with a `CircuitBreakerOpenError`.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : Failures >= Threshold
    Open --> HalfOpen : After reset_timeout
    HalfOpen --> Closed : N successful calls
    HalfOpen --> Open : Any failure
    Closed --> Closed : Success (reset failure count)
```

## States

### Closed (Normal Operation)

- Requests flow through to the external service
- Failures are counted
- When failure count reaches threshold, circuit opens
- Successful calls reset the failure count

### Open (Failing Fast)

- Requests immediately raise `CircuitBreakerOpenError`
- No calls made to the external service
- After `reset_timeout` seconds, transitions to half-open

### Half-Open (Testing Recovery)

- Limited requests allowed through
- If N successful calls complete, circuit closes
- Any failure immediately re-opens the circuit

## Basic Usage

```ruby
# Create a circuit breaker
breaker = Ragdoll::CircuitBreaker.new(name: 'my_service')

# Wrap external calls
result = breaker.call do
  # Your external API call here
  external_service.make_request(params)
end

# Handle circuit open
begin
  result = breaker.call { api.call }
rescue Ragdoll::Core::CircuitBreakerOpenError => e
  # Service unavailable, use fallback
  fallback_result
end
```

## Configuration

### Initialization Options

```ruby
breaker = Ragdoll::CircuitBreaker.new(
  name: 'embedding_service',     # Identifier for logging
  failure_threshold: 5,          # Failures before opening (default: 5)
  reset_timeout: 60,             # Seconds before half-open (default: 60)
  half_open_max_calls: 3,        # Successes needed to close (default: 3)
  logger: Rails.logger           # Optional custom logger
)
```

### Default Values

| Parameter | Default | Description |
|-----------|---------|-------------|
| `failure_threshold` | 5 | Consecutive failures before opening |
| `reset_timeout` | 60 | Seconds to wait before testing recovery |
| `half_open_max_calls` | 3 | Successful calls to close circuit |

## State Inspection

```ruby
# Check current state
breaker.closed?     # Normal operation
breaker.open?       # Failing fast
breaker.half_open?  # Testing recovery

# Get detailed statistics
stats = breaker.stats
# => {
#   name: 'embedding_service',
#   state: :closed,
#   failure_count: 2,
#   success_count: 0,
#   last_failure_time: 2025-01-01 10:30:00,
#   failure_threshold: 5,
#   reset_timeout: 60
# }
```

## Manual Control

```ruby
# Force reset to closed state
breaker.reset!

# Useful for:
# - Testing
# - Manual recovery after known fix
# - Resetting between test cases
```

## Integration with Ragdoll Services

### EmbeddingService

The embedding service uses circuit breaker internally:

```ruby
embedding_service = Ragdoll::EmbeddingService.new

begin
  embedding = embedding_service.generate_embedding(text)
rescue Ragdoll::Core::CircuitBreakerOpenError
  # LLM API is failing, embeddings unavailable
  nil
end
```

### TagService

Tag extraction is protected by its own circuit breaker:

```ruby
begin
  tags = Ragdoll::TagService.extract(content)
rescue Ragdoll::Core::CircuitBreakerOpenError
  # Tag extraction unavailable
  []
end

# Check state
Ragdoll::TagService.circuit_breaker.open?

# Reset for testing
Ragdoll::TagService.reset_circuit_breaker!
```

### PropositionService

Proposition extraction has similar protection:

```ruby
begin
  propositions = Ragdoll::PropositionService.extract(content)
rescue Ragdoll::Core::CircuitBreakerOpenError
  []
end

# Check state
Ragdoll::PropositionService.circuit_breaker.stats

# Reset for testing
Ragdoll::PropositionService.reset_circuit_breaker!
```

## Thread Safety

The circuit breaker is thread-safe using a mutex:

```ruby
# Safe for concurrent access
threads = 10.times.map do
  Thread.new do
    breaker.call { api.request }
  end
end
threads.each(&:join)
```

## Logging

Circuit breaker state changes are logged:

```ruby
# INFO: Service recovered, circuit CLOSED
# WARN: Failure #3 - APIError: Rate limit exceeded
# ERROR: Threshold reached (5), circuit OPEN
# INFO: Reset timeout elapsed (60s), circuit HALF-OPEN
# WARN: Failed during recovery test, circuit OPEN
```

Configure logging:

```ruby
# Use custom logger
breaker = Ragdoll::CircuitBreaker.new(
  name: 'my_service',
  logger: Logger.new(STDOUT)
)

# Defaults to Rails.logger if available
```

## Best Practices

### 1. Choose Appropriate Thresholds

```ruby
# For critical services - fail fast
Ragdoll::CircuitBreaker.new(
  name: 'critical_api',
  failure_threshold: 3,    # Lower threshold
  reset_timeout: 30        # Quick recovery attempts
)

# For non-critical services - more tolerance
Ragdoll::CircuitBreaker.new(
  name: 'optional_api',
  failure_threshold: 10,   # Higher threshold
  reset_timeout: 120       # Longer wait before retry
)
```

### 2. Implement Fallbacks

```ruby
def get_embedding(text)
  embedding_service.generate_embedding(text)
rescue Ragdoll::Core::CircuitBreakerOpenError
  # Fallback: return nil and skip vector search
  log_warning("Embedding service unavailable, using fallback")
  nil
end
```

### 3. Monitor Circuit State

```ruby
# Health check endpoint
def health_check
  {
    embedding_service: Ragdoll::EmbeddingService.new.circuit_breaker.stats,
    tag_service: Ragdoll::TagService.circuit_breaker.stats,
    proposition_service: Ragdoll::PropositionService.circuit_breaker.stats
  }
end
```

### 4. Reset in Tests

```ruby
# In test setup
def setup
  Ragdoll::TagService.reset_circuit_breaker!
  Ragdoll::PropositionService.reset_circuit_breaker!
end

# Or use around hooks
around(:each) do |example|
  Ragdoll::TagService.reset_circuit_breaker!
  example.run
ensure
  Ragdoll::TagService.reset_circuit_breaker!
end
```

### 5. Distinguish Transient vs Permanent Failures

```ruby
breaker.call do
  begin
    api.request
  rescue RateLimitError
    # Transient - let circuit breaker handle
    raise
  rescue InvalidAPIKeyError
    # Permanent - don't count as circuit failure
    # Handle differently
    raise ConfigurationError, "API key invalid"
  end
end
```

## Error Handling

```ruby
begin
  result = breaker.call { external_api.call }
rescue Ragdoll::Core::CircuitBreakerOpenError => e
  # Circuit is open - service known to be failing
  # e.message includes breaker name
  use_fallback_strategy
rescue ExternalAPIError => e
  # API failed but circuit may still be closed
  # This failure was recorded by the breaker
  handle_api_error(e)
end
```

## Example: Complete Integration

```ruby
class DocumentEnricher
  def initialize
    @embedding_service = Ragdoll::EmbeddingService.new
    @embedding_breaker = Ragdoll::CircuitBreaker.new(
      name: 'document_enricher_embedding',
      failure_threshold: 3,
      reset_timeout: 60
    )
  end

  def enrich(document)
    results = {}

    # Try to generate embeddings
    begin
      results[:embeddings] = @embedding_breaker.call do
        generate_embeddings(document.content)
      end
    rescue Ragdoll::Core::CircuitBreakerOpenError
      Rails.logger.warn "Embedding service unavailable for document #{document.id}"
      results[:embeddings] = nil
      results[:embedding_error] = 'Service temporarily unavailable'
    end

    # Try to extract tags
    begin
      results[:tags] = Ragdoll::TagService.extract(document.content)
    rescue Ragdoll::Core::CircuitBreakerOpenError
      results[:tags] = []
      results[:tag_error] = 'Service temporarily unavailable'
    end

    results
  end

  def service_health
    {
      embedding: !@embedding_breaker.open?,
      tags: !Ragdoll::TagService.circuit_breaker.open?,
      propositions: !Ragdoll::PropositionService.circuit_breaker.open?
    }
  end
end
```

## See Also

- [Architecture](architecture.md) - System design overview
- [API Services Reference](../api-reference/api-services.md) - Service documentation
- [Troubleshooting](../operations/troubleshooting.md) - Debugging circuit breaker issues
