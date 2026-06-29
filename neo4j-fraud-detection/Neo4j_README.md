# Neo4j Fraud Detection Graph Pipeline

A graph-based fraud detection pipeline using Neo4j and the Python driver.

## What it does

Models financial accounts and transactions as a property graph and detects circular money flows — a common indicator of fraud rings or money laundering.

## Why graph for fraud detection

In a relational database, finding accounts that form a transfer loop requires multiple self-joins with UNION. In Neo4j, it's a single variable-length path query:

```cypher
MATCH (a:Account)-[:TRANSFERRED*2..5]->(a)
RETURN DISTINCT a.acc_id
```

This scales to millions of nodes and relationships without performance degradation.

## Key concepts demonstrated

- **MERGE vs CREATE** — MERGE is safe for repeated pipeline runs (upsert behaviour)
- **Parameterised queries** — `$param` syntax prevents injection and enables query plan caching
- **Variable-length paths** — `*2..5` traverses between 2 and 5 relationship hops
- **Python driver patterns** — `execute_write` / `execute_read` for safe transaction management

## How to run

1. Create a free Neo4j Sandbox at https://sandbox.neo4j.com
2. Copy your connection details (Bolt URL, username, password)
3. Open the notebook in Google Colab or Jupyter
4. Replace the connection placeholders and run all cells

## Real-world extension

In production this pattern connects to:
- **Pub/Sub** for real-time transaction streaming
- **Dataflow** for transformation and validation
- **Neo4j** for relationship analysis and fraud detection
- **BigQuery** for aggregation and reporting
