# Hierarchical Tags System

Ragdoll provides a powerful hierarchical tagging system for organizing and filtering documents and embeddings. Tags enable precise categorization and enhance search accuracy through tag-based filtering.

## Overview

Tags in Ragdoll use a colon-separated hierarchical format:

```
database:postgresql:extension
ai:llm:embedding
cloud:aws:s3
```

This structure enables:
- **Hierarchical organization**: Parent-child relationships between concepts
- **Inheritance-based search**: Searching for `database` matches all database subtags
- **Ontology consistency**: Automatic normalization and validation
- **Multi-level tagging**: Both documents and individual chunks can be tagged

## Quick Start

```ruby
client = Ragdoll::Core.client

# Add a document with tags
doc_id = client.add_text(
  content: "PostgreSQL performance tuning guide",
  title: "PG Tuning"
)

# Tag the document
Ragdoll::TagService.add_tags_to_document(
  doc_id,
  ["database:postgresql", "performance:optimization", "tutorial"]
)

# Search with tag filtering
results = client.hybrid_search(
  query: "query optimization",
  tags: ["database:postgresql"]
)
```

## Tag Format Rules

### Valid Format

- Lowercase letters (a-z)
- Numbers (0-9)
- Hyphens (-) within segments
- Colons (:) for hierarchy separation
- Maximum 4 levels deep

```ruby
# Valid tags
"database"
"database:postgresql"
"ai:llm:embedding"
"cloud:aws:s3:bucket"
"web-development"
"python3"

# Invalid tags
"Database"           # uppercase not allowed
"data_base"          # underscores not allowed
"ai:llm:embedding:model:v2"  # 5 levels exceeds max of 4
"ai:ai"              # self-containment not allowed
"web:api:api"        # duplicate segments not allowed
```

### Validation

```ruby
# Check if a tag is valid
Ragdoll::TagService.valid_tag?("database:postgresql")  # true
Ragdoll::TagService.valid_tag?("PostgreSQL")           # false

# Validate and filter a list
tags = ["database:postgresql", "Invalid_Tag", "ai:llm"]
valid = Ragdoll::TagService.validate_and_filter_tags(tags)
# => ["database:postgresql", "ai:llm"]
```

## Automatic Tag Extraction

Ragdoll can automatically extract tags from content using LLM:

```ruby
# Extract tags from content
content = "This guide covers PostgreSQL performance tuning including indexing strategies, query optimization, and connection pooling."

tags = Ragdoll::TagService.extract(content)
# => ["database:postgresql", "performance:optimization", "tutorial:guide"]
```

### With Existing Ontology

Provide existing tags for consistency:

```ruby
existing_tags = Ragdoll::Tag.pluck(:name).sample(20)

tags = Ragdoll::TagService.extract(
  content,
  existing_ontology: existing_tags
)
```

### Custom Extractor

Replace the default LLM extractor with your own:

```ruby
custom_extractor = ->(content, ontology) {
  # Your custom logic
  keywords = content.downcase.scan(/\b\w+\b/).uniq
  keywords.select { |k| k.length > 4 }
}

tags = Ragdoll::TagService.extract(
  content,
  extractor: custom_extractor
)
```

## Tagging Documents and Embeddings

### Document-Level Tags

Tag entire documents for broad categorization:

```ruby
# Add tags to document
Ragdoll::TagService.add_tags_to_document(
  document_id,
  ["ai:llm", "research:paper"],
  source: 'manual',      # 'auto' or 'manual'
  confidence: 1.0        # 0.0 to 1.0
)

# Access document tags
document = Ragdoll::Document.find(document_id)
document.tags.pluck(:name)  # => ["ai:llm", "research:paper"]
```

### Embedding-Level Tags (Chunk Tags)

Tag individual chunks for fine-grained classification:

```ruby
# Add tags to specific embedding/chunk
Ragdoll::TagService.add_tags_to_embedding(
  embedding_id,
  ["code:python", "example:snippet"],
  source: 'auto',
  confidence: 0.85
)

# Access embedding tags
embedding = Ragdoll::Embedding.find(embedding_id)
embedding.tags.pluck(:name)  # => ["code:python", "example:snippet"]
```

## Tag Hierarchy

### Structure

Tags are stored with hierarchy metadata:

```ruby
tag = Ragdoll::Tag.find_by(name: "ai:llm:embedding")

tag.name        # "ai:llm:embedding"
tag.parent_name # "ai:llm"
tag.depth       # 2 (zero-indexed: ai=0, llm=1, embedding=2)
tag.root?       # false

tag.hierarchy
# => {
#   full: "ai:llm:embedding",
#   root: "ai",
#   parent: "ai:llm",
#   levels: ["ai", "llm", "embedding"],
#   depth: 3
# }
```

### Tree Navigation

```ruby
# Get root tags only
Ragdoll::Tag.root_tags
# => [#<Tag name="ai">, #<Tag name="database">, ...]

# Get tags by depth
Ragdoll::Tag.by_depth(1)  # All second-level tags

# Get children of a tag
parent = Ragdoll::Tag.find_by(name: "database")
parent.children
# => [#<Tag name="database:postgresql">, #<Tag name="database:mysql">, ...]

# Get all descendants
parent.descendants
# => All tags starting with "database:"

# Get ancestors
tag = Ragdoll::Tag.find_by(name: "ai:llm:embedding")
tag.ancestors
# => [#<Tag name="ai">, #<Tag name="ai:llm">]
```

### Automatic Parent Creation

When creating a hierarchical tag, parents are automatically created:

