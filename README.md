<div align="center">

<img src="./assets/banner.svg" alt="Matrix-Vector Multiplication over gRPC & GPU.js Banner" width="100%" />

<br/><br/>

<p>
  <img src="https://img.shields.io/badge/Node.js-JavaScript-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/RPC-gRPC_%2F_Protobuf-38bdf8?style=for-the-badge" alt="gRPC / Protobuf" />
  <img src="https://img.shields.io/badge/Compute-GPU.js-34d399?style=for-the-badge" alt="GPU.js" />
  <img src="https://img.shields.io/badge/Status-Archived_R%26D_(2021)-64748b?style=for-the-badge" alt="Archived" />
</p>

</div>

---

> **Archived R&D Prototype (2021):** A distributed computing experiment combining **gRPC / Protocol Buffers** row-batching with **GPU.js** server-side acceleration for matrix-vector multiplication in Node.js. Preserved as a read-only archive.

## Overview

Instead of transmitting an entire matrix in a single monolithic payload, the client partitions matrix rows into **groups of 2**, packages each batch alongside the target vector into a Protobuf message, and dispatches it over gRPC. The server executes the dot-product computation via `GPU.js` and logs the resulting values to stdout.

### Observed Performance Crossover

Benchmarking revealed a clear threshold at **>350 × 350 matrix dimensions**:

- **Below 350 × 350:** gRPC serialization and GPU kernel/memory overhead dominate execution time.
- **Above 350 × 350:** Parallel GPU kernel execution overtakes sequential JS compute.

## Architecture Flow

```mermaid
flowchart LR
  D[data.js: Matrix & Vector Input] --> C[client.js: Chunk Rows into Pairs]
  C -->|Protobuf Message: 2 Rows + Vector| P[(gRPC / .proto Contract)]
  P --> S[server.js: RPC Handler]
  S --> G[GPU.js Parallel Kernel]
  G --> O[Server Console Output]
```

## Project Structure

```text
matrix-vector-mult-with-gRPC-on-NodeJS/
├── proto/         # Protocol Buffers service & message schemas
├── data.js        # Input matrix and vector generators/fixtures
├── client.js      # Splits matrix rows into pairs and invokes gRPC calls
├── server.js      # gRPC server executing GPU.js multiplication kernels
└── package.json   # Dependencies (gRPC, GPU.js)
```

## Running Locally

> **Note:** Built with 2021-era `gpu.js` / native gRPC bindings; running locally requires a compatible legacy Node.js LTS version and local native build tools (`node-gyp`).

```bash
git clone [https://github.com/volosmith/matrix-vector-mult-with-gRPC-on-NodeJS.git](https://github.com/volosmith/matrix-vector-mult-with-gRPC-on-NodeJS.git)
cd matrix-vector-mult-with-gRPC-on-NodeJS
npm install

# Terminal 1 — start gRPC compute server
node server.js

# Terminal 2 — dispatch batched matrix rows
node client.js
```

---

<div align="center">
  <sub>Archived distributed-compute prototype (2021) by <a href="https://github.com/volosmith">Ivan Volos</a>.</sub>
</div>
