# Hi, I'm Zain.

I studied finance at The Ohio State University's Fisher College of Business and I'm the founder of [Cohorra](https://cohorra.com). I spend most of my time building neural market models, running local GPU and RDMA clusters, and shipping minimal-dependency Rust and TypeScript software tested against real hardware and live markets.

I work solo, so most of my output comes from careful system boundaries, running parallel coding and research agents on my own hardware, and holding every piece of work to checks that are hard to fool: a compiler, a differential fuzzer, a simple baseline model, or a live public scorecard.

You can find my personal site and technical notes at [zainalzh.github.io](https://zainalzh.github.io), Cohorra at [cohorra.com](https://cohorra.com) ([github.com/Cohorra](https://github.com/Cohorra), [@Cohorra](https://x.com/Cohorra)), X at [@zain_alzh](https://x.com/zain_alzh), or reach me at `zain@cohorra.com`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/systems-stack-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/systems-stack-light.png">
  <img alt="Full-stack AI systems infrastructure and minimal-dependency systems architecture map across ZainAlzh and Cohorra repositories" src="assets/systems-stack-dark.png">
</picture>

## Flagships

| Repository | Stack | Headline receipt | License |
|---|---|---|---|
| **[`Cohorra/cohorra-ds41-fast`](https://github.com/Cohorra/cohorra-ds41-fast)** | CUDA (`sm_121a`) · C++17 · Rust | `#1` lossless (`0-ULP`, `91.0339` SparkIndex, audited [PR #236](https://github.com/Enntity/sparkmodelbench/pull/236)) TP=4 DeepSeek-V4.1-Flash (`151.6` code / `316.2` C8 tok/s) | MIT / Apache-2.0 |
| **[`Cohorra/dgx-spark-networking`](https://github.com/Cohorra/dgx-spark-networking)** | C (`ibverbs`/`mlx5`) · Python | Fork of `christopherowen` v0.9.4 (`16.9 us` baseline): `+1.3k` LOC lockless `ibv_td`, ARM64 `dmb oshld`, Hop-1 SQ drain, ASan/UBSan sim | Apache-2.0 |
| **[`ZainAlzh/barehttp`](https://github.com/ZainAlzh/barehttp)** | Rust 2024 (`0 unsafe`) | `7` direct deps, `94.9k req/s` HTTP/1.1, `630.1 MiB/s` DEFLATE, `42` tests + `6` `cargo-fuzz` targets | MIT / Apache-2.0 |
| **[`ZainAlzh/viz`](https://github.com/ZainAlzh/viz)** | Rust 2024 | Headless multi-agent control plane (`6.4k` src LOC, SQLite WAL CAS, OS process trees, worktrees, `39` tests) | MIT / Apache-2.0 |
| **[`ZainAlzh/glchart`](https://github.com/ZainAlzh/glchart)** | TypeScript · WebGL2 | `0` runtime deps, SDF + `1,024`-path `R32F` Monte Carlo FBO, [`@cohorra/glchart`](https://www.npmjs.com/package/@cohorra/glchart) on npm, [live demo](https://zainalzh.github.io/glchart/) | MIT / Apache-2.0 |
| **[`ZainAlzh/market-world-bench`](https://github.com/ZainAlzh/market-world-bench)** | Python | Forward-only eval across `58` Hyperliquid perps, `7` horizons, `240 s` commit gate, `flock` hash ledger, `64` tests | MIT |
| **[`ZainAlzh/blackwell-tp3-vllm`](https://github.com/ZainAlzh/blackwell-tp3-vllm)** | Python · Triton · Shell | `0.096 s` TTFT, `13`-trial A/B ladder (`342.5` tok/s MTP-5 count probe), AST-verified `PATCH_SUMMARY.md`, `20` tests | Apache-2.0 |

## Cluster, agent, security & MCP infrastructure

| Repository | Stack | Headline receipt | License |
|---|---|---|---|
| **[`ZainAlzh/ulysses-dit-dist`](https://github.com/ZainAlzh/ulysses-dit-dist)** | PyTorch · Distributed | DeepSpeed Ulysses SP + switchless 2x2 ring CFG+SP + INT8 prefix KV (`0.0` Gloo max err, `12` tests, `bench_ulysses.py`) | Apache-2.0 / GPL-3.0 |
| **[`ZainAlzh/securechat`](https://github.com/ZainAlzh/securechat)** | TypeScript · Python · nftables | Tailscale E2EE blind relay, Ed25519 verify-before-serve, `nftables` default-deny egress, `581` CI tests + `6` E2E | MIT / Apache-2.0 |
| **[`ZainAlzh/local-code-grounding`](https://github.com/ZainAlzh/local-code-grounding)** | Python · Tree-sitter · MCP | AST graph + FTS5 + Qdrant + reranker, `flock` atomic swaps (`32`-query `5.3k`-LOC CPU ablation: `0.667` R@1, `1.00` R@10, `0.74 ms` p95, `23` tests) | MIT / Apache-2.0 |
| **[`ZainAlzh/spark-router`](https://github.com/ZainAlzh/spark-router)** | Python stdlib HTTP/1.1 | `0`-dep modular cluster router: `0`-drop SSE cold swap, interactive-first slots, tool guard (`44` pytest / `52` subtests) | MIT / Apache-2.0 |
| **[`ZainAlzh/spark-clock-control`](https://github.com/ZainAlzh/spark-clock-control)** | Python ctypes NVML · Bash | `0`-spawn 2 Hz NVML 6-rung GPU / 4-rung CPU governor + Grace X925 IRQ isolation (`74` invariants, `11` pytest) | MIT / Apache-2.0 |
| **[`ZainAlzh/local-llm-workers-mcp`](https://github.com/ZainAlzh/local-llm-workers-mcp)** | Python stdlib MCP | `0`-dep stdio MCP subagent sandbox: `audit` vs scoped `code`, warm KV followups, `RulePolicy` (`31` pytest / `28` subtests) | MIT / Apache-2.0 |
| **[`Cohorra/cohorra-mcp`](https://github.com/Cohorra/cohorra-mcp)** | Node ESM | `0` runtime deps, `20` Cohorra Core & Hyperliquid MCP tools, free live sandbox, `65` tests | MIT |

## Technical notes & upstream contributions

- **[ARM64 Outer-Shareable Barriers (`dmb oshld`), Lockless ConnectX-7 Thread Domains, and Single-Sysfence AllReduce on 4x GB10](https://zainalzh.github.io/writing/gb10-roce-arm64-barriers.html)** (PTX ISA Ch. 8 proof, 3 ASan/UBSan RDMA bugs, dead ends, and Protocol 5 receipts)
- **[Collapsing 400 Rust Crates to 7: TLS 1.3 `NewSessionTicket` Pool Traps and 630 MiB/s Pure-Rust DEFLATE](https://zainalzh.github.io/writing/barehttp-tls13-deflate.html)** (3-stage `idle_and_open()` probe, 9-bit Huffman LUT, period-doubling LZ77, Slice-by-8 CRC-32)
- **[Forward-Only Market Evaluation Without Lying to Yourself: 240-Second Commit Gates, `flock` Hash Ledgers, and Student-t CRPS](https://zainalzh.github.io/writing/forward-only-market-eval.html)** (proper scoring math, feed-hole defense, and the 23.1x NY session variance swing)
- **Upstream PRs & audited submissions:**
  - [Enntity/sparkmodelbench#236](https://github.com/Enntity/sparkmodelbench/pull/236) *(merged & audited)*: `#1` lossless (`91.0339` SparkIndex) TP=4 DeepSeek-V4.1-Flash submission on 4x GB10
  - [christopherowen/dgx-spark-networking#18](https://github.com/christopherowen/dgx-spark-networking/pull/18): symmetric ARM64 outer-shareable DMA barriers (`dmb osh` / `dmb oshld`) across `roce_mesh_t` + `pthread_setaffinity_np` return-code fix
  - [vllm-project/vllm#78518](https://github.com/vllm-project/vllm/pull/78518): `VocabParallelEmbedding` `math.lcm(padding_size, tp_size)` fix for non-power-of-2 TP (`TP=3, 5, 6`) + regression tests

---

## What I'm building at Cohorra

Cohorra started as a U.S. stock-index futures research lab. We spent months wrapping strict chronological out-of-sample tests and hash-chained audit logs around every idea, and when an edge didn't hold up out of sample, we recorded it honestly and moved on instead of torturing a backtest.

In mid-2026 we moved to markets that never close and keep open positions in the open (Hyperliquid and HIP-3 equities, indices, commodities, and FX). Instead of guessing where leverage sits from trade tape, we run our own node and read positions straight from the chain.

What's live today:

- **[Cohorra Core](https://cohorra.com/core):** A neural market model trained jointly across 222 markets to capture how volatility and cross-asset shocks propagate. It is read-only and non-custodial. It never predicts price direction and never touches keys or funds.
- **[cohorra.com/scorecard](https://cohorra.com/scorecard):** Every live model is graded in public against the simplest baseline that could replace it. A forecast band drawn wide enough never misses and is useless to anyone. When a series slips, we pause it or fall back to the simple baseline and leave the miss on the record.
- **[Cohorra Desk](https://app.cohorra.com)** and **[`@cohorra/mcp`](https://github.com/Cohorra/cohorra-mcp):** A Web and native macOS workstation (with custom WebGL2 charts) alongside a zero-dependency Node ESM MCP server, CLI, and client SDK with 20 tools and a free live sandbox.

---

## Say hi

If you're hacking on Blackwell or DGX Spark / GB10 inference, switchless RoCEv2 networking, minimal-dependency Rust transport code, multi-agent engineering infrastructure, or trading and risk tooling on Hyperliquid, reach out.

- Site & writing: [zainalzh.github.io](https://zainalzh.github.io)
- Email: `zain@cohorra.com`
- X: [@zain_alzh](https://x.com/zain_alzh) · [@Cohorra](https://x.com/Cohorra)
- Company: [cohorra.com](https://cohorra.com) · [github.com/Cohorra](https://github.com/Cohorra)
