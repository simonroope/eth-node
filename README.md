# eth-node

Docker Compose stack for a **Sepolia** node: **Geth** (execution) and **Prysm** (consensus / beacon).

## Requirements

- [Docker](https://docs.docker.com/get-docker/) and Docker Compose v2
- Enough disk and RAM for testnet sync (chain data grows over time)

## One-time: JWT secret

Both clients authenticate the Engine API with the **same** JWT file. Create it once (do not commit it; it is gitignored):

```bash
mkdir -p jwt
openssl rand -hex 32 | tr -d "\n" > jwt/jwt.hex
```

## Run

Build images and start:

```bash
docker compose build
docker compose up -d
```

Logs:

```bash
docker logs -f geth-sepolia
docker logs -f prysm-sepolia
```

Stop:

```bash
docker compose down
```

## Ports

| Service | Host port | Purpose |
|--------|-----------|---------|
| Geth   | `8545`    | HTTP JSON-RPC (`eth_*`, etc.) |
| Geth   | `30303`   | Execution P2P |
| Prysm  | `4000`    | Beacon gRPC (bound in container; adjust if you need host access) |
| Prysm  | `13000`   | Consensus P2P |

## Data

| Path (host)   | Contents          |
|---------------|-------------------|
| `data/geth/`  | Geth chain data (`--datadir /data` in container) |
| `data/prysm/` | Prysm beacon data |

Both are listed in `.gitignore`.

## JSON-RPC quick check

```bash
# Network (Sepolia → 0xaa36a7)
curl -s -X POST http://localhost:8545 \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_chainId","params":[],"id":1}'

# Syncing: false = caught up; an object = still syncing
curl -s -X POST http://localhost:8545 \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_syncing","params":[],"id":1}'

# Head block (hex); may be 0x0 for a long time while CL-led sync is early
curl -s -X POST http://localhost:8545 \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}'
```

While syncing, **`eth_syncing`** is the main RPC signal. **`result": false`** means the execution client reports it is not syncing; a **`result`** object means sync is in progress (post-merge clients may show `currentBlock` / `highestBlock` as `0x0` for a while even though headers/state work is active—check Geth logs for `Syncing beacon headers` if in doubt).

## Configuration notes

- **`--authrpc.vhosts=localhost,geth`** — allows Prysm (calling `http://geth:8551`) without overly broad `*` vhosts.
- **`PRYSM_ALLOW_UNVERIFIED_BINARIES=1`** — skips GPG verification for binaries installed by `prysm.sh` in the image. For stricter setups, install `gnupg` in the Prysm image, rebuild, and remove this env var.
- **`--accept-terms-of-use`** — required for non-interactive Prysm. Read [Prysm’s terms](https://github.com/prysmaticlabs/prysm/blob/develop/TERMS_OF_SERVICE.md) before running.

Checkpoint sync is enabled via `--checkpoint-sync-url` for faster beacon initial sync; execution layer still needs time to catch up.

## License

Repository layout and Compose files are yours to license; Prysm and Geth are under their respective upstream licenses.
