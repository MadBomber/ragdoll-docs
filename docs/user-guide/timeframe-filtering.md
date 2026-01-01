# Timeframe Filtering

Ragdoll provides intelligent time-based filtering for search queries. The timeframe system understands natural language time expressions and automatically extracts them from queries.

## Overview

Timeframe filtering restricts search results to documents indexed or modified within a specific time period. This is particularly useful for:

- Finding recent content: "what was added last week"
- Historical searches: "documents from January 2025"
- Trend analysis: "changes in the past month"

## Quick Start

```ruby
client = Ragdoll::Core.client

# Explicit timeframe as a Range
results = client.search(
  query: "PostgreSQL optimization",
  timeframe: 1.week.ago..Time.current
)

# Automatic timeframe extraction from query
results = client.search(
  query: "what documents were added last week about databases",
  timeframe: :auto
)
# The query is cleaned: "what documents were added about databases"
# Timeframe extracted: last Monday through last Sunday

# Natural language string
results = client.hybrid_search(
  query: "security updates",
  timeframe: "yesterday"
)
```

## Input Types

The Timeframe normalizer accepts multiple input types:

### Range (Recommended for precision)

```ruby
# Explicit time range
results = client.search(
  query: "updates",
  timeframe: 3.days.ago..Time.current
)

# Date-based range
results = client.search(
  query: "reports",
  timeframe: Date.new(2025, 1, 1)..Date.new(2025, 1, 31)
)
```

### Automatic Extraction (`:auto`)

Pass `:auto` to extract temporal expressions directly from the query text:

```ruby
results = client.search(
  query: "show me documents from last week about AI",
  timeframe: :auto
)

# Returns:
# - Cleaned query: "show me documents about AI"
# - Timeframe: Range for last week
# - Extracted expression: "last week"
```

### Natural Language Strings

Use plain English time expressions:

```ruby
# Standard expressions
results = client.search(query: "updates", timeframe: "yesterday")
results = client.search(query: "updates", timeframe: "last week")
results = client.search(query: "updates", timeframe: "3 days ago")

# "Few" keyword (maps to 3)
results = client.search(query: "changes", timeframe: "a few days ago")

# "Recently" (defaults to last 3 days)
results = client.search(query: "documents", timeframe: "recently")
```

### Date/Time Objects

Single dates are expanded to cover the entire day:

```ruby
# Date object - expands to full day (00:00:00 to 23:59:59)
results = client.search(
  query: "meeting notes",
  timeframe: Date.today
)

# Time object - expands to full day
results = client.search(
  query: "logs",
  timeframe: Time.now
)

# DateTime object - expands to full day
results = client.search(
  query: "records",
  timeframe: DateTime.current
)
```

### Multiple Timeframes (Array)

Search across multiple non-contiguous periods:

```ruby
# Multiple ranges (OR'd together)
results = client.search(
  query: "quarterly reports",
  timeframe: [
    Date.new(2024, 3, 1)..Date.new(2024, 3, 31),   # Q1 end
    Date.new(2024, 6, 1)..Date.new(2024, 6, 30),   # Q2 end
    Date.new(2024, 9, 1)..Date.new(2024, 9, 30),   # Q3 end
    Date.new(2024, 12, 1)..Date.new(2024, 12, 31)  # Q4 end
  ]
)
```

## Supported Time Expressions

The TimeframeExtractor recognizes a wide variety of patterns:

### Relative Time

| Expression | Meaning |
|-----------|---------|
| `yesterday` | The previous day |
| `today` | The current day |
| `last night` | Previous evening hours |
| `this morning` | Today's morning hours |
| `this afternoon` | Today's afternoon hours |
| `3 days ago` | Exactly 3 days back |
| `a few days ago` | 3 days back |
| `several hours ago` | 3 hours back |

### Week-based

| Expression | Meaning |
|-----------|---------|
| `last week` | Previous Mon-Sun (or Sun-Sat) |
| `this week` | Current week |
| `next week` | Following week |
| `in the last 2 weeks` | Past 14 days |
| `last weekend` | Previous Saturday-Sunday |
| `weekend before last` | Two weekends ago |
| `3 weekends ago` | Three weekends back |

### Month/Year-based

| Expression | Meaning |
|-----------|---------|
| `last month` | Previous calendar month |
| `this month` | Current calendar month |
| `last year` | Previous calendar year |
| `in the past 6 months` | Last 180 days |

### Day Names

| Expression | Meaning |
|-----------|---------|
| `last monday` | Previous Monday |
| `this friday` | Coming Friday |
| `next tuesday` | Following Tuesday |

### Range Expressions

| Expression | Meaning |
|-----------|---------|
| `from January 1 to January 31` | Explicit date range |
| `between March and May` | March 1 through May 31 |
| `since last month` | From last month to now |
| `before yesterday` | All time up to yesterday |
| `after January 2025` | From Jan 2025 to now |

### Special Keywords

| Expression | Meaning |
|-----------|---------|
| `recently` | Last 3 days |
| `recent` | Last 3 days |
| `few` | Maps to numeric 3 |
| `several` | Maps to numeric 3 |

## Using TimeframeExtractor Directly

For advanced use cases, access the extractor directly:

