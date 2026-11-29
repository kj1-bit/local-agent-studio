# Local Agent Studio

**Local Agent Studio** is a local-first AI coding and multi-agent desktop application for Windows. It runs local LLMs natively across multiple GPUs and NPUs, coordinates isolated parallel child agents in separate Git worktrees, and drastically reduces cloud API token consumption through structured handoffs and instant repository indexing.

> **Compiled Distribution Repository**
> This repository hosts official compiled Windows installers, release metadata (`latest.json`), documentation, and reproducible benchmarks for **Local Agent Studio**. Download the latest installer from the [Releases](https://github.com/kj1-bit/local-agent-studio/releases) page.

---

## Key Capabilities

- **Zero-Prerequisite Windows Installer:** Single lightweight Windows x64 installer (~33 MB) with no Node.js, Python, `uv`, or Docker required. Built-in updater checks for app and local compute runtime updates automatically without API rate limits.
- **Native Multi-GPU & NPU Local Inference:** Automatically detects integrated and discrete GPUs (Vulkan, AMD ROCm/HIP, NVIDIA CUDA) and Intel NPU (OpenVINO), with per-GPU memory guardrails, VRAM/shared-memory watchdog, concurrency auto-benchmarking, and per-GPU child context caps.
- **LM Studio Companion Integration:** One-click LM Studio installer in **Settings → General** with automatic GGUF model discovery from your LM Studio downloads folder.
- **Parent / Child Agent Isolation:** The parent coordinator manages project intent while child agents execute bounded coding tasks inside isolated Git worktrees and branches. Raw child transcripts and noisy tool output stay inspectable without polluting the parent context window.
- **Project Brain Code Graph:** Instant local symbol, import, and subsystem indexing (SQLite FTS5) so agents jump straight to relevant code instead of reading entire repositories.
- **Cloud & Hybrid Providers:** Connect OpenAI, Anthropic, Gemini, OpenRouter, Ollama, LM Studio, or any OpenAI-compatible endpoint—with Windows DPAPI encryption for API keys at rest. Mix a cloud planner with local GPU coding children to cut API bills.
- **Secure Optional LAN / Tailscale Access:** Disabled by default. Pair phones, tablets, or secondary PCs with single-use 3-minute codes (zero permanent keys in QR codes), view all connected devices in **Settings → Users & Devices**, and instantly **Kick from App** to revoke active sessions and streams.

---

## Quick Start (Windows 11 / 10 x64)

1. Download `Local Agent Studio_<version>_x64-setup.exe` from [Releases](https://github.com/kj1-bit/local-agent-studio/releases).
2. Run the installer (installs per-user under `%LOCALAPPDATA%\Local Agent Studio\`; mutable settings, chats, encrypted keys, and Git worktrees stay safely under `%APPDATA%\Local Agent Studio\`).
3. Open **Settings → General** to install/update your local compute runtimes (Vulkan, ROCm, CUDA, or Intel NPU) and optionally install **LM Studio** for easy GGUF model downloads.
4. Open **Settings → External & Cloud APIs** if you also want to connect cloud providers.

---

## Benchmarks

> **Status:** Reproducible benchmark harness and real measured results (local Vulkan/ROCm prefill & generation `tok/s`, multi-GPU parallel throughput, cloud provider input-token & cost savings via Parent/Child isolation + Project Brain, and idle RAM/startup footprint) are being captured and will be published here alongside the first public release.

### Planned Benchmark Suite

| Category | What Is Measured | Comparison |
| :--- | :--- | :--- |
| **Local Prefill & Generation** | Prompt processing (`pp tok/s`) & token generation (`tg tok/s`) at `8k`, `32k`, `64k`, `256k` context | Vulkan vs. ROCm native tuned `llama-server` |
| **Parallel Multi-Agent Scaling** | Combined generation throughput across `1`, `2`, `4` concurrent slots + dual-GPU routing | Single-slot vs. auto-tuned multi-slot & multi-GPU |
| **Cloud Provider Token Savings** | Total input/output tokens, wall-clock time, and estimated API cost on a multi-file coding task | Single-context baseline vs. Parent/Child + Project Brain vs. Cloud Parent + Local GPU Child |
| **App Footprint & Indexing** | Idle RAM, installer size, startup time, and Project Brain repository indexing latency | Native desktop app footprint |

---

## Security & Privacy Defaults

- **Local-first by default:** LAN access is disabled until explicitly enabled by the user.
- **Encrypted credentials:** Provider API keys are encrypted at rest using Windows DPAPI.
- **No permanent secrets in QR codes:** Remote device pairing uses short-lived single-use codes with instant revocation (`Kick from App`).
- **Lossless updates & rollback:** App and runtime updates preserve conversations, settings, encrypted keys, and uncommitted Git worktrees. Uninstall removes application-created Windows Firewall rules while preserving user data.
