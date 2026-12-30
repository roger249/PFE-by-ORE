# CI/CD Pipeline Overview (Draft)

## Pipeline Flow

```mermaid
flowchart TD
    PR["Pull Request"] -->|"Lint, typecheck, OpenAPI diff, unit & regression tests"| GATE1{"Checks pass?"}
    GATE1 -->|"Yes"| MERGE["Merge to dev"]
    MERGE --> BUILD["Build & push immutable Docker image (git SHA)"]
    BUILD --> DEP_DEV["Deploy to dev environment"]
    DEP_DEV --> E2E["Run E2E regression suite (sample trades + market data -> PV / PFE vs. baseline)"]
    E2E --> GATE2{"E2E & tolerances pass?"}
    GATE2 -->|"Yes + Human approval"| PROMOTE["Promote same image digest to prod"]
    PROMOTE --> SMOKE["Prod healthcheck & smoke test"]
```

---

## Stages

### 1. Pull Request (CI)
Triggered on every PR targeting `dev`:
- **Static & Contract Checks:** TypeScript typecheck/lint, Python lint/typecheck, and verification that the generated OpenAPI client matches the FastAPI schema.
- **Unit & Regression Tests:** Fast unit tests (trade/market-data validation, serialization, DuckDB/Parquet helpers) and deterministic ORE pricing regression tests.
- Merging to `dev` is blocked until all required checks pass.

### 2. Build & Deploy to `dev`
Triggered on merge to `dev`:
- **Build Once:** Build container images (TypeScript frontend, Python FastAPI + ORE worker) and push them to the container registry tagged with the immutable Git SHA / image digest.
- **Migrate & Deploy:** Run database migrations (SQLite/Postgres), inject `dev` secrets from the GitHub `dev` Environment, and deploy to `dev`.

### 3. End-to-End (E2E) Verification in `dev`
Automated post-deploy test suite against the live `dev` environment:
1. **Import Fixtures:** Load a versioned set of sample trades and a base market data snapshot (+ sample overrides).
2. **Execute Pipeline:** Trigger a full run—materialize ORE inputs, run ORE, convert outputs to Parquet, and update `run_manifest`.
3. **Compare Outputs:** Query PV and PFE profiles via the API/DuckDB and compare against a **pinned golden baseline** (and optionally the previous `dev` run) within defined numerical tolerances (`abs_tol` / `rel_tol` for Monte Carlo PFE).

### 4. Promote to `prod` (Human-Gated)
- **Manual Approval:** Triggered manually via `workflow_dispatch` or GitHub Environment (`prod`) required reviewers after `dev` E2E passes.
- **Immutable Promotion:** Deploy the **exact same image digest** already verified in `dev`—do not rebuild for `prod`.
- **Secrets & Migrations:** Apply `prod` migrations and inject `prod` secrets via GitHub `prod` Environment protection rules (see [Operation Procedure on Secrets](./security/operation-procedure-on-secrets.md)).
- **Post-Deploy & Rollback:** Run a `/health` + read-only smoke check after deployment; roll back by re-deploying the previous known-good image digest.

---

## Platform & Implementation Notes (GitHub Actions + PaaS)

When running CI/CD on **GitHub Actions** and deploying to a container **PaaS** (such as Instabox or a similar provider):

1. **Pre-build the ORE base image:** Publish a versioned `ore-base` image (or use `open-source-risk-engine` PyPI wheels) rather than compiling QuantLib/ORE C++ on every `dev` merge, keeping CI builds fast.
2. **Externalize or persist storage:** PaaS container filesystems are typically ephemeral across deploys—mount a persistent volume for single-node SQLite/Parquet or use managed Postgres + S3/R2 in `dev` and `prod`.
3. **Use async polling for E2E PFE runs:** PaaS reverse proxies commonly enforce 30–60s HTTP request timeouts. Trigger runs asynchronously (`POST /runs` → `run_id`) and poll `GET /runs/{run_id}` from the GitHub Actions E2E job (authenticated via service token/OIDC).
4. **Deploy by immutable GHCR digest:** Push images to `ghcr.io` on `dev` and configure both `dev` and `prod` PaaS deploys to pull the exact `@sha256:...` digest rather than triggering branch-based PaaS auto-builds.

---

## Related Docs

- [System Architecture](./architecture.md)
- [Data Schema](./data-schema.md)
- [Operation Procedure on Secrets](./security/operation-procedure-on-secrets.md)