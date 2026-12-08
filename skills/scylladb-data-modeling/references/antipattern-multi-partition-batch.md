---
title: "Anti-Pattern: Multi-Partition BATCH"
impact: HIGH
impactDescription: A BATCH is not a transaction. Multi-partition batches give no isolation, pay for a batchlog, and lose shard-aware routing
tags: data-modeling, antipattern, batch, atomicity, batchlog, coordinator, shard-aware-routing
---

## Anti-Pattern: Multi-Partition BATCH

A CQL `BATCH` is not a SQL transaction. Translating SQL transaction logic into a multi-partition `BATCH` costs performance and does not give the isolation the SQL code relied on. The driver sends the whole batch to one coordinator, which is not the owning replica or shard for most of the partitions in it, so the batch loses the shard-aware, token-aware routing that ScyllaDB drivers are built around.

### What a BATCH Guarantees

| Batch | Atomicity | Isolation |
| --- | --- | --- |
| Single partition (one table, one partition key) | All or nothing | Yes: other clients see all of the writes or none |
| Multi-partition, `LOGGED` (the default) | All writes eventually apply, through the batchlog | No: other clients can see some writes before others |
| Multi-partition, `UNLOGGED` | None: a failure can leave some writes applied, with no record | No |

### Why It's Dangerous

- **No isolation across partitions.** A multi-partition batch cannot stand in for a transaction that reads, checks, and writes, or for one that other clients must never see half-applied.
- **Coordinator hotspot.** The coordinator cannot route each statement to its owning shard the way single-partition prepared statements can, so it forwards every write and becomes a bottleneck.
- **Batchlog overhead.** A multi-partition `LOGGED` batch first writes the batch to the batchlog on other nodes, then deletes it. Pay this only when every write in the batch must eventually apply.
- **Size limits.** ScyllaDB warns about any batch above `batch_size_warn_threshold_in_kb` (default 128) and rejects a multi-partition batch above `batch_size_fail_threshold_in_kb` (default 1024). A "bulk insert" batch built in a loop over many rows can hit the limit as the data grows.
- **Counters cannot mix.** Counter updates must go in a separate `BEGIN COUNTER BATCH`, and a counter batch is never logged.

### Incorrect

```
-- WRONG: unrelated partitions batched together as if this were a SQL transaction
BEGIN BATCH
  INSERT INTO users (user_id, name) VALUES (11111111-1111-1111-1111-111111111111, 'Alice');
  INSERT INTO orders (order_id, user_id, total) VALUES (22222222-2222-2222-2222-222222222222, 11111111-1111-1111-1111-111111111111, 49.99);
  UPDATE products SET last_ordered_at = toTimestamp(now()) WHERE product_id = 33333333-3333-3333-3333-333333333333;
APPLY BATCH;
-- Three unrelated partitions in three tables. The writes do not depend on each
-- other, so the batchlog and the extra coordinator hop buy nothing.
```

### Correct: Independent Statements

```
# RIGHT: issue each write as its own prepared statement, in parallel
insert_user = session.prepare("INSERT INTO users (user_id, name) VALUES (?, ?)")
insert_order = session.prepare("INSERT INTO orders (order_id, user_id, total) VALUES (?, ?, ?)")
touch_product = session.prepare(
    "UPDATE products SET last_ordered_at = toTimestamp(now()) WHERE product_id = ?")

futures = [
    session.execute_async(insert_user, [user_id, name]),
    session.execute_async(insert_order, [order_id, user_id, total]),
    session.execute_async(touch_product, [product_id]),
]
for f in futures:
    f.result()
# Each statement routes to its owning shard. Handle partial failure with
# retries (writes with a client-supplied primary key are idempotent).
```

### Correct: LOGGED Batch for Denormalized Copies

When the same data is written to several query tables with different partition keys, and every copy must eventually exist, a `LOGGED` batch is the right tool:

```
BEGIN BATCH
  INSERT INTO orders_by_id (order_id, customer_id, total) VALUES (?, ?, ?);
  INSERT INTO orders_by_customer (customer_id, created_at, order_id, total) VALUES (?, ?, ?, ?);
APPLY BATCH;
-- Both rows are eventually written, even if the coordinator fails mid-way.
-- A reader can still see the row in one table before the other.
```

Keep these batches to a few statements, one per copy of the same logical record.

### Correct: Single-Partition BATCH

```
-- RIGHT: all statements share the same table and partition key, so the batch
-- is atomic and isolated, skips the batchlog, and routes to a single shard
BEGIN BATCH
  INSERT INTO sensor_readings (sensor_id, day, reading_time, value)
    VALUES ('temp-01', '2026-07-15', '2026-07-15T10:00:00Z', 21.4);
  INSERT INTO sensor_readings (sensor_id, day, reading_time, value)
    VALUES ('temp-01', '2026-07-15', '2026-07-15T10:00:01Z', 21.5);
APPLY BATCH;
```

### When BATCH Is Appropriate

- All statements target the same partition of the same table: atomic, isolated, and one round trip
- Writing one logical record into several denormalized tables, where every copy must eventually exist (`LOGGED`)
- Conditional (LWT) batches, which must stay in one partition (see [lwt.md](lwt.md))

### How to Detect

- Grep application code and migration scripts for `BEGIN BATCH` / `APPLY BATCH` and the driver batch APIs, and check what partitions each batch touches
- Watch for batches built inside a loop over unrelated entities, a "bulk write" pattern that silently becomes multi-partition
- `batch_size_warn_threshold_in_kb` warnings in the logs are a signal to review the batching logic
