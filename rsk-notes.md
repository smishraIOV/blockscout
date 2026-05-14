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

**Default (no stack file):** same as upstream Blockscout — container names `backend`, `db`, `redis-db`, etc., and data under `./blockscout-db-data` / `./redis-data`.

**RSK-isolated stack (recommended before indexing another chain on the same Mac):** pass [`stack-rsk.env`](docker-compose/stack-rsk.env) so images, container names, bind-mount dirs, and host ports do not collide (see [§8](#8-rsk-specific-docker-names--paths-optional)). Fresh Postgres/Redis data lives under `./blockscout-db-data-rsk` and `./redis-data-rsk` by default.

```bash
cd docker-compose

docker compose --env-file stack-rsk.env -f no-services.yml build --no-cache backend
docker compose --env-file stack-rsk.env -f no-services.yml up -d --build
```

**Legacy / no stack file** (omit `--env-file`; uses default container names and `./blockscout-db-data` / `./redis-data`):

```bash
cd docker-compose
docker compose -f no-services.yml build --no-cache backend
docker compose -f no-services.yml up -d --build
```

**Recreate vs rebuild**

- **`docker compose up --force-recreate`** only recreates **containers** from the **existing** image. It does **not** re-run `mix compile`.
- After changing **`build.args`** (for example `CHAIN_TYPE`) or the Dockerfile, run **`docker compose ... build`** (or `up --build`) before expecting indexer/schema fixes.

Convenience:

```bash
docker compose -f no-services.yml up -d --build --force-recreate backend
```

With `stack-rsk.env`, add `--env-file stack-rsk.env` to every `docker compose` invocation above, and use container name **`backend-rsk`** in `docker logs` (see §8).

## 6. Quick verification

- **`docker logs backend`** (or **`docker logs backend-rsk`** when using `stack-rsk.env`) — should **not** repeat `cannot update non-updatable field :bitcoin_merged_mining_header` if the image was built with `CHAIN_TYPE=rsk`.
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
| Parallel stacks (optional) | §8 — [`docker-compose/stack-rsk.env`](docker-compose/stack-rsk.env), [`docker-compose/stack.example.env`](docker-compose/stack.example.env), service YAML under [`docker-compose/services/`](docker-compose/services/); persistence / chain reset: **§8.5** |

## 8. RSK-specific Docker names & paths (optional)

Use this when you want a **tagged backend image**, **distinct container names**, **separate Postgres/Redis data dirs**, and **non-colliding host ports** so another blockchain stack can run beside RSK on one machine.

Compose interpolates variables from a file you pass with **`docker compose --env-file …`**. If **`STACK_SUFFIX`** is unset, Compose warns once per service and substitutes a **blank** string, so container names stay `backend`, `db`, etc. (same as upstream).

### 8.1 Stack env files (in repo)

- **[`docker-compose/stack-rsk.env`](docker-compose/stack-rsk.env)** — values used for this RSK regtest layout (`STACK_SUFFIX=-rsk`, tagged image, separate data dirs).
- **[`docker-compose/stack.example.env`](docker-compose/stack.example.env)** — template to copy for another chain (e.g. `stack-other.env`); adjust suffix, `DOCKER_TAG`, paths, and host ports.

For a **second** chain, copy `stack-rsk.env`, change every value (especially `STACK_SUFFIX`, `DOCKER_TAG`, `DB_DATA_PATH`, `REDIS_DATA_PATH`, and all `*_HOST_PORT` values), and use `--env-file stack-other.env`.

### 8.2 Service YAML (implemented in repo)

These services use **`${…:-default}`** where needed so defaults match upstream when no env file is passed:

| File | What changed |
|------|----------------|
| [`services/backend.yml`](docker-compose/services/backend.yml) | `container_name: backend${STACK_SUFFIX}` |
| [`services/db.yml`](docker-compose/services/db.yml) | `DB_DATA_PATH` bind mount; `container_name: db${STACK_SUFFIX}`; `HOST_DB_PORT` |
| [`services/redis.yml`](docker-compose/services/redis.yml) | `REDIS_DATA_PATH`; `container_name: redis-db${STACK_SUFFIX}` |
| [`services/frontend.yml`](docker-compose/services/frontend.yml) | `container_name`; `FRONTEND_HOST_PORT` |
| [`services/nginx-explorer.yml`](docker-compose/services/nginx-explorer.yml) | `container_name`; `PROXY_HOST_PORT` |
| [`services/nginx.yml`](docker-compose/services/nginx.yml) | Same as explorer proxy, plus **`PROXY_HOST_PORT_8080`** / **`PROXY_HOST_PORT_8081`** for the extra published ports |
| [`services/nft_media_handler.yml`](docker-compose/services/nft_media_handler.yml) | `container_name: nft_media_handler${STACK_SUFFIX}` (shares **`DOCKER_TAG`** with backend) |
| Microservices | [`visualizer.yml`](docker-compose/services/visualizer.yml), [`user-ops-indexer.yml`](docker-compose/services/user-ops-indexer.yml), [`stats.yml`](docker-compose/services/stats.yml), [`smart-contract-verifier.yml`](docker-compose/services/smart-contract-verifier.yml), [`sig-provider.yml`](docker-compose/services/sig-provider.yml) — `container_name` suffixed with **`${STACK_SUFFIX}`** |

Nginx still proxies to **service** hostnames `backend` and `frontend` on the Compose network — those names do not change; only **`container_name`** on the Docker host changes.

### 8.3 Notes

- **`./logs`** and **`./dets`** under `docker-compose/` are still shared paths if two stacks use the same compose directory; use separate project directories or extend volumes later if that becomes an issue.
- **`backend` / `nft_media_handler`** `pull_policy` may still differ; image tag isolation is primarily via **`DOCKER_TAG`** when you build locally.

### 8.4 “Localhost” and two explorers on one machine

**`localhost` is not the scarce resource — TCP ports are.** Two stacks cannot both bind host port **80** (or **3000**, **7432**, …). That is why `stack-*.env` sets **`PROXY_HOST_PORT`**, **`FRONTEND_HOST_PORT`**, **`HOST_DB_PORT`**, etc., so each stack listens on different host ports.

Inside Docker, each stack still has its own nginx listening on **container** port 80; they do not clash because they are different containers with different **published** host ports.

A **second** problem appears in the **browser**: [`common-frontend.env`](docker-compose/envs/common-frontend.env) defaults to **`NEXT_PUBLIC_API_HOST=localhost`** and **`NEXT_PUBLIC_APP_HOST=localhost`**. For `http://localhost` that implies **port 80**. If stack B is only exposed as **`http://localhost:9080`**, but the UI still calls the API at **`http://localhost`** (port 80), the browser will talk to **whichever stack owns port 80**. [`no-services.yml`](docker-compose/no-services.yml) therefore passes **`NEXT_PUBLIC_API_HOST`** and **`NEXT_PUBLIC_APP_HOST`** from the Compose project env (your `stack-*.env`), defaulting to `localhost` when unset. For a non-default proxy port, set both to the same **`localhost:<PROXY_HOST_PORT>`** in that stack’s env file.

### 8.5 Postgres / Redis persistence and regtest resets

**`docker compose down`** stops and removes **containers** only. It does **not** delete Blockscout’s database or Redis files.

Postgres and Redis use **bind mounts** on the host (see **`DB_DATA_PATH`** and **`REDIS_DATA_PATH`** in [`stack-rsk.env`](docker-compose/stack-rsk.env), defaulting to `./blockscout-db-data-rsk` and `./redis-data-rsk` under [`docker-compose/`](docker-compose/)). Those directories **survive** `down`; the next **`up`** reattaches the same data.

- **`docker compose down -v`** removes **named** and **anonymous** volumes declared in Compose. It still does **not** remove those **bind-mounted** directories; delete them yourself if you want a clean slate.

When you **reset or wipe the RSK regtest chain** (new genesis, cleared data dir on the node, or a chain that no longer matches what Blockscout indexed), the explorer DB will **no longer match** the node (wrong hashes, heights, stuck indexer). With the stack **stopped**, remove the Blockscout data dirs (and Redis if you want queues/caches clean too), for example:

```bash
cd docker-compose
docker compose --env-file stack-rsk.env -f no-services.yml down
rm -rf blockscout-db-data-rsk redis-data-rsk
```

Then **`up`** again so Postgres initializes empty and migrations re-run on first backend start.

### Example:

The regular regtest node will only have remasc transactions with no value. To check out the explorer, use the regtest (privatekey = keccak(`cow`+`i`)) accounts to send some coins.

```bash
cast send 0x7986b3df570230288501eea3d890bd66948c9b79 \
  --value 0.0001ether \
  --private-key 0xc85ef7d79691fe79573b1a7064c19c1a9819ebdbd1faaab1a8ec92344438aaf4 \
  --rpc-url http://127.0.0.1:4444 \
  --legacy
```

once this is mined, check the `txid` in the explorer.