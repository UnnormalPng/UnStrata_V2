# UnStrata V2

**A sovereign, open-source local AI workstation and autonomous agent host for Windows 11 — engineered for all AI models (dense and Sparse Mixture-of-Experts), including Qwen 3.8 Flash Next, the new Qwen 4 family, Gemma 4, and any GGUF or OpenAI-compatible model, with zero cloud telemetry and ~35 MB idle RAM.**

`UnStrata V2` (current stabilized release: **V2.1**) replaces bloated Electron/Chromium wrappers (~1.8 GB RAM) with a native **Rust (`Tauri v2` + `WebView2`, Windows Subsystem GUI)** host bound to `127.0.0.1:47931`. Built as a universal runtime for every model scale and architecture, it orchestrates multi-tier **VRAM / System RAM / NVMe `mmap`** offloading alongside progressive Hugging Face GGUF pre-pricing, resumable `.part` downloads, a zero-trust Win32 execution sandbox, a native DOM + pixel vision inspector (`ui_map` / `visual_inspect`), and deterministic verification tools so an autonomous coding agent can inspect, edit, rebuild, and restart itself safely on consumer hardware.

---

## Current Project Status (V2.1 Hardening Complete)

    Overall Architecture (V2.1):   [████████████████████] 100%  (1013+ offline Rust tests, 331 CDP UI checks, 99 layout checks)

    Universal Model & MoE Engine:  [████████████████████] 100%  (Supports all GGUF architectures: Qwen 3.8 Flash Next, Qwen 4, Gemma 4, etc.)
    Native Rust Core & IPC:        [████████████████████] 100%  (Zero-warning release build, zero-trust Origin/Host/Token firewall)
    HF Hub & Resumable Downloads:  [████████████████████] 100%  (Repo search, URL normalization, .part + HTTP 206 resume, SHA-256 verify)
    Context, Quoting & Compaction: [████████████████████] 100%  (Byte-stable Frame 0, anchored digest divider, message/selection quoting)
    Native Vision & Layout Loop:   [████████████████████] 100%  (CapturePreview + PrintWindow + DPR scaling + ui_map + mmproj auto-pairing)
    Security & Win32 Sandboxing:   [████████████████████] 100%  (Handle-List isolation, Job Objects, SSRF & NTFS reparse/ADS guards)
    Frontend UI (Vanilla ES):      [████████████████████] 100%  (Zero-bundler Modular Vanilla ES + 4-sheet CSS token cascade, 0 !important)

---

## System Architecture

    +-----------------------------------------------------------------------------+
    | Frontend UI (WebView2 / Modular Vanilla ES + CSS Tokens, Zero Bundler)      |
    | - 4-sheet static CSS cascade + procedural ambient stage & theme studio      |
    | - Atomic session switching, message/selection quoting & digest boundaries   |
    +--------------------------------------+--------------------------------------+
                                           | Loopback HTTP/SSE (:47931) + Tauri IPC
                                           | (Origin/Host Firewall + Session Token)
    +--------------------------------------v--------------------------------------+
    | Native Rust Host (src-tauri/, ~35 MB idle RAM, zero Python sidecars)        |
    | - Universal GGUF Metadata Walker (Qwen 3.8 Flash Next, Qwen 4, Gemma 4, etc)|
    | - Progressive Range GGUF Header Reader & VRAM/RAM/KV Budget Planner         |
    | - Byte-Stable Frame 0 & <0.1 ms Auto Thinking Classifier                    |
    | - Native Tools (FS / AST Outline / Search / Web / Vision / OS / Docs)       |
    | - Hybrid Vision Loop: STA CapturePreview + PrintWindow + ui_map + Pixel-Diff|
    | - Win32 Job Objects, Handle-List Spawning, Watchdog & Out-of-Job Updater    |
    +------------------+---------------------------------------+------------------+
                       | Embedded Mode (:8080)                 | External Mode
    +------------------v-----------------------+   +-----------v------------------+
    | Local Inference Engine (llama-server.exe)|   | OpenAI-Compatible Endpoints  |
    | - Isolated per-channel runtime binaries  |   | - llama.cpp / Ollama         |
    | - Tier 1 VRAM: Dense layers + KV cache   |   | - vLLM / LM Studio / Cloud   |
    | - Tier 2 RAM: Resident hot MoE experts   |   +------------------------------+
    | - Tier 3 NVMe: mmap cold expert streaming|
    | - Speculative MTP drafting               |
    +------------------------------------------+

