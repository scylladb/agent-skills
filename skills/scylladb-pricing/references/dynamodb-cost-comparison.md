# Compare ScyllaDB Cloud with DynamoDB On-Demand

```
POST https://developers.scylladb.dev/api/v1/calculator
Content-Type: application/json
```

The API compares ScyllaDB Cloud with DynamoDB on-demand for one AWS workload and returns monthly and annual USD for each. `GET` the same URL for the OpenAPI schema with the exact limits.

## Steady Traffic

Use the user's numbers. This example is 50k reads/s, 20k writes/s, 1 TB stored and 1 KiB items:

```json
{
  "scyllaPricing": "hybrid",
  "averageReadsPerSec": 50000,
  "averageWritesPerSec": 20000,
  "storageGB": 1000,
  "itemSizeB": 1024
}
```

- Send integer operations per second, decimal GB, and bytes.
- If the user gives only total throughput, ask for the read/write split.
- `regions` defaults to 1 and `readConst` (the percentage of strongly consistent DynamoDB reads) to 100. State these defaults when you use them.
- Always send `scyllaPricing`. Use `"hybrid"` unless the user asks for `"flex"`. The API defaults to `"flex"` for older clients, so omitting the field silently changes the plan.

## Traffic Patterns

- **Overnight batch:** add `"workload": "batch"` to the steady request. Both rates rise to 6× the supplied off-peak rates from 00:00 to 04:00 every day.
- **Daily peaks:** set `"workload": "baselinePeak"` and replace both average rates with `baselineReads`, `baselineWrites`, `peakReads`, `peakWrites`, `peakDurationReads`, and `peakDurationWrites`. Peaks are total rates, not increments, and durations are whole hours per day. For a rate that does not peak, repeat its baseline with 0 peak hours. Never use an all-day average as the baseline.
- **Hourly profile:** set `"workload": "custom"` and replace both averages with `seriesReads` and `seriesWrites`. Each is a string of 24 dot-separated integers in **thousands** of operations/s, starting at 00:00, for example `"50.50.50.50.300.300.300.300.50.50.50.50.50.50.50.50.50.50.50.50.50.50.50.50"`. When the user changes one hour, keep the other 23. Ask before rounding a value.

Ask about weekly or seasonal spikes, and about spikes shorter than an hour, before you model them. The API repeats one day.

## Reading the User's Evidence

- **Operation counts:** divide by the observation window in seconds, including quiet periods. 18 million reads in one hour average 5,000 reads/s.
- **Capacity units:** provisioned RCUs and WCUs describe capacity, not traffic. For single-item operations, reads consume units in 4 KiB blocks and writes in 1 KiB blocks, and an eventually consistent read costs half a strong read. Transactions, indexes, and batches change this. See [read and write capacity](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/read-write-operations.html). Prefer measured operation rates.
- **Global tables:** ask whether the supplied writes already include replication before you set `regions`, so replicas are not counted twice.
- **Infrastructure code:** if asked to inspect a project, read DynamoDB tables, replicas, consistency, and billing mode from Terraform, CloudFormation, or the application code. Keep that code local.

## Explaining the Result

The response has `scylladb` and `dynamodb`, each with `monthly` and `annual` USD, plus `workload` (the inputs used), `pricing`, and `revision`.

- Show monthly and annual cost for both side by side. Use the returned `annual` values. Annual figures are rounded down.
- Savings = `dynamodb.annual − scylladb.annual`, and the percentage is relative to `dynamodb.annual`. Call a negative difference extra cost. Do not claim ScyllaDB is always cheaper.
- ScyllaDB uses AWS us-east-1 with one year upfront. Hybrid is a Professional subscription for the baseline plus Flex overage. DynamoDB uses pinned on-demand rates. See [ScyllaDB Cloud billing](https://cloud.docs.scylladb.com/stable/cloud-services/billing.md).
- To compare Hybrid with Flex, call the API twice with identical inputs.
- The estimate excludes DynamoDB provisioned capacity, negotiated discounts, migration work, and operational costs. Separate it from savings against the user's actual AWS bill.

## Editable Calculator Links

Offer links that reopen the inputs in the browser calculator at `https://calculator.scylladb.com/`. URL-encode the returned `workload` fields as query parameters, with `provider=aws` and:

- ScyllaDB: `service=scylladb` and `pricing=<pricing.model>`. For Hybrid add `hybrid=flex`, `hybridBaseline=0`, `plan=professional`, and `term=1`.
- DynamoDB: `service=dynamodb` and `pricing=demand`.

The links contain the numeric workload, so omit them if the user wants the inputs kept private. Never put a workload description or credentials in a URL. The browser calculator uses its own current prices, so its totals can differ slightly from the API.

## Errors

A 400 response has an `error` message with the violated limit. Report it and ask the user for a valid value. For any other failure, report it and stop. Never fill in prices from memory.
