## 🌍 **Mainnet Endpoints**  
Networks currently supported on **Mainnet**:

### 🟣 **THORChain (`thorchain-1`)**  
<!-- 🔎 **Explorer:** [THORChain Explorer](https://explore.bryanlabs.net/thorchain) -->
- **🌍 API Endpoints**  
  - HTTP: [http://thornode-mainnet-api.bryanlabs.net/](http://thornode-mainnet-api.bryanlabs.net/)  
  - HTTPS: [https://thornode-mainnet-api.bryanlabs.net/](https://thornode-mainnet-api.bryanlabs.net/)  
- **⚙️ RPC Endpoints**  
  - HTTP: [http://thornode-mainnet-rpc.bryanlabs.net/](http://thornode-mainnet-rpc.bryanlabs.net/)  
  - HTTPS: [https://thornode-mainnet-rpc.bryanlabs.net/](https://thornode-mainnet-rpc.bryanlabs.net/)  
- **🛠 gRPC Endpoints**  
  ```bash
  grpcurl -plaintext thornode-mainnet-grpc.bryanlabs.net:80 list
  grpcurl thornode-mainnet-grpc.bryanlabs.net:443 list
  ```

### 🔵 **Kujira (`kaiyo-1`)**  
🔎 **Explorer:** [Kujira Explorer](https://explore.bryanlabs.net/kujira)
- **🌍 API Endpoints**  
  - HTTP: [http://kujira-api.bryanlabs.net/](http://kujira-api.bryanlabs.net/)  
  - HTTPS: [https://kujira-api.bryanlabs.net/](https://kujira-api.bryanlabs.net/)  
- **⚙️ RPC Endpoints**  
  - HTTP: [http://kujira-rpc.bryanlabs.net/](http://kujira-rpc.bryanlabs.net/)  
  - HTTPS: [https://kujira-rpc.bryanlabs.net/](https://kujira-rpc.bryanlabs.net/)  
- **🛠 gRPC Endpoints**  
  ```bash
  grpcurl -plaintext kujira-grpc.bryanlabs.net:80 list
  grpcurl kujira-grpc.bryanlabs.net:443 list
  ```

### 🟠 **Osmosis (`osmosis-1`)**  
🔎 **Explorer:** [Osmosis Explorer](https://explore.bryanlabs.net/osmosis)
- **🌍 API Endpoints**  
  - HTTP: [http://osmosis-api.bryanlabs.net/](http://osmosis-api.bryanlabs.net/)  
  - HTTPS: [https://osmosis-api.bryanlabs.net/](https://osmosis-api.bryanlabs.net/)  
- **⚙️ RPC Endpoints**  
  - HTTP: [http://osmosis-rpc.bryanlabs.net/](http://osmosis-rpc.bryanlabs.net/)  
  - HTTPS: [https://osmosis-rpc.bryanlabs.net/](https://osmosis-rpc.bryanlabs.net/)  
- **🛠 gRPC Endpoints**  
  ```bash
  grpcurl -plaintext osmosis-mainnet-grpc.bryanlabs.net:80 list
  grpcurl osmosis-mainnet-grpc.bryanlabs.net:443 list
  ```

### 🔴 **Cosmos Hub (`cosmoshub-4`)**  
- **🌍 API Endpoints**  
  - HTTP: [http://gaia-api.bryanlabs.net/](http://gaia-api.bryanlabs.net/)  
  - HTTPS: [https://gaia-api.bryanlabs.net/](https://gaia-api.bryanlabs.net/)  
- **⚙️ RPC Endpoints**  
  - HTTP: [http://gaia-rpc.bryanlabs.net/](http://gaia-rpc.bryanlabs.net/)  
  - HTTPS: [https://gaia-rpc.bryanlabs.net/](https://gaia-rpc.bryanlabs.net/)  
- **🛠 gRPC Endpoints**  
  ```bash
  grpcurl -plaintext gaia-grpc.bryanlabs.net:80 list
  grpcurl gaia-grpc.bryanlabs.net:443 list
  ```

### 🟢 **Odin (`odin-mainnet-freya`)**  
🔎 **Explorer:** [Odin Explorer](https://explore.bryanlabs.net/odin)
- **🌍 API Endpoints**  
  - HTTP: [http://odin-api.bryanlabs.net/](http://odin-api.bryanlabs.net/)  
  - HTTPS: [https://odin-api.bryanlabs.net/](https://odin-api.bryanlabs.net/)  
- **⚙️ RPC Endpoints**  
  - HTTP: [http://odin-rpc.bryanlabs.net/](http://odin-rpc.bryanlabs.net/)  
  - HTTPS: [https://odin-rpc.bryanlabs.net/](https://odin-rpc.bryanlabs.net/)  
- **🛠 gRPC Endpoints**  
  ```bash
  grpcurl -plaintext odin-mainnet-grpc.bryanlabs.net:80 list
  grpcurl odin-mainnet-grpc.bryanlabs.net:443 list
  ```

---

## 🚀 **Devnet Endpoints**  
Networks currently supported on **Devnet**:

### 🟣 **THORChain Devnet (`dev-1`)**  
🔎 **Explorer:** [THORChain Devnet Explorer](https://explore.bryanlabs.net/thornode)
- **🌍 API Endpoints**  
  - HTTP: [http://thornode-devnet-api.bryanlabs.net/](http://thornode-devnet-api.bryanlabs.net/)  
  - HTTPS: [https://thornode-devnet-api.bryanlabs.net/](https://thornode-devnet-api.bryanlabs.net/)  
- **⚙️ RPC Endpoints**  
  - HTTP: [http://thornode-devnet-rpc.bryanlabs.net/](http://thornode-devnet-rpc.bryanlabs.net/)  
  - HTTPS: [https://thornode-devnet-rpc.bryanlabs.net/](https://thornode-devnet-rpc.bryanlabs.net/)  
- **🛠 gRPC Endpoints**  
  ```bash
  grpcurl -plaintext thornode-devnet-grpc.bryanlabs.net:80 list
  grpcurl thornode-devnet-grpc.bryanlabs.net:443 list
  ```
- **p2p**
  ```bash
  tmp2p v e460cd5595f1611e979f737273cdc70921c8ee56@thornode-devnet-p2p.bryanlabs.net:26656
  ```
- **📸 Snapshots**
  ```bash
  curl https://bryanlabs-9792374.s3.us-west-2.amazonaws.com/genesis-2025-02-14.json
  curl https://bryanlabs-9792374.s3.us-west-2.amazonaws.com/snapshot-2025-02-14.tgz
  ```
- **Node Deployment**


| HEIGHT    | VERSION | GIT_SHA | GENESI_URL | SSNAPSHOT_URL|
| -------- | ------- | ---- | ---- | ---- |
| 1340900  | 3.3.0   | 63e665476 | [Genesis](https://bryanlabs-9792374.s3.us-west-2.amazonaws.com/genesis-2025-02-14.json) | [Snapshot](https://bryanlabs-9792374.s3.us-west-2.amazonaws.com/snapshot-2025-02-14.tgz) |
| 2190000  | 3.4.0   | b24f32e61 | [Genesis](https://bryanlabs-9792374.s3.us-west-2.amazonaws.com/genesis-2190000.json) | [Snapshot](https://bryanlabs-9792374.s3.us-west-2.amazonaws.com/snapshot-2025-04-04.tgz) |

Use the table above for reference

1. Check out the GIT_SHA (from table above)
```bash
git checkout GIT_SHA
```
2. Build the docker image
```bash
BUILDTAG=stagenet make docker-gitlab-build
```
3. Deploy new docker image
4. Stop the node
5. Restore new genesis and snapshot

Download genesis file using GENESIS_URL and replace your current genesis.
Download snapshot file using SNAPSHOT_URL and restore it on your node.

6. Start node

### 🔵 **Kujira Devnet (`kujira-dev-1`)**  
- **🌍 API Endpoints**  
  - HTTP: [http://kujira-dev-api.bryanlabs.net/](http://kujira-dev-api.bryanlabs.net/)  
  - HTTPS: [https://kujira-dev-api.bryanlabs.net/](https://kujira-dev-api.bryanlabs.net/)  
- **⚙️ RPC Endpoints**  
  - HTTP: [http://kujira-dev-rpc.bryanlabs.net/](http://kujira-dev-rpc.bryanlabs.net/)  
  - HTTPS: [https://kujira-dev-rpc.bryanlabs.net/](https://kujira-dev-rpc.bryanlabs.net/)  
- **🛠 gRPC Endpoints**  
  ```bash
  grpcurl -plaintext kujira-dev-grpc.bryanlabs.net:80 list
  grpcurl kujira-dev-grpc.bryanlabs.net:443 list
  ```