---

## Project Layout (`UnStrata_V2` / `C:\UnStrataV2.1`)

Heavy GGUF model weights live outside Git tracking and can be mounted into `Release\models` via an NTFS Directory Junction (`mklink /J`) or added as external folders without hardcoded machine paths:

    UnStrata_V2\                            # Clean portable Git root (UTF-8 no BOM)
    ├── .cargo\config.toml                  # [build] jobs = 2 (prevents rustc from starving RAM experts)
    ├── src-tauri\
    │   ├── Cargo.toml                      # Minimal dependencies; Win32 FFI via extern "system"
    │   ├── capabilities\default.json       # Tauri v2 IPC permissions for local WebView2
    │   └── src\
    │       ├── main.rs                     # Single-instance mutex + AttachThreadInput focus, :47931 bind, tray
    │       ├── engine.rs                   # RAM/VRAM margins, Job Objects, :8080 guard, 2s crash watchdog
    │       ├── moe_plan.rs                 # Universal GGUF metadata walker & exact VRAM/RAM/KV budget planner
    │       ├── hf_repo.rs                  # Hugging Face search, URL normalizer & progressive Range header probe
    │       ├── download.rs                 # Resumable .part downloader (HTTP 206 + SHA-256 + GGUF EOF check)
    │       ├── vision_bridge.rs            # Multimodal mmproj pairing & vision capability detection
    │       ├── updater.rs                  # Isolated engine channel downloader & out-of-job self-updater
    │       ├── compat.rs                   # Native tool registry, KV estimator & /api/models filtering
    │       ├── hardware.rs                 # Sub-ms CPU/RAM/GPU/VRAM telemetry (NVML + DXGI fallback)
    │       ├── desktop_vision.rs           # SendInput Focus Guard, privileged blacklist, emergency hotkey
    │       ├── pixel.rs                    # WebView2 CapturePreview + PrintWindow + native flate2 PNG
    │       ├── vision.rs                   # ui_map, ui_zoom (+64 px), 10-slot Vision Proxy
    │       └── api\
    │           ├── mod.rs                  # Origin/Host/Token firewall, /api/themes & /api/palette, SSE, audit.jsonl
    │           ├── tools.rs                # Handle-List shell, CP866/UTF-16 decoder, NTFS guards, spooling
    │           ├── prompt.rs               # Byte-stable Frame 0, THINK_KEEP_TURNS, Anchored Compaction
    │           └── tests.rs                # 1013+ offline unit & integration tests
    └── Release\
        ├── unstrata.exe                    # Native Rust GUI host (~35 MB idle RAM, ignored by Git)
        ├── models\                         # Local GGUF weights or NTFS Junction (ignored by Git)
        ├── engine\<channel>\               # Isolated inference binaries (e.g., upstream-cuda\llama-server.exe)
        ├── data\                           # Configs (ui_prefs.json), sessions (.jsonl), skills, logs
        └── ui\                             # Zero-bundler Vanilla ES frontend
            ├── index.html                  # SPA entry point, inline SVG sprite, boot guard
            ├── theme.js                    # Synchronous theme engine, HSL/RGB token generator & ambient stage
            ├── unstrata-v2.js              # Wire & SSE transport layer, session recorder, tool gating
            ├── unstrata-tokens.css         # Root geometry, radius ladder, typography & motion tokens
            ├── unstrata-palette.css        # Base dark/light scheme contracts & quick theme popover styles
            ├── unstrata-ui.css             # Base shell, layout & chat styles (cascade sheet 1/4)
            ├── unstrata-ui-screens.css     # Models, Monitor, Skills, Tasks & Settings views (cascade sheet 2/4)
            ├── unstrata-ui-kit.css         # Controls, pills, modals & cards (cascade sheet 3/4)
            ├── unstrata-ui-tail.css        # Theme overrides & state utilities (cascade sheet 4/4, 0 !important)
            ├── themes\                     # JSON theme definitions (amoled-black, amoled-white, espresso + custom)
            └── src\                        # Modular Vanilla ES UI controllers (31 modules)

