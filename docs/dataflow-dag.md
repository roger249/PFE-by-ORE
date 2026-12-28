# ORE Dataflow DAG & Cross-Process Memoization — Draft Design

**Status:** Draft  
**Scope:** C++ ORE layer (`OREData`, `OREAnalytics`, and orchestration/wrapper boundaries)

---

## 1. Overview & Goals

This initiative moves ORE computation onto a **content-addressed dataflow DAG** with cross-process memoization to accelerate risk and valuation workloads by:

1. **Deduplicating computation:** Reusing previously computed objects across requests, scenarios, and workers.
2. **Enabling cross-process / cross-machine transport:** Dehydrating solved objects into portable artifacts and rehydrating them in remote or separate worker processes.

**Initial target workloads:** Pricing, cashflow generation, PFE, and SIMM. Additional workflows (e.g., full quote-level sensitivities, diagnostics, and re-calibration audits) are scoped via fallback or follow-on design.

---

## 2. Design Principles & Constraints

* **Target the ORE Layer, Not QuantLib:** Implement changes in the C++ ORE layer (`OREData` / `OREAnalytics` / wrapper boundaries) rather than modifying `QuantLib` core. Keeping `QuantLib` untouched avoids upstream merge conflicts across releases.
* **Two-Plane Architecture:** Separate orchestration from numerical evaluation with a strict artifact contract between them:
  * **Outer DAG (Control & Memoization Plane):** Owns node identity, canonical content-addressed hashes, topological invalidation, single-flight deduplication, and routing.
  * **Inner QuantLib/ORE Plane (Leaf Compute):** Runs single-threaded, rehydrates immutable solved artifacts, and executes `LazyObject` / pricing-engine math.
* **Minimal Rehydrated State:** Transport is performed via *dehydrate* and *rehydrate* codecs. A rehydrated object is intentionally simpler than one built from scratch—for example, a rehydrated calibrated model omits intermediate calibration history and retains only the solved parameters required for evaluation.
* We need a full stat on each object built time from native/rehydrate.  Sometime it may be faster to built from scratch.

---

## 3. Canonical DAG & Content-Addressed Keys

Every expensive computation is modeled as an immutable DAG node whose cache key encodes **both data and math semantics** (never raw XML text or mutable C++ handles):

| DAG Node | Inputs Included in Hash | Output Artifact |
| --- | --- | --- |
| `QuoteSet` | `as_of_date`, normalized quotes, fixing cutoff | Compact quote vector |
| `Curve` | Parent `QuoteSet` hash, conventions, calendar, interpolation/extrapolation spec | Pillar dates + discount/zero factors |
| `CalibratedModel` | Dependent `Curve` hashes, vol grid hash, calibration basket, optimizer/seed spec | Parameter vector / swaption-caplet fit |
| `TradeSpec` | Canonical trade terms, `pricingengine` spec, ORE/QL build ABI tag | Built leg/schedule metadata (optional) |
| `Exposure / Risk` | `NettingSet` hash, `Curve`/`Model` hashes, shock/horizon spec | PFE cube, VaR, or sensitivities |

**Dependency Rule:** DAG edges represent *hash dependencies*, not live C++ pointers. A quote tick only invalidates the subgraph reachable from that `QuoteSet`.

---

## 4. Dehydration & Rehydration Architecture

### 4.1 Factory / Facade Pattern

The split between *native construction* and *rehydration* lives in **factories and codecs**, not as overloaded constructors on `QuantLib::PricingEngine` or `YieldTermStructure` subclasses:

```mermaid
flowchart TD
    Start((" ")) --> Req["Caller requests object (getCurve / getEngine)"]
    Req --> Hash["Compute canonical content-addressed hash key"]
    Hash --> Lookup["resolve(key): L1 → L2 → L3 → L4 (cpp-distributed-store.md)"]
    Lookup --> Check{"Hit in a tier & valid header/contract?"}
    Check -->|"Yes (L2–L4)"| Rehydrate["Hydrate blob (in-place from mmap)"]
    Rehydrate --> Backfill["L1 adopt + backfill faster tiers (async)"]
    Backfill --> Return(["Return rehydrated object"])
    Check -->|No| SingleFlight["Acquire single-flight slot"]
    SingleFlight --> Native["NativeBuilder::build()"]
    Native --> Dehydrate["Dehydrate -> L1 put + write-through L1→L2→L3→L4 (async)"]
    Dehydrate --> Return
```

Why factories/codecs are preferred over dual constructors on core classes:

