# CaliperDev — Local-First AI DevTools, Quant Research & Privacy Utilities

Pure-stdlib Python & browser-local tools that run offline with zero telemetry, zero external runtime dependencies, and reproducible benchmarks.

- **Official Hub (`180` static pages & browser sandboxes):** https://caliperdev.site
- **Pure-DevTools Catalog (`12-in-1` Suite):** https://caliperdev.site/devtools.html
- **Live Storefront (itch.io):** https://lllooo165.itch.io
- **CN Offline Privacy Tools (`30-in-1` Browser Hub):** https://caliperdev.site/cn-tools/index.html
- **Creator Support / Afdian (爱发电官方主页):** https://afdian.com/a/caliperdev

## Pure-DevTools & Agent Reliability (MIT)

| Repository | Problem Solved | Measured Throughput / Latency | Interactive Sandbox |
|---|---|---|---|
| **[agentshield-mcp](https://github.com/233333hi/agentshield-mcp)** *(TensorBlock MCP Index)* | Pre-execution firewall for OWASP LLM01–LLM10 prompt injection, MCP tool poisoning, and Unicode smuggling | `100%` F1 / `0%` FPR (`132` scenarios) · `0.127 ms` p50 | [Sandbox](https://caliperdev.site/playgrounds/agentshield_live_sandbox.html) |
| **[evalbench-oss](https://github.com/233333hi/evalbench-oss)** | Deterministic LLM CI regression gate with JUnit XML and PR diff output (`$0` LLM-judge spend) | `385,000+` assertions/sec | [Sandbox](https://caliperdev.site/playgrounds/evalbench_live_sandbox.html) |
| **[tokenforge-finops](https://github.com/233333hi/tokenforge-finops)** | Multi-provider LLM token cost analyzer, cache-hit estimator, and CI budget gate | `100k+` log records/sec | [Sandbox](https://caliperdev.site/playgrounds/tokenforge_live_sandbox.html) |
| **[agentops-guard](https://github.com/233333hi/agentops-guard)** | Local JSONL trace auditor for retry loops, tool errors, and runaway token spend | Sub-ms per trace | [Sandbox](https://caliperdev.site/playgrounds/agentops_live_sandbox.html) |
| **[promptdiff-oss](https://github.com/233333hi/promptdiff-oss)** | Deterministic system-prompt regression diff and token-delta linter for CI | Sub-ms per diff | [Sandbox](https://caliperdev.site/playgrounds/promptdiff_live_sandbox.html) |
| **[mcpbench-oss](https://github.com/233333hi/mcpbench-oss)** | Stdio JSON-RPC 2.0 MCP server latency profiler, schema validator, and drift detector | Sub-ms harness overhead | [Sandbox](https://caliperdev.site/playgrounds/mcpbench_live_sandbox.html) |
| **[ragaudit-oss](https://github.com/233333hi/ragaudit-oss)** | Offline RAG retrieval, citation grounding, and chunk-coverage auditor | `0` API calls required | [Sandbox](https://caliperdev.site/playgrounds/ragaudit_live_sandbox.html) |
| **[logshrink-oss](https://github.com/233333hi/logshrink-oss)** | Structured JSONL / NDJSON & OpenTelemetry trace compressor and PII redactor for LLM context windows | `60–85%` token reduction | [Sandbox](https://caliperdev.site/playgrounds/logshrink_live_sandbox.html) |
| **[schemaguard-oss](https://github.com/233333hi/schemaguard-oss)** | Deterministic JSON Schema & MCP tool-call output validator and auto-repair gate for CI | `350k+` checks/sec | [Sandbox](https://caliperdev.site/playgrounds/schemaguard_live_sandbox.html) |
| **[contexttrim-oss](https://github.com/233333hi/contexttrim-oss)** | Python AST skeletonizer and knapsack context-window packer with strict token budgets | `1.65M+` LOC/sec compact mode | [Sandbox](https://caliperdev.site/playgrounds/contexttrim_live_sandbox.html) |
| **[tracediff-oss](https://github.com/233333hi/tracediff-oss)** | Offline multi-agent JSONL/OTel trajectory diff engine (LCS tool edit distance, loop & allowlist CI gate) | `2.64M+` spans/sec | [Sandbox](https://caliperdev.site/playgrounds/tracediff_live_sandbox.html) |
| **[cachesim-oss](https://github.com/233333hi/cachesim-oss)** | 3-cloud LLM prompt-cache & prefix-trie replay simulator (Anthropic / OpenAI / Gemini) | `188k+` turns/sec | [Sandbox](https://caliperdev.site/playgrounds/cachesim_live_sandbox.html) |
| **[quotagate-oss](https://github.com/233333hi/quotagate-oss)** | Multi-tenant LLM rate-limit (RPM/TPM token-bucket), burst-429 & daily spend-cap replay simulator | `669k+` reqs/sec | [Sandbox](https://caliperdev.site/playgrounds/quotagate_live_sandbox.html) |

## Quantitative Research & Read-Only Market Microstructure (MIT)

*All market tools are strictly read-only analytical research engines (`auto_trade_enabled: false`, `$0` execution) and are not financial advice.*

| Repository | Scope | Key Highlights |
|---|---|---|
| **[quantmcp-oss](https://github.com/233333hi/quantmcp-oss)** *(TensorBlock MCP Index)* | Local stdio JSON-RPC 2.0 MCP server (`v1.2.0`) for quantitative finance in Claude / Cursor / IDE | `0.0056 ms` warm p50 · `<1e-10` Black-Scholes & Greeks parity |
| **[polyarb-oss](https://github.com/233333hi/polyarb-oss)** | Read-only binary prediction-market orderbook vig, arbitrage gap, and Quarter-Kelly math verifier | Exact integer-basis-point math · `0` trading keys |
| **[arb-radar-oss](https://github.com/233333hi/arb-radar-oss)** | Read-only cross-venue prediction-market vig, exposure guard & maker/taker fee-frontier MCP (`v1.1.0`, `8` tools) | `0.20 ms` warm stdio MCP · `read_only: true` |

## Local-First Privacy & Edge NAS (MIT)

| Repository | Scope | Key Highlights |
|---|---|---|
| **[localvault-ai-nas](https://github.com/233333hi/localvault-ai-nas)** | Air-gapped local NAS PII redaction & document search studio (`v2.5.0`, Docker Compose ready) | `<150 MB` RAM · `46 ms` local redaction · `0` cloud uploads |

## Engineering Principles

1. **Zero Hidden Dependencies:** Core Python engines rely strictly on the Python standard library; browser sandboxes use zero external CDNs and zero background network calls.
2. **Offline Verification:** Every release ships with deterministic `self-test` commands, SHA-256 artifact checksums on [caliperdev.site/activate.html](https://caliperdev.site/activate.html), and reproducible pytest suites.
3. **Strict Safety Boundaries:** Analytical market modules are read-only by construction (`auto_trade_enabled: false`), and privacy tools process all data locally in memory.