---

## Quick Start

1. **Build the native host:**
   ```powershell
   cd src-tauri
   cargo build --release -j 2
   Copy-Item target\release\unstrata.exe ..\Release\unstrata.exe -Force
   ```
2. **Prepare the inference engine & models:**
   * Place `llama-server.exe` (and CUDA/Vulkan runtime DLLs) into `Release\engine\upstream-cuda\` or download a release channel directly from the **Models** screen inside the app.
   * Put any `.gguf` weights — including **Qwen 3.8 Flash Next**, the **new Qwen 4 family** (single-file or multi-shard `*-00001-of-0000N.gguf`), Gemma 4, or dense models, plus optional `mmproj-*.gguf` vision projectors — into `Release\models\` or search and download directly from Hugging Face inside the UI.
3. **Launch:**
   Run `Release\unstrata.exe`. The host binds exclusively to `127.0.0.1:47931` and manages the local `:8080` inference worker automatically.

---

## Core Mechanics & Subsystems

### 1. Universal Model Engine, Three-Tier Offload & HF Pre-Pricing
`UnStrata V2` is engineered from the ground up to run **all local and API models** without hardcoded architecture locks — seamlessly handling **Qwen 3.8 Flash Next**, the **new Qwen 4 generation**, Gemma 4, DeepSeek, Llama, and custom GGUF builds across dense and Sparse MoE topologies:
* **Universal GGUF Metadata & Progressive Pre-Pricing (`hf_repo.rs`, `moe_plan.rs`):** Reads arbitrary GGUF headers (including multi-megabyte `tokenizer.chat_template` blocks and 151K+ token vocabularies) both locally and remotely via progressive HTTP `Range` requests (`2 MiB -> 64 MiB`), calculating exact SSD footprint, resident VRAM layers, System RAM expert spill, and KV-cache cost before downloading a single shard.
* **Resumable `.part` Downloads (`download.rs`):** Streams shards into `.gguf.part` with sidecar revision metadata, resuming interrupted transfers via `Range: bytes=N-` (`206 Partial Content`) and verifying exact byte size, `SHA-256`, and GGUF end-of-file structure before atomic rename.
* **Dynamic OS & VRAM Headroom + Watchdog (`engine.rs`):** Reserves OS RAM and `1.5–2.0 GiB` of VRAM to protect DWM and WebView2 `CapturePreview` surfaces. A background supervisor polls worker health every `2 s`, logs crash diagnostics, and auto-restarts `llama-server.exe` when enabled (with loop protection after repeated rapid failures).
* **Duplicate-Spawn Protection & Slot Drain:** Probes `127.0.0.1:8080` via `GetExtendedTcpTable` before spawning `llama-server.exe`. During cold long-context `prefill`, Rust emits `: keepalive\n\n` SSE frames every `5 s` and drains cancelled slots cleanly on `AbortController` disconnect.

### 2. Byte-Stable `Frame 0`, Quoting & Anchored Compaction
* **Zero-Invalidation Prompt Caching (`prompt.rs`):** System instructions and tool JSON schemas are serialized deterministically using `BTreeMap` and sorted vectors with normalized `\n` line endings. Dynamic `[MEMORY]` blocks and timestamps stay out of `Frame 0` so KV prompt caches survive across turns.
* **Message & Selection Quoting:** Users can quote an entire message or a highlighted text selection from either side of the conversation. Quotes render as compact visual chips/blocks in the UI and travel in the wire-only suffix of the current turn without mutating stored user prose or invalidating prior KV cache prefixes.
* **Anchored Compaction Divider:** When context usage crosses the compaction threshold, older turns are summarized into a `wireOnly` `[CONVERSATION_DIGEST]` frame while preserving the full transcript on disk. The UI renders an inline divider at the exact boundary (`firstKeptTid`) and flags quotes originating from the summarized zone.
* **Dual-Layer Conversation State & `<0.1 ms` Thinking Router:** Collapses `Thinking (Xs)` blocks in the UI while keeping raw reasoning inside a sliding window (`THINK_KEEP_TURNS`) for multi-step tool loops.

### 3. Hybrid Native Vision & Layout Inspector (`desktop_vision.rs`, `pixel.rs`, `vision.rs`)
Designed so a text-only LLM can visually inspect and debug its own UI without burning context tokens on raw base64 images:
* **Zero-Bloat Capture Pipeline:** Captures the WebView2 surface asynchronously via `ICoreWebView2::CapturePreview` (dispatched on the UI STA thread, rewound via `IStream::Seek(0)`, and awaited via `oneshot`), with a Win32 `PrintWindow(hwnd, hdc, PW_CLIENTONLY | PW_RENDERFULLCONTENT)` fallback for external windows.
* **DPI-Aware Coordinate & Color Verification:** Scales logical CSS rects from `ui_map` by `window.devicePixelRatio` (`dpr`) before cropping physical frames, encodes PNGs natively via `flate2`, computes localized `Pixel-Diff` percentages, and runs deterministic `3×3` / `5×5` median `Pixel-Assert` checks in linearized sRGB.
* **Semantic DOM/CSS Inspector (`ui_map` & `ui_zoom`):** Inspects the live DOM/CSSOM in `~150–250` tokens and flags `CLIPPED_*`, `OVERLAP` (`> 1.5 CSS px`), `ZERO_HEIGHT`, `TRUNCATED_TEXT`, `VERTICAL_CRUSH`, `OCCLUDED_CENTER`, `CONTRAST_FAIL`, and `THEME_SURFACE_MISMATCH`.
* **Optional Multi-Key `Vision Proxy`:** Supports up to 10 user-configured VLM slots (`Gemini`, `OpenRouter`, or custom OpenAI-compatible endpoints, disabled by default) with `+64 px` contextual padding, circuit breakers, and strict key redaction.

### 4. Zero-Trust Loopback Firewall, Win32 Isolation & Self-Update Lifecycle
* **IPC & CSRF Firewall (`api/mod.rs`):** Validates `Origin` (`http://127.0.0.1:47931`, `http://tauri.localhost`, `https://tauri.localhost`), `Host`, and `OPTIONS` preflight headers, enforcing a cryptographic per-boot session token on all `/api/*`, `/v1/*`, and mutating routes.
* **Hardened Shell & Process Isolation (`api/tools.rs`, `engine.rs`):**
  * Normalizes `cmd.exe` caret (`^`) escapes and quotes before deny-list inspection; blocks encoded PowerShell (`-e`/`-ec`/`-enc`), destructive `robocopy /MIR /purge`, `rd /s`, `format`, and `taskkill` targeting host/engine PIDs.
  * Spawns subprocesses via `STARTUPINFOEXW` + `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` inside `TOOLS_JOB` (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE | JOB_OBJECT_LIMIT_ACTIVE_PROCESS = 32`) and decodes `UTF-16` BOM, `UTF-8`, `CP866`, and `CP1251` console streams cleanly.
* **NTFS Traversal & Reparse Guards (`resolve_tool_path`):** Walks path components top-down via `symlink_metadata()`, rejecting symlinks, NTFS Junctions, Alternate Data Streams (`:`), trailing dots/spaces, and 8.3 short-name bypasses (`GetLongPathNameW`).
* **Crash-Safe Lifecycle & Self-Updater (`main.rs`):** Protects single-instance execution via `Local\UnStrataV2_Master_Instance_Mutex` with `AttachThreadInput` foreground activation, cleans orphaned `EBWebView/LOCK` processes prior to window creation, captures full backtraces to `crash.log`, and spawns an out-of-job micro-updater (`--wait-pid`) to swap `unstrata.exe` autonomously.

---

## Built-In Native Agent Tools

| Tool | Mechanism | Purpose & Guardrails |
| :--- | :--- | :--- |
| `execute_command` | `STARTUPINFOEXW` + `TOOLS_JOB` | Async shell execution (`<= 30 s`), `CancelIoEx`, `CP866`/`CP1251` decoding, caret/quote deny-list |
| `read_slice` | `BufReader` streaming | Line-range file reader with pagination (`<= 250` lines / `16 KB` cap) |
| `file_outline` | Lexical Rust/JS/Py scanner | Extracts structs, traits, functions, and signatures without reading full files |
| `write_file` / `edit_file` | Atomic `.tmp` + `sync_all` | UTF-8/BOM/CRLF-preserving file creation and exact-match patching with `mtime` guard |
| `fast_search` | `ripgrep` + native fallback | High-speed codebase search with `--` arg barrier and `logs/`/`temp/` exclusions |
| `file_search` | Directory walker (`POST /api/search`) | Fast filename discovery respecting NTFS reparse guards |
| `read_skill` | Allowlisted Markdown loader | On-demand engineering runbooks (`rust_win32.md`, `win_internals.md`, `ui_layout.md`) |
| `doc_extract` | Pure-Rust `flate2` ZIP/XML | `~1.4 ms` text extraction from `.docx`, `.xlsx`, and `.txt` |
| `web_search` | HTTPS Exa API client | Web search with SSRF private-IP blocking (including IPv4 shorthand) and strict timeouts |
| `web_read_page` | Native HTML-to-text parser | Clean webpage extraction with redirect validation and secret redaction |
| `visual_inspect` | `CapturePreview` + `PrintWindow` | DPI-scaled screenshot crop, `Pixel-Diff`, `3×3`/`5×5` `Pixel-Assert`, optional VLM proxy |
| `ui_map` | WebView2 DOM/CSSOM bridge | `~150–250` token layout audit (`OVERLAP`, `CLIPPED_*`, `CONTRAST_FAIL`, `OCCLUDED_CENTER`) |
| `ui_zoom` | Sub-rect DOM + `Pixel-Assert` | High-detail CSS/geometry inspection inside a target bounding box |
| `desktop_inspect` | `EnumWindows` / `EnumChildWindows` | External Win32 window hierarchy and signed `i32` multi-monitor coordinates |
| `desktop_action` | `SendInput` + `Focus Guard` | Foreground-verified mouse/keyboard automation with privileged-process blacklist |

---

## Key Engineering Problems Solved in V2.1

* **Eliminated Electron & React Bundle Bloat (`~1.8 GB -> ~35 MB RAM`):** Reclaimed nearly 2 GB of system memory for model weights and KV caches while decoupling completely from legacy V1 ports.
* **Amputated All Python Sidecars:** Removed external HTTP sidecars (`Release/serve/` and audio/tool bridges) in favor of sub-millisecond native Rust handlers and direct `llama-server.exe` process management.
* **Resolved Large GGUF Header Rejections (`> 1 KB` Metadata Blobs):** Updated the GGUF metadata walker to stream and skip large `tokenizer.chat_template` (11+ KB) and 151K+ token vocabulary arrays safely during both local and remote HTTP `Range` inspection — enabling full compatibility with **Qwen 3.8 Flash Next**, **Qwen 4**, and other modern large-vocabulary models.
* **Atomic Session Switching & Persistent Preferences:** Eliminated empty-state flash frames during chat switching via atomic transcript replacement and persisted context size, KV quant, computer-use mode, and vision toggles in `ui_prefs.json`.
* **Fixed High-DPI (`125%` / `150%`) Vision Coordinate Drift & Single-Instance Focus:** Separated `client_origin` from DWM shadow bounds (`-7 px`), scaled CSS coordinates by `dpr`, and added `AttachThreadInput` foreground restoration on secondary launch.

---

## System Requirements

* **OS:** Windows 11 x64 (with Microsoft Edge WebView2 Runtime)
* **CPU:** x86_64 processor with `AVX2` support (8+ cores recommended for MoE expert routing)
* **GPU:** NVIDIA GPU (CUDA) or Vulkan-capable GPU for local inference, or any CPU/GPU setup when using External OpenAI-compatible APIs
* **RAM & Storage:** 32–80+ GB DDR4/DDR5 and a fast PCIe NVMe SSD (with system-managed Windows pagefile for large `mmap` model weights)
