---
name: scylladb-pricing
description: Estimates ScyllaDB Cloud costs with the public ScyllaDB calculator APIs. It compares ScyllaDB Hybrid or Flex with DynamoDB on-demand for an AWS workload, and sizes Vector Search clusters with their monthly cost. Use this skill when the user asks what a workload would cost on ScyllaDB, how much they would save by moving from DynamoDB, or how many Vector Store nodes and how much RAM an embedding workload needs. Implementing Vector Search indexes and queries goes to scylladb-vector-search. Triggers on "cost", "pricing", "price", "how much", "savings", "cost comparison", "DynamoDB cost", "DynamoDB on-demand", "TCO", "ScyllaDB Hybrid", "ScyllaDB Flex", "calculator", "vector search sizing", "capacity planning", "how many nodes".
---

# ScyllaDB Pricing

If the task goes beyond this skill, use the parent `scylladb` skill for a ScyllaDB overview and the list of other ScyllaDB skills. If it is not installed, fetch it from `https://raw.githubusercontent.com/scylladb/agent-skills/main/skills/scylladb/SKILL.md`.

Two public JSON APIs at `https://developers.scylladb.dev` return ScyllaDB Cloud estimates. They need no authentication. Never estimate ScyllaDB or DynamoDB prices from memory: call the API, and if it fails, report the error.

| Question | Endpoint | Reference |
| --- | --- | --- |
| ScyllaDB vs DynamoDB on-demand for a key-value workload | `POST /api/v1/calculator` | [dynamodb-cost-comparison](references/dynamodb-cost-comparison.md) |
| Vector Search cluster size and cost | `POST /api/v1/vector-sizing` | [vector-search-sizing](references/vector-search-sizing.md) |

`GET` either endpoint for its OpenAPI schema with the exact limits.

## When to Use This Skill

- The user asks what a workload would cost on ScyllaDB Cloud
- The user wants savings or a cost comparison against DynamoDB on-demand
- The user has traffic peaks, an overnight batch, or an hourly traffic profile to price
- The user asks how many Vector Store nodes, how much RAM, or what monthly cost an embedding workload needs
- The user wants to compare quantization or corpus growth scenarios for Vector Search by cost

For adjacent topics, use the sibling skill instead:

- Creating vector indexes, ANN queries, and quantization settings in CQL: `scylladb-vector-search`
- Porting a DynamoDB application to the DynamoDB-compatible API: `scylladb-alternator`
- Measuring the real throughput and latency of a cluster: `scylladb-benchmark`

## Core Rules

1. **Use the user's numbers.** Map plain language to the API fields and state each conversion ("1 TB" → `storageGB: 1000`). The examples in the references show the format only. Never substitute them for missing inputs.
2. **Ask for all missing required inputs in one question.** Do not call the API with guessed values.
3. **Disclose defaults.** Name every optional field you left at its default.
4. **Send only numbers.** Never send the user's prompt, source code, records, account identifiers, or credentials to the API.
5. **Compare scenarios separately.** For a what-if, call the API once per scenario with otherwise identical inputs, and label each result.
6. **Report the pricing source.** Live ScyllaDB Cloud prices are cached for up to 24 hours. Give `pricing.fetchedAt`, say whether `pricing.cached` is true, and flag a snapshot fallback when `pricing.source` is `"static"`.
7. **Call them estimates.** The results are list-price estimates for AWS us-east-1, not bills or quotes. Point the user to [ScyllaDB pricing](https://www.scylladb.com/pricing/) for a quote.

## Quick Reference

- [dynamodb-cost-comparison](references/dynamodb-cost-comparison.md) — Request fields for steady traffic, daily peaks, overnight batches, and hourly profiles, how to read capacity units and AWS bills, how to explain the result, and editable calculator links. Consult before you call `/api/v1/calculator`.
- [vector-search-sizing](references/vector-search-sizing.md) — Required and default inputs, quantization and growth scenarios, which response fields to report, and what the cost excludes. Consult before you call `/api/v1/vector-sizing`.
