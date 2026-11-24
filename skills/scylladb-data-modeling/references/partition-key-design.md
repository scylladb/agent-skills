---
title: Partition Key Design
impact: CRITICAL
impactDescription: Determines data distribution, query capability, and cluster balance
tags: data-modeling, fundamentals, partition-key, composite-key, distribution, cardinality
---

## Partition Key Design

**The partition key determines which node and shard holds your data.** It is the most critical design decision in a ScyllaDB table. A poor partition key causes hot spots, large partitions, or queries that require table scans.

### Rules

1. **Every `SELECT` must include the full partition key in the `WHERE` clause** — without it, ScyllaDB must scan every node (requires `ALLOW FILTERING`)
2. **High cardinality** — the partition key should have many distinct values to distribute data evenly across the cluster
3. **Even distribution** — no single partition key value should receive a disproportionate share of reads or writes
4. **Right granularity** — one row per partition is right for key lookups. If queries read a range or a sorted set of rows, put those rows in one partition with clustering columns, but keep the partition bounded (millions of rows per partition creates large partitions)

### Simple Partition Key

A single column as the partition key:

```
CREATE TABLE users (
    user_id uuid PRIMARY KEY,
    name text,
    email text
);
-- partition key: user_id
-- No clustering columns
-- One row per partition
```

Best when: each entity is accessed individually by its ID.

### Composite Partition Key

Multiple columns form the partition key (wrapped in extra parentheses):

```
CREATE TABLE sensor_readings (
    sensor_id text,
    day date,
    reading_time timestamp,
    value double,
    PRIMARY KEY ((sensor_id, day), reading_time)
) WITH CLUSTERING ORDER BY (reading_time DESC);
```

- Partition key: `(sensor_id, day)` — data for one sensor on one day lives in one partition
- Clustering column: `reading_time` — readings sorted newest-first within each partition
- Query: `SELECT * FROM sensor_readings WHERE sensor_id = ? AND day = ?`

This is a **bucketing** pattern — each partition is bounded to one day's data for one sensor.

### Incorrect: Low-Cardinality Partition Key

```
-- WRONG: Only a few distinct values → hot partitions
CREATE TABLE events (
    event_type text,
    event_time timestamp,
    data text,
    PRIMARY KEY (event_type, event_time)
);
-- If event_type has 5 values, ALL data goes to 5 partitions
-- 5 nodes/shards do all the work, rest of cluster is idle
```

### Correct: Add Cardinality

```
-- RIGHT: Add a bucketing dimension for cardinality
CREATE TABLE events (
    event_type text,
    bucket int,          -- e.g., hash(event_id) % 100
    event_time timestamp,
    event_id uuid,
    data text,
    PRIMARY KEY ((event_type, bucket), event_time, event_id)
) WITH CLUSTERING ORDER BY (event_time DESC, event_id ASC);
-- 5 event types × 100 buckets = 500 partitions → well distributed
-- event_id keeps two events with the same event_time from overwriting each other
```

Trade-off: queries for a single `event_type` now require reading up to 100 partitions (fan-out). Choose the bucket count based on your write rate vs. read pattern.

### Choosing the Right Partition Key

| Access Pattern               | Partition Key            | Why                          |
| ---------------------------- | ------------------------ | ----------------------------- |
| Lookup by user               | `user_id`                | 1:1 mapping                   |
| Messages in a conversation   | `conversation_id`        | All messages together         |
| Sensor data (time-series)    | `(sensor_id, day)`       | Bounded daily partitions      |
| Events by type (high volume) | `(event_type, bucket)`   | Distribute high-volume types  |
| Entity in a multi-tenant app | `(tenant_id, entity_id)` | Large tenants spread out       |

### Partition Size Guidelines

- **Target**: 100 MB or less per partition
- **Soft warning**: > 100 MB — queries may become slower, compaction takes longer
- **Hard trouble**: > 1 GB — hot shard, query timeouts, slow repair and streaming
- Monitor with `nodetool tablehistograms <keyspace>.<table>` — check the partition size percentiles

Note: 100 MB is a design target, not ScyllaDB's current system default. The scylla.yaml parameter that controls ScyllaDB's own large-partition warning, compaction_large_partition_warning_threshold_mb, currently defaults to 1000 MB. Designing to the stricter 100 MB target leaves headroom before the system's own warning would fire, and is a better guide for schema design than the configured default itself.

### Verify Partition Key Distribution

Token values do not show skew. The Murmur3 partitioner spreads tokens over the whole range whatever the cardinality, and `SELECT token(pk) ... LIMIT n` returns the lowest tokens first, not a sample. Look at partition sizes and access counts instead:

```
# Most-accessed partitions on this node, sampled for 10 seconds
nodetool toppartitions <keyspace> <table> 10000
```

```
-- Partitions over the large-partition thresholds, recorded by this node when it writes SSTables
SELECT partition_key, partition_size, rows
FROM system.large_partitions
WHERE keyspace_name = '<keyspace>' AND table_name = '<table>';
```

Both are per node, so check every node. In ScyllaDB Monitoring, uneven load across shards of the same node also points to a hot partition (see [antipattern-hot-partitions.md](antipattern-hot-partitions.md)).
