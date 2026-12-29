# C++ distributed store for ORE PFE calculation

Here is a specification for a distributed store that will be used in ORE PFE calculation.  The target is to allow PFE calculation to run across machines with cache for reusable compute objects.  Details please refer to `RMJJConcurrency/Docs/dataflow-exposure-concurrency.md`

The document `RMJJConcurrency/Docs/dataflow-dag.md` outlines the idea about the incremental compute that this distributed store will play a large key part.

Two directions, do not confuse them:

- **Read path (find):** L1 → L2 → L3 → L4 → native build. Tiers are ordered by *time to find the object*; the first hit wins.
- **Write path (fill):** a newly built object is written down the chain **L1 → L2 → L3 → L4**, each hop best-effort and gated.

On a read hit at a slower tier, the object is hydrated into L1 (the caller needs it) and the blob is backfilled into any faster byte tier that missed it (L4 → L3, L3 → L2) — see Write path & backfill.

# Tiers

| Tier | Scope | Medium | Expected hit | Lifetime | Stores |
| --- | --- | --- | --- | --- | --- |
| L1 | process | RAM, typed `shared_ptr<T>` | ~50 ns | process | live objects |
| L2 | host | RAM, `mmap`/shm slab (optional cachelib) | ~1–5 µs | host boot | artifact bytes |
| L3 | host | local disk, content-addressed file, read via `mmap` | ~50 µs cold / ~2 µs page-cache warm | machine | artifact bytes |
| L4 | cluster | S3/MinIO content-addressed store | ~10–50 ms | durable | artifact bytes |

Notes on the ordering:

- Disk (L3) is found faster than anything off-host and is RAM-backed when pages are warm, so it sits above the cluster tier. "Across hosts in memory" is **not** a tier; if ever needed it is an optional Redis accelerator between L4 and native build, justified by measured latency.
- L2–L4 are the same **content-addressed blob** (same key, same header); only location and lifetime differ. Content addressing applies to every byte tier.
- A rehydrated object is simpler than a natively built one (see `dataflow-dag.md` §4.4); L1 holds the hydrated object, L2–L4 hold dehydrated bytes.

# Lookup

```
resolve(key):                          # read path: fastest tier first
  if (obj  = L1.get(key))    return obj
  if (blob = L2.get(key))    return L1.put(key, hydrate(blob))
  if (blob = L3.get(key))    { L2.view(key, blob);  return L1.put(key, hydrate(blob)) }
  if (blob = L4.get(key))    { backfill(key, blob); return L1.put(key, hydrate(blob)) }

  obj  = NativeBuilder::build(key)     # write path: L1 -> L2 -> L3 -> L4
  L1.put(key, obj)
  write_through(key, dehydrate(obj))   # async: L1 -> L2 -> L3 -> L4
  return obj

backfill(key, blob):                   # async, only on a hit at a slower tier
  L3.put_async(key, blob)              # L4 hit -> L3
  L2.view(key, blob)                   # L3 hit -> L2 is a view, no copy
```

- **Tier presence is per phase**: a phase only enables the tiers it ships, and `resolve()` skips the rest (Phase 1 = L1 only; Phase 2 adds L2/L3; Phase 3 adds L4). The algorithm is unchanged.
- **Key**: DAG content hash + schema/ABI tag. Presence differs between tiers; contents never do — no invalidation logic, only GC.
- **Write-through on build**: the new object is written **L1 → L2 → L3 → L4**, never synchronously — see Write path & backfill below.
- **Backfill on hit**: a hit at a slower tier fills only the tiers *between* the hit and the caller, and only if they missed (L4 hit → L3; L3 hit → L2 is a view). L1 always receives the hydrated object.
- **Admission**: a tier stores a blob only if `native_build_ms >= tier.min_build_ms` (a cheap curve need not reach L4). This implements "sometimes rebuild is faster than rehydrate".
- **Fail-open**: any tier error or header/checksum mismatch = miss; corrupt entries are dropped. A cache never fails a run.
- **Stampede**: per-process single-flight map on `key`; cross-host duplicates are benign since `put` is idempotent (temp + atomic rename; S3 `If-None-Match: *`).
- **Telemetry**: each lookup increments the per-tier, per-family counters defined in **Cache statistics** below; snapshots are written to `object_telemetry` (`dataflow-exposure-concurrency.md` §6.2).

## Write path & backfill

Neither direction may add latency to the resolve that triggered it. Hydrate is unavoidable (the caller needs the object); the writes and copies are not.

**Write-through (new object): L1 → L2 → L3 → L4.** One hop at a time, each hop gated and async.

| Hop | Cost if synchronous | How it is made non-blocking |
| --- | --- | --- |
| L1 | map insert (`shared_ptr`), no copy | happens on the build path; ~100 ns |
| L1→L2 | copy blob into shm / touch page cache | async queue; may merge with L3 when L2 is the mmap view of the L3 file |
| L2→L3 | write + atomic rename, ms per MB | async queue; writes the same buffer |
| L3→L4 | S3/MinIO PUT, tens of ms | async, best-effort, `If-None-Match: *` |

