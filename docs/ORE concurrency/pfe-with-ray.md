---
layout: default
title: Distributed PFE with Ray (POC)
---

# Distributed PFE Computation Using Ray (POC Specification)

**Goal:** Validate distributed Potential Future Exposure (PFE) computation using **Ray** to fan out ORE exposure simulations across multiple cores locally (Mac mini) and later across cloud worker nodes, with Parquet as the durable output format.

---

## 1. Basic Framework (Split → Ray Workers → Aggregate)

```mermaid
flowchart TD
    DRV["Coordinator / Driver (Python)"] -->|"1. ray.put(market data & XML configs)"| OBJ["Ray Object Store (Shared Read-Only)"]
    DRV -->|"2. Partition trades by counterparty / netting set"| TASKS["Ray Remote Tasks (@ray.remote ORE Workers)"]
    OBJ -->|"Zero-copy / shared read"| TASKS
    TASKS -->|"3. Run ORE & return partial NPV/exposure Arrow tables"| AGG["Aggregator (DuckDB / PyArrow)"]
    AGG -->|"4. Compute PFE / EE quantiles & write"| PQ[("Parquet Output")]
```

1. **Gather & Partition (Coordinator):**
   - Load trades, `netting_sets`, market data snapshot, and ORE XML configs.
   - Partition trades by **counterparty / `netting_set_id`** so all trades sharing a CSA/netting agreement are evaluated together (or split very large netting sets into trade batches that emit partial NPV cubes).
2. **Distribute to Ray Workers (`@ray.remote`):**
   - Each Ray task receives a portfolio slice (`portfolio_slice.xml`, `netting_slice.xml`) and an `ObjectRef` to the shared market data/config bundle.
   - The worker materializes inputs into a per-task temp directory, executes ORE, parses the resulting exposure/NPV tables, and cleans up the temp directory.
3. **Aggregate for PFE:**
   - The coordinator collects results via `ray.wait()` (for incremental progress) and merges partial results with **DuckDB / PyArrow** to produce counterparty/netting-set PFE, EE, and EPE profiles in Parquet.

---

## 2. Job Monitor & CLI Interface

Use Ray's built-in observability alongside a thin project CLI so developers don't have to inspect raw Ray internals:

- **Ray Built-ins (for debugging):**
  - `ray status` (cluster/node resources) and **Ray Dashboard** (`http://localhost:8265`) for task timelines, CPU/memory usage, and worker logs.
  - Ray Jobs API (`ray job submit`, `ray job status`, `ray job logs`) when submitting to a remote cluster.
- **POC CLI (`python -m pfe_ray.cli`):**
  - `run --portfolio <path> --snapshot <id> --workers <n> --seed <int>` — submits the run and prints `run_id`.
  - `status <run_id>` — displays batch progress (`completed / total`), per-batch duration, and failed/retried tasks using `ray.wait()`.
  - `logs <run_id>` — fetches ORE/worker stderr/stdout for failed or slow batches.
  - `cancel <run_id>` — cancels in-flight Ray tasks via `ray.cancel()`.
  - Outputs a concise Markdown/JSON summary on completion (compatible with the `job-monitor` direction in [dataflow-exposure-concurrency.md](./dataflow-exposure-concurrency.md)).

---

## 3. Shared Data & Stateless Workers

**Workers must remain strictly stateless** (no local persistent DB or cross-task mutable state on worker nodes).

| Data | Storage / Transport | Why |
| --- | --- | --- |
| **Base Market Data & Historical Snapshots** | **Parquet** (local disk in POC; S3/R2 in cloud) | Durable, compressed system of record. |
| **Active Run Market Data & XML Configs** | **Ray Object Store (`ray.put`)** | Materialized once on the driver and passed by `ObjectRef` to all workers—avoids repeated S3/disk reads and serialization overhead. |
| **Partial Worker Outputs** | **Ray `ObjectRef` (Arrow/Parquet bytes)** for POC; **S3/R2 Parquet** for large portfolios | Fast in-memory collection via `ray.get()` for small/medium POC runs without needing shared POSIX storage across nodes. |
| **Final Aggregated PFE / MTM** | **Parquet** | Queried directly by DuckDB and the FastAPI backend. |

