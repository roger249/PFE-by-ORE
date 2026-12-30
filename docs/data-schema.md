## Trade

Uses a **common `trades` table + typed `JSONB` payload** (with optional instrument-specific child tables only where SQL indexing is needed) and separates contractual terms from valuation outputs:

### 1. Core `trades` Table (Postgres)

- `trade_id` (TEXT / UUID)
- `version` (INT, for amendment/lifecycle tracking)
- `trade_type` (TEXT, e.g. `FxOption`, `Swap`)
- `counterparty_id` (TEXT, FK → `counterparties`)
- `netting_set_id` (TEXT, required for ORE PFE aggregation)
- `trade_currency` (TEXT)
- `notional` (DOUBLE PRECISION / NUMERIC)
- `maturity_date` (DATE)
- `status` (TEXT, e.g. `active`, `terminated`, `matured`)
- `instrument_payload` (JSONB, validated by Pydantic — holds product-specific fields such as `expiry`, `strike`, leg schedules, etc.)
- `updated_at` (TIMESTAMPTZ)

### 2. Valuation Outputs (Not Stored on `trades`)

- `MTM`, `PFE`, `EE`, and `CVA` are run-scoped outputs stored in Parquet (keyed by `(run_id, trade_id)` / `(run_id, netting_set_id)`), with an optional `latest_valuations` cache/view for UI display.

### 3. Materialization for ORE

At run time, active trades for the run's as-of/version are materialized into ORE's `portfolio.xml` (and `netting.xml` for netting sets/CSAs).

## Market data

Uses an **immutable base + Postgres overlay** pattern:

### 1. Immutable Base Snapshots (Parquet in Object Storage)

- **`quotes.parquet`** (partitioned by `asof_date`, `snapshot_id`):
  - `asof_ts` (timestamp)
  - `quote_key` (string, e.g. `FX/EUR/USD`, `ZERO/RATE/EUR/6M`)
  - `value` (`float64`)
  - `asset_class` (string)
  - `quote_type` (string)
  - `currency` (string)
  - `source` (string, e.g. `vendor`)
- **`fixings.parquet`**:
  - `fixing_date` (date)
  - `index_name` (string)
  - `value` (`float64`)
  - `source` (string)
- **ORE Config Blobs** (stored alongside the snapshot and linked by URI/hash):
  - `todaysmarket.xml`
  - `curveconfig.xml`

### 2. Snapshot Manifests & Overrides (Postgres)

- **`market_snapshots`**: tracks each snapshot cut (`snapshot_id`, `asof_date`, `cut_name`, `asof_ts`, `quotes_parquet_uri`, `fixings_parquet_uri`, `config_bundle_uri`, `created_at`).
- **`market_quote_overrides`**: stores only manual edits or what-if shocks on top of a base snapshot:
  - `snapshot_id` (UUID, FK → `market_snapshots`)
  - `quote_key` (TEXT)
  - `value` (DOUBLE PRECISION)
  - `updated_by` (TEXT)
  - `updated_at` (TIMESTAMPTZ)
  - `comment` (TEXT)
  - `PRIMARY KEY (snapshot_id, quote_key)`

### 3. Materialization for ORE

At run time, the Python worker merges the base `quotes.parquet` with `market_quote_overrides` (`base LEFT JOIN overrides`, where Postgres wins on matching `quote_key`) and materializes `marketdata.txt`, `fixings.txt`, and XML configs for ORE.

---

## Netting Sets & CSA Agreements

PFE is aggregated at the **netting-set** level rather than per individual trade; every row in `trades` references a `netting_set_id`.

### `netting_sets` Table (SQLite / Postgres)
- `netting_set_id` (TEXT PK)
- `counterparty_id` (TEXT, FK → `counterparties`)
- `is_collateralized` (BOOLEAN)
- `margin_period_of_risk` (TEXT, e.g. `2W` — MPOR)
- `threshold_pay` / `threshold_receive` (DOUBLE PRECISION)
- `mta_pay` / `mta_receive` (DOUBLE PRECISION — Minimum Transfer Amount)
- `independent_amount` (DOUBLE PRECISION)
- `csa_currency` (TEXT)
- `margining_frequency` (TEXT, e.g. `1D`)
- `updated_at` (TIMESTAMPTZ)

At run time, active netting sets referenced by the portfolio are materialized into ORE's `netting.xml`.

---

## ORE Config Bundles

Structural ORE XML templates (`ore.xml`, `simulation.xml`, `pricingengine.xml`, `todaysmarket.xml`, `curveconfig.xml`) are stored as immutable versioned bundles in Git / object storage keyed by `config_bundle_id` (content hash or semantic version). Each `run_manifests` row pins `config_bundle_id` (and optional per-run overrides such as `mc_paths`, `mc_seed`, or `time_grid`) for reproducibility.
