# Running Blockscout locally with RSK Regtest

See https://docs.blockscout.com/setup/deployment/docker-compose-deployment for high level guides for self-hosting blockscout.

This documents what I changed (with Cursor) to index **Rootstock (RSK)** from Docker (regtest on **JSON-RPC port 4444**, **chain id 33**). Paths are relative to the **Blockscout repo root** (`blockscout/`).

**Scope:** This flow has only been run and verified on **macOS** (Docker Desktop).

## Prerequisites

- **RSK node** reachable from the host on `http://127.0.0.1:4444/` (or adjust URLs below).
    - the rskj node must have rpc with `trace` module enabled. For example, copy over the `rpc` section from `rskj-core/src/main/resources/reference.conf` and set `trace` module to enabled.
- **Docker Desktop** on macOS with Compose v2.
- The backend **container** uses `extra_hosts: host.docker.internal:host-gateway` (see [`docker-compose/services/backend.yml`](docker-compose/services/backend.yml)) so RPC URLs like `http://host.docker.internal:4444/` reach the RSK node on the Mac host.

## Pick one Compose entrypoint

Thus far, I only used `docker-compose/no-services.yml` which does not use microservices like `stats`, `viewer`. Use `docker-compose/docker-compose.yml` to run all microservices.

These notes assume **`docker-compose/no-services.yml`** from [`docker-compose/`](docker-compose/).

## 1. RSK-aware **image** (compile-time `CHAIN_TYPE`)

RSK-only fields (block columns) and JSON-RPC types are wired into the **compiled** app when `CHAIN_TYPE=rsk` is set **during `mix compile`** (see `docker/Dockerfile`: `ARG CHAIN_TYPE` / `ENV CHAIN_TYPE` before `RUN mix compile`).

**If the image is built without `CHAIN_TYPE=rsk` but run with `CHAIN_TYPE=rsk` at runtime**, you can see errors such as **`cannot update non-updatable field :bitcoin_merged_mining_header`** on block upserts—the import runner uses runtime chain type, while the Ecto schema fields exist only when compiled for RSK.

In [`docker-compose/no-services.yml`](docker-compose/no-services.yml), under `backend.build.args`, set:

- `CHAIN_TYPE: 'rsk'` — **required** for a correct RSK build.
- `RELEASE_VERSION: 11.0.3` — must match the Blockscout version in the repo’s `mix.exs` so `config_helper.exs` is copied to the path the release expects under `RELEASE_VERSION` in the final image stage.

If you build from [`docker-compose/docker-compose.yml`](docker-compose/docker-compose.yml) instead, add the same `CHAIN_TYPE` (and matching `RELEASE_VERSION`) under `backend.build.args` there too.

## 2. Runtime env ([`docker-compose/envs/common-blockscout.env`](docker-compose/envs/common-blockscout.env))

These are read when the container **starts** (no image rebuild needed for env-only edits; **restart** the backend after changes).

| Variable | Purpose |
|----------|---------|
| `CHAIN_TYPE=rsk` | Runtime chain behaviour (must stay aligned with how the image was built). |
| `CHAIN_ID=33` | Regtest chain id (use your network’s id for testnet/mainnet). |
| `ETHEREUM_JSONRPC_VARIANT=rsk` | RSK JSON-RPC behaviour. |
| `ETHEREUM_JSONRPC_HTTP_URL` / `TRACE_URL` | e.g. `http://host.docker.internal:4444/` so the container reaches the host’s RSK node. |
| `ETHEREUM_JSONRPC_HTTP_HEADERS={"Host":"127.0.0.1:4444"}` | RSK’s HTTP stack can reject requests whose `Host` is `host.docker.internal`; forcing `Host` to the address the node expects avoids **HTTP 400** / empty bodies and indexer decode failures. |
| `DATABASE_URL=...?sslmode=disable` | Local Postgres without TLS. |
| `ECTO_SSL_MODE=disable` | Matches the above for the Ecto repo. |
| `COIN_NAME=RBTC` / `COIN=RBTC` | Display / API coin labels. Do **not** leave `COIN=` empty—empty string overrides the default and is worse than unset. |
| `DISABLE_MARKET=true` | Optional; avoids market features when not configured. |

