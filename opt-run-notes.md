# Notes on indexing + explorer for op-stack



## Docker Blockscout (this branch)

Run the **no-services** stack with an isolated **Compose project** (`COMPOSE_PROJECT_NAME` in [`stack-opt.env`](docker-compose/stack-opt.env)), **image tag** (`DOCKER_TAG`), containers (`STACK_SUFFIX`), DB/redis dirs, and **non-default host ports** so an RSK explorer can keep **80 / 3000 / 7432** on the same Mac.

```bash
cd docker-compose
docker compose --env-file stack-opt.env -f no-services.yml build --no-cache backend
docker compose --env-file stack-opt.env -f no-services.yml up -d --build
```

- **UI:** `http://localhost:8088/` (nginx `proxy-opt`; matches `NEXT_PUBLIC_*` in [`stack-opt.env`](docker-compose/stack-opt.env)).
- **Postgres on host:** port **7532** (`HOST_DB_PORT` in `stack-opt.env`).
- **Logs:** `docker logs -f backend-opt`

If you **previously** ran without `COMPOSE_PROJECT_NAME` in `stack-opt.env`, tear down the default-named project once:  
`docker compose -p docker-compose --env-file stack-opt.env -f no-services.yml down`

Runtime env for L2 + OP indexer: [`docker-compose/envs/common-blockscout.env`](docker-compose/envs/common-blockscout.env) (`CHAIN_TYPE=optimism`, `INDEXER_OPTIMISM_*`, L1 RPC **4444**). L2 JSON-RPC from Docker uses `ETHEREUM_JSONRPC_HTTP_HEADERS={"Host":"127.0.0.1:8545"}` so the node does not reject `host.docker.internal` with **invalid host**. Internal-tx tracing is turned off in [`no-services.yml`](docker-compose/no-services.yml) (`INDEXER_DISABLE_INTERNAL_TRANSACTIONS_FETCHER`) when the L2 has no `debug_traceTransaction`.

If L1 (RSK) rejects requests by `Host`, Blockscout does not expose a separate header map for `INDEXER_OPTIMISM_L1_RPC` only; you may need a tiny local proxy or to relax the L1 RPC host check.

**Reset DB after wiping the chain:** `docker compose ... down` then `rm -rf docker-compose/blockscout-db-data-opt docker-compose/redis-data-opt`.

### Rollup reference (re-indexing or a new deployment)

The large `optimism_rollupConfig` and `state.json` copies were only useful once to line up [`docker-compose/envs/common-blockscout.env`](docker-compose/envs/common-blockscout.env) (`CHAIN_ID`, `INDEXER_OPTIMISM_*`, genesis L1 block). That file is the source of truth; Blockscout never reads `state.json` at runtime. Most `state.json` implementation addresses are not used by the indexer.

- **L2 (Blockscout):** `http://localhost:8545` on the host, `http://host.docker.internal:8545` in containers.
- **L1 (OP indexer):** `http://host.docker.internal:4444/` in `common-blockscout.env` (this devnet’s L1 chain id is **33**).
- **Refresh rollup config** after redeploying the stack (op-node admin RPC is often **9545**):

```bash
cast rpc optimism_rollupConfig --rpc-url http://127.0.0.1:9545 | jq .
```

If `batch_inbox_address`, `deposit_contract_address`, `l1_system_config_address`, or `genesis.l1` change, update `common-blockscout.env` (including `INDEXER_OPTIMISM_L1_START_BLOCK` when the L1 anchor block changes), then recreate the backend container.
