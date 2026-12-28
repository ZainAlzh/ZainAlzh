# Hi, I'm Zain.

I studied finance at The Ohio State University's Fisher College of Business and I'm the founder of [Cohorra](https://cohorra.com). I spend most of my time building neural market models, running local GPU and RDMA clusters, and shipping minimal-dependency Rust and TypeScript software tested against real hardware and live markets.

I work solo, so most of my output comes from careful system boundaries, running parallel coding and research agents on my own hardware, and holding every piece of work to checks that are hard to fool: a compiler, a differential fuzzer, a simple baseline model, or a live public scorecard.

You can find my personal site at [zainalzh.github.io](https://zainalzh.github.io), Cohorra at [cohorra.com](https://cohorra.com) ([github.com/Cohorra](https://github.com/Cohorra), [@Cohorra](https://x.com/Cohorra)), X at [@zain_alzh](https://x.com/zain_alzh), or reach me at `zain@cohorra.com`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/systems-stack-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/systems-stack-light.png">
  <img alt="Full-stack AI systems infrastructure and minimal-dependency systems architecture map across ZainAlzh and Cohorra repositories" src="assets/systems-stack-dark.png">
</picture>

## At a glance (11 personal + 3 Cohorra OSS)

| Repository | Stack | Headline receipt | License |
|---|---|---|---|
| **[`ZainAlzh/blackwell-tp3-vllm`](https://github.com/ZainAlzh/blackwell-tp3-vllm)** | Python · Triton · Shell | `0.096 s` TTFT, `13`-trial A/B ladder (`342.5` tok/s on MTP-5 count probe) on 3x RTX PRO 6000 (`sm_120`, TP=3) | Apache-2.0 |
| **[`ZainAlzh/ulysses-dit-dist`](https://github.com/ZainAlzh/ulysses-dit-dist)** | PyTorch · Distributed | DeepSpeed Ulysses SP + switchless 2x2 ring CFG+SP + INT8 prefix KV (`<1e-5`, `12` tests: `6` Gloo + `6` unit) | Apache-2.0 / GPL-3.0 |
| **[`ZainAlzh/spark-clock-control`](https://github.com/ZainAlzh/spark-clock-control)** | Python ctypes NVML · Bash | `0`-spawn 2 Hz NVML 6-rung GPU / 4-rung CPU governor + Grace X925 IRQ isolation (`74` invariants) | MIT / Apache-2.0 |
| **[`ZainAlzh/spark-router`](https://github.com/ZainAlzh/spark-router)** | Python stdlib HTTP/1.1 | `0`-dep cluster router: `0`-drop SSE cold swap, interactive-first slots, tool guard (`44` pytest) | MIT / Apache-2.0 |
| **[`ZainAlzh/viz`](https://github.com/ZainAlzh/viz)** | Rust 2024 | Headless multi-agent control plane (`6.4k` src LOC, SQLite WAL CAS, OS process trees, `39` tests) | MIT / Apache-2.0 |
| **[`ZainAlzh/local-code-grounding`](https://github.com/ZainAlzh/local-code-grounding)** | Python · Tree-sitter · MCP | Hybrid AST + FTS5 + Qdrant + reranker, `flock` atomic generations (`8` REST, `5` MCP, `20` tests + offline CI smoke) | MIT / Apache-2.0 |
| **[`ZainAlzh/local-llm-workers-mcp`](https://github.com/ZainAlzh/local-llm-workers-mcp)** | Python stdlib MCP | `0`-dep stdio MCP subagent sandbox: `audit` vs scoped `code`, warm KV followups, `RulePolicy` (`11` tests) | MIT / Apache-2.0 |
| **[`ZainAlzh/barehttp`](https://github.com/ZainAlzh/barehttp)** | Rust 2024 (`0 unsafe`) | `7` direct deps, `94.9k req/s` HTTP/1.1, `630.1 MiB/s` DEFLATE, `>5,000` differential fuzz checks | MIT / Apache-2.0 |
| **[`ZainAlzh/market-world-bench`](https://github.com/ZainAlzh/market-world-bench)** | Python | Forward-only eval across `58` Hyperliquid perps, `7` horizons, `240 s` commit gate, `64` tests | MIT |
| **[`ZainAlzh/glchart`](https://github.com/ZainAlzh/glchart)** | TypeScript · WebGL2 | `0` runtime deps, SDF + `1,024`-path `R32F` Monte Carlo FBO, [live demo](https://zainalzh.github.io/glchart/) | MIT / Apache-2.0 |
| **[`ZainAlzh/securechat`](https://github.com/ZainAlzh/securechat)** | TypeScript · Python · nftables | Tailscale E2EE blind relay, Ed25519 verify-before-serve, `nftables` deny-all, `581` CI tests + `6` E2E | MIT / Apache-2.0 |
| **[`Cohorra/cohorra-ds41-fast`](https://github.com/Cohorra/cohorra-ds41-fast)** | CUDA (`sm_121a`) · C++17 · Rust | `#1` lossless (`0-ULP`, `91.0` SparkIndex) TP=4 DeepSeek-V4.1-Flash on 4x GB10 (`151.6` code / `316.2` C8 tok/s) | MIT / Apache-2.0 |
| **[`Cohorra/dgx-spark-networking`](https://github.com/Cohorra/dgx-spark-networking)** | C (`ibverbs`/`mlx5`) · Python | Fork of `christopherowen` v0.9.4 (`16.9 us` baseline): `+1.3k` LOC lockless `ibv_td`, ARM64 `dmb oshld`, Hop-1 SQ drain, ASan/UBSan sim | Apache-2.0 |
| **[`Cohorra/cohorra-mcp`](https://github.com/Cohorra/cohorra-mcp)** | Node ESM | `0` runtime deps, `20` Cohorra Core & Hyperliquid MCP tools, free live sandbox, `65` tests | MIT |

---

## What I'm building at Cohorra

Cohorra started as a U.S. stock-index futures research lab. We spent months wrapping strict chronological out-of-sample tests and hash-chained audit logs around every idea, and when an edge didn't hold up out of sample, we recorded it honestly and moved on instead of torturing a backtest.

In mid-2026 we moved to markets that never close and keep open positions in the open (Hyperliquid and HIP-3 equities, indices, commodities, and FX). Instead of guessing where leverage sits from trade tape, we run our own node and read positions straight from the chain.

What's live today:

- **[Cohorra Core](https://cohorra.com/core):** A neural market model trained jointly across 222 markets to capture how volatility and cross-asset shocks propagate. It is read-only and non-custodial. It never predicts price direction and never touches keys or funds.
- **[cohorra.com/scorecard](https://cohorra.com/scorecard):** Every live model is graded in public against the simplest baseline that could replace it. A forecast band drawn wide enough never misses and is useless to anyone. When a series slips, we pause it or fall back to the simple baseline and leave the miss on the record.
- **[Cohorra Desk](https://app.cohorra.com)** and **[`@cohorra/mcp`](https://github.com/Cohorra/cohorra-mcp):** A Web and native macOS workstation (with custom WebGL2 charts) alongside a zero-dependency Node ESM MCP server, CLI, and client SDK with 20 tools and a free live sandbox.

---

## How I ended up in CUDA kernels, RoCEv2, and raw Rust HTTP

None of the infrastructure repos here started as side projects. Every one of them came out of a bottleneck I ran into while building Cohorra.

### 1. Local GPU inference, thermal governors, and distributed collectives

Running coding and research agents 24/7 against cloud APIs gets expensive fast, and rate limits stall long runs. Local inference fixes the ceiling, except silently quantized models break structured tool calls and quantitative code in subtle ways, and raw multi-GPU clusters hit thermal, networking, and scheduling bottlenecks immediately.

On the desk I put together a heterogeneous 4x NVIDIA GB10 cluster (two NVIDIA DGX Spark FE units, an ASUS Ascent GX10, and an Acer Veriton GN100, 512 GB unified memory total) in a switchless 200 Gb/s ConnectX-7 RoCEv2 loop. Standing on open-source foundations from `knapcio/ds41-fast`, `christopherowen/dgx-spark-networking`, `MiaAI-Lab`, `ALDRISE`, and the SparkModelBench community, we pushed strictly lossless (`0-ULP`, unmodified weights, `1M` native context, `6/6` native capabilities) DeepSeek-V4.1-Flash TP=4 serving to **#1 lossless (`as_shipped`, 91.0 SparkIndex)** on SparkModelBench Protocol 5 ([Enntity/sparkmodelbench#236](https://github.com/Enntity/sparkmodelbench/pull/236)): 12/12 RigMark Quality tasks, 24/24 two-hop needles up to 128K context, 151.6 tok/s on code, 202.2 tok/s on structured output, and 316.2 tok/s aggregate at concurrency 8.

- **[`ZainAlzh/blackwell-tp3-vllm`](https://github.com/ZainAlzh/blackwell-tp3-vllm)** (Apache-2.0): Sanitized launcher, 14 `sm_120` and TP=3 vLLM overlays (non-mutating `64->66` head and `2048->2112` MoE padding, `TRITON_MLA_SPARSE`, Marlin + MTP-5), full 13-trial A/B ladder including dead ends, probe harness, charts, and 17 CPU verification tests on 3x RTX PRO 6000 (**0.096 s TTFT**, 342.5 tok/s on the MTP-5 count probe, 5-problem sanity check).
- **[`ZainAlzh/ulysses-dit-dist`](https://github.com/ZainAlzh/ulysses-dit-dist)** (Apache-2.0 core / GPL-3.0 `comfyui/`): Pure-PyTorch DeepSpeed Ulysses sequence parallelism (fused QKV All-to-All, masked padding for arbitrary `N`, 3D/4D/5D `UlyssesDiTAttention`), per-rank pinned/INT8 `LocalHeadPrefixCache`, and 1-hop switchless 2x2 ring CFG+SP collectives (`DistributedCFGExecutor`), verified by 12 pytest tests (6 multi-process CPU Gloo + 6 unit, `<1e-5` max abs err).
- **[`ZainAlzh/spark-clock-control`](https://github.com/ZainAlzh/spark-clock-control)** (MIT / Apache-2.0): Zero-dependency, zero-spawn 2 Hz `ctypes` `libnvidia-ml` thermal and `dI/dt` governor (decoupled 6-rung GPU and 4-rung CPU ladders, feedforward ACPI fan floor, 60 s `fdatasync` CSV, 74 self-test invariants) paired with stock-sysfs Grace ARMv9 X925 cpuidle and ConnectX-7/NVIDIA IRQ isolation.
- **[`ZainAlzh/spark-router`](https://github.com/ZainAlzh/spark-router)** (MIT / Apache-2.0): Zero-dependency Python stdlib HTTP/1.1 cluster router for sharing mutually-exclusive multi-GPU engines across interactive sessions, background swarms, and training locks: zero-drop SSE keepalive cold swaps, interactive-first slot scheduling with `MSG_PEEK` dead-client eviction, single-tool turn validation, Turn-1 adaptive effort routing, and fail-closed `cluster_guard.sh` preflight (`44` pytest + `52` subtests).
- **[`Cohorra/cohorra-ds41-fast`](https://github.com/Cohorra/cohorra-ds41-fast)** (MIT / Apache-2.0): CUDA (`sm_121a`), C++17, and Rust TP=4 lossless serving stack (`#1` lossless, `91.0` SparkIndex).
- **[`Cohorra/dgx-spark-networking`](https://github.com/Cohorra/dgx-spark-networking)** (Apache-2.0): Fork of `christopherowen/dgx-spark-networking` v0.9.4 (`16.9 us` 10 KiB baseline) adding `+1.3k` LOC of C (`libibverbs`/`mlx5`): lockless `ibv_td` thread domains into the 4-node relay mesh, ARM64 outer-shareable memory barriers (`dmb osh`/`dmb oshld`), 128 B aligned Peterson-ordered wakeups, Hop-1 SQ draining, and an ASan/UBSan offline RDMA state-machine simulator.

### 2. Multi-agent engineering infrastructure

Running parallel coding agents on the same repository creates immediate failure modes: overlapping edits on the same files, orphaned subprocesses still mutating disk after a cancellation, unrestricted shell calls from local models, and retrieval layers feeding stale or fabricated file paths into prompts.

- **[`ZainAlzh/viz`](https://github.com/ZainAlzh/viz)** (MIT / Apache-2.0): Headless Rust 2024 control plane (`viz-core`, `vizd`, `viz-cli`, 6,385 src LOC / 39 tests) with a single-writer SQLite WAL CAS state machine, OS process supervision (Windows kill-on-close Job Objects, Linux `PR_SET_PDEATHSIG`, Unix process-group `SIGTERM`/`SIGKILL` escalation), isolated git worktrees from private dirty snapshots, lexically normalized write-claim leases, JSON Schema golden wire tests, and a per-turn bearer-tokenized MCP server (`viz_status`, `viz_claim`, `viz_post`).
- **[`ZainAlzh/local-code-grounding`](https://github.com/ZainAlzh/local-code-grounding)** (MIT / Apache-2.0): Self-hosted hybrid repository retrieval and structural code graph service (`4,601` src LOC / `20` pytest tests) pairing Tree-sitter AST definitions/imports/calls, SQLite FTS5 BM25, Qdrant dense embeddings, and cross-encoder reranking behind fail-closed `flock`-locked atomic generation builds and rollbacks (`8` FastAPI routes incl. `/v1/impact`, `5` FastMCP tools, plus an 11-query offline synthetic CI smoke suite).
- **[`ZainAlzh/local-llm-workers-mcp`](https://github.com/ZainAlzh/local-llm-workers-mcp)** (MIT / Apache-2.0): Zero-dependency Python stdio JSON-RPC 2.0 MCP server dispatching bounded parallel read-only `audit` workers and branch-isolated, allowlisted `code` workers onto any OpenAI-compatible local server, with pluggable `RulePolicy` / `PolicyHook`, symlink `.resolve()` containment, `shell=False` verification, and warm KV-cache `worker_followup` turns (`11` pytest).

### 3. Minimal-dependency Rust transport and forward-only ML evaluation

While preparing Cohorra Desk for public release, generating the third-party license screen turned up roughly 400 linked Rust crates, nearly half pulled in just to speak HTTP/1.1, SSE, WebSockets, and gzip. Separately, evaluating probabilistic market models on backtests leaks in quiet ways that are hard to audit after the fact.

- **[`ZainAlzh/barehttp`](https://github.com/ZainAlzh/barehttp)** (MIT / Apache-2.0): Replaces `hyper`, `reqwest`, `tungstenite`, `flate2`, `url`, and `http` with 5,397 src LOC (+2,054 inline test LOC) of `#![forbid(unsafe_code)]` Rust on 7 direct dependencies (`tokio`, `rustls`, `tokio-rustls`, `aws-lc-rs`, `rustls-platform-verifier`, `serde`, `serde_json`). Handles TLS 1.3 post-handshake `NewSessionTicket` / `KeyUpdate` pooling, strict gzip-bomb wire and inflated caps, and pure-Rust DEFLATE/gzip (`630.1 MiB/s` dynamic Huffman, `94.9k req/s` HTTP/1.1 keep-alive loopback) verified against Python `zlib` and `>5,000` differential fuzz checks.
- **[`ZainAlzh/market-world-bench`](https://github.com/ZainAlzh/market-world-bench)** (MIT): Live, forward-only probabilistic forecasting benchmark across 58 round-the-clock Hyperliquid perpetuals and 7 horizons (`5m` to `24h`). Uses first-write-immutable SQLite WAL bar storage, a hash-chained append-only ledger locked with `flock`, strict 4-minute posting deadlines before the 5-minute horizon closes, SHA-256 weight-pinned open-weight rivals, frozen `har-x` Student-t copula baselines, and strictly proper CRPS + cross-market variogram scoring (`64` pytest tests).

### 4. GPU charting, zero-trust security, and zero-dependency MCP

- **[`ZainAlzh/glchart`](https://github.com/ZainAlzh/glchart)** (MIT / Apache-2.0): Zero-dependency TypeScript + WebGL2 charting and 1,024-path `R32F` GPU Monte Carlo fan engine extracted from Cohorra Desk, with automatic Canvas2D fallback, 11 pure technical indicators, a 12-tool interactive annotation engine, and a live browser demo ([zainalzh.github.io/glchart](https://zainalzh.github.io/glchart/)).
- **[`ZainAlzh/securechat`](https://github.com/ZainAlzh/securechat)** (MIT / Apache-2.0): Self-hosted, end-to-end encrypted direct messenger (`14.7k` src / `14.1k` test LOC) over Tailscale CGNAT identity, libsodium (`X25519` + `Ed25519` + `XChaCha20-Poly1305` + `Argon2id`), BLAKE2b hash-chained history, ciphertext-only FastAPI blind relay, Ed25519 verify-before-serve immutable asset buffers, `nftables` UID-972 default-deny egress fence, and 581 automated CI tests + 6 Playwright E2E specs.
- **[`Cohorra/cohorra-mcp`](https://github.com/Cohorra/cohorra-mcp)** (MIT): Zero-dependency Node.js ESM MCP server, CLI, and client SDK exposing Cohorra Core and 20 Hyperliquid microstructure and execution tools with strict URL/byte guards and a free live sandbox.

---

## Say hi

If you're hacking on Blackwell or DGX Spark / GB10 inference, switchless RoCEv2 networking, minimal-dependency Rust transport code, multi-agent engineering infrastructure, or trading and risk tooling on Hyperliquid, reach out.

- Site: [zainalzh.github.io](https://zainalzh.github.io)
- Email: `zain@cohorra.com`
- X: [@zain_alzh](https://x.com/zain_alzh) · [@Cohorra](https://x.com/Cohorra)
- Company: [cohorra.com](https://cohorra.com) · [github.com/Cohorra](https://github.com/Cohorra)
