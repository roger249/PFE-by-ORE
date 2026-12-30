To manage secrets in **GitHub Environments** and automate generating multiple `*.enc.yaml` files in your local repo without leaving plaintext secrets on disk, separate the workflow into two clean layers:

1. **GitHub Environment secret CRUD** (UI, `gh` CLI, or REST API—note that secrets are write-only once saved).
2. **A manifest-driven generator** that pulls/maps environment secrets in CI (or reads from a local in-memory/RAM-backed source) and streams YAML straight into `sops --encrypt --filename-override ...`.

> **When to use this pattern:** Use `*.enc.yaml` when non-CI runtimes (local dev, Kubernetes, on-prem ORE workers) need Git-versioned encrypted secrets. If secrets are *only* consumed inside GitHub Actions jobs, GitHub Environment secrets alone are sufficient.

---

### Part 1: Add, Update, List, and Remove GitHub Environment Secrets

#### 1. GitHub CLI (`gh`) — Recommended for Scripting

* **Add or update (interactive hidden prompt, avoids shell history):**
```bash
gh secret set DB_PASSWORD --env prod --repo OWNER/REPO
```
*(Or pipe from a password manager CLI such as `op read ... | gh secret set DB_PASSWORD --env prod --repo OWNER/REPO`. Avoid `DB_PASSWORD="..."` on the command line, which records the secret in shell history.)*

* **List secret names (values are never readable back):**
```bash
gh secret list --env prod --repo OWNER/REPO
```

* **Remove a secret:**
```bash
gh secret delete DB_PASSWORD --env prod --repo OWNER/REPO
```

#### 2. Web UI

Go to **Repo → Settings → Environments → `<env>` → Environment secrets**, then click **Add secret** (or the trash/remove icon next to an existing entry).

#### 3. REST API (Automation / Terraform)

GitHub's Secrets REST API uses libsodium-sealed public-key encryption for `PUT` creations/updates and `DELETE` for removal (`GET` only returns metadata, never plaintext).

---

### Part 2: Automate Multiple `*.enc.yaml` Files in Your Local Repo

Instead of hardcoding one `jq` pipe per file, keep a **non-secret manifest** mapping each target `*.enc.yaml` file and its YAML key structure to secret names (or env vars). Because GitHub Environments already isolate `dev` and `prod`, both environments can use uniform secret names (`DB_PASSWORD`, `API_KEY`).

#### 1. Manifest (`secrets/manifest.json`)

```json
{
  "targets": [
    {
      "env": "dev",
      "output": "secrets/dev.enc.yaml",
      "keys": {
        "db_password": "DB_PASSWORD",
        "api_key": "API_KEY"
      }
    },
    {
      "env": "prod",
      "output": "secrets/prod.enc.yaml",
      "keys": {
        "db_password": "DB_PASSWORD",
        "api_key": "API_KEY"
      }
    }
  ]
}
```

#### 2. `.sops.yaml` Creation Rules

Scope recipients per environment path so `dev` and `prod` don't share the same blast radius:

```yaml
creation_rules:
  - path_regex: secrets/dev\.enc\.yaml$
    age: ["age1devrecipient..."]
  - path_regex: secrets/prod\.enc\.yaml$
    age: ["age1prodrecipient..."]
```

#### 3. Batch Encryption Script (`scripts/render-enc-yaml.sh`)

This builds each YAML object in `jq` from environment variables and pipes straight into `sops` with `--filename-override` so no plaintext file is written inside the repo. Passing an optional second argument (`TARGET_ENV`) filters to a single environment for matrix CI jobs:

```bash
#!/usr/bin/env bash
set -euo pipefail

MANIFEST="${1:-secrets/manifest.json}"
TARGET_ENV="${2:-}"

render_target() {
  local target="$1"
  local out json_payload tmp_out

  out=$(jq -r '.output' <<<"$target")
  mkdir -p "$(dirname "$out")"

  # Build JSON object from env vars referenced by the manifest
  json_payload=$(
    jq -n --argjson keys "$(jq '.keys' <<<"$target")" '
      reduce ($keys | to_entries[]) as $e ({}; . + {($e.key): env[$e.value]})
    '
  )

  # Fail fast if any mapped secret is missing/empty
  if jq -e 'to_entries[] | select(.value == null or .value == "")' <<<"$json_payload" >/dev/null; then
    echo "Missing required env var for $out" >&2
    return 1
  fi

  tmp_out=$(mktemp "${TMPDIR:-/tmp}/sops-enc.XXXXXX")
  trap 'rm -f "$tmp_out"' RETURN

  printf '%s' "$json_payload" \
    | sops --encrypt --input-type json --output-type yaml \
        --filename-override "$out" /dev/stdin > "$tmp_out"

  grep -q 'sops:' "$tmp_out"
  mv "$tmp_out" "$out"
  echo "Wrote $out"
}

jq -c --arg env "$TARGET_ENV" '
  .targets[] | select($env == "" or .env == $env)
' "$MANIFEST" | while IFS= read -r target; do
  render_target "$target"
done
```

*(Note: for key removal, delete the key from `manifest.json`, delete the unused secret with `gh secret delete ... --env <env>`, and re-run the script to regenerate the `*.enc.yaml` file. When adding/removing `age` recipients in `.sops.yaml`, run `sops updatekeys secrets/*.enc.yaml`.)*

#### 4. Wire It Into GitHub Actions (Matrix Over Environments)

Run one matrix leg per environment so GitHub enforces each environment's protection rules and injects only that environment's secrets:

```yaml
name: sync-enc-yaml
on:
  workflow_dispatch:

jobs:
  generate:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        env_name: [dev, prod]
    environment: ${{ matrix.env_name }}
    permissions:
      contents: write
      pull-requests: write
    steps:
      - uses: actions/checkout@v4 # Pin to full commit SHA in production
      # Install sops & age here and verify SHA-256 checksums
      - name: Generate encrypted YAML for environment
        env:
          DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
          API_KEY: ${{ secrets.API_KEY }}
        run: ./scripts/render-enc-yaml.sh secrets/manifest.json "${{ matrix.env_name }}"
      - name: Open PR with updated encrypted files
        uses: peter-evans/create-pull-request@v7 # Pin to full commit SHA in production
        with:
          branch: chore/sync-secrets-${{ matrix.env_name }}
          delete-branch: true
          title: "chore(secrets): sync ${{ matrix.env_name }} encrypted yaml"
          commit-message: "chore(secrets): sync ${{ matrix.env_name }} encrypted yaml"
          add-paths: secrets/${{ matrix.env_name }}.enc.yaml
```

*(Note: CI only needs the `age` public keys in `.sops.yaml` to encrypt; no `age` private key is required in GitHub Actions. Because `sops --encrypt` generates a fresh data key each run, `*.enc.yaml` will show a diff even if secret values did not change. If you run this locally for a single environment, pass `<env>` as the second argument and export env vars in-session without saving a `.env` file.)*

### Verification

1. Run `gh secret list --env prod` to confirm additions/removals match your manifest.
2. Run `./scripts/render-enc-yaml.sh secrets/manifest.json <env>` and check `git diff secrets/` contains `ENC[` blocks and zero plaintext values.
3. Confirm no `.tmp`, `.bak`, or unencrypted `.yaml`/`.env` files exist in the workspace.