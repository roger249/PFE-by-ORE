---
layout: default
title: Home
nav_order: 1
---

# PFE by ORE — Developer Overview

Welcome to the **PFE by ORE** documentation. This site is the starting point for newly onboarded developers to understand the system architecture, data model, ORE concurrency design, and security practices.

---

## Recommended Reading Order

1. **[System Architecture](./architecture.md)**
   High-level stack (TypeScript, OpenAPI, Python/FastAPI, ORE, SQLite/Postgres, Parquet + DuckDB) and the end-to-end PFE run workflow.
2. **[Data Schema](./data-schema.md)**
   Trade persistence (`trades` + `JSONB` payload), valuation separation, and the immutable Parquet + Postgres override pattern for market data.
3. **ORE Concurrency & Dataflow**
   - [Dataflow DAG](./ORE%20concurrency/dataflow-dag.md)
   - [Dataflow Exposure Concurrency](./ORE%20concurrency/dataflow-exposure-concurrency.md)
   - [C++ Distributed Store](./ORE%20concurrency/cpp-distributed-store.md)
   - [DAG and QuantLib Note](./ORE%20concurrency/DAG%20and%20QuantLib%20Note.md)
4. **Security & Operations**
   - [Security Overview](./security/security.md)
   - [Operation Procedure on Secrets](./security/operation-procedure-on-secrets.md)
