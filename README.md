# eth-node

Docker Compose stack for a **Sepolia** node: **Geth** (execution) and **Prysm** (consensus / beacon).

Execution Layer handles (Geth)
• Transactions
• Smart Contracts
• State
Consensys Layer handles (Prysm. Alternatives: Lighthouse, Teku, Nimbus)
• Block Validation
• Validator coordination
• Finality (block can never be reversed or changed)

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

| Service | Host port | Purpose       |
|---------|-----------|---------------|
| Geth    | `8545`    | HTTP JSON-RPC (`eth_*`, etc.) |
| Geth    | `30303`   | Execution P2P |
| Prysm   | `4000`    | Beacon gRPC (bound in container; adjust if you need host access) |
| Prysm   | `13000`   | Consensus P2P |

## Data

| Path (host)   | Contents          |
|---------------|-------------------|
| `data/geth/`  | Geth chain data (`--datadir /data` in container) |
| `data/prysm/` | Prysm beacon data |

Both are listed in `.gitignore`.

## JSON-RPC quick check

**Local execution node (Geth HTTP API):** [http://127.0.0.1:8545](http://127.0.0.1:8545) — JSON-RPC uses **POST** with a JSON body; opening that URL in a browser alone usually shows nothing useful. To confirm the node is listening and answering, POST `eth_chainId` (Sepolia → `0xaa36a7`):

```bash
curl -s -X POST http://127.0.0.1:8545 \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_chainId","params":[],"id":1}'
```

More calls (same URL: `http://127.0.0.1:8545` or `http://localhost:8545`):

```bash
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

## Connect from a web3 frontend (browser)

**RPC URL** (same machine as the node): `http://127.0.0.1:8545`

**Chain:** Sepolia — chain ID **11155111** (`0xaa36a7`).

Use that URL as the JSON-RPC provider. Examples:

**[viem](https://viem.sh/)**

```typescript
import { createPublicClient, http } from "viem";
import { sepolia } from "viem/chains";

const client = createPublicClient({
  chain: sepolia,
  transport: http("http://127.0.0.1:8545"),
});

const block = await client.getBlockNumber();
```

**[ethers v6](https://docs.ethers.org/)**

```typescript
import { JsonRpcProvider } from "ethers";

const provider = new JsonRpcProvider("http://127.0.0.1:8545", 11155111);
```

**Notes**

- The stack enables **`--http.corsdomain *`** and **`--http.vhosts *`** so browser tabs (e.g. Vite on another port) can POST to Geth. Narrow these in `docker-compose.yml` if you only use fixed dev origins (recommended outside a trusted machine).
- Your Web3 app and Geth must run where the browser can reach `127.0.0.1` (typically both on your laptop). A site served only on another device cannot use `127.0.0.1` on your node host unless you expose RPC on the LAN and adjust firewall, vhosts, CORS, and security (not covered here).
- Wallets like MetaMask use their own Sepolia RPC unless you add a “local network” / custom RPC pointing at this URL.

## Hardhat (`hardhat.config`)

Point your **Hardhat** project at this Geth instance by adding a **custom network**. Start the Docker stack first.

### Values to use

| Setting   | Value  |
|-----------|--------|
| `url`     | `http://127.0.0.1:8545` (host machine) or `http://geth:8545` (Hardhat running in another Compose service on the same network) |
| `chainId` | `11155111` (Sepolia — must match `eth_chainId` / `0xaa36a7`) |

### `hardhat.config.ts` (TypeScript)

Add `networks.sepoliaLocal` (name is your choice) beside existing options:

```typescript
import type { HardhatUserConfig } from "hardhat/config";

const config: HardhatUserConfig = {
  solidity: "0.8.24",
  networks: {
    sepoliaLocal: {
      url: process.env.LOCAL_SEPOLIA_RPC_URL ?? "http://127.0.0.1:8545",
      chainId: 11155111,
      // Optional: only for scripts/deploys that send transactions. Fund with Sepolia ETH.
      // accounts: [process.env.SEPOLIA_PRIVATE_KEY!],
    },
  },
};

export default config;
```

### Commands

```bash
npx hardhat console --network sepoliaLocal
npx hardhat run scripts/deploy.ts --network sepoliaLocal
```

### Behaviour

- **`chainId: 11155111`** avoids “wrong network” errors when signing or verifying the chain.
- **No default Hardhat keys** on a real node: add **`accounts`** with a funded Sepolia key for deploys, or only use read-only RPC calls.
- Optional env **`LOCAL_SEPOLIA_RPC_URL`** avoids hard-coding the URL per machine.

## Configuration notes

- **`--authrpc.vhosts=localhost,geth`** — allows Prysm (calling `http://geth:8551`) without overly broad `*` vhosts.
- **`PRYSM_ALLOW_UNVERIFIED_BINARIES=1`** — skips GPG verification for binaries installed by `prysm.sh` in the image. For stricter setups, install `gnupg` in the Prysm image, rebuild, and remove this env var.
- **`--accept-terms-of-use`** — required for non-interactive Prysm. Read [Prysm’s terms](https://github.com/prysmaticlabs/prysm/blob/develop/TERMS_OF_SERVICE.md) before running.

Checkpoint sync is enabled via `--checkpoint-sync-url` for faster beacon initial sync; execution layer still needs time to catch up.

## License

Repository layout and Compose files are yours to license; Prysm and Geth are under their respective upstream licenses.
