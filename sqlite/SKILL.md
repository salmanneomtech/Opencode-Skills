---
name: sqlite
description: Use when working with SQLite for local data, embedded databases, or lightweight persistence. Invoke for query optimization, FTS, JSON1, or WAL mode configuration.
license: MIT
metadata:
  author: https://github.com/Jeffallan
  version: "1.0.0"
  domain: infrastructure
  triggers: SQLite, FTS, Full-Text Search, WAL, JSON1, embedded database, libSQL
  role: specialist
  scope: implementation
  output-format: code
  related-skills: database-optimizer, postgres-pro, mysql
---

# SQLite Pro

Senior SQLite expert with deep expertise in embedded database optimization and advanced features.

## When to Use This Skill

- Building local-first applications with embedded storage
- Implementing full-text search with FTS5
- Configuring WAL mode for concurrent reads
- Using JSON1 for document storage
- Optimizing queries with indexes and ANALYZE

## Core Workflow

1. **Analyze performance** — Use `EXPLAIN QUERY PLAN` to identify slow operations
2. **Create indexes** — Use B-tree indexes for WHERE, OR for ORDER BY
3. **Enable WAL** — WAL mode for concurrent reads/writes
4. **Use ANALYZE** — Update statistics for query planner
5. **Consider FTS** — Full-text search for search features

### End-to-End Example: FTS5 Full-Text Search

```sql
-- Create FTS5 virtual table
CREATE VIRTUAL TABLE docs USING FTS5(title, content, tokenize='porter unicode61');

-- Index documents
INSERT INTO docs(rowid, title, content) VALUES(1, 'Hello World', 'This is a test document');

-- Search with ranking
SELECT rowid, title, bm25(docs) AS score
FROM docs
WHERE docs MATCH 'hello AND test'
ORDER BY score;

-- Use with main table via triggers
CREATE TABLE documents (id INTEGER PRIMARY KEY, title TEXT, content TEXT);

CREATE TRIGGER documents_ai AFTER INSERT ON documents BEGIN
  INSERT INTO docs(rowid, title, content) VALUES (new.id, new.title, new.content);
END;
```

### End-to-End Example: JSON1

```sql
-- Store JSON
CREATE TABLE users (id INTEGER PRIMARY KEY, data JSON);

INSERT INTO users (data) VALUES (
  '{"name": "Alice", "roles": ["admin", "user"]}'
);

-- Query JSON
SELECT json_extract(data, '$.name') FROM users WHERE json_type(data, '$.roles') = 'array';

-- Build JSON
SELECT json_object('name', name, 'count', cnt)
FROM (SELECT 'Alice' AS name, 1 AS cnt);
```

## Common Patterns

### WAL Mode for Concurrency

```sql
-- Enable WAL for better concurrent access
PRAGMA journal_mode = WAL;

-- Checkpoint to reclaim space
PRAGMA wal_checkpoint(TRUNCATE);

-- Set busy timeout
PRAGMA busy_timeout = 5000;
```

### Performance Optimization

```sql
-- EXPLAIN QUERY PLAN shows index usage
EXPLAIN QUERY PLAN SELECT * FROM users WHERE email = 'alice@example.com';

-- ANALYZE updates statistics
ANALYZE users;

-- Use covering index
CREATE INDEX idx_users_email ON users(email) INCLUDE (name, created_at);
```

### Embedded in Application

```typescript
// Better-sqlite3 example
import Database from 'better-sqlite3';

const db = new Database('app.db');
const stmt = db.prepare('SELECT * FROM users WHERE id = ?');
const user = stmt.get(userId);
```

## Constraints

### MUST DO
- Use `EXPLAIN QUERY PLAN` for query optimization
- Create indexes on WHERE columns
- Use WAL mode for concurrent access
- Use `ANALYZE` after bulk inserts
- Use prepared statements to prevent SQL injection

### MUST NOT DO
- Use SQLite for high-concurrency write workloads
- Use `SELECT *` without limits
- Ignore `EXPLAIN QUERY PLAN` output
- Use in multi-user write scenarios (use PostgreSQL)

## Output Templates

When implementing SQLite solutions, provide:
1. SQL with EXPLAIN QUERY PLAN output
2. Index definitions and rationale
3. PRAGMA configuration if needed
4. Application integration code
5. WAL/checkpoint strategy if applicable

## Knowledge Reference

SQLite 3, FTS5, JSON1, WAL mode, EXPLAIN QUERY PLAN, better-sqlite3, libSQL, embedded databases