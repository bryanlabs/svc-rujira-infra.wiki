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

### 🟡 **Noble (`noble-1`)**

🔎 **Explorer:** [Noble Explorer](https://explore.bryanlabs.net/noble)

* **🌍 API Endpoints**

  * HTTP: [http://noble-api.bryanlabs.net/](http://noble-api.bryanlabs.net/)
  * HTTPS: [https://noble-api.bryanlabs.net/](https://noble-api.bryanlabs.net/)
* **⚙️ RPC Endpoints**

  * HTTP: [http://noble-rpc.bryanlabs.net/](http://noble-rpc.bryanlabs.net/)
  * HTTPS: [https://noble-rpc.bryanlabs.net/](https://noble-rpc.bryanlabs.net/)
* **🛠 gRPC Endpoints**

  ```bash
  grpcurl -plaintext noble-grpc.bryanlabs.net:80 list
  grpcurl noble-grpc.bryanlabs.net:443 list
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


| HEIGHT   | VERSION | GENESIS_URL                                                                                     | GENESIS_SHA256                                                          |
|----------|---------|--------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| 168500   | 3.6.0   | [Genesis](https://bryanlabs-public.s3.amazonaws.com/thornode/genesis/genesis-2025-05-14.json)   | 81a10ccb249da5391428c0cc24f27e815abee2ebb7d66edf510b2a554097785d       |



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

