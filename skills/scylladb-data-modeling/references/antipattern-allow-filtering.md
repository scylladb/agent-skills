---
title: "Anti-Pattern: ALLOW FILTERING"
impact: CRITICAL
impactDescription: "Causes full cluster scans — the single most common ScyllaDB performance mistake"
tags: data-modeling, antipattern, allow-filtering, full-scan, performance
---

## Anti-Pattern: ALLOW FILTERING

**Without the full partition key, `ALLOW FILTERING` forces ScyllaDB to scan every partition in the table.** ScyllaDB cannot determine which node holds the data, so it reads ALL partitions on ALL nodes, then filters the results. The cost is O(N) in the total data size, regardless of how many rows match. With the full partition key restricted, `ALLOW FILTERING` scans only that one partition: the cost is the partition's size, which is acceptable when the partition is bounded.

### Why It's Dangerous (Without the Partition Key)

- **Full cluster scan** — every node reads every partition, serializing results back to the coordinator
- **Unpredictable latency** — query time grows linearly with data size: acceptable on 1000 rows, catastrophic on 100 million
- **Resource exhaustion** — a single `ALLOW FILTERING` query can saturate CPU, disk I/O, and memory on all nodes simultaneously
- **Coordinator bottleneck** — one node must collect and merge results from all other nodes

### Incorrect: Query Without Partition Key

```sql
CREATE TABLE orders (
    order_id uuid PRIMARY KEY,
    customer_id uuid,
    status text,
    total decimal,
    created_at timestamp
);

-- WRONG: customer_id is not the partition key
SELECT * FROM orders WHERE customer_id = ? ALLOW FILTERING;
-- Scans every order in the entire table to find ones matching this customer
```

### Correct: Design the Table for the Query

```sql
-- RIGHT: Create a table where customer_id IS the partition key
CREATE TABLE orders_by_customer (
    customer_id uuid,
    created_at timestamp,
    order_id uuid,
    status text,
    total decimal,
    PRIMARY KEY (customer_id, created_at, order_id)
) WITH CLUSTERING ORDER BY (created_at DESC, order_id ASC);
-- order_id keeps two orders placed in the same millisecond from overwriting each other

-- Efficient: goes directly to the correct partition
SELECT * FROM orders_by_customer WHERE customer_id = ?;
```

### Incorrect: Filtering Inside a Large Partition

```sql
CREATE TABLE products (
    category text,
    product_id uuid,
    name text,
    price decimal,
    in_stock boolean,
    PRIMARY KEY (category, product_id)
);

-- WRONG when the partition is large and few rows match
SELECT * FROM products WHERE category = 'Electronics' AND in_stock = true ALLOW FILTERING;
-- category (the partition key) limits the scan to one partition, but ScyllaDB
-- still reads every row in it and checks in_stock. On a partition with
-- millions of products, that is slow even if only a few rows match.
```

### Correct: Include Filter Columns in the Model

If you frequently filter by `in_stock`, either:

**Option A: Separate table for the query**
```sql
CREATE TABLE in_stock_products_by_category (
    category text,
    in_stock boolean,
    product_id uuid,
    name text,
    price decimal,
    PRIMARY KEY ((category, in_stock), product_id)
);
-- Query: WHERE category = 'Electronics' AND in_stock = true
-- in_stock is part of the key, so a stock change moves the row: delete it from
-- one partition and insert it into the other
```

**Option B: Use a local secondary index** (acceptable because the query always includes the partition key — see `secondary-indexes-and-mv.md`)
```sql
CREATE INDEX ON products ((category), in_stock);
-- Query: WHERE category = 'Electronics' AND in_stock = true
```

### When ALLOW FILTERING Is Acceptable

- **The full partition key is restricted, the partition is bounded by the schema, and most of its rows match** — filtering then costs little more than reading the partition
- **One-time analytics/debug queries** on small tables (< 10,000 rows) that are not in the application's critical path
- **Development/testing** with trivial data volumes
- **Never without the full partition key in production application code** — that is a data model problem

### Red Flags in Code Review

If you see any of these in application code, investigate:
- `ALLOW FILTERING` in a query string, especially without the full partition key
- A `SELECT` with a `WHERE` clause that doesn't include all partition key columns
- Queries that work in dev but time out in production (data volume grew)