* **Upstream Merge Friction:** Adding custom rehydration constructors directly onto `QuantExt` / `OREData` classes turns every upstream release into a patch-conflict chore.
* **Asymmetric Types:** A *native* bootstrapped curve (`PiecewiseYieldCurve`) carries root-finders, rate helpers, and live quote observers. A *rehydrated* curve is a materialization target (`ZeroCurve` / `DiscountCurve` or interpolated pillar table). Forcing both into one class constructor creates awkward half-initialized states.
* **Engine State vs. Inputs:** Pricing engines hold `Handle`s and write `results_` rather than long-lived solved parameters. Memoizing *engine assembly* (via a builder/cache analogous to ORE's `CachingPricingEngineBuilder`) from already-resolved curve/model handles is cleaner than serializing internal engine scratch state.

**Core Components:**

1. **Facade (`MarketFacade` / `EngineFacade`):** Exposes a uniform lookup (`getCurve(spec, snapshot)` or `getEngine(tradeSpec, marketCtx)`), hiding whether the result came from an L1 `shared_ptr` hit, rehydration from an L2–L4 content-addressed blob, or a fresh native build. Tiers, read/write paths, backfill rules, and cache statistics are defined in [cpp-distributed-store.md](file:///Users/roger/Documents/GitHub/MM/RMJJConcurrency/Docs/cpp-distributed-store.md).
2. **Typed Codec / Rehydrator Pair per Object Family:**
   * **Curves:** Native bootstrapper ↔ `(pillars, discount/zero factors, math-contract header)`.
   * **Calibrated Models:** Native calibrator ↔ `(parameter vector, calibration metadata, seed/optimizer hash)`.
   * **Engines:** Builder/cache that wires already-resolved curve and model handles into QuantLib engines.

### 4.2 Artifact Format & Math Contract

Cross-process and cross-host memoization stores **solved outputs**, not raw `QuantLib::TermStructure` memory:

1. **Alignment-Safe Binary Layout:** Versioned header + FlatBuffers / Cap'n Proto payload (see `cpp-distributed-store.md` §Artifact format): header carries schema version, blob length, blake3 checksum, math contract, and `engine_version`; payload compressed with zstd. Workers `mmap` and verify in place without heap churn.
2. **Embedded Math Contract:** Every artifact header must carry `day_counter`, `calendar_id`, `compounding`, `interpolation_id`, `extrapolation_mode`, `referenceDate`, `maxDate`, jumps, and `engine_version`. Rehydration must fail/reject on any contract mismatch.
3. **Non-Bootstrapping Constructors:** Rehydrate curves as interpolated discount/zero curves and models from solved parameter vectors, avoiding root-finders or optimizers on hot paths.

### 4.3 QuantLib Integration Boundaries

`QuantLib` has no global object-factory hook inside `TermStructure`, `LazyObject`, or `PricingEngine::calculate()`; its dataflow is strictly `shared_ptr` + `Handle<T>` + virtual dispatch (`LazyObject` only tracks dirty/clean state). Injection therefore happens at the **OREData / wrapper boundary**:

1. **Engine / Builder Layer (Primary):** `EngineFactory` / `PricingEngineBuilder` already acts as a factory boundary. Wrapping or replacing builders resolves cached/rehydrated artifacts *before* wiring handles into the QuantLib engine.
2. **Handle / Proxy Layer (Optional Adapter):** A `RelinkableHandle<T>` or lazy proxy `TermStructure` can consult a resolver on first use, though resolving at the snapshot/batch boundary is preferred because doing I/O or cache lookups inside `discountImpl()` is harder to profile and isolate.

### 4.4 Information Loss & Correctness Trade-offs

Because bootstrapping/calibration state differs from evaluation state, rehydrated objects intentionally omit upstream construction state:

| What Native Has | What Rehydrated Drops | Impact on Calculations |
| --- | --- | --- |
| **Discount / zero / vol values** | — | **None** (provided interpolation, day counter, compounding, and extrapolation match). |
| **Rate helpers, quotes, solver tolerances** | Bootstrapper history, quote links | **No impact on NPV/PFE**; *breaks* live quote-bump observers unless routed to a shock-specific node or native fallback. |
| **Calibration basket & weights** | Optimizer/seed state | **No impact on static simulation**; *breaks* re-calibration checks or market-implied hedging diagnostics. |
| **Metadata (`referenceDate`, `maxDate`, jumps)** | Omitted in naive blobs | **Breaks range checks / `extrapolate` guards**—must be enforced in the artifact header. |

**Key Correctness Guardrails:**

1. **Interpolation & Knot Mismatch:** A bootstrapped `PiecewiseYieldCurve` has knots at instrument maturities and a specific interpolator (e.g., log-linear discount, cubic zero, forward-flat). Rehydrating onto a coarser grid or different interpolator causes forward rates and **DV01 / key-rate durations** to drift even when spot NPV matches.
2. **In-Place Shocks / Bump-and-Reprice:** Mutating a `SimpleQuote` will not re-solve a static rehydrated `ZeroCurve` / `DiscountCurve`. The DAG must treat a shocked curve as a **new DAG node/key** (or fall back to native bootstrapping for quote-level sensitivities).
3. **Fixings & Calendars:** Pricing engines and indices still require fixing histories, calendars, and day counts in the execution context to avoid silent or incorrect coupon projections.

---

## 5. End-to-End Target-State Dataflow: Pricing a Vanilla Swap

To illustrate how the **Outer DAG** and **Inner QuantLib/ORE Plane** interact in the target state, consider pricing a 20-year EUR Fixed-vs-EURIBOR6M swap (`Swap_20y`):

```mermaid
sequenceDiagram
    autonumber
    actor Caller
    participant Scheduler as DAG Scheduler
    participant Cache as Memo / Artifact Cache
    participant Facade as MarketFacade / EngineFacade
    participant Worker as QuantLib Worker

    Caller->>Scheduler: Price Swap_20y (as_of_date, TradeSpec, QuoteSet)
    Scheduler->>Scheduler: Compute hashes (h_quotes, h_disc, h_fwd, h_fix, h_trade, h_val)
    Scheduler->>Cache: Lookup SwapValuation (h_val)

    alt h_val HIT
        Cache-->>Scheduler: Memoized NPV + cashflows
        Scheduler-->>Caller: Return SwapValuation
    else h_val MISS
        Scheduler->>Facade: Resolve curves (h_disc, h_fwd)
        Facade->>Cache: Lookup curve artifacts (h_disc, h_fwd)

        alt Curve HIT (valid math contract)
            Cache-->>Facade: mmap curve blobs
            Facade->>Facade: Rehydrate DiscountCurve (no bootstrapping)
        else Curve MISS (single-flight coalesced)
            Facade->>Worker: Native bootstrap PiecewiseYieldCurve
            Worker-->>Facade: Solved curve
            Facade->>Cache: Dehydrate (pillars, DFs, math contract) & save
        end

        Scheduler->>Worker: Dispatch leaf compute (h_trade, h_disc, h_fwd, h_fix, as_of_date)
        Worker->>Worker: Bind evaluationDate & FixingSlice (Euribor6M)
        Worker->>Worker: Wire Handles -> VanillaSwap + DiscountingSwapEngine
        Worker->>Worker: Compute swap->NPV() & cashflows()
        Worker-->>Cache: Write-back SwapValuation (h_val)
        Worker-->>Scheduler: Return NPV + cashflows
        Scheduler-->>Caller: Return SwapValuation
    end
```

### Step-by-Step Execution

1. **Canonical Key Resolution (Outer DAG):**
   The orchestrator computes content-addressed hashes for the swap's dependencies:
   * `h_quotes`: `as_of_date`, normalized market quotes, and fixing cutoff.
   * `h_disc`, `h_fwd`: parent `h_quotes` + curve conventions, calendar, day counter, and interpolation/extrapolation spec.
   * `h_fix`: `EUR-EURIBOR-6M` historical fixings up to `as_of_date`.
   * `h_trade`: canonical `Swap_20y` leg terms (notional, fixed rate, schedules, day counts) + `DiscountingSwapEngine` spec + `engine_version`.
   * `h_val`: `(h_trade, h_disc, h_fwd, h_fix, as_of_date)`.

2. **Memo Lookup & Curve Materialization (`MarketFacade`):**
   * **Warm Hit (steady state):** If `h_val` itself is cached, return the memoized NPV/cashflows immediately. Otherwise, the worker resolves the `h_disc` and `h_fwd` curve artifacts through the tier chain (L1 → L2 → L3 → L4), `mmap`s the blob from the winning tier, verifies its artifact header (blake3 checksum + math contract: `day_counter`, `calendar_id`, `interpolation_id`, `extrapolation_mode`, `referenceDate`, `maxDate`, `engine_version`), and constructs lightweight, non-bootstrapping `DiscountCurve` (or `ZeroCurve`) objects. A hit at L2–L4 is hydrated in place and backfilled into faster tiers asynchronously.
   * **Cold Miss:** If `h_disc` or `h_fwd` is missing, **single-flight coalescing** ensures only one worker runs the native `PiecewiseYieldCurve` bootstrapper, dehydrates the solved `(pillars, discount_factors, math_contract)` blob to the artifact store, and fans the handle out to waiting requests.

3. **Worker Context & Engine Assembly (`EngineFacade`):**
   * Inside a single-threaded worker, `Settings::instance().evaluationDate()` is bound to `as_of_date`, and `h_fix` is loaded into the `Euribor6M` index.
   * `EngineFacade` / `CachingPricingEngineBuilder` wraps the rehydrated curves in `Handle<YieldTermStructure>` (forwarding handle on `Euribor6M`, discounting handle on `DiscountingSwapEngine`) and builds the `QuantLib::VanillaSwap`.

4. **Leaf Evaluation & Write-Back:**
   * `swap->NPV()` and leg `cashflows()` execute in-process with zero root-finding or curve bootstrapping.
   * The resulting NPV and cashflow table are returned to the caller and stored under `h_val`.

5. **Incremental Invalidation on a Market Tick or Shock:**
   * If only 6M EURIBOR quotes move, `h_fwd` changes to `h_fwd'` while `h_disc`, `h_fix`, and `h_trade` remain unchanged. The worker reuses the cached `h_disc` artifact, materializes only `h_fwd'`, and re-evaluates `swap->NPV()`.

---

## 6. Execution Runtime & DAG Scheduler

### 6.1 DAG Scheduler

The orchestrator absorbs the concurrency and global-state constraints of QuantLib:

* **Single-Flight Coalescing:** When multiple concurrent requests miss on the same `Curve` or `CalibratedModel` hash, execute **one** build and fan out the resulting artifact handle to all waiters.
* **Explicit `evaluationDate` & Fixing Scoping:** Bind `as_of_date` and fixing slices to each DAG execution context; never share a mutated global singleton across concurrent jobs.
* **Batch / Sub-Graph Fan-Out:** Group independent leaf valuations (e.g., trades sharing the same discounting curve) into batched worker calls to amortize RPC overhead.
* **Partial-Shock Routing:** For small bumps/what-ifs, decide in the DAG whether to *fork* only the affected `Curve` node (reusing untouched `CalibratedModel` nodes where valid) or fall back to full `ScenarioSimMarket`.

### 6.2 Hardened QuantLib Worker Runtime

Keep the C++ compute tier predictable, isolated, and easy to recycle:

* **Process-per-Core Topology:** Run one single-threaded C++ worker per core (or a small pool behind UDS/gRPC) rather than multi-threaded shared `LazyObject` graphs.
* **Immutable Read-Only Cache:** Workers read `mmap`ped artifacts from L2/L3 (or stream from L4) and construct per-request `Handle`s/engines with zero in-place mutation of cached curves.
* **Bounded Lifecycle:** Track per-tier hit rate and latency from the cache statistics (`cpp-distributed-store.md` Cache statistics), rehydration latency, and memory RSS; recycle workers cleanly on drift or fault signals so C++ leaks or rare exceptions do not degrade availability.

---

## 7. Migration & Rollout Plan

### 7.1 Runtime Policy Flags

Support per-object-family policy flags during incremental adoption:

* `native_only` — baseline ORE behavior.
* `rehydrate_with_fallback` — try cache/blob → on miss or mismatch, run native build → write back artifact.
* `shadow_verify` — run both rehydrated and native paths on a sample; log/alert if NPV, DV01, or calibration error exceeds tolerance.

### 7.2 Sample Configuration (`RMJJConcurrency/Configuration/config.yaml` — Phase 2)

Extends the Phase 1 `config.yaml` with DAG, memoization, incremental compute, and parity-gate settings:

```yaml
dag:
  enabled: true
  single_flight: true
  policies:
    yield_curve: "rehydrate_with_fallback"     # native_only | rehydrate_with_fallback | shadow_verify
    vol_surface: "shadow_verify"
    calibrated_model: "native_only"
    pricing_engine: "native_only"

cache:
  tiers: ["l1"]                                # enabled tiers: l1 | l2 | l3 | l4 (added per store phase)
  l1:
    max_items: 2048
  l2:
    backend: "mmap"                            # mmap view of l3 | shm
  l3:
    backend: "local_fs"
    dir: "RMJJConcurrency/cache/cas"           # <root>/<hh>/<hash>
  l4:
    backend: "s3"                              # none | s3 | minio
    bucket: "s3://ore-exposure-runs/artifacts"
  compression: "zstd"                          # none | zstd
  write_through: true                          # async L1→L2→L3→L4 on build
  admission:
    min_build_ms: 5

incremental:
  enabled: true
  invalidate_on: ["quote_tick", "trade_change", "fixing_update", "netting_change"]
  partial_shock_routing: true
  stage3_counterparty_merge: true

parity:
  shadow_sample_rate: 0.05
  npv_abs_tol: 1.0e-8
  dv01_rel_tol: 1.0e-6
  fallback_on_mismatch: true

telemetry:
  enabled: true
  emit_object_stats: true                      # feeds job-monitor.py object-stats
```

`cache.tiers` follows the store phases in [cpp-distributed-store.md](file:///Users/roger/Documents/GitHub/MM/RMJJConcurrency/Docs/cpp-distributed-store.md): store Phase 1 enables `l1` only; store Phase 2 adds `l2` + `l3` (L2 is an mmap view of the L3 CAS directory); store Phase 3 adds `l4`. Tiers not listed are reported as `disabled`, not as misses.

### 7.3 Cache & Object Telemetry (`job-monitor.py` / MCP)

To measure cache ROI objectively as each object family is migrated, Phase 2 extends the Phase 1 `object_telemetry` schema (`job-monitor.py object-stats` / MCP `get_object_stats`):

* **Cache Metrics per Object Family (`YieldTermStructure`, `VolSurface`, `CalibratedModel`, `PricingEngine`, `Valuation`):**
  * per-tier, per-family counters from [cpp-distributed-store.md](file:///Users/roger/Documents/GitHub/MM/RMJJConcurrency/Docs/cpp-distributed-store.md) **Cache statistics**: `lookups`, `hits`, `misses`, `written`, `evictions`, `entries`, `bytes`
  * `served_by` (`L1 | L2 | L3 | L4 | NATIVE`) and derived `tier_hit_rate`, `effective_hit_rate`, `cache_hit_rate`, `native_build_rate`, `weighted_hit_rate`, `net_savings_ms`
  * `lookup_ns` / `hydrate_ns` / `dehydrate_ns` histograms (p50/p95) and `artifact_bytes`
  * `time_saved_ms` (computed against the Phase 1 native `compute_ms` baseline)
  * rows keyed by `(run_id, job_id, tier, object_family)`; aggregate raw counters with `SUM`/`GROUP BY`, never average percentages
* **Agent & Report Integration:** `job-monitor.py object-stats --json` exposes these metrics to the agent, and `job-report.py` renders them into the Markdown summary so cache sizing, compression, and eviction policies can be tuned per object family.

### 7.4 Object Migration Order (Lowest Risk First)

1. **Curves (`YieldTermStructure`):** Highest reuse across bonds, swaps, and PFE; straightforward to verify via exact discount-factor and par-rate diffs.
2. **Vol Surfaces & Hazard Curves:** Next largest re-parse cost; lock interpolation and extrapolation enums in the artifact header.
3. **Calibrated Models:** Highest CPU savings, highest subtle-drift risk (verify repricing error of the calibration basket, not just parameter equality).
4. **Engines / Builders:** Memoize handle wiring and builder lookup last; keep `calculate()` outputs snapshot-scoped rather than globally cached across shocks.

### 7.5 Phased Rollout & Parity Gates

1. **Stage 1 — Curve Memoization Only (store Phase 1, L1 only):** Dehydrate/rehydrate bootstrapped curves through the same artifact format used by every tier; gate on NPV and DV01 parity against full ORE runs. Cross-process reuse starts when store Phase 2 adds L2/L3.
2. **Stage 2 — Model Parameter Reuse:** Add `CalibratedModel` nodes; audit swaption/FX/IR repricing error and tail-PFE drift under stressed scenarios.
3. **Stage 3 — Incremental DAG Invalidation:** Enable delta shocks and selective re-evaluation; measure p99 latency, cache-hit ratio, and cost per 1,000 valuations.
4. **Stage 4 — Automatic Cold-Fallback:** Route any cache miss, schema mismatch, or parity-check failure deterministically back to full native build + artifact write-back.

---

## 8. Open Questions / Follow-On Design

* **Quote-Level Sensitivities Policy:** Define the threshold/criteria for when a bump-and-reprice request forks a `Curve` node vs. falls back to `ScenarioSimMarket` or native bootstrap.
* **Artifact ABI & Versioning:** Define what constitutes a breaking `engine_version` / ORE-QL ABI tag bump and cache eviction strategy across releases.
* **Beyond Valuation/PFE/SIMM:** Identify which diagnostic, hedging, or regulatory-reporting workflows require retaining calibration baskets or rate-helper metadata.
