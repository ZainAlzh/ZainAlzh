# Hi, I'm Zain.

My background is in finance, and I'm the founder of [Cohorra](https://cohorra.com). I spend most of my time building market infrastructure, neural market models, and the local GPU, RDMA networking, and Rust systems that run underneath them.

I'm a solo founder, so a lot of how I work comes down to architecting systems carefully, running large fleets of coding and research agents on my own hardware, and testing every piece of output against something hard to fool: a compiler, a differential fuzzer, a baseline model, or a live public scorecard.

You can find me at [cohorra.com](https://cohorra.com), on X at [@zain_alzh](https://x.com/zain_alzh), under the company org at [github.com/Cohorra](https://github.com/Cohorra), or by email at `zain@cohorra.com`.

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

### 1. The desk-side 4x GB10 cluster and lossless local inference

Running coding and research agents 24/7 against cloud APIs gets expensive fast, and rate limits stall long runs. The obvious move is local inference, except silently quantized models break structured tool calls and quantitative code in subtle ways that waste hours to debug.

So I put together a heterogeneous 4x NVIDIA GB10 cluster on my desk (two NVIDIA DGX Spark FE units, an ASUS Ascent GX10, and an Acer Veriton GN100, 512 GB of unified memory total), cabled directly in a switchless 200 Gb/s ConnectX-7 RoCEv2 loop with eight external cooling fans and a custom NVML thermal governor to keep clocks steady under sustained load.

Standing on great open-source foundations from `knapcio/ds41-fast`, `christopherowen/dgx-spark-networking`, `MiaAI-Lab`, `ALDRISE`, and the SparkModelBench community, we pushed strictly lossless (`0-ULP`, unmodified weights, `1M` native context, `6/6` native capabilities) DeepSeek-V4.1-Flash TP=4 serving to **#1 lossless (`as_shipped`, 91.0 SparkIndex)** and #2 overall on SparkModelBench Protocol 5 ([Enntity/sparkmodelbench#236](https://github.com/Enntity/sparkmodelbench/pull/236)): 12/12 RigMark Quality tasks, 24/24 two-hop needles up to 128K context, 151.6 tok/s on code, 202.2 tok/s on structured output, and 316.2 tok/s aggregate at concurrency 8.

- **[`Cohorra/cohorra-ds41-fast`](https://github.com/Cohorra/cohorra-ds41-fast)** (MIT fork of `knapcio/ds41-fast`): CUDA (`sm_121a`), C++17, and Rust. Adds single-fence decode AllReduce, a 5-slot Direct-MR RoCE ring, draft-only speculative accelerators verified 100% by the unmodified target model (vocab-pruned MXFP4 draft head, FlashMLA Tensor-Core draft attention, wide PLD up to 15 tokens, zero-VRAM template drafter), TinyLFU Engram cache admission, and a thinking-budget reserve guard so long reasoning traces don't eat the whole output budget.
- **[`Cohorra/dgx-spark-networking`](https://github.com/Cohorra/dgx-spark-networking)** (Apache-2.0 fork of `christopherowen/dgx-spark-networking`): C (`libibverbs`/`mlx5`) and Python. Extends lockless ConnectX-7 thread domains (`ibv_td`) and `CQ_EX`/`QP_EX` into the 4-node relay mesh, fixes ARM64 outer-shareable memory barriers (`dmb osh` / `dmb oshld`), adds 128 B cache-line-aligned Peterson-ordered wakeups and periodic Hop-1 CQ draining (fixing `ENOMEM` stalls past 64 MiB/rail), and tests the whole state machine in an ASan/UBSan offline RDMA simulator.

### 2. Ripping ~400 crates out of a desktop client

While preparing Cohorra Desk for public release, generating the in-app third-party license screen turned up roughly 400 linked Rust crates. A huge share of that tree was pulled in just to speak HTTP/1.1, SSE, WebSockets, and gzip.

- **[`ZainAlzh/barehttp`](https://github.com/ZainAlzh/barehttp)** (MIT / Apache-2.0): Replaces `hyper`, `reqwest`, `tungstenite`, `flate2`, `url`, and `http` with ~7.4k lines of `#![forbid(unsafe_code)]` Rust on 7 direct dependencies (`tokio`, `rustls`, `tokio-rustls`, `aws-lc-rs`, `rustls-platform-verifier`, `serde`, `serde_json`). Hardened by real transport bugs we hit in production: TLS 1.3 post-handshake `NewSessionTicket` / `KeyUpdate` pooling without breaking `close_notify` eviction before `POST`s, strict wire and inflated caps against gzip bombs, and a pure-Rust DEFLATE/gzip decoder (~630 MiB/s dynamic Huffman, ~94.9k req/s HTTP/1.1 keep-alive loopback) verified against Python `zlib` vectors and 5,000+ differential fuzz checks.

### 3. Coordinating concurrent coding agents and honest live benchmarks

Running parallel coding agents on the same repository creates three immediate failure modes: overlapping edits on the same files, orphaned subprocesses still mutating disk after a cancellation, and cold child sessions repeating work neighboring agents already finished. Separately, evaluating probabilistic market models on backtests leaks in subtle ways that are hard to audit after the fact.

- **[`ZainAlzh/viz`](https://github.com/ZainAlzh/viz)** (MIT / Apache-2.0): A headless Rust 2024 control plane (`viz-core`, `vizd`, `viz-cli`) with a single-writer SQLite WAL state machine, OS process supervision (Windows kill-on-close Job Objects, Linux `PR_SET_PDEATHSIG`, Unix process-group `SIGTERM`/`SIGKILL` escalation), isolated git worktree creation from private dirty snapshots, lexically normalized write-claim leases, JSON Schema golden wire tests, and a per-turn bearer-tokenized MCP server (`viz_status`, `viz_claim`, `viz_post`).
- **[`ZainAlzh/market-world-bench`](https://github.com/ZainAlzh/market-world-bench)** (MIT): A live, forward-only probabilistic forecasting benchmark across 58 round-the-clock Hyperliquid perpetuals (29 crypto, 24 equities and indices, 5 commodities). Uses first-write-immutable SQLite WAL bar storage, a hash-chained append-only ledger locked with `flock`, strict 4-minute posting deadlines before the 5-minute horizon closes, SHA-256 weight-pinned open-weight rivals (`Chronos-3`, `Timestral-209M`, `TiRex-2`), frozen `har-x` / `har-x-clock` Student-t copula baselines, and strictly proper CRPS + cross-market variogram scoring.

### 4. GPU charting, E2E security, and shipping Cohorra Core without bloat

- **[`ZainAlzh/glchart`](https://github.com/ZainAlzh/glchart)** (MIT / Apache-2.0): Zero-dependency TypeScript + WebGL2 charting and GPU Monte Carlo fan engine extracted from Cohorra Desk, with an automatic Canvas2D fallback, 12 pure technical indicators, an interactive annotation engine, and a live browser demo ([zainalzh.github.io/glchart](https://zainalzh.github.io/glchart/)). Batches instanced SDF geometry, quantile bands, and procedural `gl_VertexID` 1,024-path `R32F` trajectory textures into an LRU-cached offscreen FBO so hover-highlighted path subsets and zoom springs render with zero re-bakes.
- **[`ZainAlzh/securechat`](https://github.com/ZainAlzh/securechat)** (MIT / Apache-2.0): Self-hosted, end-to-end encrypted direct messenger over Tailscale identity, libsodium (`X25519` + `Ed25519` + `XChaCha20-Poly1305` + `Argon2id`), BLAKE2b hash-chained message history, a ciphertext-only Python/FastAPI blind relay, Ed25519 verify-before-serve static asset delivery, an `nftables` default-deny egress fence, and 581 automated server and client tests.
- **[`Cohorra/cohorra-mcp`](https://github.com/Cohorra/cohorra-mcp)** (MIT): A zero-dependency Node.js ESM MCP server, CLI, and client SDK exposing Cohorra Core and 20 Hyperliquid microstructure and execution tools, complete with strict URL/byte guards, response sanitization, and a free live sandbox.

---

## What I'm cleaning up to open-source next

Two more pieces of AI systems infrastructure are in the queue:

- **Blackwell `sm_120` TP=3 vLLM field report & overlays (`blackwell-tp3-vllm`, Python + Triton):** Making tensor-parallel 3 legal for `GLM-5.3-Flash-NVFP4` across 3x RTX PRO 6000 (96 GB) via non-divisible head/MoE padding (`64->66` / `2048->2112`), `TRITON_MLA_SPARSE`, and Marlin + MTP-5 (342.5 tok/s verified with full A/B ladder and charts).
- **Hybrid code retrieval & structural graph service (`local-code-grounding`, Python):** Self-hosted repository retrieval combining Tree-sitter AST symbol/reference graphs, Qdrant dense embeddings, SQLite FTS5 lexical search, cross-encoder reranking, and fail-closed atomic generation builds and rollbacks over MCP.

---

## Say hi

If you're hacking on DGX Spark / GB10 inference, switchless RoCEv2 networking, minimal-dependency Rust transport code, multi-agent engineering infrastructure, or trading and risk tooling on Hyperliquid, reach out.

- Email: `zain@cohorra.com`
- X: [@zain_alzh](https://x.com/zain_alzh)
- Company: [cohorra.com](https://cohorra.com) / [github.com/Cohorra](https://github.com/Cohorra)
