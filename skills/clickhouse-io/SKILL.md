---
name: clickhouse-io
description: ClickHouse database patterns, query optimization, analytics, and data engineering best practices for high-performance analytical workloads.
version: 1.0
priority: MEDIUM
---

# ClickHouse Analytics Patterns

ClickHouse-specific patterns for high-performance analytics, OLAP storage, and data engineering.

## Overview
ClickHouse is an open-source column-oriented DBMS for real-time analytical reporting.

## Key Table Engines

### MergeTree Engine (Standard)
```sql
CREATE TABLE analytics_events (
    event_date Date,
    event_time DateTime,
    user_id UInt64,
    event_type LowCardinality(String),
    payload String
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(event_date)
ORDER BY (event_type, event_date, user_id)
SETTINGS index_granularity = 8192;
```

## Best Practices
1. **LowCardinality**: Use `LowCardinality(String)` for strings with fewer than 10,000 distinct values.
2. **Order By Selection**: Put the most filtered columns first in the `ORDER BY` tuple.
3. **Partitioning**: Partition by month (`toYYYYMM`) or week. Never partition by day if cardinality is too high.
4. **Batch Inserts**: Always insert in batches of 1,000 to 100,000 rows. Avoid single-row inserts.