```ruby
# This creates three tags: "cloud", "cloud:aws", "cloud:aws:s3"
Ragdoll::Tag.find_or_create_with_hierarchy!("cloud:aws:s3")
```

## Tag-Based Search

### Filter by Specific Tags

```ruby
# Find content with exact tags
results = client.hybrid_search(
  query: "performance optimization",
  tags: ["database:postgresql"]
)
```

### Hierarchical Matching

Searching for a parent tag matches all descendants:

```ruby
# Matches database:postgresql, database:mysql, database:sqlite, etc.
embeddings = Ragdoll::Embedding
  .joins(:tags)
  .where(ragdoll_tags: { name: "database" })

# Or use starting_with for explicit hierarchical search
Ragdoll::Tag.starting_with("database")
```

### Combined Search Strategies

In hybrid search, tag matches contribute to the RRF score:

```ruby
results = client.hybrid_search(
  query: "indexing strategies",
  tags: ["database:postgresql", "performance"]
)

# Results that match tags get boosted in RRF scoring
results[:results].each do |r|
  puts "Sources: #{r['sources']}"      # May include 'tags'
  puts "Matched: #{r['matched_tags']}" # Tags that matched
  puts "Score: #{r['tag_score']}"      # Ratio of matched tags
end
```

## Singularization

The tag system automatically singularizes plural terms for consistency:

```ruby
Ragdoll::TagService.singularize_tag_levels("databases:postgresql")
# => "database:postgresql"

Ragdoll::TagService.singularize_tag_levels("languages:ruby")
# => "language:ruby"
```

### Skip List

Some terms are preserved in their plural form:

```ruby
# These are NOT singularized
"rails"        # frameworks with 's'
"kubernetes"   # proper names
"analytics"    # words ending in 'ics'
"aws"          # acronyms
"postgresql"   # database names
```

## Usage Tracking

Tags track their usage count:

```ruby
# Get most used tags
popular_tags = Ragdoll::Tag.by_usage.limit(10)

popular_tags.each do |tag|
  puts "#{tag.name}: #{tag.usage_count} uses"
end

# Increment usage
tag = Ragdoll::Tag.find_by(name: "database:postgresql")
tag.increment_usage!
```

## Circuit Breaker Protection

Tag extraction uses a circuit breaker to handle LLM API failures:

```ruby
# Check circuit breaker state
breaker = Ragdoll::TagService.circuit_breaker
breaker.closed?     # true = healthy
breaker.open?       # true = failing, won't make requests
breaker.half_open?  # true = testing after failure

# Reset if needed (useful in tests)
Ragdoll::TagService.reset_circuit_breaker!
```

When the circuit breaker is open, tag extraction raises `CircuitBreakerOpenError` instead of making failing API calls.

## Database Schema

### Tags Table

```sql
CREATE TABLE ragdoll_tags (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR NOT NULL UNIQUE,
  parent_name VARCHAR,
  depth INTEGER DEFAULT 0,
  usage_count INTEGER DEFAULT 0,
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);

CREATE UNIQUE INDEX idx_tags_name ON ragdoll_tags (name);
CREATE INDEX idx_tags_parent ON ragdoll_tags (parent_name);
CREATE INDEX idx_tags_depth ON ragdoll_tags (depth);
```

### Association Tables

```sql
CREATE TABLE ragdoll_document_tags (
  id BIGSERIAL PRIMARY KEY,
  document_id BIGINT REFERENCES ragdoll_documents(id),
  tag_id BIGINT REFERENCES ragdoll_tags(id),
  confidence FLOAT DEFAULT 1.0,
  source VARCHAR DEFAULT 'auto',
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);

CREATE TABLE ragdoll_embedding_tags (
  id BIGSERIAL PRIMARY KEY,
  embedding_id BIGINT REFERENCES ragdoll_embeddings(id),
  tag_id BIGINT REFERENCES ragdoll_tags(id),
  confidence FLOAT DEFAULT 1.0,
  source VARCHAR DEFAULT 'auto',
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);
```

## Best Practices

### 1. Design a Consistent Ontology

```ruby
# Good: Consistent hierarchy patterns
"language:ruby"
"language:python"
"framework:rails"
"framework:django"

# Avoid: Inconsistent patterns
"ruby-language"
"python"
"framework:rails"
"django-framework"
```

### 2. Balance Specificity

```ruby
# Too broad (not useful for filtering)
"document"

# Too specific (not enough matches)
"database:postgresql:13.4:ubuntu:performance:vacuum:autovacuum"

# Good balance (2-3 levels)
"database:postgresql:performance"
```

### 3. Use Both Document and Chunk Tags

```ruby
# Document-level: broad categorization
add_tags_to_document(doc_id, ["tutorial", "database"])

# Chunk-level: specific content
add_tags_to_embedding(embedding_id, ["code:sql", "example:query"])
```

### 4. Leverage Auto-Extraction

```ruby
# Let LLM extract initial tags, then refine manually
auto_tags = Ragdoll::TagService.extract(content)
refined_tags = auto_tags + ["manual:verified"]
```

### 5. Track Confidence

```ruby
# High confidence for manual tags
add_tags_to_document(doc_id, ["verified"], source: 'manual', confidence: 1.0)

# Lower confidence for auto-extracted
add_tags_to_document(doc_id, extracted_tags, source: 'auto', confidence: 0.8)
```

## See Also

- [Hybrid Search](hybrid-search.md) - Using tags in RRF search
- [Keywords Search](keywords-search.md) - Keyword-based filtering
- [Document Processing](document-processing.md) - Automatic tagging during import
- [API Services Reference](../api-reference/api-services.md) - TagService API
