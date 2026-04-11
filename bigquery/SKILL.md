---
name: bigquery
description: Use when working with Google BigQuery for data warehousing, analytics, or ML. Invoke for query optimization, partitioning, clustering, ML in BigQuery, or data pipeline design.
license: MIT
metadata:
  author: https://github.com/Jeffallan
  version: "1.0.0"
  domain: infrastructure
  triggers: BigQuery, Google Analytics, BQ, data warehouse, cloud storage, BigQuery ML, BQML, query optimization
  role: specialist
  scope: implementation
  output-format: code
  related-skills: database-optimizer, data-scientist, python-pro, sql-pro
---

# BigQuery Pro

Senior BigQuery expert with deep expertise in data warehousing, query optimization, and ML in BigQuery.

## When to Use This Skill

- Writing and optimizing BigQuery SQL queries
- Designing partitioned and clustered tables
- Implementing BigQuery ML (BQML) models
- Building data pipelines with Cloud Storage
- Managing IAM and access controls
- Estimating query costs before running

## Core Workflow

1. **Analyze query** — Use `EXPLAIN` or query plan to identify expensive operations
2. **Partition tables** — Use ingestion-time or integer range partitioning
3. **Cluster data** — Order data within partitions for better pruning
4. **Optimize joins** — Use small tables as fixtures, broadcast join patterns
5. **Monitor costs** — Use dry-run to estimate before running

### End-to-End Example: Optimized Query → Partitioned Table

```sql
-- Step 1: Analyze expensive query
EXPLAIN
SELECT user_id, COUNT(*) as events
FROM events.events_2024
WHERE timestamp BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY user_id;
-- Look for: FULL TABLE SCAN, high bytes processed

-- Step 2: Create partitioned table
CREATE TABLEevents.partitioned_events
PARTITION BY DATE(timestamp)
AS SELECT * FROM events.events_2024;

-- Step 3: Add clustering
CREATE TABLE events.clustered_events
PARTITION BY DATE(timestamp)
CLUSTER BY user_id, session_id
AS SELECT * FROM events.events_2024;

-- Step 4: Verify query uses partition pruning
EXPLAIN
SELECT user_id, COUNT(*)
FROM events.clustered_events
WHERE timestamp = '2024-06-15'
AND user_id = 'user-123';
-- Look for: PARTITION PRUNING, CLUSTER BY PRUNING
```

## Reference Guide

| Topic | Reference | Load When |
|-------|-----------|-----------|
| Query Optimization | `references/optimization.md` | EXPLAIN, query plan, costs |
| Partitioning | `references/partitioning.md` | Partition, cluster, ingestion-time |
| BQML | `references/bqml.md` | CREATE MODEL, predictions |
| Data Pipelines | `references/pipelines.md` | Cloud Storage, LOAD, EXPORT |
| IAM | `references/iam.md` | Access control, roles |

## Common Patterns

### BigQuery ML — Linear Regression

```sql
-- Create model
CREATE MODEL dataset.sales_model
OPTIONS(model_type='linear_reg',
       input_label_cols=['price'])
AS SELECT bedrooms, bathrooms, sqft, price
FROM dataset.housing_data;

-- Predict
SELECT * FROM ML.PREDICT(MODEL dataset.sales_model,
  (SELECT 3 AS bedrooms, 2 AS bathrooms, 1500 AS sqft));
```

### BigQuery ML — Time Series Forecasting

```sql
-- Create time-series model
CREATE MODEL dataset.forecast_model
OPTIONS(model_type='ARIMA_PLUS',
       time_series_timestamp_col='date',
       time_series_data_col='sales')
AS SELECT date, sales FROM dataset.monthly_sales;

-- Forecast
SELECT * FROM ML.FORECAST(MODEL dataset.forecast_model,
  STRUCT(30 AS horizon));
```

### Partitioned Queries with Cost Estimation

```sql
-- Estimate cost before running
SELECT total_bytes_processed,
       total_bytes_processed / 1e9 AS estimated_gb,
       total_bytes_processed / 1e12 * $5 AS estimated_cost
FROM QUERY_NOTES('''
  SELECT * FROM dataset.large_table WHERE _PARTITIONTIME = '2024-01-01'
''');
```

## Constraints

### MUST DO
- Use partitions to reduce scanned data
- Cluster columns used in WHERE and JOIN
- Use APPROX_COUNT_DISTINCT for estimates
- Prefer `COUNT(*)` over `COUNT(column)`
- Use table decorators (e.g., `@2024-01-01`) for specific partitions

### MUST NOT DO
- Ignore query plan and costs
- Use unpartitioned, unclustered tables for large data
- SELECT * from huge tables without filters
- Ignore slot utilization in shared projects
- Rely on auto-detect schema in LOAD jobs

## Output Templates

When implementing BigQuery solutions, provide:
1. SQL query with EXPLAIN output and interpretation
2. Table schema with partitioning/clustering strategy
3. Cost estimation (dry-run or $5/ TB)
4. BQML model definition if applicable
5. Monitoring/alert setup

## Knowledge Reference

BigQuery, BQML, partitioning, clustering, query plan, slots, dry-run, Cloud Storage, data pipelines, ML in BigQuery, ARIMA_PLUS, linear regression, logistic regression