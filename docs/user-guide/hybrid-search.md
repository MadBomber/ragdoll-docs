# Hybrid Search with Reciprocal Rank Fusion

Ragdoll provides a sophisticated hybrid search system that combines multiple search strategies for superior retrieval quality. The hybrid search uses Reciprocal Rank Fusion (RRF) to merge results from vector similarity, full-text, and tag-based searches.

## Overview

Hybrid search addresses a fundamental limitation of single-strategy search: each approach has different strengths.

| Strategy | Strengths | Weaknesses |
|----------|-----------|------------|
| **Vector (Semantic)** | Understands meaning, synonyms, concepts | May miss exact keywords |
| **Full-text (Lexical)** | Exact keyword matching, fast | Misses synonyms, context |
| **Tag-based** | Precise categorization | Requires pre-tagging |

By combining all three, hybrid search delivers results that are both semantically relevant and keyword-accurate.

## Quick Start

```ruby
# Get the Ragdoll client
client = Ragdoll::Core.client

# Basic hybrid search (parallel execution by default)
results = client.hybrid_search(query: "PostgreSQL performance tuning")

# With filters
results = client.hybrid_search(
  query: "machine learning algorithms",
  tags: ["ai:llm", "python"],
  timeframe: 1.week.ago..Time.current,
  limit: 20
)

# Access results
results[:results].each do |result|
  puts "#{result['content'][0..100]}..."
  puts "  RRF Score: #{result['rrf_score'].round(4)}"
  puts "  Sources: #{result['sources'].join(', ')}"
  puts "  Similarity: #{result['similarity']&.round(3)}" if result['similarity']
end
```

## Reciprocal Rank Fusion (RRF)

RRF is a rank aggregation algorithm that combines multiple ranked lists into a single, merged ranking. It's particularly effective because:

- **No score normalization needed**: Works with ranks, not scores
- **Handles different scales**: Vector similarity (0-1) and text rank scores merge seamlessly
- **Boosts multi-source matches**: Items appearing in multiple result sets rank higher

### The RRF Formula

```
RRF_score(d) = Σ 1/(k + rank_i(d))
```

Where:
- `d` is a document
- `k` is a constant (default: 60, balances top results vs. long-tail)
- `rank_i(d)` is the rank of document `d` in result list `i`

### Example

Consider a document appearing in three search results:
- Vector search: rank 1 → contribution = 1/(60+1) = 0.0164
- Full-text search: rank 3 → contribution = 1/(60+3) = 0.0159
- Tag search: rank 2 → contribution = 1/(60+2) = 0.0161

Total RRF score = 0.0164 + 0.0159 + 0.0161 = **0.0484**

A document appearing only in vector search at rank 1 would score just 0.0164 - significantly lower than our multi-source match.

## Parallel Execution

Hybrid search runs all three search strategies in parallel using SimpleFlow workflows for maximum performance:

```mermaid
flowchart LR
    A[Query] --> B[Generate Embedding]
    B --> C[Vector Search]
    B --> D[Full-text Search]
    B --> E[Tag Search]
    C --> F[RRF Merge]
    D --> F
    E --> F
    F --> G[Results]
```

```ruby
# Parallel execution (default, faster)
results = client.hybrid_search(query: "database optimization", parallel: true)

# Sequential execution (useful for debugging)
results = client.hybrid_search(query: "database optimization", parallel: false)
```

## Search Options

### Basic Parameters

```ruby
results = client.hybrid_search(
  query: "your search query",    # Required: the search query
  limit: 20,                     # Maximum results (default: 20, max: 1000)
  parallel: true                 # Use parallel execution (default: true)
)
```

### Tag Filtering

Filter results to documents with specific tags:

```ruby
results = client.hybrid_search(
  query: "neural networks",
  tags: ["ai:llm", "python", "research"]
)
```

Tag search uses hierarchical matching - searching for `ai` will match `ai:llm`, `ai:ml`, etc.

### Timeframe Filtering

Restrict results to a specific time period:

```ruby
# Using a Range
results = client.hybrid_search(
  query: "recent developments",
  timeframe: 1.week.ago..Time.current
)

# Automatic timeframe detection
results = client.hybrid_search(
  query: "what happened last week",
  timeframe: :auto  # Extracts "last week" from query
)
```

### Additional Filters

```ruby
results = client.hybrid_search(
  query: "API documentation",
  filters: {
    document_type: "markdown",
    keywords: ["api", "rest", "graphql"]
  }
)
```

### Custom Candidate Limits

Control how many candidates are fetched from each search strategy before RRF fusion:

```ruby
results = client.hybrid_search(
  query: "machine learning",
  candidate_limit: 50  # Fetch 50 candidates from each strategy (default: 100)
)
```

Higher values improve recall but increase processing time.

## Result Structure

Each result contains rich metadata about how it was found:

```ruby
result = results[:results].first

result['id']              # Document/embedding ID
result['content']         # The matched content
result['rrf_score']       # Combined RRF score (higher = better)
result['sources']         # Which searches found this: ['vector', 'fulltext', 'tags']
result['similarity']      # Vector cosine similarity (if from vector search)
result['text_rank']       # PostgreSQL ts_rank score (if from fulltext search)
result['matched_tags']    # Tags that matched (if from tag search)
result['tag_score']       # Tag match ratio (matched / total query tags)
result['vector_rank']     # Rank in vector results (nil if not found)
result['fulltext_rank']   # Rank in fulltext results (nil if not found)
result['tag_rank']        # Rank in tag results (nil if not found)
```

