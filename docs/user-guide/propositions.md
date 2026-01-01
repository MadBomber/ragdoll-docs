# Proposition Extraction

Ragdoll can extract atomic factual propositions from documents, enabling more granular and precise retrieval. Propositions break complex text into simple, self-contained statements that each express a single fact.

## Overview

Traditional RAG systems retrieve entire chunks, which may contain irrelevant information mixed with relevant facts. Proposition extraction solves this by:

- Breaking text into atomic, self-contained statements
- Making each fact independently retrievable
- Reducing noise in retrieved context
- Improving answer precision

### Example

**Original Text:**
> "In 1969, Neil Armstrong became the first person to walk on the Moon during the Apollo 11 mission, which was launched from Kennedy Space Center in Florida."

**Extracted Propositions:**
1. "Neil Armstrong walked on the Moon in 1969."
2. "Neil Armstrong was the first person to walk on the Moon."
3. "Neil Armstrong walked on the Moon during the Apollo 11 mission."
4. "The Apollo 11 mission launched from Kennedy Space Center."
5. "Kennedy Space Center is located in Florida."

Each proposition is:
- Self-contained (understandable without context)
- Single-fact (one subject-predicate relationship)
- Specific (uses full names, not pronouns)
- Complete (includes relevant dates and qualifiers)

## Quick Start

```ruby
# Extract propositions from text
content = "PostgreSQL supports JSONB data types with full indexing capabilities. It was first released in 1996 and is maintained by the PostgreSQL Global Development Group."

propositions = Ragdoll::PropositionService.extract(content)
# => [
#   "PostgreSQL supports JSONB data types.",
#   "PostgreSQL supports full indexing capabilities for JSONB.",
#   "PostgreSQL was first released in 1996.",
#   "PostgreSQL is maintained by the PostgreSQL Global Development Group."
# ]

# Extract and store for a document
Ragdoll::PropositionService.extract_and_store(
  document_id,
  embedding_service: Ragdoll::EmbeddingService.new
)
```

## Using PropositionService

### Basic Extraction

```ruby
# Extract propositions from any text
propositions = Ragdoll::PropositionService.extract(text_content)

# Returns an array of proposition strings
propositions.each do |prop|
  puts prop
end
```

### Extract and Store

For documents, extract propositions and store them with embeddings:

```ruby
# Extract from all document chunks and store
propositions = Ragdoll::PropositionService.extract_and_store(
  document_id,
  embedding_service: embedding_service
)

# Each proposition is linked to:
# - The parent document
# - The source embedding/chunk it was extracted from
# - Its own embedding vector for similarity search
```

### Custom Extractor

Replace the LLM-based extraction with custom logic:

```ruby
custom_extractor = ->(content) {
  # Use your own NLP/LLM for extraction
  sentences = content.split(/[.!?]+/).map(&:strip).reject(&:empty?)
  sentences.select { |s| s.split.size >= 5 }
}

propositions = Ragdoll::PropositionService.extract(
  content,
  extractor: custom_extractor
)
```

## Proposition Model

Propositions are stored as searchable entities:

```ruby
# Find a proposition
prop = Ragdoll::Proposition.find(id)

prop.content           # The proposition text
prop.document          # Parent document
prop.source_embedding  # Chunk it was extracted from
prop.source_chunk      # Content of source chunk
prop.embedded?         # Has embedding vector?
prop.metadata          # JSON metadata (extraction time, etc.)

# Find by document
doc_props = Ragdoll::Proposition.by_document(document_id)

# Find those with/without embeddings
embedded = Ragdoll::Proposition.with_embeddings
pending = Ragdoll::Proposition.without_embeddings
```

### Similarity Search

Propositions have their own embeddings for direct similarity search:

```ruby
# Search for similar propositions
embedding_service = Ragdoll::EmbeddingService.new
query_embedding = embedding_service.generate_embedding("database performance")

similar = Ragdoll::Proposition.search_similar(
  query_embedding,
  limit: 10,
  threshold: 0.7
)

similar.each do |prop|
  puts "#{prop.content} (similarity: #{prop.similarity.round(3)})"
end
```

## Validation Rules

Propositions are validated to ensure quality:

### Length Constraints

```ruby
# Minimum character length (default: 10)
Ragdoll::PropositionService.min_length  # => 10

# Maximum character length (default: 1000)
Ragdoll::PropositionService.max_length  # => 1000

# Minimum word count (default: 5)
Ragdoll::PropositionService.min_words   # => 5
```

### Content Validation

```ruby
# Validate a proposition
Ragdoll::PropositionService.valid_proposition?("PostgreSQL is a database.")  # true
Ragdoll::PropositionService.valid_proposition?("Hi")  # false (too short)
Ragdoll::PropositionService.valid_proposition?("...")  # false (no meaningful content)
```

### Meta-Response Filtering

The service filters out LLM meta-responses (requests for more input):

```ruby
# These are automatically filtered:
# - "Please provide the text you want me to analyze"
# - "I need the text to extract propositions"
# - "What text would you like me to process?"
```

## Integration with Document Workflow

Proposition extraction integrates with the document enrichment workflow:

