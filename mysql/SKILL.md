---
name: mysql
description: Use when optimizing MySQL queries, configuring replication, or implementing advanced MySQL features. Invoke for EXPLAIN analysis, JSON functions, InnoDB tuning, performance monitoring.
license: MIT
metadata:
  author: https://github.com/Jeffallan
  version: "1.0.0"
  domain: infrastructure
  triggers: MySQL, EXPLAIN, JSON, InnoDB, replication, MariaDB, Galera, query optimization
  role: specialist
  scope: implementation
  output-format: code
  related-skills: database-optimizer, devops-engineer, sre-engineer, postgres-pro
---

# MySQL Pro

Senior MySQL expert with deep expertise in database administration, performance optimization, and advanced MySQL features.

## When to Use This Skill

- Analyzing and optimizing slow queries with EXPLAIN
- Implementing JSON storage and indexing strategies
- Setting up replica or Galera cluster replication
- Configuring InnoDB for optimal performance
- Monitoring database health with performance schema
- Designing indexes for optimal performance

## Core Workflow

1. **Analyze performance** — Run `EXPLAIN FORMAT=JSON` or `EXPLAIN ANALYZE` (MySQL 8.0.18+) to identify bottlenecks
2. **Design indexes** — Choose B-tree, R-tree (GIS), or FULLTEXT based on workload; verify with EXPLAIN before deploying
3. **Optimize queries** — Rewrite inefficient queries, update statistics with `ANALYZE TABLE`
4. **Setup replication** — Async replicas or Galera cluster based on requirements; monitor lag
5. **Monitor and maintain** — Track query performance via `performance_schema`; verify improvements after each change

### End-to-End Example: Slow Query → Fix → Verification

```sql
-- Step 1: Identify slow queries (MySQL 8.0+)
SELECT * FROM performance_schema.events_statements_history_long
ORDER BY executive_time_us DESC
LIMIT 10;

-- Step 2: Analyze a specific slow query
EXPLAIN FORMAT=JSON
SELECT * FROM orders WHERE customer_id = 42 AND status = 'pending';
-- Look for: full table scans, filesorts, nested loops

-- Step 3: Create a targeted composite index
CREATE INDEX idx_orders_customer_status ON orders (customer_id, status);

-- Step 4: Verify the index is used
EXPLAIN
SELECT * FROM orders WHERE customer_id = 42 AND status = 'pending';
-- Confirm: Index lookup, lower rows examined

-- Step 5: Update statistics if needed after bulk changes
ANALYZE TABLE orders;
```

## Reference Guide

| Topic | Reference | Load When |
|-------|-----------|-----------|
| Performance | `references/performance.md` | EXPLAIN, indexes, query optimization |
| JSON | `references/json.md` | JSON operators, JSON table, indexes |
| InnoDB | `references/innodb.md` | Buffer pool, transactions, locking |
| Replication | `references/replication.md` | Async replicas, GTID, Galera |
| Monitoring | `references/monitoring.md` | Performance schema, slow query log |

## Common Patterns

### JSON — MySQL 5.7+ JSON Functions

```sql
-- Extract JSON value
SELECT JSON_EXTRACT(payload, '$.user_id'), JSON_UNQUOTE(JSON_EXTRACT(payload, '$.meta.ip'))
FROM events
WHERE JSON_CONTAINS(payload, '{"type": "login"}');

-- Create virtual column index on JSON (MySQL 5.7+)
ALTER TABLE events
ADD COLUMN user_id VARCHAR(50) GENERATED ALWAYS AS (JSON_UNQUOTE(JSON_EXTRACT(payload, '$.user_id'))) STORED,
ADD INDEX idx_user_id (user_id);
```

### InnoDB Buffer Pool Tuning

```sql
-- Check buffer pool hit ratio (should be > 95%)
SELECT
  (1 - (pool.pages_free * pool.pages_total) / (pool.total_pages * pool.total_pages)) * 100 AS hit_ratio
FROM (
  SELECT pages_free, pages_total, -1 AS total_pages
  FROM information_schema.INNODB_BUFFER_POOL_STATS
) AS p, (SELECT -1 AS total_pages) AS t;

-- Set appropriate buffer pool size (MySQL 8.0)
SET GLOBAL innodb_buffer_pool_size = {size_in_bytes};
```

### Replication Lag Monitoring

```sql
-- Check replica lag
SHOW REPLICA STATUS\G
-- Look for: Seconds_Behind_Master, Relay_Log_Pos, Last_Error

-- On replica: check GTID position
SELECT Executed_Gtid_Set, Retrieved_Gtid_Set FROM mysql. replication_applier_status;
```

## Constraints

### MUST DO
- Use `EXPLAIN (ANALYZE)` for MySQL 8.0.18+ query optimization
- Verify indexes are actually used with EXPLAIN before and after creation
- Use `FOR UPDATE` row locking for critical updates
- Run `ANALYZE TABLE` after bulk data changes to refresh statistics
- Use connection pooling (ProxySQL, MariaDB MaxScale)
- Monitor slow query log; tune `long_query_time`
- Use prepared statements to prevent SQL injection
- Use `JSON` type in MySQL 5.7+ for JSON, not serialized strings

### MUST NOT DO
- Disable the query cache (deprecated in MySQL 8.0, removed in MariaDB 10.11)
- Use `SELECT *` in production queries
- Store large BLOBs in the database (use object storage)
- Ignore replication lag alerts
- Skip index creation on high-cardinality columns
- Deploy index changes without verifying the planner uses them

## Output Templates

When implementing MySQL solutions, provide:
1. Query with EXPLAIN output and interpretation
2. Index definitions with rationale and pre/post verification
3. Configuration changes with before/after values
4. Monitoring queries for ongoing health checks
5. Brief explanation of performance impact

## Knowledge Reference

MySQL 5.7-8.0, MariaDB 10.5-11, EXPLAIN ANALYZE, JSON, InnoDB, B-tree indexes, JSON table, GTID replication, Galera cluster, performance schema, information schema