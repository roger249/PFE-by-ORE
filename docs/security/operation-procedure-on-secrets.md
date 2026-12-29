To manage secrets in **GitHub Environments** and automate generating multiple `*.enc.yaml` files in your local repo without leaving plaintext secrets on disk, separate the workflow into two clean layers:

1. **GitHub Environment secret CRUD** (UI, `gh` CLI, or REST API—note that secrets are write-only once saved).
2. **A manifest-driven generator** that pulls/maps environment secrets in CI (or reads from a local in-memory/RAM-backed source) and streams YAML straight into `sops --encrypt --filename-override ...`.

---

### Part 1: Add, Update, List, and Remove GitHub Environment Secrets

#### 1. GitHub CLI (`gh`) — Recommended for Scripting

* **Add or update (from stdin / pipe, avoids shell history):**
```bash
printf '%s' "$DB_PASSWORD" | gh secret set DB_PASSWORD --env prod --repo OWNER/REPO

```


*(You can also omit `--body` for an interactive prompt or use `--env-file` for dotenv pairs.)*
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

Instead of hardcoding one `jq` pipe per file, keep a **non-secret manifest** mapping each target `*.enc.yaml` file and its YAML key structure to secret names (or env vars).

#### 1. Manifest (`secrets/manifest.json`)

```json
{
  "targets": [
    {
      "env": "dev",
      "output": "secrets/dev.enc.yaml",
      "keys": {
        "db_password": "DEV_DB_PASSWORD",
        "api_key": "DEV_API_KEY"
      }
    },
    {
      "env": "prod",
      "output": "secrets/prod.enc.yaml",
      "keys": {
        "db_password": "PROD_DB_PASSWORD",
        "api_key": "PROD_API_KEY"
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

This builds each YAML object in `jq` from environment variables and pipes straight into `sops` with `--filename-override` so no plaintext file is written inside the repo:

```bash
#!/usr/bin/env bash
set -euo pipefail

MANIFEST="${1:-secrets/manifest.json}"

jq -c '.targets[]' "$MANIFEST" | while IFS= read -r target; do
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
    exit 1
  fi

  tmp_out=$(mktemp "${TMPDIR:-/tmp}/sops-enc.XXXXXX")
  trap 'rm -f "$tmp_out"' RETURN

  printf '%s' "$json_payload" \
    | sops --encrypt --input-type json --output-type yaml \
        --filename-override "$out" /dev/stdin > "$tmp_out"

  grep -q 'sops:' "$tmp_out"
  mv "$tmp_out" "$out"
  echo "Wrote $out"
done

```

*(Note: for rotation/removal, remove the key from `manifest.json`, delete the unused secret with `gh secret delete ... --env <env>`, and re-run the script to regenerate the `*.enc.yaml` file.)*

#### 4. Wire It Into GitHub Actions (Matrix Over Environments)

Run one matrix leg per environment so GitHub enforces each environment's protection rules and injects only that environment's secrets:

```yaml
name: sync-enc-yaml
on:
  workflow_dispatch:
    inputs:
      envs:
        description: "Comma-separated environments (e.g. dev,prod)"
        default: "dev,prod"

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
      - uses: actions/checkout@v4
      # Install/pin sops & age here (verify checksums in production)
      - name: Generate encrypted YAML for environment
        env:
          DEV_DB_PASSWORD: ${{ secrets.DEV_DB_PASSWORD }}
          DEV_API_KEY: ${{ secrets.DEV_API_KEY }}
          PROD_DB_PASSWORD: ${{ secrets.PROD_DB_PASSWORD }}
          PROD_API_KEY: ${{ secrets.PROD_API_KEY }}
        run: ./scripts/render-enc-yaml.sh secrets/manifest.json
      - name: Open PR with updated encrypted files
        uses: peter-evans/create-pull-request@v7
        with:
          branch: chore/sync-secrets-${{ matrix.env_name }}
          delete-branch: true
          title: "chore(secrets): sync ${{ matrix.env_name }} encrypted yaml"
          commit-message: "chore(secrets): sync ${{ matrix.env_name }} encrypted yaml"
          path: secrets/${{ matrix.env_name }}.enc.yaml

```

*(If you run this locally instead of in CI, export the mapped env vars into your shell session—or inject them from a local secret store—without saving a `.env` file in the workspace, then verify `git status` shows only `*.enc.yaml` changes.)*

### Verification

1. Run `gh secret list --env prod` to confirm additions/removals match your manifest.
2. Run `./scripts/render-enc-yaml.sh secrets/manifest.json` and check `git diff secrets/` contains `ENC[` blocks and zero plaintext values.
3. Confirm no `.tmp`, `.bak`, or unencrypted `.yaml`/`.env` files exist in the workspace.