Generate your own **`SECRET_KEY_BASE`** and DB credentials for anything beyond disposable local dev.

## 3. Compose overrides ([`docker-compose/no-services.yml`](docker-compose/no-services.yml))

`services/backend.yml` pins a **`ghcr.io`** image but **`no-services.yml`** adds `backend.build`, so Compose **builds** a local image when you run `build` / `up --build`.

Useful adjustments in this repo:

- **`backend.build.args`**: `CHAIN_TYPE`, `RELEASE_VERSION` (see above).
- **`backend.environment`**: `ETHEREUM_JSONRPC_*`, `CHAIN_ID` aligned with RSK (overrides or supplements env file as needed).
- **[`docker-compose/services/backend.yml`](docker-compose/services/backend.yml)**: `pull_policy: if_not_present` so a local **`docker compose build backend`** is not replaced by `pull` on every `up` when using a registry tag like `latest`.

## 4. Dockerfile runtime deps ([`docker/Dockerfile`](docker/Dockerfile))

The release image installs **`openssl`** (with `jq` / `curl`). With **`DATABASE_URL` … `sslmode=disable`** you do not strictly need OpenSSL for TLS to Postgres, but we still added **`openssl`** because the OTP / Postgrex stack could otherwise surface **“ssl not available”** at runtime. It is a pragmatic fix, not a functional requirement for this local setup.

## 5. Build and run (from `docker-compose/`)

```bash
cd docker-compose

# Build a new backend image (needed after Dockerfile or build-arg changes)
docker compose -f no-services.yml build --no-cache backend

# Start stack (build if needed)
docker compose -f no-services.yml up -d --build
```

**Recreate vs rebuild**

- **`docker compose up --force-recreate`** only recreates **containers** from the **existing** image. It does **not** re-run `mix compile`.
- After changing **`build.args`** (for example `CHAIN_TYPE`) or the Dockerfile, run **`docker compose ... build`** (or `up --build`) before expecting indexer/schema fixes.

Convenience:

```bash
docker compose -f no-services.yml up -d --build --force-recreate backend
```

## 6. Quick verification

- **`docker logs backend`** — should **not** repeat `cannot update non-updatable field :bitcoin_merged_mining_header` if the image was built with `CHAIN_TYPE=rsk`.
- **`cast block latest --rpc-url http://127.0.0.1:4444`** — RSK blocks expose merged-mining fields (`bitcoinMergedMiningHeader`, etc.); Blockscout maps them when variant and build match RSK.

## 7. Known follow-ups (optional)

- **Internal transactions**: logs may show Postgres **`42P10`** (*no unique or exclusion constraint matching the ON CONFLICT specification*) for `InternalTransaction` imports. That is separate from the RSK block upsert issue and usually points at **migrations / DB state** vs the code path doing `ON CONFLICT`. Worth a dedicated investigation if you need full internal-tx indexing.
- **`version:` in compose YAML**: Docker may warn that the top-level `version` key is obsolete; safe to ignore or remove in a later cleanup.

## File checklist

| Area | Files |
|------|--------|
| RSK build + release version | [`docker-compose/no-services.yml`](docker-compose/no-services.yml), optionally [`docker-compose/docker-compose.yml`](docker-compose/docker-compose.yml) |
| Runtime RPC, DB, coin, chain | [`docker-compose/envs/common-blockscout.env`](docker-compose/envs/common-blockscout.env) |
| Backend service / pull policy | [`docker-compose/services/backend.yml`](docker-compose/services/backend.yml) |
| Image compile args + OpenSSL | [`docker/Dockerfile`](docker/Dockerfile) — same note as §4: **`openssl`** avoids **“ssl not available”** in practice even though **`sslmode=disable`** means you do not really need TLS to the DB here. |