**How Ray's Object Store works:**
- **Same host (e.g. Mac mini or single container):** Ray's Plasma store uses **shared memory** (`/tmp` mmap on macOS, `/dev/shm` on Linux), so all workers on that host read immutable buffers **zero-copy** without duplicating RAM per worker (spilling to local disk if full).
- **Across multiple hosts:** Each node has its own local Plasma shared-memory store; when a worker on Node B requests an `ObjectRef` from Node A, Ray transfers it once over the network into Node B's shared memory for all workers on Node B to share.
- **Container `/dev/shm` note:** Docker defaults `/dev/shm` to 64 MB, which is too small for Ray—configure `--shm-size` (or a memory-backed `/dev/shm` mount in PaaS/Kubernetes).

---

## 4. Test Data & Pulling in ORE

### Pulling in ORE (Avoid Compiling from Source for POC)
- **Option A — Python Wheels (fastest if supported on your OS/Python):** `pip install open-source-risk-engine` (ORE-SWIG) to drive `OREApp` directly in Python Ray workers.
- **Option B — Pre-built Docker Image (recommended for Mac mini ↔ Cloud parity):** Use an existing ORE Docker image (wrapping the `ore` CLI binary via `subprocess` in the Ray worker). Avoids 30–60 min C++ compilation on every machine and guarantees identical behavior between macOS (Apple Silicon via container) and Linux cloud nodes.

### Test Data (Reusing ORE Examples)
- Start from ORE's bundled exposure examples (e.g. `Examples/Exposure/` in the ORE repo, which already include `portfolio.xml`, `netting.xml`, `marketdata.txt`, `fixings.txt`, `simulation.xml`, `todaysmarket.xml`, and `curveconfig.xml`).
- **POC Dataset Setup:** Ensure **≥ 3 counterparties** (`CPTY_A`, `CPTY_B`, `CPTY_C`), each with multiple trades across different types/maturities (e.g. IRS, FX Forward, Swaption) by cloning/perturbing the ORE example trades if needed.
- **Correctness Check:** Fix `mc_seed` in `simulation.xml` and verify that the distributed Ray PFE/EE output matches a single-process ORE run on the full portfolio within floating-point tolerance.

---

## 5. Moving from Local Mac mini to Cloud (PaaS)

- **Do we still need containers?** **Yes.** Ray schedules and supervises Python/worker processes across nodes, but it does not package C++ libraries (`QuantLib`, `ORE`). Building a **single Docker image** containing `ORE + Python + Ray` ensures the exact same runtime on Mac mini and in the cloud.
- **Local vs. Cloud Execution:**
  - **Local Mac mini:** `ray.init()` starts a local multi-process Ray runtime using local cores and local Parquet files.
  - **Cloud:** Deploy the same container image as a **Ray Cluster** (Ray head + autoscaling worker nodes on KubeRay/Kubernetes, AWS EC2/Batch, or Anyscale) with `S3/R2` for Parquet.
  - **PaaS Note:** Standard stateless HTTP PaaS hosts (e.g. Instabox/Render/App Runner) are ideal for the **FastAPI + TypeScript** web tier, while Ray head/worker nodes require persistent TCP/gRPC cluster networking—so FastAPI should submit jobs to the Ray cluster (via `ray job submit` or Ray Client) rather than running Ray workers inside an HTTP web dyno.

---

## 6. POC Acceptance Criteria

1. **Parity:** Distributed Ray PFE/EE matches single-process ORE baseline across ≥ 3 counterparties with a fixed `mc_seed`.
2. **Speedup:** Measurable wall-clock speedup on Mac mini vs. single-process ORE as worker count increases.
3. **Resilience:** Killing a worker mid-run triggers Ray task retry (`max_retries`) and still produces complete Parquet output.
4. **Operability:** CLI reports live `completed / total` progress and outputs a run summary.