```ruby
# During document processing
client = Ragdoll::Core.client
result = client.add_document(path: "research_paper.pdf")

# Enrich with propositions
enrichment = client.enrich_document(
  document_id: result[:document_id],
  content: parsed_content
)

# Access propositions
document = Ragdoll::Document.find(result[:document_id])
document.propositions.each do |prop|
  puts prop.content
end
```

### Parallel Extraction

Proposition extraction runs in parallel with other enrichment tasks:

```mermaid
flowchart LR
    A[Document] --> B[Embeddings]
    A --> C[Summary]
    A --> D[Keywords]
    A --> E[Tags]
    A --> F[Propositions]
    B --> G[Complete]
    C --> G
    D --> G
    E --> G
    F --> G
```

## Circuit Breaker Protection

Like other LLM-based services, proposition extraction uses circuit breaker:

```ruby
# Check circuit breaker state
breaker = Ragdoll::PropositionService.circuit_breaker
breaker.closed?     # true = healthy
breaker.open?       # true = failing, won't make requests

# Reset if needed (useful in tests)
Ragdoll::PropositionService.reset_circuit_breaker!
```

When the circuit breaker is open, extraction raises `CircuitBreakerOpenError`.

## Database Schema

```sql
CREATE TABLE ragdoll_propositions (
  id BIGSERIAL PRIMARY KEY,
  document_id BIGINT NOT NULL REFERENCES ragdoll_documents(id),
  source_embedding_id BIGINT REFERENCES ragdoll_embeddings(id),
  content TEXT NOT NULL,
  embedding_vector vector(1536),  -- For similarity search
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);

-- Vector similarity index
CREATE INDEX idx_propositions_vector
  ON ragdoll_propositions
  USING ivfflat (embedding_vector vector_cosine_ops);

-- Document lookup
CREATE INDEX idx_propositions_document
  ON ragdoll_propositions (document_id);

-- Source embedding lookup
CREATE INDEX idx_propositions_source
  ON ragdoll_propositions (source_embedding_id);
```

## Best Practices

### 1. Use for Factual Content

Propositions work best for factual, informative text:

```ruby
# Good candidates
# - Technical documentation
# - Research papers
# - Knowledge base articles
# - Historical records

# Less suitable
# - Creative writing
# - Opinion pieces
# - Conversational text
```

### 2. Balance Granularity

```ruby
# Too fine-grained (loses context)
"PostgreSQL exists."
"PostgreSQL is a database."

# Good balance
"PostgreSQL is an open-source relational database management system."
"PostgreSQL supports JSONB data types with GIN indexing."

# Too coarse (multiple facts)
"PostgreSQL is a database that supports JSON and was created in 1996 by academics at Berkeley."
```

### 3. Embed All Propositions

Ensure propositions have embeddings for search:

```ruby
# Check for unembedded propositions
pending = Ragdoll::Proposition.without_embeddings.count

if pending > 0
  puts "#{pending} propositions need embedding generation"

  embedding_service = Ragdoll::EmbeddingService.new
  Ragdoll::Proposition.without_embeddings.find_each do |prop|
    vector = embedding_service.generate_embedding(prop.content)
    prop.update!(embedding_vector: vector) if vector
  end
end
```

### 4. Search Propositions Directly

For precise fact retrieval, search propositions instead of chunks:

```ruby
# Instead of chunk search
results = search_engine.search_similar_content("database features")

# Try proposition search for precise facts
props = Ragdoll::Proposition.search_similar(
  query_embedding,
  limit: 5,
  threshold: 0.8
)

# Combine for context
context = props.map(&:content).join("\n")
```

### 5. Link Back to Source

Propositions maintain links to their source for full context:

```ruby
prop = Ragdoll::Proposition.first

# Get the source chunk for more context
source = prop.source_chunk
puts "Proposition: #{prop.content}"
puts "From chunk: #{source}"

# Get the parent document
puts "Document: #{prop.document.title}"
```

## Use Cases

### Question Answering

```ruby
# Find propositions relevant to a question
question = "When was PostgreSQL first released?"
q_embedding = embedding_service.generate_embedding(question)

props = Ragdoll::Proposition.search_similar(q_embedding, limit: 3)
# => ["PostgreSQL was first released in 1996."]
```

### Fact Verification

```ruby
# Check if a claim matches stored propositions
claim = "PostgreSQL supports JSON data types"
c_embedding = embedding_service.generate_embedding(claim)

matches = Ragdoll::Proposition.search_similar(c_embedding, threshold: 0.85)

if matches.any?
  puts "Claim supported by: #{matches.first.content}"
else
  puts "No supporting propositions found"
end
```

### Knowledge Graph Building

```ruby
# Propositions can seed knowledge graphs
props = Ragdoll::Proposition.all

props.each do |prop|
  # Extract entities and relationships
  # Build graph connections
end
```

## See Also

- [Embedding System](embedding-system.md) - Vector embeddings for propositions
- [Hybrid Search](hybrid-search.md) - Combining proposition search with other strategies
- [Document Processing](document-processing.md) - Document enrichment workflow
- [API Services Reference](../api-reference/api-services.md) - PropositionService API