```ruby
# Extract timeframe from query text
result = Ragdoll::TimeframeExtractor.extract("show me notes from last week about Ruby")

result.query              # "show me notes about Ruby"
result.timeframe          # Range for last week
result.original_expression # "last week"

# Check if a query contains temporal expressions
Ragdoll::TimeframeExtractor.temporal?("documents from yesterday")  # true
Ragdoll::TimeframeExtractor.temporal?("all documents")             # false
```

## Using Timeframe Normalizer

The Timeframe class normalizes various inputs to consistent Range objects:

```ruby
# Normalize different inputs
Ragdoll::Timeframe.normalize(nil)                    # nil (no filter)
Ragdoll::Timeframe.normalize(Date.today)             # Range for entire day
Ragdoll::Timeframe.normalize("last week")            # Range for last week
Ragdoll::Timeframe.normalize(1.week.ago..Time.now)   # Pass through

# Auto mode with query
result = Ragdoll::Timeframe.normalize(:auto, query: "docs from yesterday about API")
result.timeframe  # Range for yesterday
result.query      # "docs about API"
result.extracted  # "yesterday"

# Validation
Ragdoll::Timeframe.valid?(1.week.ago..Time.now)  # true
Ragdoll::Timeframe.valid?("invalid input")       # true (strings are valid, parsed later)
Ragdoll::Timeframe.valid?(12345)                 # false
```

## Configuration

### Week Start Day

Configure whether weeks start on Sunday (US) or Monday (ISO):

```ruby
# In queries
result = Ragdoll::TimeframeExtractor.extract(
  "last week",
  week_start: :monday  # Default: :sunday
)

# In configuration
Ragdoll::Core.configure do |config|
  config.timeframe[:week_start] = :monday
end
```

### Default "Recent" Value

The "few" and "recently" keywords default to 3. This is defined as `FEW = 3` in the TimeframeExtractor.

## Integration with Search

Timeframe filtering integrates seamlessly with all search methods:

### Basic Search

```ruby
# Filter by document creation time
results = client.search(
  query: "API documentation",
  timeframe: 1.month.ago..Time.current
)
```

### Hybrid Search

```ruby
# Combine timeframe with tags
results = client.hybrid_search(
  query: "security updates",
  timeframe: 2.weeks.ago..Time.current,
  tags: ["security", "updates"]
)
```

### Auto Mode in Hybrid Search

```ruby
# Extract timeframe from the query itself
results = client.hybrid_search(
  query: "what security updates were added last week",
  timeframe: :auto
)

# The HybridSearchWorkflow cleans the query and applies the timeframe filter
```

## Database Indexing

For optimal timeframe query performance, ensure appropriate indexes exist:

```sql
-- Index on document creation time
CREATE INDEX idx_documents_created_at ON ragdoll_documents (created_at);

-- Index on embedding creation time
CREATE INDEX idx_embeddings_created_at ON ragdoll_embeddings (created_at);

-- For indexed_at column (when documents were added to Ragdoll)
CREATE INDEX idx_documents_indexed_at ON ragdoll_documents (indexed_at);

-- For content timeframe ranges (GIST index)
CREATE INDEX idx_documents_content_timeframe ON ragdoll_documents
  USING GIST (content_timeframe);
```

## Error Handling

```ruby
begin
  Ragdoll::Timeframe.normalize(12345)
rescue Ragdoll::Core::TimeframeError => e
  puts e.message
  # "Unsupported timeframe type: Integer. Expected nil, Range, Array<Range>, Date, DateTime, Time, String, or :auto"
end

# Auto mode requires a query
begin
  Ragdoll::Timeframe.normalize(:auto, query: nil)
rescue Ragdoll::Core::TimeframeError => e
  puts e.message
  # "query is required when timeframe is :auto"
end

# Arrays must not be empty
begin
  Ragdoll::Timeframe.normalize([])
rescue Ragdoll::Core::TimeframeError => e
  puts e.message
  # "Array timeframe cannot be empty"
end
```

## Best Practices

1. **Use `:auto` for user-facing queries**: Let users naturally include time in their questions
2. **Use explicit ranges for programmatic filtering**: More precise and predictable
3. **Index timeframe columns**: Ensure `created_at` and `indexed_at` are indexed
4. **Consider time zones**: All times are normalized to the server's timezone
5. **Use date ranges for day-level precision**: Dates expand to full days automatically

## Examples

### Finding Recent Updates

```ruby
# All documents added in the last 3 days
results = client.search(
  query: "updates",
  timeframe: "recently"
)
```

### Weekly Report Search

```ruby
# Documents from last week about project status
results = client.search(
  query: "project status report",
  timeframe: "last week"
)
```

### Historical Analysis

```ruby
# Compare Q4 2024 to Q4 2023
q4_2024 = Date.new(2024, 10, 1)..Date.new(2024, 12, 31)
q4_2023 = Date.new(2023, 10, 1)..Date.new(2023, 12, 31)

recent = client.search(query: "sales figures", timeframe: q4_2024)
historical = client.search(query: "sales figures", timeframe: q4_2023)
```

### Natural Query Interface

```ruby
# Let users ask questions naturally
query = "what did we discuss about the API last month"

results = client.hybrid_search(
  query: query,
  timeframe: :auto
)

# Query is cleaned: "what did we discuss about the API"
# Timeframe applied: last calendar month
```

## See Also

- [Hybrid Search](hybrid-search.md) - Combining timeframe with RRF search
- [Search Analytics](search-analytics.md) - Tracking search patterns over time
- [Keywords Search](keywords-search.md) - Combining timeframe with keyword filtering
