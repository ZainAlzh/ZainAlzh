# Zain

AI systems infrastructure & generalist systems engineer. Founder at **[Cohorra](https://cohorra.com)**.

I build low-latency local LLM inference & RDMA networking stacks, neural market models, and minimal-dependency Rust/TypeScript systems held to strict mechanical verification.

[cohorra.com](https://cohorra.com) · [Cohorra on GitHub](https://github.com/Cohorra) · [X (@zain_alzh)](https://x.com/zain_alzh) · `zain@cohorra.com`

---

### Personal Systems & AI-Infra Open Source

| Repository | Stack | Highlights |
| :--- | :--- | :--- |
| **[`barehttp`](https://github.com/ZainAlzh/barehttp)** | Rust (`#![forbid(unsafe_code)]`) | Zero-`hyper`, zero-`tungstenite`, zero-`flate2` async HTTP/1.1 keep-alive client, SSE, RFC 6455 WebSocket client & server, pure-Rust RFC 1951/1952 DEFLATE/gzip with bomb caps, TLS 1.3-safe pooling, and WHATWG URL parser over `tokio` + `rustls` + `aws-lc-rs`. |

---

### Open-Source Infrastructure at [Cohorra](https://github.com/Cohorra)

| Repository | Stack | Highlights |
| :--- | :--- | :--- |
| **[`Cohorra/cohorra-ds41-fast`](https://github.com/Cohorra/cohorra-ds41-fast)** | CUDA (`sm_121a`) · C++17 · Rust | Strictly lossless (`0-ULP`, `TVD=0.0`, `BINV=1`) TP=4 inference engine for DeepSeek-V4.1-Flash-1214 on 4× NVIDIA DGX Spark (MIT fork of `knapcio/ds41-fast`) — 1M native context, 6/6 native capabilities, `#1` lossless (`as_shipped`) on SparkModelBench Protocol 5. |
| **[`Cohorra/dgx-spark-networking`](https://github.com/Cohorra/dgx-spark-networking)** | C (`libibverbs`/`mlx5`) · Python | Switchless 200 Gb/s ConnectX-7 RoCEv2 collectives for 4× DGX Spark TP=4 inference (Apache-2.0 fork of `christopherowen/dgx-spark-networking`) — lockless thread domains (`ibv_td`), `CQ_EX`/`QP_EX`, ARM64 `dmb osh` barriers, and ASan/UBSan offline RDMA simulator. |
| **[`Cohorra/cohorra-mcp`](https://github.com/Cohorra/cohorra-mcp)** | Node.js ESM (0 deps) | Zero-dependency MCP server, CLI, and ESM client SDK for **[Cohorra Core](https://cohorra.com/core)** (222-market neural market model) and Hyperliquid microstructure & execution tools. |
