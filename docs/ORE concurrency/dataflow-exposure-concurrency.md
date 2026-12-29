# Multi-Process Exposure Concurrency — Specification

**Status:** Draft Spec (Phase 1)  
**Related:** [dataflow-dag.md](file:///Users/roger/Documents/GitHub/MM/RMJJConcurrency/Docs/dataflow-dag.md) (Phase 2 — DAG + Memoization)

---

## 1. Introduction & Phasing

Currently, ORE's exposure and XVA cube generation runs in a single process (`nThreads = 1` sequential, or `nThreads > 1` in-process threads requiring `QL_ENABLE_SESSIONS`). This initiative extends exposure computation across **multiple independent OS processes** so it can scale across cores locally and across containers on **AWS Batch**:

* **Phase 1 (This Spec — Concurrency):** Split exposure simulation into independent trade-batch jobs, dispatch them across multiple processes (local SQLite queue → AWS Batch), and merge the partial cubes for counterparty PFE / XVA post-processing.
* **Phase 2 ([dataflow-dag.md](file:///Users/roger/Documents/GitHub/MM/RMJJConcurrency/Docs/dataflow-dag.md) — Incremental Compute & DAG/Memo):** Introduce content-addressed DAG caching, artifact dehydration/rehydration through the tier chain (`L1` process RAM, `L2` host mmap, `L3` host disk CAS, `L4` cluster S3/MinIO — see [cpp-distributed-store.md](file:///Users/roger/Documents/GitHub/MM/RMJJConcurrency/Docs/cpp-distributed-store.md)), and **incremental computation across the entire pipeline** (trades, market data, curves, models, counterparties, and Stage 3 merge/XVA).
* **Phase 3 (Persistent Analytical Store & Scalability):** Introduce **DuckDB + Parquet** (or an analytical DB) for persistent cube/report/telemetry storage, vectorized SQL merging on S3, cross-run historical queries, and large-portfolio scalability testing.

---

## Guidelines

- What's the name of the dispatcher, broker?  The worker are named ORE worker
- Prefer dynamic load balance.  Worker doing long polling for jobs.  We can parallel distribution using counterparty with a switch.
- Static distribution upfront in some cases will be faster for everyday job as we can distribute the data to the worker node at one batch.  This may be a refinement later.
- All detail job stat in SQL lite.  Long polling mechanism serve by NATS Jetstream (or AWS SQS later)

---

## 2. Acceptance Criteria

1. **Concurrency Configuration:** Read runtime parameters from `RMJJConcurrency/Configuration/config.yaml`:
   ```yaml
   max_processes: 3
   max_trades_in_a_job: 10
   ```
2. **Test Portfolio:** Enrich `Examples/ExposureWithCollateral` to **100 trades across 2 counterparties** (`CPTY_A`, `CPTY_B`).
3. **Numerical Parity:** Merged multi-process outputs (`exposure_nettingset_*.csv`, `exposure_trade_*.csv`, `xva.csv`, `colva_*.csv`) match single-process ORE (`nThreads = 1`) within tolerance (exact/near-exact when using identical scenario paths).
4. **Fault Tolerance:** Killing or interrupting a worker process mid-run does not corrupt the merged cube; the job is reclaimed/retried cleanly.

---

## 3. Architecture: Split → Dispatch → Worker → Merge

```mermaid
flowchart TD
    In["ORE Inputs<br/>(portfolio, simulation, market, netting)"] --> Split["1. Splitter<br/>Group by Cpty + Cost/Deps<br/>Pack &lt;= max_trades_in_a_job"]
    Split -->|"Write job manifests +<br/>shared scenario/market"| Store["Artifact Store<br/>(Local Folder / AWS S3)"]
    Split -->|"Enqueue N jobs"| Queue["Dispatcher<br/>(Local SQLite / AWS Batch)"]
    Queue -->|"Pull / Array Index 0..N-1"| W1["Worker Process 1<br/>(ore slice, nThreads=1)"]
    Queue --> W2["Worker Process 2<br/>(ore slice, nThreads=1)"]
    Queue --> W3["Worker Process k<br/>(ore slice, nThreads=1)"]
    W1 -->|"cube_0.csv.gz"| Store
    W2 -->|"cube_1.csv.gz"| Store
    W3 -->|"cube_k.csv.gz"| Store
    Store -->|"All N jobs DONE"| Merge["3. Merger / XVA Post-Processor<br/>Combine cubes -> PFE / XVA reports"]
```

### Sample `RMJJConcurrency/Configuration/config.yaml`

```yaml
# Concurrency & batching
max_processes: 3
max_trades_in_a_job: 10

# Job & artifact workspace (local folder for Phase 1; s3://bucket/prefix for AWS Batch)
job_folder: "RMJJConcurrency/runs"

# Dispatcher backend: "sqlite" (local) or "aws_batch"
dispatcher:
  backend: "sqlite"
  sqlite:
    db_name: "queue.sqlite"
    lease_seconds: 300
    max_attempts: 3
  aws_batch:
    job_queue: "ore-exposure-spot-queue"
    worker_job_definition: "ore-worker-1vcpu"
    merger_job_definition: "ore-merger"
    s3_bucket: "s3://ore-exposure-runs"
  docker_swarm:
    service_name: "ore-worker"           # replicated long-polling workers (scale by --replicas)
    replicas: 8
    broker: "nats://nats:4222"           # NATS JetStream stream for job dispatch
    artifacts: "s3://ore-exposure-runs"  # S3/MinIO; shared host folder not used across nodes
    merger_image: "ore-merger"

# Cost weights & binary path
cost_weights_file: "RMJJConcurrency/Configuration/cost_weights.yaml"
ore_binary: "build/App/ore"
```

### 3.1 Stage 1 — Splitter (Python Coordinator)

1. Loads `config.yaml`, `portfolio.xml`, `simulation.xml`, `todaysmarket.xml`, and `netting.xml`.
2. Partitions trades by **Counterparty / NettingSet**, extracts per-trade dependencies and cost weights (Section 4), and packs them into `N` jobs where each job has `<= max_trades_in_a_job` trades.
3. Materializes a shared immutable run directory (local folder or `s3://<bucket>/runs/<run_id>/`) containing:
   * Shared market/simulation/config files and per-job sub-portfolios (`portfolio_<job_id>.xml`).
   * **Scenario Consistency Artifact:** Either a shared `scenariodata` / fixed PRNG seed + identical `simulation.xml` so every worker generates the **exact same `(date, path)` market scenarios** independently.
   * `manifest.json` listing all `N` jobs, their inputs/outputs, and descriptive metadata per job so `job-monitor` and MCP tools can inspect what each job computes without re-parsing XML:
     ```yaml
     computation_type: exposure_with_collateral
     trades: 10
     counterparty: CPTY_A
     currencies: [EUR, USD]
     trade_types: [Swap]
     ```
4. Registers all `N` jobs in the dispatcher (SQLite locally; NATS JetStream stream for Docker Swarm; AWS Batch Array Job for cloud).

### 3.2 Stage 2 — Worker Processes

* Each worker runs as an isolated single-threaded C++ `ore` process (`nThreads = 1`) spawned by Python, executing only the `simulation` / cube-generation analytic on its assigned `portfolio_<job_id>.xml` (skipping `xva` aggregation).
* **Idempotency:** Each worker writes its partial NPV cube to a job-scoped path (`cubes/<counterparty_id>/cube_<job_id>.csv.gz`, written atomically via temp file + rename/upload) so retries never corrupt another job's output.
* **Local Pool (`max_processes`):** A Python supervisor spawns up to `max_processes` worker processes. Each worker pulls from SQLite in a loop until no `PENDING` jobs remain.

### 3.3 Stage 3 — Merger & XVA Post-Processor

* Triggered once all `N` jobs reach `DONE` (in AWS Batch, a dependent job with `dependsOn: [{jobId: arrayJobId}]`).
* Reads all partial cubes `cubes/<counterparty_id>/cube_<job_id>.csv.gz` (plus shared `scenariodata.csv.gz`), merges them into a unified NPV cube (grouped by netting set / counterparty), and runs ORE's XVA/collateral post-processing (`exposure_nettingset_*.csv`, `exposure_trade_*.csv`, `xva.csv`, `colva_*.csv`).
* Keeping partial cubes partitioned by `counterparty_id` and `job_id` preserves the seam for incremental merging and counterparty-scoped XVA in Phase 2.

---

## 4. Job Grouping, Dependencies & Cost Weights

### 4.1 Counterparty Partitioning & Packing

1. **Counterparty / NettingSet Boundary:** Trades are first grouped by counterparty (`nettingSetId`). Collateral, VM/IM, and netting-set PFE/XVA require all trades in a netting set together at merge time, while trade-level `(date, path)` NPVs are embarrassingly parallel.
2. **Dependency & Cost-Aware Ordering:** Within each counterparty, trades are ordered by their dependency signature and estimated compute cost before chunking into slices of `<= max_trades_in_a_job`.
   * *Why:* Grouping trades that share expensive engines/curves (e.g., `Swap_EUR` sharing `EUR-EONIA` / `EUR-EURIBOR-6M` + `DiscountingSwapEngine`) minimizes per-worker market-build overhead in Phase 1 and maximizes cache locality in Phase 2. Ordering heaviest-first (Longest Processing Time first) prevents tail-latency stragglers.

### 4.2 Where Dependencies & Cost Weights Come From

* **Dependencies (No C++ Source Scanning Needed):** Extract dependencies directly from ORE's runtime/config metadata rather than scanning C++ code:
  1. `Portfolio` / `Trade` (`tradeType()`, `currency()`, `legs()`, `nettingSetId()`).
  2. `EngineData` (`pricingengine.xml`) mapping `TradeType` → `Engine` / `Model`.
  3. `TodaysMarket` / `CurveConfig` / `DependencyMarket` (`OREAnalytics/orea/engine/dependencymarket.hpp`) resolving which curves, FX spots, and vol surfaces a trade touches.
* **Cost Weights (`RMJJConcurrency/Configuration/cost_weights.yaml`):**
  * Maintain a YAML table of relative weights by `(trade_type, engine_type)` and market object type (e.g., pricer/engine weights > vol surface > yield curve).
  * Refresh weights periodically (daily/weekly) from ORE's built-in `runtimes.csv` / `pricingstats.csv` telemetry.

---

## 5. Dispatch & Queue Design (Python `Dispatcher`: Local SQLite → Docker Swarm → AWS Batch)

All Phase 1 orchestration (**Splitter, Dispatcher, Worker Supervisor, Stage 3 Merger, `job-monitor`, and `job-report`**) is implemented in **Python** (stdlib `sqlite3`, `subprocess`, `xml.etree`, `gzip`/`csv` + `pyyaml` + `boto3`), keeping C++ strictly focused on the `ore` compute worker.

A thin Python `Dispatcher` abstraction (`submit_run`, `claim_job` / `poll_status`, `wait_for_completion`) decouples job execution from the backend—selected via `dispatcher.backend` in `config.yaml` without needing a persistent cluster framework (e.g., Ray/Dask/Celery):

* `LocalSQLiteDispatcher` (`backend: "sqlite"`) — local multi-process pool + `queue.sqlite`.
* `DockerSwarmDispatcher` (`backend: "docker_swarm"`) — replicated long-polling `ore-worker` service + NATS JetStream queue + S3/MinIO artifacts (see §5.3).
* `AwsBatchDispatcher` (`backend: "aws_batch"`) — S3 manifest + AWS Batch Array Job + dependent Merger job.
* *(later, if a K8s cluster exists)* `KubernetesDispatcher` (`backend: "k8s"`) — Indexed `Job` (`JOB_COMPLETION_INDEX`) or Argo Workflows fan-out/merger. Deferred until a concrete cluster is available.

### 5.1 Local Mode: SQLite Queue + Local Folder

* **Database:** `run_dir/queue.sqlite` configured with `PRAGMA journal_mode=WAL;` and `PRAGMA busy_timeout=5000;`.
* **Schema (`jobs` table):**
  * `job_id` (PK), `run_id`, `computation_type`, `counterparty_id`, `currencies` (JSON), `trade_types` (JSON), `trade_count`, `estimated_cost`
  * `portfolio_path`, `output_cube_path`
  * `status` (`PENDING | RUNNING | DONE | FAILED`)
  * `attempt` (int), `max_attempts` (int)
  * `worker_id`, `lease_expires_at` (UTC timestamp)
  * `created_at`, `started_at`, `finished_at`, `updated_at` (UTC timestamps for wait/run profiling)
* **Atomic Claim:** Workers claim a job in a single `BEGIN IMMEDIATE` transaction:
  ```sql
  UPDATE jobs
  SET status = 'RUNNING',
      worker_id = :wid,
      lease_expires_at = datetime('now', '+300 seconds'),
      started_at = COALESCE(started_at, datetime('now')),
      attempt = attempt + 1,
      updated_at = datetime('now')
  WHERE job_id = (
      SELECT job_id FROM jobs
      WHERE status = 'PENDING'
         OR (status = 'RUNNING' AND lease_expires_at < datetime('now'))
      ORDER BY estimated_cost DESC, job_id ASC
      LIMIT 1
  )
  RETURNING *;
  ```
* **Heartbeat & Crash Recovery:** Long-running workers extend `lease_expires_at` periodically; if a worker crashes, its lease expires and another worker reclaims the job (up to `max_attempts`).

### 5.2 Cloud Mode: AWS Batch + Amazon S3

When moving from local `max_processes` to AWS Batch, **no custom SQLite polling is needed**:

1. **Storage (`Local Folder` → `Amazon S3`):**
   * Stage 1 uploads shared inputs, `manifest.json`, and `portfolio_<job_id>.xml` to `s3://<bucket>/runs/<run_id>/`.
   * Workers download only their slice + shared market files to ephemeral `/tmp`, run `ore`, and upload `cube_<job_id>.csv.gz` back to S3.
2. **Dispatch (`SQLite` → `AWS Batch Array Job`):**
   * Stage 1 submits **one AWS Batch Array Job** of size `N` (`arrayProperties: { size: N }`), with `vCPUs = 1` per array child (matching `nThreads = 1`) and Spot retry strategy (`attempts: 3` for EC2/Fargate Spot interruptions).
   * Each container reads `AWS_BATCH_JOB_ARRAY_INDEX` (e.g., `0..N-1`), looks up `manifest.json[index]`, and executes that exact job—zero database contention or polling.
   * Stage 3 (Merger) is submitted as a single dependent Batch job (`dependsOn: [{ jobId: arrayJobId, type: "SEQUENTIAL" }]`) that merges the S3 partial cubes and writes final PFE/XVA reports.
3. *(Alternative for dynamic/streaming queues)*: If jobs arrive continuously rather than per-batch, replace the Array Job with **SQS** (job messages + visibility timeout as the lease) + **DynamoDB** (run completion counter) + AWS Batch workers.

### 5.3 Dynamic Long-Polling Mode: Docker Swarm + NATS JetStream

This matches the guideline *"worker doing long polling for jobs"* (line 21) and the **static-distribution-upfront** refinement (line 22) stays an option for later. A long-polling worker is a long-lived replicated service, which is what Swarm spawns most cheaply:

```bash
docker service create --name ore-worker \
  --replicas 8 \
  --limit-cpu 1 --limit-memory 4g \
  --mount type=bind,src=/mnt/ore-cache,dst=/cache \
  --env OREDATA_RUN_QUEUE=nats://nats:4222 \
  ore-worker:1.8.18
```

`docker service scale ore-worker=16` during a PFE run; `=0` afterwards. Swarm reschedules failed replicas, supports rolling updates (`--update-parallelism 2`) and placement (`--placement-pref spread=node.labels.az`), and provides DNS for the broker.

**What changes vs. local mode**

* **Queue: SQLite → NATS JetStream (or SQS).** `queue.sqlite` cannot be shared across nodes — WAL locking over NFS/EFS is unsafe and slow. The `jobs` schema and the atomic-claim SQL in §5.1 remain for `job-monitor.py` reporting, but **claims come from the broker** and the JetStream ACK / visibility timeout is the lease. A per-run status row is maintained by workers after claim/ack so the existing monitor works unchanged.
* **Artifacts: shared folder → S3/MinIO.** `--mount` of a bind directory requires a shared filesystem on every node; instead write/read cubes through the S3 API (§5.2 storage layout), which is also the `L4` content-addressed store in [cpp-distributed-store.md](file:///Users/roger/Documents/GitHub/MM/RMJJConcurrency/Docs/cpp-distributed-store.md).
* **Merger:** Swarm has no dependency graph. The coordinator runs a one-shot merger container once the queue drains (or on the run-completion counter), rather than relying on a `dependsOn` primitive.

**Limitations**

* No indexed array-job primitive — fine for polling workers, but if the *"static distribution upfront"* refinement (line 22) is adopted, one-shot tasks per slice need `docker run` on a chosen node or a K8s `Job`.
* Swarm mode is in maintenance (removed from Docker Desktop, no managed cloud offering). Use it for on-prem clusters you already run; do not put it behind the cloud or multi-cloud path — that is AWS Batch (or EKS/Argo).

**Choosing a backend**

| Environment | Backend | Why |
| --- | --- | --- |
| Single machine (Phase 1) | `sqlite` (`subprocess` pool) | zero infrastructure; no containers needed |
| A few on-prem hosts | `docker_swarm` | cheapest way to spawn/scale long-polling workers; matches dynamic long-polling |
| AWS / cloud | `aws_batch` | managed array jobs, Spot retry, dependent merger, scale-to-zero |
| Existing K8s cluster / strict multi-cloud | `k8s` (Indexed Jobs or Argo Workflows) | portable across EKS/GKE/AKS/on-prem; Argo supplies fan-out + merger + UI |

---

## 6. `job-monitor` CLI, MCP Interface & Markdown Report Generator

Provide a lightweight, read-only Python monitoring and profiling tool (`RMJJConcurrency/tools/job-monitor.py`) backed by a stateless query module so the same functions can serve **CLI JSON output** and **MCP tools** for client agents:

| Command / MCP Tool | Purpose | Needed in Phase 1? |
| --- | --- | --- |
| `status` (`get_queue_status`) | Queue snapshot for a `run_id`: total created, `PENDING` (queue length), `RUNNING`, `DONE` (consumed), `FAILED`, expired leases, and duration summary (min/p50/p95/max). | **Yes** |
| `profile` (`get_job_profile`) | Per-job timing profile in **JSON**: `computation_type`, `counterparty`, `currencies`, `trade_types`, `trades`, `created_at`, `started_at`, `finished_at`, `wait_time_s` (`started_at - created_at`), `run_time_s` (`finished_at - started_at`), `attempt`, and `estimated_cost`. | **Yes** |
| `jobs` (`list_jobs`) | Filter jobs by `status` / `counterparty_id`; returns `job_id`, `trade_count`, `estimated_cost`, `attempt`, `worker_id`, elapsed time, and error summary. | **Yes** |
| `inspect` (`inspect_job`) | Returns a single job's SQLite row, `portfolio_<job_id>.xml` path, output cube existence/size, and tail of its worker log. | **Yes** |
| `verify` (`verify_run`) | Verifies all `N` jobs are `DONE`, every `cube_<job_id>.csv.gz` exists and is non-empty, and no orphaned leases remain. | **Yes** |
| `object-stats` (`get_object_stats`) | Aggregates per-object-family **baseline compute time** (`compute_ms` min/p50/p95/total) in **JSON** to identify optimization targets and feed `cost_weights.yaml`. | **Yes** |
| `timeline` (`get_throughput`) | Time-bucketed created vs. consumed rate for tuning `cost_weights.yaml`. | Optional (can derive from `profile` JSON later) |

### 6.1 Human-Readable Markdown Generator (`RMJJConcurrency/tools/job-report.py`)

* A separate CLI (`RMJJConcurrency/tools/job-report.py --run <run_id> [--out report.md]`) that **invokes `job-monitor.py` directly** (`status`, `profile`, and `jobs --status FAILED`), parses the returned JSON, and renders a human-readable Markdown report containing:
  * **Run Summary:** total jobs, completion %, queue/worker counts, and min/p50/p95/max `wait_time_s` and `run_time_s`.
  * **Per-Job Breakdown:** table of `job_id`, `computation_type`, `counterparty`, `currencies`, `trade_types`, `trades`, `wait_time_s`, `run_time_s`, `attempt`, and `status`.
  * **Bottlenecks & Failures:** top slowest / longest-wait jobs and error summaries for any `FAILED` jobs.
  * **Object Compute Summary:** per-object-family baseline `compute_ms` distribution (from `object-stats`).
* **Design Note:** Keeping `job-monitor.py` strictly JSON-first (and MCP-ready) while `job-report.py` consumes that JSON means the Markdown generator works identically across local `queue.sqlite` runs and future AWS Batch runs.

### 6.2 Baseline Object Compute Telemetry (Pre-Cache)

Before introducing caches in Phase 2, workers emit per-object compute timings so agents and developers know which objects are actually expensive:

* **Telemetry Record (`object_telemetry` table in `queue.sqlite` or `telemetry_<job_id>.jsonl`):**
  * `run_id`, `job_id`, `object_family` (`YieldTermStructure`, `VolSurface`, `CalibratedModel`, `PricingEngine`, `Valuation`), `object_id`, `compute_ms`
* Cache statistics extend this same schema when caching is enabled: per-tier, per-family counters (`lookups`, `hits`, `misses`, `written`, `evictions`, `entries`, `bytes`), `served_by` (`L1 | L2 | L3 | L4 | NATIVE`), derived `tier_hit_rate`, `effective_hit_rate`, `cache_hit_rate`, `weighted_hit_rate`, `net_savings_ms`, plus lookup/hydrate/dehydrate latency histograms and `artifact_bytes`. Rows are keyed by `(run_id, job_id, tier, object_family)` and aggregated with `SUM`/`GROUP BY`, never by averaging percentages. Full definitions: [cpp-distributed-store.md](file:///Users/roger/Documents/GitHub/MM/RMJJConcurrency/Docs/cpp-distributed-store.md) **Cache statistics**.

---

## 7. Future Refinement (Phase 2 & Phase 3 Roadmap)

Once multi-process dispatch is verified, plug in the memoization layers from [dataflow-dag.md](file:///Users/roger/Documents/GitHub/MM/RMJJConcurrency/Docs/dataflow-dag.md) and scale out storage:

* **L1 (Process RAM):** typed `shared_ptr<T>` memo, LRU — zero copy, ~50 ns.
* **L2 (Host RAM):** mmap view of the L3 file / shm slab — host-wide sharing, ~1–5 µs.
* **L3 (Host disk CAS):** content-addressed file `<root>/<hh>/<hash>` read via `mmap` — durable on the host, ~50 µs cold / ~2 µs page-cache warm.
* **L4 (Cluster CAS):** S3/MinIO content-addressed object store — durable across hosts, ~10–50 ms.
* Read path is L1 → L2 → L3 → L4 → native build; a newly built object is written through L1 → L2 → L3 → L4 (async); a hit at a slower tier backfills faster tiers. Details: [cpp-distributed-store.md](file:///Users/roger/Documents/GitHub/MM/RMJJConcurrency/Docs/cpp-distributed-store.md).
* **Full-Pipeline Incremental Compute (Phase 2):** Extend incrementalism across the entire DAG—trades, market data quotes, curves, vol surfaces, calibrated models, counterparties, and Stage 3 merge/XVA (`cube_new = cube_old - old_job_cube + new_job_cube`)—so upstream changes only invalidate and recompute affected downstream nodes.
* **Persistent Analytical Store & Scalability (Phase 3):** Migrate partial cubes from `csv.gz` to **Parquet on S3** and introduce **DuckDB** for fast vectorized Stage 3 merging (`SUM(npv) GROUP BY netting_set, date, sample`), persistent cross-run history, ad-hoc PFE/XVA slicing, and large-portfolio stress/scalability testing.


---

NATS JetStream -> AWS SQS
Local processes -> AWS Batch on EC2 Spot

NATS JetStream: A single ~15–20 MB Go binary that combines push-based pub/sub with persistent disk/file-backed streams, consumer groups, ACKs, and replay. It uses far less memory than Kafka and avoids the RAM ceiling of Redis Streams by persisting streams directly to disk.