**Backfill (read hit at a slower tier):** only the tiers between the hit and the caller are filled, and only if they missed.

| Hit at | Fills | Cost if synchronous | How it is made non-blocking |
| --- | --- | --- | --- |
| L2 | L1 (`shared_ptr` adopt) | map insert | ~100 ns |
| L3 | L2 (view), L1 (adopt) | page-table op | no copy — L2 *is* the mmap of L3 |
| L4 | L3 (write), L2 (view), L1 (adopt) | disk write, ms per MB | async backfill queue; reuse the buffer from the L4 GET |

Rules:

1. **Async writer.** `write_through()` / `backfill()` push `(key, blob_ref, target_tier)` onto a bounded queue and return immediately; a background thread performs the write. Queue full ⇒ drop (best-effort). The trigger path is `O(1)`, independent of blob size.
2. **In-place hydrate from mmap.** L3/L2 expose the blob as an `mmap` view; the FlatBuffers/Cap'n Proto verifier validates it in place and the rehydrated object holds a `shared_ptr` with a deleter keeping the mapping alive. No payload copy on the hit path; L1 insert just adopts that handle.
3. **Second-hit admission (temporal filter).** A bounded per-key counter (`seen[key]++`, no blob, e.g. 64k-entry LRU) lets a write proceed only when `seen == 2`. Prevents one-off blobs from paying the write and evicting hotter entries.
4. **Size and time budget.** Skip a hop when `blob_bytes > tier.max_blob_bytes`, or when `native_build_ms < tier.min_build_ms` (admission) — a cheap curve need not reach L4, a large cube need not reach L2.
5. **Coalesce and deduplicate.** An `inflight` set prevents N workers writing the same key; batch writes and commit once per job (staging dir + single rename) instead of one rename per hit.
6. **L1 admission is cheap but not free.** Insert only when `estimated_object_bytes <= l1_budget`; cheap guard against churn on a hot path.
7. **Write failures are invisible.** A failed/dropped write never changes the returned object or the `hits` counters; count `written` / `write_dropped` / `write_failed` per hop.

Effective stack: **async write-through + mmap-backed L2/L3 with in-place hydrate + second-hit filter + per-hop size cap**. The only costs left on the triggering path are the hydrate and a bounded queue push (~100 ns).

# Artifact format

Header + payload, content-addressed:

