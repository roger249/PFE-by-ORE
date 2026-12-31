# System Architecture

## High-Level Stack

- **Frontend:** TypeScript web application
- **API Bridge:** OpenAPI specification (typed contract & client generation between frontend and backend)
- **Backend / Control Plane:** Python (FastAPI) orchestrating ORE runs and serving analytics
- **Risk Engine:** ORE (Open Source Risk Engine) for pricing, Monte Carlo simulation, and PFE/exposure calculation
- **Transactional Store:** SQLite (lightweight / single-node) or Postgres (multi-user / production) for trades, market data overrides, run manifests, and major summary outputs
- **Analytical Store & Query Engine:** Parquet files + embedded **DuckDB** for immutable market data snapshots and exposure/valuation time series

```mermaid
flowchart LR
    UI["TypeScript Frontend"] <-->|"OpenAPI (REST / JSON)"| API

    subgraph BACKEND["Python Backend & ORE Worker"]
        API["FastAPI Control Plane"] -->|"Materialize XML / txt & invoke"| ORE["ORE Engine (CLI / Python Bindings)"]
        ORE -->|"CSV / in-memory reports"| API
        API <-->|"In-process analytics"| DUCK["Embedded DuckDB"]
    end

    API -->|"Read/Write trades, overrides, manifests"| DB[("SQLite / Postgres")]
    API -->|"Write exposure & MTM Parquet"| PQ[("Parquet Store (Local / S3 / R2)")]
    DUCK -->|"Read Parquet"| PQ
```

## PFE Run Workflow (Activity View)

```mermaid
flowchart TD
    START((Start)) --> SUBMIT["Submit PFE run (as-of snapshot, portfolio)"]

    subgraph FE["TypeScript Frontend"]
        SUBMIT
        VIEW["View PFE / exposure & MTM results"]
    end

    subgraph PY["Python Backend & ORE Worker"]
        INIT["Create run_manifest (status = running)"]
        LOAD["Load active trades & overrides from DB; base quotes/fixings from Parquet"]
        MAT["Merge overrides & materialize portfolio.xml, marketdata.txt, fixings.txt"]
        EXEC["Run ORE Engine"]
        OK{"ORE succeeded?"}
        CONV["Convert ORE CSV / in-memory reports to Parquet"]
        DONE_OK["Update run_manifest (status = succeeded) & major summaries"]
        DONE_ERR["Update run_manifest (status = failed, error_log)"]
    end

    SUBMIT --> INIT --> LOAD --> MAT --> EXEC --> OK
    OK -->|"Yes"| CONV --> DONE_OK --> VIEW --> STOP((End))
    OK -->|"No"| DONE_ERR --> STOP
```

---

## Core Components

1. **TypeScript Frontend**
   - Manages trade blotter, market data override editing, PFE run submission, and exposure visualization.
   - Consumes a typed client generated from the backend's OpenAPI schema.

2. **OpenAPI Bridge**
   - Single source of truth for request/response models, validation, and type safety between TypeScript and Python.

3. **Python Backend & ORE Orchestrator**
   - Materializes active versioned trades (`portfolio.xml`, `netting.xml`) and merged market data (`marketdata.txt`, `fixings.txt`, `todaysmarket.xml`, `curveconfig.xml`) for each ORE run.
   - Executes ORE asynchronously via background workers and records run lineage (`run_manifests`) and major summary outputs.

---

## Async Run Execution & `run_manifests`

ORE PFE simulations can take seconds to minutes—exceeding typical HTTP and PaaS reverse-proxy timeouts (30–60s). FastAPI therefore **never blocks on ORE execution**: `POST /runs` enqueues the job (`202 Accepted` with `run_id`), background workers execute it, and the TypeScript UI (or CI E2E suite) polls `GET /runs/{run_id}`.

```mermaid
stateDiagram-v2
    [*] --> queued: "POST /runs"
    queued --> running: "Worker claims job"
    queued --> cancelled: "POST /runs/{id}/cancel"
    running --> succeeded: "Parquet written & manifest finalized"
    running --> failed: "ORE error / timeout"
    running --> cancelled: "Cancellation signal"
    succeeded --> [*]
    failed --> [*]
    cancelled --> [*]
```

- **`run_manifests` key fields:** `run_id`, `status`, `asof_ts`, `snapshot_id` (base Parquet cut), `override_hash`, `portfolio_cutoff`, `config_bundle_id`, `mc_seed` (for deterministic regression/E2E runs), `output_parquet_uri`, `log_uri`, `created_by`, `started_at`, `finished_at`.
- **Reliability:** Support `Idempotency-Key` on `POST /runs`, worker `heartbeat_at` with stale-lock timeout recovery, and per-`run_id` scratch directories cleaned up after Parquet outputs and logs are persisted.

---

## ORE Concurrency & Distributed Execution

For larger portfolios, ORE execution scales out from a single worker process to a multi-process / distributed architecture:

- **Phase 1 — Multi-Process Exposure Concurrency:** Splits exposure simulation into independent trade-batch or counterparty-scoped jobs dispatched to ORE workers (via local SQLite queue, NATS JetStream, or AWS SQS / AWS Batch), then merges partial cubes for PFE/XVA post-processing ([dataflow-exposure-concurrency.md](./ORE%20concurrency/dataflow-exposure-concurrency.md)).
- **Phase 2 — Dataflow DAG & Cross-Process Memoization:** Uses a content-addressed dataflow DAG in the ORE layer to deduplicate curves, models, and scenarios across workers via dehydrate/rehydrate codecs ([dataflow-dag.md](./ORE%20concurrency/dataflow-dag.md)) backed by the L1–L4 C++ distributed store ([cpp-distributed-store.md](./ORE%20concurrency/cpp-distributed-store.md)).
- **Phase 3 — Persistent Analytical Store:** Persists cubes, exposures, and telemetry in Parquet and queries/merges them with embedded DuckDB.
- **Deployment & Bindings Notes:** Worker compute sizing (AWS Batch / Spot / Fargate) and ORE-SWIG Python bindings ([DAG and QuantLib Note.md](./ORE%20concurrency/DAG%20and%20QuantLib%20Note.md)).

---

## Storage & Query Layer

### 1. Relational Store (SQLite / Postgres)
- **Trades & Netting:** Common trade fields, `netting_set_id`, and instrument-specific payloads (see [data-schema.md](./data-schema.md)).
- **Market Data Manifests & Overrides:** Tracks base snapshot URIs and stores manual quote overrides (`market_quote_overrides`) on top of immutable Parquet snapshots.
- **Run Manifests & Major Outputs:** Tracks `run_id`, timestamps, input snapshot/trade versions, status, and top-level run summaries.
- *SQLite vs. Postgres:* SQLite keeps local/single-node deployments zero-config; Postgres is preferred when you need concurrent multi-user writes, `JSONB` indexing, or bitemporal run lineage.

### 2. Parquet + Embedded DuckDB
- **No standalone query cluster needed:** **DuckDB** runs in-process inside the Python backend (like SQLite for analytics) and queries Parquet files directly (locally or via S3/R2 HTTP range requests).
- **Market Data:** Immutable base snapshots (`quotes.parquet`, `fixings.parquet`) merged with relational overrides at run materialization time.
- **Exposure & Valuation Outputs:** Granular run-scoped outputs (`MTM`, `PFE`, `EE`, `CVA` profiles) written as immutable Parquet files and aggregated/diffed via DuckDB.
- **Bitemporality & Corrections:** Keep `run_manifests` in the relational store pointing to immutable run-scoped Parquet files (or adopt Apache Iceberg / Delta Lake later if external SQL/BI engines need direct lakehouse access).

---

## Licensing & Cost Overview

### Open-Source Stack (Zero License Cost)

| Component | License | Commercial / Proprietary Use |
| --- | --- | --- |
| **ORE & QuantLib** | Modified BSD (3-Clause) | Free, no copyleft |
| **Ray (open-source)** | Apache 2.0 | Free (self-hosted on Mac mini / VMs / KubeRay) |
| **FastAPI, PyJWT, DuckDB, Polars, TypeScript** | MIT | Free |
| **Apache Parquet, PyArrow, OpenAPI** | Apache 2.0 | Free |
| **SQLite / PostgreSQL** | Public Domain / PostgreSQL License | Free |
| **SOPS / `age`** | MPL-2.0 (`sops`), BSD-3 (`age`) | Free (`sops` MPL-2.0 only applies if modifying & redistributing `sops` itself) |
| **Jekyll & `just-the-docs`** | MIT | Free |

### Cloud & SaaS Services

| Service | Free Tier / Model | When You Pay |
| --- | --- | --- |
| **GitHub Pages & Actions** | Free for public repos; private repos include monthly free Actions minutes | Private repos needing **GitHub Pages** or **GitHub Environment required reviewers** require GitHub Team/Enterprise; extra Actions minutes |
| **Auth0** | Free tier includes SPA login + **1,000 M2M tokens/month** | Exceeding 1,000 M2M tokens/month, high MAU, or enabling built-in dashboard User RBAC |
| **Tailscale** | Free Personal plan (up to 3 users / 100 devices) | Team/multi-admin plans or enterprise ACL/audit features |
| **Instabox / AWS EC2 / Batch** | Usage-based compute (or provider free tier) | Ongoing VM/container CPU, RAM, and egress |
| **Object Storage (S3 / Cloudflare R2)** | R2 includes a free tier with zero egress fees; S3 is pay-per-GB | Storage volume, API requests, and (on S3) data egress |

---

## Related Docs

- [Data Schema](./data-schema.md)
- [Multi-Process Exposure Concurrency](./ORE%20concurrency/dataflow-exposure-concurrency.md)
- [ORE Dataflow DAG & Memoization](./ORE%20concurrency/dataflow-dag.md)
- [C++ Distributed Store (L1–L4)](./ORE%20concurrency/cpp-distributed-store.md)
- [DAG and QuantLib Note](./ORE%20concurrency/DAG%20and%20QuantLib%20Note.md)
- [Distributed PFE with Ray (POC)](./ORE%20concurrency/pfe-with-ray.md)
- [CI/CD Pipeline Overview](./overview-cicd.md)
- [Security Overview](./security/overview-security.md)
- [Operation Procedure on Secrets](./security/operation-procedure-on-secrets.md)
