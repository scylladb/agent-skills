# Size Vector Search

```
POST https://developers.scylladb.dev/api/v1/vector-sizing
Content-Type: application/json
```

The API returns the Vector Store nodes, ScyllaDB nodes, and monthly cost that a Vector Search workload needs on ScyllaDB Cloud. `GET` the same URL for the OpenAPI schema with the exact limits. For background on memory and instance choice, see [Sizing and Capacity Planning](https://cloud.docs.scylladb.com/stable/vector-search/vector-search-sizing.md).

## Request

Use the user's numbers. This example is 50M 768-dimension embeddings at 5k queries/s and 95% recall:

```json
{
  "numVectors": 50000000,
  "dimensions": 768,
  "targetQps": 5000,
  "recall": 95
}
```

| Field | Required | Default | Limits |
| --- | --- | --- | --- |
| `numVectors` | yes | | 10,000–500,000,000 |
| `dimensions` | yes | | 1–4,000 |
| `targetQps` | yes | | 10–100,000 |
| `recall` | no | 95 | 70–99, whole percent |
| `k` | no | 10 | 1–1,000 results per query |
| `quantization` | no | `"none"` | `"none"`, `"scalar"`, `"binary"` |
| `metadataBytesPerVector` | no | 100 | 4–1,048,576 |
| `filteringColumns` | no | 0 | 0–10 |

- Ask for `numVectors`, `dimensions`, and `targetQps` together if any are missing. The embedding model usually fixes `dimensions`; ask for the model if the user does not know it.
- Send recall as a whole percentage: 0.95 becomes 95.
- Send integers only. Unknown fields are rejected.
- Name every default you used in the answer.

## Scenarios

- **Quantization:** `"scalar"` and `"binary"` shrink index memory but add re-ranking work, so the API sizes them with more compute. Compare them as separately labeled scenarios with otherwise identical inputs. To configure quantization on the index itself, use the `scylladb-vector-search` skill and [Quantization and Rescoring](https://cloud.docs.scylladb.com/stable/vector-search/vector-search-quantization.md).
- **Growth:** for a growing corpus, size today's vector count and the expected count as separate scenarios.
- **Index does not fit:** a 400 error saying no instance has enough RAM means the index is too large for one Vector Store node. Suggest quantization, and size it as a new scenario.

## Explaining the Result

Report:

- `instanceSelection`: `numInstances` × `instanceType`, with `totalVcpus` and `totalRamGb`.
- Monthly cost on one year upfront (`totalCostPerMonthYearly`) and on-demand (`totalCostPerMonth`). Annual cost is 12 × monthly.
- `scylladbNode`: `numNodes` × `vcpusPerNode` vCPU and `totalStorageGb`.
- `algorithmVersion` and the pricing source (`pricing.source`, `pricing.fetchedAt`, `pricing.cached`).

The cost covers the Vector Store nodes only. Say that the ScyllaDB nodes, data transfer, and embedding generation are priced separately. Prices are AWS us-east-1 list prices. These are estimates, not bills.

## Errors

A 400 response has an `error` message with the violated limit or the RAM problem above. Report it and ask the user for a valid value. For any other failure, report it and stop. Never estimate instance counts or prices from memory.
