---
layout: default
title: Security Overview
---

# Security Overview

> **Operational Runbook:** See [operation-procedure-on-secrets.md](./operation-procedure-on-secrets.md) for GitHub Environments + SOPS batch rendering.

---

## 1. Security Objectives & SOPS + `age` Foundation

### 1.1 Objectives & Principles

Enable developers, CI/CD, the FastAPI application, and coding/support agents to operate without exposing raw human passwords, root credentials, or plaintext secrets in git, disk, or LLM context:

* **Cloud-Agnostic Encryption (SOPS + `age`):** Store encrypted secret files in git using [SOPS](https://github.com/getsops/sops) with `age` public/private keypairs (zero lock-in to AWS KMS / GCP KMS / Azure Key Vault; KMS keys can be added later via `.sops.yaml` if desired).
* **Replace Raw Passwords with Scoped Credentials:** Never grant personal, root, or superuser passwords. Every credential is dedicated, least-privilege, and independently revocable.
* **Environment & Tier Isolation:** Separate **development** (`dev.enc.yaml`), **support read-only** (`support-ro.enc.yaml`), **support maintenance** (`support-maint.enc.yaml`), and **application** (`app-dev.enc.yaml` / `app-prod.enc.yaml`) using distinct `age` keys.
* **Ephemeral In-Memory Injection:** Decrypt secrets only into child-process environment variables (`sops exec-env`), never into plaintext `.env` files, shell history, or LLM transcripts.

### 1.2 SOPS + `age` Repository Layout

```text
.
├── .sops.yaml                      # Path rules mapping secrets/*.enc.yaml -> age public keys
└── secrets/
    ├── dev.enc.yaml                # Dev secrets (GitHub PAT, dev DB, test frontend token)
    ├── support-ro.enc.yaml         # Default always-on support secrets (agent_ro DB, read-only logs)
    ├── support-maint.enc.yaml      # Elevated support secrets (agent_maint DB, restart SSH key)
    ├── app-dev.enc.yaml            # Application dev secrets
    └── app-prod.enc.yaml           # Application prod secrets
```

Example `.sops.yaml` (cloud-agnostic, multi-recipient `age` keys):

```yaml
creation_rules:
  - path_regex: secrets/dev\.enc\.yaml$
    age: >-
      age1dev1publickey...,
      age1dev2publickey...
  - path_regex: secrets/support-ro\.enc\.yaml$
    age: >-
      age1alwaysonagentpublickey...
  - path_regex: secrets/support-maint\.enc\.yaml$
    age: >-
      age1alwaysonagentpublickey...
```

### 1.3 Cross-Platform Key Custody & Just-in-Time Injection

1. **Cross-Platform Key Custody (Windows / macOS / Linux + Always-On Host):**
   * **Always-On Agent/App Host (Linux container/VM):** Store the `age` private key in a service-owned `chmod 600` file (e.g., `/etc/sops/age/keys.txt` or mounted container secret) referenced by `SOPS_AGE_KEY_FILE`.
   * **Developers (Windows, macOS, Linux):** Each developer generates their own local `age` keypair (`age-keygen`, cross-platform) and adds their public key to `.sops.yaml` for `dev.enc.yaml`—no shared private key or macOS-only Keychain required. *(Optionally use a cross-platform vault like 1Password `op` or Bitwarden `bw` CLI for team backup.)*
2. **Just-in-Time Injection:** Commands run via `sops exec-env` (works identically on Linux/macOS bash/zsh and Windows PowerShell):
   ```sh
   sops exec-env secrets/support-ro.enc.yaml "python3 tools/job-monitor.py status --json"
   ```
   Decrypted values exist only in the child process's environment and disappear on exit.

---

## 2. Agent Secrets & Host Security

### 2.1 Credential Scope Matrix

| Target | Original Need | Scoped Replacement (Least Privilege) | Env / Tier |
| --- | --- | --- | --- |
| **GitHub** | GitHub password | Fine-grained PAT or GitHub App token (scoped to target repo: `contents:write`, `pull_requests:write`; no admin/delete). | `dev` / `support-ro` |
| **Database** | DB password | `agent_dev` (dev read/write), `agent_ro` (strictly `SELECT`-only for support diagnostics), and `agent_maint` (scoped `INSERT`/`UPDATE` on backfill/maintenance tables or vetted APIs—no `DROP`/`TRUNCATE`). | `dev` / `support-ro` / `support-maint` |
| **Machine / Host** | Machine password | Dedicated `agent-ops` SSH key with `sudoers` restricted to an explicit allowlist (e.g., `systemctl restart ore-worker`, log reads)—never root password or unrestricted shell. | `support-ro` / `support-maint` |
| **App Front-End** | App front-end user password | Dedicated test/support service account or short-lived OAuth/JWT token scoped to diagnostic/backfill endpoints. | `dev` / `support-ro` |

### 2.2 Maintenance Guardrails

* Always-on diagnostics default to `support-ro.enc.yaml`.
* `support-maint.enc.yaml` actions (data backfill, DB maintenance, service restarts) must emit an audit log entry (timestamp, actor, command, target) and prefer vetted Python/OpenAPI backfill endpoints + dry-run checks over raw SQL writes.
* Agent tool wrappers must redact secret patterns and never print decrypted env vars to stdout/logs.

### 2.3 VM / Host Threat Model (Instabox)

Anyone with `root` on the VM running the agent can inspect process memory or `/proc/<pid>/environ` while secrets are in use. Mitigate this with defense in depth:

* **Eliminate Shared Root Passwords:** Disable root and password SSH (`PermitRootLogin no`, `PasswordAuthentication no`); restrict SSH/`sudo` on the agent VM to named infra admins only (never developers who shouldn't access support secrets).
* **Keep `age` Keys Off Disk at Rest:** Inject `SOPS_AGE_KEY` into RAM at service startup (e.g., via `systemd` `LoadCredential` / `tmpfs` or boot-time injection) so VM disk snapshots/backups never contain the private key.
* **Optional Tool / MCP Gateway (Strongest Isolation):** Keep raw DB passwords and SSH keys off the Instabox VM entirely by running a locked-down MCP/API gateway on the target/trusted host; the agent VM only holds a short-lived gateway token for allowlisted actions.

---

## 3. Agent-to-FastAPI Authentication (Auth0 + JWKS + Tailscale)

Describes how an AI or automation **Agent** authenticates to and invokes the Python **FastAPI** application (`Resource Server`), building on the **SOPS + `age`** secret-custody model in Section 1.

### 3.1 Terminology

* **Client (Agent):** The autonomous or support agent process calling the FastAPI backend.
* **Identity Provider (IdP) / Authorization Server:** Authenticates the agent (`client_credentials` or `private_key_jwt`), issues short-lived signed JWT access tokens, and publishes public signing keys via **JWKS**.
* **Resource Server (Python FastAPI):** Validates the bearer JWT locally using the IdP's JWKS (`PyJWT` + `PyJWKClient`), enforces `aud`/`iss`/`scope`, and serves the PFE API.
* **Tailscale:** Private WireGuard mesh VPN + ACL layer restricting FastAPI reachability to authorized tailnet nodes.
* **SOPS + `age` / OpenBao:** Secrets custody layer holding the agent's OAuth2 client credentials (`CLIENT_ID` / `CLIENT_SECRET` or client private key) so plaintext secrets never sit on disk.

### 3.2 Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant SOPS as SOPS + age (or OpenBao)
    participant Agent as Client (Agent)
    participant IdP as Authorization Server / IdP
    participant TS as Tailscale Network
    participant API as FastAPI Resource Server

    Note over SOPS,Agent: 1. Bootstrap credentials in RAM only
    SOPS->>Agent: sops exec-env (inject CLIENT_ID, CLIENT_SECRET / key)

    Note over Agent,IdP: 2. Obtain short-lived access token
    Agent->>IdP: POST /oauth/token (grant_type=client_credentials, scope)
    IdP-->>Agent: Signed JWT Access Token (exp=5-15m, aud=pfe-api, scope)

    Note over Agent,API: 3. Invoke FastAPI over Tailscale
    Agent->>TS: HTTPS request + Authorization: Bearer <JWT>
    TS->>API: Forward (allowed by Tailscale ACL)

    Note over API,IdP: 4. Local JWT verification (cached JWKS)
    API->>IdP: GET /.well-known/jwks.json (cached, refresh on unknown kid)
    IdP-->>API: Public JWKS keys
    API->>API: Verify signature, iss, aud, exp, and required scope
    API-->>Agent: 200 OK (JSON response) + audit log (sub, scope, endpoint)
```

### 3.3 Security Controls

1. **Scoped Tokens (Least Privilege):** Issue separate OAuth2 clients/scopes for read-only diagnostics (`support-ro`: `runs:read`, `trades:read`, `logs:read`) vs. maintenance (`support-maint`: `runs:trigger`, `market:override`).
2. **Permission Ownership (IdP vs. FastAPI):**
   * **IdP / Authorization Server:** Maps **user/agent → role (and/or scopes)** and stamps them into the signed JWT.
   * **FastAPI (Resource Server):** Maps **role/scope → exact API endpoint** without storing a duplicate user/agent list.
3. **Short-Lived JWTs & Strict Claim Checks:** 5–15 min TTL; FastAPI verifies `signature`, `iss`, `aud` (`https://pfe-api`), `exp`, and endpoint `scope`.
4. **JWKS Caching & Key Rotation:** Cache JWKS in FastAPI with a short TTL and refresh on unknown `kid`.
5. **Network Defense-in-Depth (Tailscale):** Restrict agent/admin endpoints to the Tailscale interface and enforce Tailscale ACLs.
6. **Audit Logging:** Log `sub`, `jti`, `scope`, method/path, and status code (never log the raw `Bearer` token).

### 3.4 POC Implementation: Auth0 (Free Plan)

* **API (Resource Server):** Identifier (`aud`) `https://pfe-api` with API scopes (`runs:read`, `runs:trigger`, `trades:read`, `logs:read`, `market:override`).
* **M2M Applications (Agents):** Separate clients (`pfe-agent-ro`, `pfe-agent-maint`) authorized directly for their respective scopes on `https://pfe-api` (no paid dashboard User RBAC required); credentials stored in `secrets/support-*.enc.yaml` via SOPS.
* **Token Caching Required:** Auth0's Free Plan caps M2M tokens at **1,000/month**—agents must cache and reuse the JWT until shortly before `exp`.
* **SPA Application (Human Users):** Authorization Code + PKCE for login (`sub` / `email`), with FastAPI mapping `sub → role` in its relational DB.
* **FastAPI Verification (`PyJWT` + `PyJWKClient`):** `jwks_uri = https://<TENANT>.auth0.com/.well-known/jwks.json`, `issuer = https://<TENANT>.auth0.com/`, `audience = https://pfe-api`.
* **OpenBao (Future Upgrade):** Optional HashiCorp Vault fork if dynamic short-lived DB credentials or centralized secret leasing are needed later.

---

## 4. Application Runtime Secrets

Follows the same **SOPS + `age` + `sops exec-env` + `rotate-secrets.py`** blueprint in Section 1 and Section 6, with two Application-specific adjustments:

### 4.1 Scope & Key Isolation (`app-dev.enc.yaml` / `app-prod.enc.yaml`)

* **Secrets Managed:** `LLM API key`, `DB password` (`app_rw` read/write role), `License key`.
* **Strict File & Key Isolation:** Keep application secrets separate from `dev.enc.yaml` and `support-*.enc.yaml` in `.sops.yaml`. Developers hold `age` keys only for `app-dev.enc.yaml` (Section 6.1); only the production application host holds the `age` key for `app-prod.enc.yaml` (injected into RAM at startup).

### 4.2 Direct Runtime Injection

Unlike the agent, the application process receives its credentials directly at launch via `sops exec-env`:

```sh
sops exec-env secrets/app-prod.enc.yaml "uvicorn app:main"
```

---

## 5. GitHub Release & CI/CD Security

Replaces `target machine root password` with **scoped deploy credentials**, **GitHub Environments**, and **SOPS**:

### 5.1 Scoped `deploy-ci` SSH Key

* Provision a dedicated `deploy-ci` user on `dev` / `prod` hosts with an `ed25519` SSH keypair and `sudoers` restricted strictly to deploy commands (e.g., `docker compose pull && docker compose up -d`, `systemctl restart <service>`).
* On `prod`, pin `command="/opt/deploy/run-release.sh"` in `~deploy-ci/.ssh/authorized_keys` so the CI key cannot open an interactive shell.

### 5.2 GitHub Environment Isolation & OIDC

* **Environment Isolation (`dev` vs. `prod`):** Store `DEPLOY_SSH_KEY_DEV` / `SOPS_AGE_KEY_DEV` in the `dev` GitHub Environment and `DEPLOY_SSH_KEY_PROD` / `SOPS_AGE_KEY_PROD` in the `prod` Environment (never as repo-wide secrets). Enable **Required Reviewers** and **Branch/Tag Protection** (`main` or `v*`) on `prod`.
* **Container Registry & SOPS Integration:** Push Docker images to GHCR/ECR using short-lived **OIDC** (or scoped registry token) rather than static cloud admin keys. Decrypt environment-specific runtime secrets via `sops exec-env` using the Environment's `SOPS_AGE_KEY`—never store plaintext `.env` files in GitHub Secrets.
* **Rotation:** Rotate `DEPLOY_SSH_KEY_*` via `rotate-secrets.py --target ssh` (Section 6.2) and update the corresponding GitHub Environment secret.

---

## 6. Lifecycle Runbooks (Onboarding, Offboarding & Rotation)

### 6.1 Developer Onboarding & Offboarding

#### Onboarding (Windows / macOS / Linux)
1. Install `sops` and `age`, then generate a personal keypair (keep the private key local—never commit it):
   * **macOS / Linux:** `age-keygen -o ~/.config/sops/age/keys.txt`
   * **Windows (PowerShell):** `age-keygen -o "$env:APPDATA\sops\age\keys.txt"`
2. Share **only** the public key (`age1...`) with a repo maintainer.
3. Maintainer adds the public key to `.sops.yaml` under `secrets/dev.enc.yaml` and runs:
   ```sh
   sops updatekeys secrets/dev.enc.yaml
   ```
4. Developer verifies decryption works locally (`sops -d secrets/dev.enc.yaml > /dev/null`).

#### Offboarding
1. Remove the departing developer's `age1...` public key from `.sops.yaml`.
2. Rotate the file's DEK and strip their wrapped DEK entry:
   ```sh
   sops rotate -i secrets/dev.enc.yaml
   ```
3. **Rotate the actual dev credentials** inside `dev.enc.yaml` (dev DB password, GitHub PAT, test frontend tokens) using `rotate-secrets.py` (Section 6.2).
4. Revoke any separate repo/VM/VPN access held by the developer.

### 6.2 Secret Rotation Tool (`tools/rotate-secrets.py`)

Because `sops rotate` only replaces the **Data Encryption Key (DEK)**—not the underlying passwords or tokens—provide a CLI tool (`tools/rotate-secrets.py`) to rotate the **actual secrets** cleanly on schedule or during offboarding:

* **CLI Interface:**
  ```sh
  python3 tools/rotate-secrets.py --env dev --target db [--dry-run]
  ```
* **Workflow per Target (`db`, `ssh`, `tokens`, `all`):**
  1. **Generate & Apply at Source:**
     * `db`: Generate a high-entropy password and run `ALTER ROLE <role> WITH PASSWORD '...'` on the target Postgres instance.
     * `ssh`: Generate a new `ed25519` keypair for `agent-ops` and deploy the new public key to `authorized_keys` (removing the old key after verification).
     * `tokens` (GitHub PAT / LLM / License keys): Prompt or accept a newly minted token via stdin (for providers without programmatic rotation APIs).
  2. **Update Encrypted File:** Call `sops set` to write the new value into `secrets/<env>.enc.yaml`.
  3. **Rotate DEK:** Run `sops rotate -i secrets/<env>.enc.yaml` so any previously removed keys/old DEKs are invalidated.
  4. **Smoke Test & Audit:** Verify the new credential works (e.g., `SELECT 1` via `sops exec-env`) and append `(timestamp, actor, env, target, status)` to an audit log without ever printing secret values.
