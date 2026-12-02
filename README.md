# Local Agent Studio

**Local Agent Studio** is a local-first AI coding and multi-agent desktop application for Windows. It runs local LLMs natively across multiple GPUs and NPUs, coordinates isolated parallel child agents in separate Git worktrees, and cuts cloud API token usage through structured handoffs, hybrid local-GPU offload, and instant repository indexing.

> **Compiled Distribution Repository**
> This repository hosts official compiled Windows installers, release metadata (`latest.json`), documentation, and reproducible benchmarks for **Local Agent Studio**. Download the latest installer from the [Releases](https://github.com/kj1-bit/local-agent-studio/releases) page.

---

## Key Capabilities

- **Zero-Prerequisite Windows Installer:** Single lightweight Windows x64 installer (~36 MiB) with no Node.js, Python, `uv`, or Docker required. Built-in updater performs seamless in-place updates with SHA-256 verification and automatic restart (no uninstall prompts), and checks for local compute runtime updates automatically across every Compute Host PC without API rate limits.
- **Mandatory End-to-End HTTPS (TLS 1.3) for All Inter-App & Remote VM Traffic:** Every remote desktop-to-desktop, compute cluster, and Remote VM Sandbox connection is enforced over **End-to-End HTTPS (TLS 1.3)** with zero extra ports or external tools. Custom website domains (`https://yourdomain.com`, `https://*.ts.net`) behind Cloudflare Tunnel, Caddy, Nginx, or Tailscale Serve work seamlessly over standard WebPKI CA-verified HTTPS (including chained multi-hop proxies and RFC 7239 `Forwarded`), while direct LAN Host Connection URLs use built-in ECDSA P-256 TLS 1.3 certificates stored encrypted in Windows DPAPI with SHA-256 certificate fingerprint pinning (`#tls=<sha256>`). Plain `http://` remote connections are blocked in Rust code (`426 Upgrade Required` + client-side block) and browser GETs upgrade via hardened `308 Permanent Redirect`.
- **Opt-In Isolated Windows Sandbox VM Computer Use, Guest-Side MCP & Remote VM Hosts:** Disabled and hidden by default until explicitly enabled under **Settings → General → Enable Isolated VM Sandbox Mode**, unlocking a dedicated **Settings → VM Sandbox** menu and strictly separated **VM Sandbox** Projects and Chats. Every lock defaults closed (Air-Gapped networking with optional fail-closed RFC1918/Tailscale firewall blocking, Step-by-Step User Approval ON, One-Way Host-Quarantined SHA-256 Airlock diff/export, Guest-Side stdio MCP strictly inside the VM, and optional Remote Windows 11 Pro/Enterprise VM Host offloading with dual opt-in on both PCs over mandatory HTTPS). Models, tools, skills, and MCP servers can never unlock capabilities or touch host files.
- **Native Multi-GPU & Intel AI Boost NPU Local Inference:** Automatically detects integrated and discrete GPUs (Vulkan, AMD ROCm/HIP, NVIDIA CUDA) and Intel NPU (OpenVINO), with per-GPU memory guardrails, VRAM/shared-memory watchdog, concurrency auto-benchmarking, per-GPU child context caps, and **On-Demand NPU Loading with Idle Auto-Unload**.
- **Built-In Release-Synced Assistant Help (`lookup_app_help`):** Chat models—including local NPU `Qwen3-8B`—can look up exact, version-matched instructions and troubleshooting steps from an embedded manual on demand without bloating their context window.
- **Auto-Compact & Click-to-Compact Long Chats:** Long conversations automatically compact before running out of context (~78% of the active model's window, or 2,800 tokens on Intel NPU) into a structured continuity brief preserving goals, decisions, files, symbols, and active state—or click the 3-color **Context Fill Bar** under the chat input anytime to inspect exact token usage and click **Compact Chat Now** manually while keeping full scrollback visible above expandable **Compacted** summary cards.
- **Queued Messages & Hardened Stop Cancellation:** Send follow-up prompts while a model is replying to queue them per conversation (edit inline, delete, clear all, send now when paused after Stop, or auto-drain on warm KV cache), backed by instant multi-run Stop cancellation and cross-device active-run sync.
- **LM Studio Companion Integration:** One-click LM Studio installer in **Settings → General** with automatic GGUF model discovery from your LM Studio downloads folder.
- **Parent / Child Agent Isolation:** The parent coordinator manages project intent while child agents execute bounded coding tasks inside isolated Git worktrees and branches. Raw child transcripts and noisy tool output stay inspectable without polluting the parent context window.
- **Project Brain Code Graph:** Instant local symbol, import, and subsystem indexing (SQLite FTS5) with optional NPU semantic embeddings so agents jump straight to relevant code instead of reading entire repositories.
- **Cloud & Hybrid Providers:** Connect OpenAI, Anthropic, Gemini, OpenRouter, Ollama, LM Studio, or any OpenAI-compatible endpoint—with Windows DPAPI encryption for API keys at rest. Mix a cloud planner with local GPU coding children to cut API bills.
- **Permission-Based Crash & Bug Reporting:** Captures local diagnostics with automatic redaction of user paths, tokens, and API keys; nothing is ever sent automatically without your review and click.
- **Unified 2-Option Login (GitHub & Local Account) + Multi-Host Compute Mode:** Every fresh install, signed-out desktop app, and web/mobile browser presents **exactly two sign-in options**—never pulling credentials from GitHub CLI or Windows `USERNAME`: (1) **Sign in with GitHub** (OAuth Device Flow) and (2) **Sign in with Local Account** (210k-round salted PBKDF2-HMAC-SHA256 encrypted via Windows DPAPI, with brute-force rate limiting and instant session revocation on password reset/delete). On the Desktop App, paste the simple, secret-free **Host Connection URL** copied from **Settings → Users & Devices** on your host PC for the initial handshake (after sign-in, all traffic runs over an encrypted 30-day DPAPI-protected session). Toggle **Compute Host Mode ON** on one or multiple signed-in PCs to share all of their GPUs, NPUs, and local GGUF models over zero-firewall outbound tunnels—every available GPU, NPU, and model displays a clear **`Host: <Device Name>`** badge, while non-host devices stay hidden.
- **Secure Optional LAN / Tailscale Remote Access & Mobile Web UI (HTTPS Enforced):** Disabled by default. Configure **Trusted Custom Domains** in **Settings → Memory & Network**, then sign in remotely over mandatory End-to-End HTTPS (TLS 1.3) via **GitHub 2FA** or a host **Local Account** managed in **Settings → Users & Devices**. Verified remote browser and desktop client sessions persist encrypted via Windows DPAPI for 30 days (rolling), adapt automatically to mobile with a live offline/reconnecting banner, and **Kick from App** terminates active sessions and streams immediately.

---

## Benchmarks

All numbers below were measured on real Windows 11 x64 hardware using the actual Local Agent Studio engine and managed `llama.cpp` (`vulkan-b12847`) runtime—no synthetic estimates or mocked token counts.

### 1. Local GPU Prefill & Generation Speedup

Comparing unoptimized baseline flags (`-fa off`, FP16 KV cache, `-b 512 -ub 256`, mmap) against **Local Agent Studio Tuned** defaults (`-fa on`, `q8_0` KV cache, `-b 2048 -ub 512`, `--load-mode none`) on an **AMD Radeon RX 9070 XT (16 GB VRAM)** running **`Ministral-3-14B-Reasoning-2512-Q4_K_M` (7.7 GB, Vulkan `b12847`)**:

| Prompt Context Size | Metric | Baseline (Unoptimized) | Local Agent Studio Tuned | Speedup |
| :--- | :--- | ---: | ---: | ---: |
| **~3.1k tokens** (+200 gen) | Prefill (`pp`) | 2,021.9 tok/s | **2,101.1 tok/s** | +3.9% |
| **~3.1k tokens** (+200 gen) | Generation (`tg`) | 53.7 tok/s | **59.4 tok/s** | **+10.6%** |
| **~3.1k tokens** (+200 gen) | End-to-end wall time | 5.29 s | **4.87 s** | -7.9% |
| **~12.3k tokens** (+200 gen) | Prefill (`pp`) | 1,336.6 tok/s | **2,013.6 tok/s** | **+50.7% (1.51x)** |
| **~12.3k tokens** (+200 gen) | Generation (`tg`) | 42.6 tok/s | **52.9 tok/s** | **+24.2% (1.24x)** |
| **~12.3k tokens** (+200 gen) | End-to-end wall time | 14.05 s | **10.02 s** | **-28.7%** |

*Additional measured single-slot baselines with Studio tuning (`vulkan-b12847`): `Gemma-4-26B-A4B-it-QAT Q4_0` on RX 9070 XT achieved **43.7 tok/s** gen at 3.4k tokens and **42.6 tok/s** gen at 13.5k tokens (`343.8 tok/s` prefill); `Qwen3.6-35B-A3B Q4_K_M` (19.7 GB MoE) on Intel Arc 140T unified memory achieved **289.3 tok/s** prefill / **17.9 tok/s** gen at 3.3k tokens.*

---

### 2. Multi-Slot Parallel Agent Scaling (Single GPU)

Running concurrent coding-agent requests (~3.2k prompt tokens + 200 generated tokens each) on **AMD Radeon RX 9070 XT** (`Ministral-3-14B-Reasoning Q4_K_M`, Studio Tuned):

| Concurrent Agents | Per-Slot Decode | Combined Decode Throughput | Wall Time (All Agents) | vs. Sequential Wall Time |
| :--- | ---: | ---: | ---: | ---: |
| **1 Agent (`-np 1`)** | 59.4 tok/s | 59.4 tok/s | 4.87 s *(19.48 s for 4)* | 1.00x (baseline) |
| **2 Parallel (`-np 2`)** | 46.8 tok/s | **93.6 tok/s** | **6.69 s** *(vs. 9.74 s)* | **1.46x faster** |
| **4 Parallel (`-np 4`)** | 33.4 tok/s | **133.6 tok/s** | **10.91 s** *(vs. 19.48 s)* | **1.79x faster** |

---

### 3. Heterogeneous Dual-GPU Parallel Routing

Running a real **Parent + 2 Coding Children** wave (~3.1k prompt + 250 generated tokens per task):
- **GPU 0 (`Intel Arc 140T`, 48 GB unified):** `Qwen3.6-35B-A3B-Q4_K_M` (19.7 GB MoE — Parent Coordinator)
- **GPU 1 (`AMD Radeon RX 9070 XT`, 16 GB VRAM):** `Ministral-3-14B-Reasoning-Q4_K_M` (7.7 GB, `-np 2` — 2 Simultaneous Coding Children)

| Execution Mode | Combined Decode Throughput | Total Wall-Clock Time (3 Tasks) | Speedup |
| :--- | ---: | ---: | ---: |
| **Single-GPU Sequential** (all 3 queued on Arc 140T) | 18.8 tok/s | 69.14 s | 1.00x |
| **Local Agent Studio Dual-GPU Wave** (Arc 140T + RX 9070 XT parallel) | **113.4 tok/s** | **23.82 s** | **2.90x faster (-65.5%)** |

---

### 4. Cloud Provider Token & Cost Savings

Measured across a **4-task consecutive coding & unit-test session** (Billing, Inventory, Reporting, and Auth bug-fixes with real `node --test` verification and Git commits; **100% tests passing** in both runs):

- **Baseline (Monolithic Single-Context Cloud):** `gemini-flash-latest` handles all 4 tasks in one growing chat context.
- **Local Agent Studio Hybrid:** `gemini-flash-latest` acts as the Parent Coordinator while 4 isolated Git worktree child sessions execute all file reads, edits, and test loops locally on an **RX 9070 XT** (`Devstral-Small-2-24B-Instruct Q4_K_M`, `$0.00` API cost).

| Metric (4 Consecutive Coding Tasks) | Monolithic Cloud Baseline | Local Agent Studio Hybrid (Cloud Parent + Local GPU Child) | Savings |
| :--- | ---: | ---: | ---: |
| **All Unit Tests Pass** | Pass (4/4) | **Pass (4/4)** | Equal quality |
| **Paid Cloud Turns** | 42 turns | **24 turns** *(6 per task)* | **-42.9%** |
| **Paid Cloud Input (Prompt) Tokens** | 389,315 | **172,769** | **-55.6%** |
| **Paid Cloud Output (Completion) Tokens** | 2,676 | **1,518** | **-43.3%** |
| **Total Paid Cloud Tokens** | 391,991 | **174,287** | **-55.5%** |
| **Local GPU Child Offload (`$0.00` Cloud Cost)** | 0 | 94,118 prompt / 3,276 completion *(4 isolated worktrees)* | Offloaded locally |

> **Why savings compound on longer sessions:** On Task 1 alone, Hybrid mode reduced paid cloud prompt tokens by **67.0%** (`81,285` → `26,802`). Even in **100% Cloud mode** (without a local GPU), a separate 2-module test showed Parent Coordinator context tokens dropped **44.7%** (`78,549` → `43,440`) because raw child file reads and test logs remain isolated inside child worktrees and never pollute the parent window.

---

### 5. Intel NPU & OpenVINO Multi-Role Hub (Zero GPU VRAM)

Running **Speech-to-Text**, **Text-to-Speech**, and **Semantic Embeddings** simultaneously inside one managed loopback OpenVINO Model Server (`127.0.0.1:18470`, leaving 100% of GPU VRAM free for coding LLMs):

| NPU / OpenVINO Role | Verified Official Model | Target Device | Measured Latency |
| :--- | :--- | :--- | ---: |
| **Voice Input (Speech-to-Text)** | `OpenVINO/whisper-base.en-fp16-ov` | OpenVINO CPU *(0 GPU VRAM)* | **280 ms** |
| **Voice Output (Text-to-Speech)** | `OpenVINO/Kokoro-82M-int8-ov` (`af_heart`) | OpenVINO CPU *(0 GPU VRAM)* | **1,590 ms** |
| **Semantic Embeddings (768-dim)** | `OpenVINO/bge-base-en-v1.5-int8-ov` | **Intel AI Boost NPU** | **126 ms** |
| **Context Reranker & Helper LLM** | `bge-reranker-base-int8-ov` / `Qwen3-8B-int4-cw-ov` | **Intel AI Boost NPU** *(driver 32.0.100.4023+)* | 1-click pull + `lookup_app_help` tool |

---

### 6. App Footprint & Project Brain Indexing Speed

| Metric | Measured Result |
| :--- | :--- |
| **Windows x64 NSIS Installer Size** | **34.19 MiB** (zero Node.js, Python, `uv`, or Docker prerequisites) |
| **Idle Desktop Memory (`las-desktop.exe`)** | **35.1–40.5 MB RAM** (`0` background `llama-server` or `ovms` processes) |
| **Backend Cold Start to `/api/health`** | **199 ms** |
| **Project Brain Indexing (25 files, 162 symbols)** | **119–125 ms** |
| **Project Brain Indexing (74 files, 588 symbols, 10 subsystems)** | **115.7–128 ms** (warm) / **589 ms** (cold) |

---

### Benchmark Methodology & Hardware

- **Test Machine:** Windows 11 x64, Intel Core Ultra 9 285H, 64 GB system RAM, Intel Arc 140T iGPU (48,085 MiB Vulkan unified), AMD Radeon RX 9070 XT (16,304 MiB Vulkan dedicated VRAM).
- **Local Runtime:** Managed `llama.cpp` Vulkan build `b12847` (`cache_prompt: false` on all local throughput benchmarks so prefill numbers reflect true cold prompt processing rather than KV cache hits).
- **Cloud Provider & Pricing Relevance:** All cloud token counts are exact API-reported `usage.prompt_tokens` and `usage.completion_tokens` recorded by Local Agent Studio's SQLite store. Actual dollar savings scale linearly with your chosen provider's per-million token rates.

---

## Quick Start (Windows 11 / 10 x64)

1. Download `Local Agent Studio_<version>_x64-setup.exe` from [Releases](https://github.com/kj1-bit/local-agent-studio/releases).
2. Run the installer (installs per-user under `%LOCALAPPDATA%\Local Agent Studio\`; mutable settings, chats, encrypted keys, and Git worktrees stay safely under `%APPDATA%\Local Agent Studio\`).
3. Open **Settings → General** to install/update your local compute runtimes (Vulkan, ROCm, CUDA, or Intel NPU) and optionally install **LM Studio** for easy GGUF model downloads.
4. Open **Settings → External & Cloud APIs** if you also want to connect cloud providers.

---

## Security & Privacy Defaults

- **Local-first by default:** LAN access is disabled until explicitly enabled by the user.
- **Mandatory End-to-End HTTPS (TLS 1.3):** All remote inter-app, cluster compute, and Remote VM Sandbox traffic requires HTTPS (WebPKI CA-verified for custom domains/Tailscale; SHA-256 certificate-pinned TLS 1.3 for direct LAN). Plain `http://` remote connections are blocked in application code.
- **Encrypted credentials:** Provider API keys, host TLS private keys, and session tokens are encrypted at rest using Windows DPAPI.
- **No permanent secrets in QR codes:** Remote device pairing uses short-lived single-use codes with instant revocation (`Kick from App`).
- **Lossless updates & rollback:** App and runtime updates preserve conversations, settings, encrypted keys, and uncommitted Git worktrees. Uninstall removes application-created Windows Firewall rules while preserving user data.