## Search Strategies in Detail

### Vector (Semantic) Search

Uses pgvector's cosine similarity to find semantically similar content:

```ruby
# Internally performs:
Ragdoll::Embedding
  .nearest_neighbors(:embedding_vector, query_embedding, distance: "cosine")
  .limit(candidate_limit)
```

**Best for:**
- Conceptual queries ("how to improve application speed")
- Synonym handling ("fast" matches "quick", "rapid")
- Natural language questions

### Full-text Search

Uses PostgreSQL's tsvector with trigram fallback:

```sql
-- Primary: tsvector with ts_rank
SELECT id, content,
       (1.0 + ts_rank(to_tsvector('english', content), plainto_tsquery($1))) as text_rank
FROM ragdoll_embeddings
WHERE to_tsvector('english', content) @@ plainto_tsquery($1)

-- Fallback: trigram similarity for partial matches
UNION ALL
SELECT id, content, similarity(content, $1) as text_rank
FROM ragdoll_embeddings
WHERE similarity(content, $1) >= 0.1
```

**Best for:**
- Exact keyword matches
- Technical terms and names
- Acronyms and abbreviations

### Tag Search

Matches documents by their assigned tags:

```ruby
# Internally performs:
Ragdoll::Embedding
  .joins(:tags)
  .where(ragdoll_tags: { name: tags })
  .distinct
```

**Best for:**
- Category-based filtering
- Pre-classified content
- Combining with semantic search

## Using HybridSearchService Directly

For lower-level control, use the service directly:

```ruby
embedding_service = Ragdoll::EmbeddingService.new
hybrid_service = Ragdoll::HybridSearchService.new(embedding_service: embedding_service)

results = hybrid_service.search(
  query: "PostgreSQL indexing strategies",
  limit: 20,
  timeframe: 1.month.ago..Time.current,
  tags: ["database", "postgresql"],
  parallel: true
)
```

## Workflow Visualization

The HybridSearchWorkflow can generate a Mermaid diagram of its execution plan:

```ruby
workflow = Ragdoll::Workflows::HybridSearchWorkflow.new(
  embedding_service: embedding_service
)

# Get Mermaid diagram
puts workflow.to_mermaid

# Get execution plan
plan = workflow.execution_plan
plan.each { |step| puts "Step: #{step[:name]}, depends_on: #{step[:depends_on]}" }
```

## Performance Considerations

### Database Indexes

Ensure these indexes exist for optimal performance:

```sql
-- Vector similarity (created by pgvector)
CREATE INDEX idx_embeddings_vector ON ragdoll_embeddings
  USING ivfflat (embedding_vector vector_cosine_ops);

-- Full-text search
CREATE INDEX idx_embeddings_content_fulltext ON ragdoll_embeddings
  USING GIN (to_tsvector('english', content));

-- Trigram similarity
CREATE INDEX idx_embeddings_content_trigram ON ragdoll_embeddings
  USING GIN (content gin_trgm_ops);

-- Tag associations
CREATE INDEX idx_embedding_tags_embedding ON ragdoll_embedding_tags (embedding_id);
CREATE INDEX idx_embedding_tags_tag ON ragdoll_embedding_tags (tag_id);
```

### Tuning RRF

The RRF constant `k` affects result ranking:

```ruby
# Lower k (e.g., 10): Top results dominate
# Higher k (e.g., 100): More even weighting across ranks
# Default k = 60: Good balance for most use cases
```

Currently, `k` is set to 60 (standard value). Customization is planned for future releases.

### Candidate Multiplier

Internally, Ragdoll fetches 3x the candidate limit to ensure good coverage before RRF fusion:

```ruby
# If you request limit: 20, candidate_limit: 100
# Each search fetches: 100 * 3 = 300 candidates
# After RRF fusion, top 20 are returned
```

## Error Handling

The hybrid search gracefully handles failures in individual search strategies:

```ruby
# If vector search fails, results from fulltext and tag searches are still returned
# If fulltext search fails, ILIKE fallback is used
# If embedding generation fails, only fulltext and tag results are returned

results = client.hybrid_search(query: "test query")

if results[:total_results] == 0
  puts "No results found"
elsif results[:results].first['sources'] == ['fulltext']
  puts "Note: Only text search results available (vector search may have failed)"
end
```

## Best Practices

1. **Use tags for known categories**: Pre-tag documents for faster filtering
2. **Combine with timeframe**: Narrow results to relevant time periods
3. **Start broad, then filter**: Use hybrid search, then apply post-processing filters
4. **Monitor result sources**: Check which strategies are finding your content
5. **Parallel by default**: Only use `parallel: false` for debugging

## See Also

- [Keywords Search](keywords-search.md) - Pure keyword-based search
- [Embedding System](embedding-system.md) - Vector embeddings
- [Tags System](tags-system.md) - Hierarchical tag management
- [Timeframe Filtering](timeframe-filtering.md) - Time-based search filtering
