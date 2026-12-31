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
   High-level stack (TypeScript, OpenAPI, Python/FastAPI, ORE, SQLite/Postgres, Parquet + DuckDB), PFE run workflow, and async `run_manifests` orchestration.
2. **[Data Schema](./data-schema.md)**
   Trade persistence (`trades` + `JSONB` payload), valuation separation, immutable Parquet + Postgres overrides for market data, `netting_sets` / CSA terms, and ORE config bundles.
3. **ORE Concurrency & Dataflow**
   - [Dataflow DAG](./ORE%20concurrency/dataflow-dag.md)
   - [Dataflow Exposure Concurrency](./ORE%20concurrency/dataflow-exposure-concurrency.md)
   - [C++ Distributed Store](./ORE%20concurrency/cpp-distributed-store.md)
   - [DAG and QuantLib Note](./ORE%20concurrency/DAG%20and%20QuantLib%20Note.md)
   - [Distributed PFE with Ray (POC)](./ORE%20concurrency/pfe-with-ray.md)
4. **CI/CD & Operations**
   - [CI/CD Pipeline Overview](./overview-cicd.md)
   - [Security Overview](./security/overview-security.md)
   - [Operation Procedure on Secrets](./security/operation-procedure-on-secrets.md)