- schema version, blob length, **checksum** (blake3 of payload)
- **math contract**: `day_counter`, `calendar_id`, `compounding`, `interpolation_id`, `extrapolation_mode`, `referenceDate`, `maxDate`, jumps
- `engine_version` / ABI tag
- compression (zstd), then payload (FlatBuffers / Cap'n Proto)

A mismatch on checksum or any contract field is a miss and the entry is treated as corrupt.

# Cache statistics

Three concepts, because "hit rate" alone is ambiguous in a chain:

- **resolve** — one top-level `resolve(key)` call. This is the unit of demand.
- **tier attempt** — one `get()` on a tier, counted only while the tier is *enabled* (a phase that ships only L1 reports L2–L4 as `disabled`, not miss).
- **served by** — the tier that satisfied the resolve, including a backfilled hit; `native` if the object had to be built.

## Per-tier counters (monotonic, reset per process)

| Counter | Meaning |
| --- | --- |
| `lookups` | `get()` attempts on this tier (enabled only) |
| `hits` | `get()` returned a valid object/blob (header + checksum passed) |
| `misses` | `lookups - hits` |
| `corrupt` | checksum/contract/schema mismatch (counted as miss, entry dropped) |
| `errors` | I/O or transport error (fail-open, counted as miss) |
| `puts` / `put_skipped` / `put_failed` | write path; `put_skipped` = below the admission threshold |
| `evictions` | entries dropped by LRU / TTL / GC |
| `entries`, `bytes`, `capacity_bytes` | current occupancy |
| `written` / `write_dropped` / `write_failed` | write-through/backfill hops completed / dropped (full queue or budget) / failed |
| `lookup_ns`, `hydrate_ns`, `dehydrate_ns` | latency histograms (p50/p95), sampled |
| `time_saved_ms` | Σ over hits of `native_build_ms(object_family) - lookup_ns - hydrate_ns` |

## Derived metrics (computed at query time from summed counters)

- `tier_hit_rate[t] = hits[t] / lookups[t]`
- `fall_through[t] = 1 - tier_hit_rate[t]` — probability the lookup continues to the next tier
- `effective_hit_rate[t] = served_by[t] / resolves` — share of demand satisfied by `t`, **including backfilled hits**
- `cache_hit_rate = Σ tier served_by[t] / resolves` — the headline number
- `native_build_rate = native / resolves`
- `weighted_hit_rate = Σ time_saved_ms / Σ native_build_ms(all resolves)` — cost-weighted ROI; a curve miss is cheap, a calibrated-model miss is not
- `net_savings_ms = Σ time_saved_ms - Σ overhead_ms` where `overhead_ms` = lookup + hydrate + dehydrate + put
- `occupancy = bytes / capacity_bytes`; `avg_blob_bytes = bytes / entries`

## Rules

- **Never average percentages across workers.** Each worker emits raw counters; aggregate with `SUM` in SQL and derive ratios from the sums. (A 100% hit on a 2-lookup job must not outweigh a 90% hit on 10,000 lookups.)
- **Denominator is resolves, not tier attempts.** A Phase 1 run with no reuse reads `cache_hit_rate = 0%` instead of an inflated 100% from one repeated curve.
- **Always break down by `object_family`** (`YieldTermStructure`, `VolSurface`, `CalibratedModel`, `PricingEngine`, `Valuation`) and by tier — curves and calibrated models have very different hit rates and very different rebuild costs.
- **Phase 2 caveat:** L2 and L3 share one mmap'd file, so page-cache residency is not directly observable on Windows. Report them as one `host` tier and classify a hit as **warm** (`lookup_ns < 10 µs`, likely page cache) vs **cold** (disk read) from the latency histogram rather than as separate counters.
- **Phase 1 caveat:** L1 is per process, so a short-lived worker's hit rate is near zero by construction — read it as "duplicate lookups within one job", not as cache efficiency.
- **Overhead is negligible:** one relaxed atomic increment per `get()`; histograms are `thread_local` and merged at snapshot. Sample at 100% for counters, at a configurable rate for latency timings.
- **Snapshot cadence:** end of job emits the final snapshot; optionally every N seconds while running.

## Storage & surfacing

Rows in `object_telemetry` (`dataflow-exposure-concurrency.md` §6.2), keyed by `(run_id, job_id, tier, object_family)` so aggregation is plain `SUM`/`GROUP BY`:

```yaml
run_id: r-2026-12-23
job_id: job_017
object_family: YieldTermStructure
tier: L1
resolves: 120
lookups: 120
hits: 118
misses: 2
corrupt: 0
errors: 0
puts: 2
puts_skipped: 0
evictions: 0
entries: 118
bytes: 4128768
capacity_bytes: 8589934592
written: 0
lookup_ns_p50: 41
lookup_ns_p95: 96
hydrate_ns_p50: 740
time_saved_ms: 11812
served_by: L1
```

Surfaced by `job-monitor.py` as a new command `cache-stats` (MCP `get_cache_stats`) and rendered by `job-report.py` as a **Cache Summary** table (per-tier and per-family hit rate, occupancy, `weighted_hit_rate`, `net_savings_ms`) — extending the existing `object-stats` / `object_telemetry` schema rather than adding a second telemetry channel.

# Schedule

Phasing is by **risk**, not by tier number: Phase 1 proves the codec + injection seam with the smallest possible cache, then each later phase adds a storage tier behind the same `ArtifactStore` interface.

## Phase 1 — hydrate/dehydrate + L1 only
The hard part is the ORE injection seam (where the facade replaces a native build with a rehydrated object), not the storage. So Phase 1 ships with the smallest tier — process-local RAM — and accepts that its hit rate is low for short-lived workers. The goal is to prove the seam and the blob format work end to end.

- artifact format: header (checksum, math contract, ABI tag) + payload
- dehydrate/hydrate codecs for **one object family first (curves)**; other families fall back to native build
- `ArtifactStore` interface + `L1ObjectStore` (`shared_ptr<T>` memo, LRU, request/job-scoped)
- **facade / injection point** in `OREData` (`MarketFacade`), with `native_only` and `rehydrate_with_fallback` policies
- parity gates on curves (`npv_abs_tol`, `dv01_rel_tol`)
- `object_telemetry` snapshot per job: per-tier, per-family counters (`lookups`, `hits`, `misses`, latency histograms, `time_saved_ms`) per **Cache statistics**

Out of scope for Phase 1: file layout, mmap, shm, eviction across processes, any network store. Expected benefit is limited to repeated lookups inside one job and to validating the design.

**Exit criteria (not hit rate):**

- a rehydrated curve reprices identically to a natively built one within tolerance;
- `native_only` reproduces baseline ORE results byte-for-byte;
- `shadow_verify` reports no mismatch over a sample run;
- L1 lookup/hydrate overhead is negligible against native build time.

Because Phase 1 ends with only an in-process memo, hit-rate targets are deferred to Phase 2, where cross-process reuse makes them meaningful.

## Phase 2 — L2 + L3 host tiers
Same blob, same key, now durable on the host: one file-backed content-addressed directory read via `mmap` covers both (page cache = L2, file = L3). This is where cross-process and cross-run reuse starts.

- `FileArtifactStore`: `<root>/<hh>/<hash>`, temp + atomic rename write, `mmap` read, fail-open on checksum/contract mismatch
- write-through L1→L2 (mmap view / `mmap(MAP_SHARED)`); cachelib only if a hard RAM cap is measured as necessary
- admission threshold `native_build_ms >= tier.min_build_ms`
- extend codecs to vol surfaces / calibrated models
- per-tier GC, size cap

## Phase 3 — L4 cluster content-addressed store
- `S3ArtifactStore` (S3/MinIO) consumed by AWS Batch workers, async best-effort `put` with `If-None-Match: *`
- backfill L4 hit → L3, L3 hit → L2 view; L1 receives the hydrated object
- optional Redis accelerator on the L4 miss path only if measured

# ORE
