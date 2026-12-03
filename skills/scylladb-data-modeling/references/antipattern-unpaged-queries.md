---
title: "Anti-Pattern: Unpaged Queries"
impact: CRITICAL
impactDescription: Unbounded result sets cause cluster-wide memory pressure, timeouts, and node instability
tags: data-modeling, antipattern, paging, fetch-size, memory
---

## Anti-Pattern: Unpaged Queries

A SELECT without paging asks the coordinator to assemble the entire result set before returning anything to the client. On a small table this is invisible. On a table with an unbounded or large result set, it forces the coordinator to hold the full result in memory, increases the chance of timeouts, and can degrade the whole node, not just the one query, because ScyllaDB is shard-per-core and one shard doing this work blocks other work queued on it.

### Why It's Dangerous

- Unbounded memory growth on the coordinator while it assembles the full result
- Increased timeout risk on large tables
- ScyllaDB itself (not only ScyllaDB Cloud) ends a page at `query_page_size_in_bytes` of result data (default 1 MB), so a page can hold far fewer rows than the fetch size. Iterate until there is no paging state; never assume one page holds the whole result
- An unpaged query logs a warning once its result exceeds `max_memory_for_unlimited_query_soft_limit` and fails once it exceeds `max_memory_for_unlimited_query_hard_limit`. A query that works on today's data fails as the data grows
- Can degrade a whole shard, not just the offending query, due to ScyllaDB's shard-per-core architecture

### Incorrect: Python Driver

```
from cassandra.query import SimpleStatement
statement = SimpleStatement(
    "SELECT * FROM events WHERE partition_key = %s",
    fetch_size=None  # disables paging: the whole result comes back in one response
)
rows = session.execute(statement, [pk])
# Setting session.default_fetch_size = None has the same effect for every query.
```

### Correct: Python Driver

```
from cassandra.query import SimpleStatement
statement = SimpleStatement(
    "SELECT * FROM events WHERE partition_key = %s",
    fetch_size=1000
)
for row in session.execute(statement, [pk]):
    process(row)
# The driver transparently fetches subsequent pages as iteration continues.
```

### Incorrect: Rust Driver

```
session.query_unpaged("SELECT * FROM events WHERE partition_key = ?", (pk,)).await?;
// query_unpaged / execute_unpaged bypass paging entirely.
```

### Correct: Rust Driver

```
use futures::TryStreamExt;

let mut rows = session
    .query_iter("SELECT id, value FROM events WHERE partition_key = ?", (pk,))
    .await?
    .rows_stream::<(i64, String)>()?;
while let Some((id, value)) = rows.try_next().await? {
    process(id, value);
}
// query_iter / execute_iter page automatically.
```

### When Skipping Paging Is Acceptable

- Queries guaranteed by the schema to return at most one row (a full primary key lookup)
- A bounded clustering range on a partition that is itself size-bounded by design (see antipattern-large-partitions.md)
- If the result size cannot be bounded by the schema itself, it should be paged rather than left unbounded on the assumption that current data volume is small

### How to Detect

- Grep application code for `query_unpaged`, `execute_unpaged` (Rust), `fetch_size=None` / `default_fetch_size = None` (Python), `setFetchSize(Integer.MAX_VALUE)` (Java driver 3.x), or a page size of 0 or less in gocql (`Query.PageSize`, `Session.SetPageSize`, `ClusterConfig.PageSize`). In Java driver 4.x, `setPageSize(0)` falls back to the configured default and does not disable paging; look for a very large `setPageSize` or `basic.request.page-size` instead
- In ScyllaDB Cloud, unusually large per-query response sizes or coordinator memory pressure isolated to specific queries is the operational signal
