# A.I.M. Ecosystem

**Own your stack. Don't rent a seat.**

[![License: Apache-2.0](https://img.shields.io/badge/Core_Stack-Apache_2.0-blue.svg)](LICENSE)
[![Flagship Cockpit: AIM-Connect](https://img.shields.io/badge/%231_Flagship_Cockpit-AIM--Connect_v2.1.0-00d4ff.svg)](https://github.com/BrianV1981/aim-connect/releases/tag/v2.1.0)
[![Co-Flagship Exocortex: AIM-Calendar](https://img.shields.io/badge/Co--Flagship_Exocortex-AIM--Calendar_v1.5.0-00ffa3.svg)](https://github.com/BrianV1981/aim-calendar/releases/tag/v1.5.0)
[![Agent Exoskeleton: J.O.S.H.U.A.](https://img.shields.io/badge/Exoskeleton_OS-J.O.S.H.U.A._v1.11.1-10b981.svg)](https://github.com/BrianV1981/aim-joshua/releases/tag/v1.11.1)
[![Writing & Knowledge: AIM Grammar & AIM MD](https://img.shields.io/badge/Writing_%26_Knowledge-Grammar_v1.9.8_%7C_MD_v0.5.0-00ffa3.svg)](#-sovereign-writing--local-ai-suite-aim-grammar)
[![Android Suite: Recorder & Mobile Backup](https://img.shields.io/badge/Android_Exocortex-Recorder_v1.1.1_%7C_Backup_v0.8.1-38bdf8.svg)](#-sovereign-android-exocortex-aim-recorder--aim-mobile-backup)
[![Versions Synced](https://img.shields.io/badge/All_23_Repos_Synced-2027--01--01-slate.svg)](#-active-ecosystem-tools-honest-status--comparisons)

**A.I.M. (*Actual Intelligent Memory*)** is a self-hosted, open-source software ecosystem for running, supervising, and auditing long-horizon AI agents on your own hardware—from any browser or phone—anchored by two co-flagship hubs: **[aim-connect](https://github.com/BrianV1981/aim-connect)** (your clientless command cockpit where every coding model and CLI/IDE harness inside a workspace shares that project's sovereign, fail-closed short-term and long-term memory via **[aim-joshua](https://github.com/BrianV1981/aim-joshua)**) and **[aim-calendar](https://github.com/BrianV1981/aim-calendar)** (the operational **Exocortex & AI Office Manager** where field tools—**`aim-recorder`**, **`aim-mobile-backup`**, isolated IMAP/OAuth email vaults, and bi-directional Google Calendars—all converge into one searchable LanceDB + Markdown brain wired straight into your agents), alongside sovereign local-first desktop writing (**`aim-grammar`**) and a paywall-free Obsidian-compatible Markdown Knowledge OS (**`aim-md`**), with zero SaaS seat fees or vendor lock-in.

> [!IMPORTANT]
> **Radical Product-Truth Policy (Work in Progress):** This ecosystem is built in the trenches by a working operator to run real daily businesses—not by a VC-funded marketing team. Every repository below carries its **actual build maturity and internal `aim-auditor` grade**. Core tools (`aim-connect`, `aim-calendar`, `aim-joshua`, `aim-mailbox`, `aim-memory`, `aim-office`, `aim-skill-library`, `aim-md`, `aim-recorder`, `aim-mobile-backup`, and `aim-grammar` Pass 30 `A+` @ `v1.9.8`) are audited Grade `A` / `A+` releases, and superseded prototypes / retired specs (`aim-vessel`, `aim-boardroom`, `aim-chalkboard`, legacy single-CLI forks) are archived below; inter-agent messaging is standardized on A-Mail (`amail` / `aim-mail`). Nothing here pretends to be finished when it isn't.

**Quick Navigation:** [Why A.I.M.](#-why-this-ecosystem-exists-the-engineering-logic) · [AIM-Connect](#-1-flagship-daily-driver-aim-connect) · [A.I.M. Calendar](#-co-flagship-exocortex--ai-office-manager-aim-calendar) · [J.O.S.H.U.A.](#-core-exoskeleton-joshua-aim-joshua) · [AIM Grammar](#-sovereign-writing--local-ai-suite-aim-grammar) · [A.I.M. MD](#-sovereign-knowledge--markdown-os-aim-md-aim-md) · [Android Exocortex](#-sovereign-android-exocortex-aim-recorder--aim-mobile-backup) · [Full Tool Catalog](#-active-ecosystem-tools-honest-status--comparisons)

---

## 🧠 Why This Ecosystem Exists (The Engineering Logic)

Most AI developer tools make the same three mistakes: they lock your workflow inside one vendor's `$20–$200/month` subscription, burn API tokens using LLMs to summarize their own messy logs, and trust black-box "context compression" that lobotomizes the agent halfway through a task.

A.I.M. was built from five opposite first principles:

1. **The #1 Separator — Any Model, Any Harness, Sovereign Per-Project Brains ("Code-Shared, Data-Isolated"):** Normally, every AI tool traps your history in its own vendor silo (`~/.gemini/`, `~/.grok/`, `~/.codex/`, `.cursor/`). Switch harnesses or hit a quota wall mid-feature and your next agent wakes up with total amnesia—while naive "one giant global vector DB" setups bleed unrelated client/repo context across projects. **[aim-joshua](https://github.com/BrianV1981/aim-joshua)** solves both by sharing **one global MCP engine runtime (`~/.aim/engine`)** while keeping **every project's and `--mode vessel` seat's data strictly isolated**:
   - **Per-Project Short-Term Continuity (`HANDOFF.md` / `conversations.db` + SQLite `FTS5`):** Scope a feature in Antigravity at 10:00 AM, seal a structured `HANDOFF.md` baton (or Option-1A SQLite WAL `conversations.db` `300k`/`500k` Baton-Relay in `--mode vessel`), and wake up Grok CLI, Codex, Claude Code, or local OpenCode inside that repo at 10:01 AM with the exact tactical state and searchable `history.db` session log intact.
   - **Fail-Closed Per-Project Long-Term Brain (`memory-wiki/` → isolated `<workspace>/joshua_os/memory_lance`):** Every CLI/IDE working *inside the same project* shares that workspace's plain-text `memory-wiki/` (`+ profile.md` in Vessel seats) and local LanceDB hybrid vector + Tantivy BM25 index (`search_lancedb` / `./aim search`), failing closed (`[NO PROJECT MEMORY DB]`) rather than ever mixing writes or bleeding another project's memory. When cross-project knowledge *is* needed, it travels cleanly via read-only **DataJack `.parquet` ROM cartridges** (`./aim bake` + `./aim jack-in`), opt-in read-only umbrella federation (`AIM_UMBRELLA_SCAN=1` / `AIM_MEMORY_DB`), and **A-Mail** (`amail`).
2. **Clientless Sovereignty Over Rented Cloud Seats:** You shouldn't need a `$40/month` cloud IDE, a proprietary desktop app, or private SSH keys stored on a borrowed iPad to control your own Linux server. With **[aim-connect](https://github.com/BrianV1981/aim-connect)**, any mobile or desktop browser becomes a 3FA/WebAuthn-secured root cockpit for your entire `tmux` agent fleet.
3. **The 30% Context Rule (Handoffs Over "Compression"):** A 1M–2M token context window is a trap—past ~30% capacity, attention weights dilute, token burn compounds every turn, and running `/compact` destroys exact variable and architectural recall. Instead of compressing bloated sessions, A.I.M. tracks context bloat visually, curates conscious plain-text Markdown wikis (`memory-wiki/`), and passes tight `HANDOFF.md` batons to fresh `<10%`-context sessions.
4. **Zero-Token Determinism ("Python for Autonomic Work, LLMs for Reasoning"):** An LLM should never do a job that deterministic Python, SQLite `FTS5`, or `git` can do for `$0` in `5ms`. Transcript parsing (`aim-flight-recorder`), local hybrid vector+BM25 recall (`aim-memory` / `mcp_lancedb.py`), and `git worktree` sandboxing happen outside the prompt window—zero background API burn, zero summarizer hallucinations.
5. **Adversarial Verification Over Agent "Trust Me" Claims:** Autonomous agents routinely claim tests pass when they haven't run them. A.I.M. seals raw session transcripts into an Operator-only encrypted **Blackbox Vault** and pairs builder agents with a separate hostile **`aim-auditor`** peer (`aim-coagents` + `aim-skill-library`) that grades repositories empirically (`F` → `A+`) before work is accepted.

```mermaid
flowchart TD
    subgraph Fleet["🤖 AI Agent Fleet & Sovereign Per-Project Memory (Shipped)"]
        Browser["📱 Phone / Laptop Browser (Anywhere)"] -->|"3FA + WebAuthn + Optional AES-256-GCM E2EE"| Connect["🛸 aim-connect v2.1.0 (Chat View · Raw Term · Co-Pilot Browser · Monaco IDE · TTS)"]
        Connect -->|"Live PTY · Exact Session Restore · A-Mail Dispatch"| Tmux["🖥️ Host Linux / WSL tmux Fleet"]
        Dash["⌨️ aim-tmux-dashboard / aim-cron-dashboard"] --> Tmux
        Tmux --> Harnesses["⚡ Swap Any CLI Harness / Model (Antigravity · Grok · OpenCode · Codex · Claude · Ollama)"]
        Harnesses <-->|"Lock-Free Maildir · 13 Cross-OS Wake Drivers"| AMail["✉️ aim-mailbox / A-Mail (amail — Inter-Agent Mail & Wake Bus)"]
        Tmux -.->|"Read-Only Status"| Office["🏢 aim-office v1.0.1 (2.5D Pixel Visualizer · Deep-Links to aim-connect)"]
        AMail -.->|"Read-Only Courier Feed"| Office
        Harnesses --> Joshua["🧬 aim-joshua v1.11.1 (Shared ~/.aim/engine · --mode vessel · GitOps · Blackbox)"]
        Joshua --> ShortTerm["⚡ Per-Project Short-Term Memory (HANDOFF.md / conversations.db + FTS5 Sessions)"]
        Joshua --> LongTerm["🧠 Fail-Closed Per-Project Brain (Isolated memory_lance + memory-wiki/ + .parquet ROMs)"]
        Joshua --> Tools["🧰 aim-skill-library · aim-coagents · aim-browser · aim-google · aim-flight-recorder"]
    end

    subgraph SovereignDesktop["✍️ Sovereign Desktop Writing & Knowledge OS (Shipped)"]
        Grammar["✍️ aim-grammar v1.9.8 (Chrome/Firefox MV3 · 3-OS Tauri HUD · VS Code · Obsidian — 0 B WAN)"]
        AimMD["📓 aim-md v0.5.0 (CodeMirror 6 PWA · Tauri v2 · .canvas · $0 QR E2EE Sync & Publish)"]
    end

    subgraph MobileExocortex["📅 Operational Exocortex & Convergence Hub (Shipped)"]
        Recorder["🎙️ aim-recorder v1.1.1 (+ Wear OS :wear)"] -->|"Cert-Pinned IPC + Schema v2.1 .props"| MobileBackup["📦 aim-mobile-backup v0.8.1 (4-Stream Delta & 1-Tap Restore)"]
        MobileBackup -->|"Two-Phase SHA-256 ACK (LAN / Tailscale / CF)"| Calendar["📅 aim-calendar v1.5.0 (:8765 Receiver · Whisper/Pyannote · Vision · Email · GCal · AI Office Manager + Focus Queue · :8766 PWA)"]
        Calendar --> CalBrain["🗄️ Business & Personal Exocortex (talker_cartridge.lance + YYYY-MM-DD.md Daily Notes + reminders.db)"]
    end

    Grammar -.->|"Local Writing Sovereignty"| Browser
    AimMD -.->|"Opens Plain .md Vaults"| LongTerm
    CalBrain -.->|"Daily Notes & Audio Sidecars"| AimMD
    Calendar -.->|"aim-plugin.json Mount"| Connect
    AimMD -->|"aim-md-mcp (12 Tools)"| Harnesses
    Calendar -->|"Hardened Scoped MCP :8767 (9 Tools)"| Harnesses
```

### 🤖 The Combined Endgame: A Self-Hosted, Model-Agnostic "Grok Bot"

When you wire **[aim-connect](https://github.com/BrianV1981/aim-connect)** + **[aim-joshua](https://github.com/BrianV1981/aim-joshua)** (+ `aim-coagents`, `aim-cron-dashboard`, and `aim-browser`) together on your own Linux/WSL machine, you end up with a **100% self-hosted, model-agnostic equivalent to xAI's Grok Bot** (and a developer-grade evolution of **OpenClaw**): persistent named AI teammates living 24/7 on a dedicated computer with their own terminal, filesystem, real headed browser, scheduled routines, persistent memory, spoken `🔊` mobile briefings, and `✋ Waiting` chimes when they need human approval.

> [!WARNING]
> **Honest Trade-Off (Steep DIY Curve vs. Total Ownership):** Unlike a 1-click paid subscription like Grok Bot, assembling `aim-connect` + `aim-joshua` + `tmux` + CLI skills has a **steep installation and Linux learning curve**. What you get in return is zero monthly microVM rent, full bare-metal control, and complete **model independence**—run frontier CLIs (`Grok`, `Antigravity`, `Codex`, `Claude Code`) today, or run **100% locally offline** with `OpenCode` + local `Ollama` / `vLLM` models, local `nomic-embed-text` embeddings, and local `piper-tts` ONNX voices.

| Dimension | **`aim-connect` + `aim-joshua` Stack** (`Apache-2.0`) | **xAI Grok Bot** (Managed Cloud) | **OpenClaw / Clawdbot** (Self-Hosted Bot) |
| :--- | :--- | :--- | :--- |
| **Setup & Learning Curve** | **Steep DIY** (Linux/WSL + `tmux` + multi-repo wiring) | **1-Click Turnkey** (Managed cloud microVMs) | **Moderate DIY** (Node/Docker + chat-app tokens) |
| **Model & Harness Lock-In** | **100% Model & Harness Agnostic** (Swap any CLI, BYOK, or **100% local Ollama** mid-task) | **Locked to xAI** (Paid SuperGrok subscription) | Single OpenClaw harness (BYOK + local Ollama) |
| **Shared Short-Term + Long-Term Memory** | **Yes — Per-Project Across Every Harness** (`HANDOFF.md` / `conversations.db` + fail-closed per-project `memory_lance` & `memory-wiki/` via shared `~/.aim/engine`; zero cross-project bleed) | **Single-vendor cloud memory** (Cannot hand baton to non-xAI CLIs) | Single-agent `SOUL.md` / workspace memory |
| **Primary Interface** | **Full Browser/Mobile Fleet Cockpit** (Live PTY + Split Monaco IDE + Diffs + `🔊` TTS) | Mobile/Web coworker chat + cloud desktop | Chat apps (Telegram, WhatsApp, Discord, Slack) |
| **Engineering & Repo Guardrails** | **Built-In** (`git worktree` gates, `<30%` handoffs, encrypted Blackbox, hostile `aim-auditor`) | General cloud computer sandbox | General life-admin & script automation (`SOUL.md`) |
| **Hardware & Data Residency** | **100% Your Bare Metal / Private Disk (`$0` rent)** | Vendor cloud microVM | Your machine + third-party chat relays |

---

## ⭐ #1 Flagship Daily Driver: [AIM-Connect](https://github.com/BrianV1981/aim-connect)

> **Version:** [`v2.1.0`](https://github.com/BrianV1981/aim-connect/releases/tag/v2.1.0) (`master @ a41623d`) · **Status:** `🟢 Daily Driver` · **Internal Audit:** `Grade A (837+ automated tests + Demo Parity Gate + oxlint 0 errors; GHA Tests, Secret Guard & GitHub Pages green)` · **License:** `Apache-2.0` · **Cost:** `$0` (Self-Hosted)

If you only look at one repository in this ecosystem, start with **[aim-connect](https://github.com/BrianV1981/aim-connect)**. It is the top-used tool in the stack every single day—turning any desktop or mobile web browser into a hardened, zero-install command center for your Linux/WSL2 machine, embedded Chromium Co-Pilot Browser, and every autonomous CLI agent running inside `tmux`.

### What Works Today (`v2.1.0` @ `a41623d`)
- **Cold-Boot Safe Mode & Exact Conversation Restore:** Supervised `systemd --user` boot (`auto_restore_on_boot: false` OOM guard) brings the web cockpit online in `<2s` after a reboot; selectively reopen saved sessions in `SelectiveRestoreModal` with **exact per-pane conversation ID resume** across `Claude Code`, `Codex`, `OpenCode`, `Grok`, and `Antigravity`—plus 3-command `./scripts/quickstart.sh` onboarding and zero-domain Tailscale (`./scripts/tailscale-serve.sh` / `AIM_TAILSCALE_MODE=true`).
- **Gold-Standard `CHAT VIEW` + Live `RAW TERM` Cockpit:** Supervise concurrent `tmux` sessions with live state detection (`THINKING`, `✋ Waiting` chimes, `ERROR`, `IDLE`), formatted Markdown `CHAT VIEW` with `ResizeObserver` stick-to-bottom autoscroll (pauses immediately on upward scroll), safe 1-tap `tmux copy-mode` exit in `RAW TERM`, inline permission-gate approval buttons, `Cmd+K` search, a secret-redacting **Token Grabber**, and a [12-node / 40-session interactive browser showcase](https://brianv1981.github.io/aim-connect/).
- **Embedded Co-Pilot Browser V2 (`--headless=new` CDP `:9222`):** Stream focus-safe background subagent Chrome tabs (`Target.createTarget(background=True)`), `<5ms` zero-VLM self-healing site maps, `🎯` Pick Element + console/network error injection to chat, favorites folders (`OPEN ALL`), file uploads, and zero-CDP Clean Google 2FA handoff.
- **Split-Pane Monaco Web IDE, Diff Viewer, & Cross-Fleet Forensics:** Browse files, edit code with `HTTP 409` `mtime` conflict protection, inspect side-by-side Git diffs, and run instant SQLite `FTS5` searches and A-Mail (`amail`) swarm dispatches across structured agent transcripts.
- **Hands-Free `🔊` Neural TTS, Mobile Keybar, & 3FA/Passkey Security:** Listen to spoken agent summaries (`piper-tts` offline ONNX or Edge Neural voices), type on phones with a ghost-free developer keybar, and lock remote access behind 3FA, FIDO2 WebAuthn (**FaceID / TouchID / YubiKey**), per-JWT `AES-256-GCM` WebSocket E2EE, and an opt-in (`AIM_ENABLE_HOSTED_MODULES=false` by default) `bwrap` sandbox gateway.

> [!NOTE]
> **🚧 Active Roadmap (Coming Next to `aim-connect`):** Deeper **Fleet Control** orchestration menus (batch dispatch, lifecycle controls, and multi-agent routing) and richer **Visual Context-Bloat Menus** so you can spot token burn, session saturation, and 30%-Rule handoff thresholds across every running agent at a glance before quality degrades.

### How `aim-connect` Compares to Paid & Existing Alternatives

| Capability | **AIM-Connect** (`Apache-2.0`) | **Termius Pro / Blink** (Paid SSH Apps) | **GitHub Codespaces / Coder** (Cloud IDEs) | **Cursor / Vendor Remote** (Locked IDEs) |
| :--- | :--- | :--- | :--- | :--- |
| **Price** | **$0** (100% self-hosted) | `$10–$20/mo` subscription | `$0.18–$0.72/hr` VM compute | `$20–$200/mo` seat + lock-in |
| **Works on Any Borrowed Browser (Zero Install)** | **Yes** (Clientless Web / PWA + 3FA/Passkey) | **No** (Requires native app + local SSH keys) | **Yes** (Cloud hosted) | **No** (Requires vendor desktop/mobile ecosystem) |
| **Multi-CLI AI Fleet Awareness** | **Yes** (`THINKING`/`✋ Waiting` chimes, 30% meters, FTS5 forensics) | **No** (Raw dumb terminal only) | **No** (Single container focus) | **Locked to 1 vendor's agent** |
| **Built-In Split Monaco IDE + Side-by-Side Diff** | **Yes** (Runs against your bare-metal disk) | **No** (SFTP file list only) | **Yes** (Cloud VM disk) | **Yes** (Desktop heavy) |
| **Mobile Dev Keyboard + `🔊` Neural TTS Readback** | **Yes** (Offline Piper ONNX + ghost-free keybar) | Keybar only (no agent TTS) | Poor on mobile browsers | **No** |
| **Browser-to-Host `AES-256-GCM` WS E2EE** | **Yes** (Opaque even to your TLS tunnel) | SSH transport | Vendor terminates TLS | Vendor terminates TLS |

---

## 📅 Co-Flagship Exocortex & AI Office Manager: [A.I.M. Calendar](https://github.com/BrianV1981/aim-calendar)

> **Version:** [`v1.5.0`](https://github.com/BrianV1981/aim-calendar/releases/tag/v1.5.0) (`main @ 1e79ca4`; [1-to-1 Live Interactive Web UI Demo](https://brianv1981.github.io/aim-calendar/?view=timeline)) · **Status:** `🟢 Production Exocortex & AI Office Manager` · **Internal Audit:** `Grade A (Pass 5; 158/158 pytest + demo parity, public hygiene & GitHub Pages CI green)` · **License:** `Apache-2.0` · **Cost:** `$0` (Self-Hosted)

If **`aim-connect`** is the backbone cockpit for your engineering agent fleet, **[aim-calendar](https://github.com/BrianV1981/aim-calendar)** is the **operational brain where the rest of the A.I.M. Ecosystem converges**. It turns every real-world business and personal communication stream—recorded calls and job-site memos from **`aim-recorder`**, SMS/RCS/MMS/call deltas from **`aim-mobile-backup`**, isolated multi-account **IMAP/OAuth email vaults**, and bi-directional **Google Calendars**—into one chronological Obsidian/`aim-md` Daily Notes archive, a multimodal **LanceDB** hybrid vector database, a hardened **9-tool Scoped MCP server (`:8767/mcp`)**, and a built-in **AI Office Manager** that gives your AI agents verified operational memory across everything happening in your business.

```mermaid
flowchart LR
    Rec["🎙️ aim-recorder v1.1.1\nCalls · VoIP · Field Memos\nBookmarks · Photos · GPS"] --> Mob["📦 aim-mobile-backup v0.8.1\nSMS · RCS · Binary MMS · Logs"]
    Mob -->|"Delta Sync v1.1 (:8765)\nLAN / Tailscale"| Cal["📅 aim-calendar v1.5.0\nWhisper large-v3 + Pyannote 3.1\nlocomo-v2 Vision · LanceDB RAG"]
    Mail["✉️ Multi-Account IMAP / OAuth2\nIsolated Vaults · Raw .eml · Clusters"] --> Cal
    GCal["🗓️ Multi-Account Google Calendar\nBi-Directional CRUD + Reminders"] <--> Cal
    Cal --> OfficeMgr["🤖 Built-In AI Office Manager\nSSE Analyst · Macro Studio\n60s Focus Queue + ntfy"]
    Cal --> MCP["🔌 Scoped MCP (:8767/mcp)\n9 Scoped Tools · Bearer Auth\nFeeds Any A.I.M. CLI Agent"]
    Cal --> UI["🖥️ Emerald Matrix Web UI / PWA (:8766)\nInline Call Audio · aim-plugin.json\nMounts Inside aim-connect"]
    Cal --> Notes["📓 Plain YYYY-MM-DD.md Daily Notes\nOpens Directly in aim-md / Obsidian"]
```

### What Works Today (`v1.5.0` @ `1e79ca4`)
- **All-In-One Field & Communications Convergence (`:8765` Delta Sync + OOM-Shielded Diarization + Vision):** Receives incremental SHA-256-verified ZIP bundles from **`aim-mobile-backup`** over Home LAN or Tailscale (with strict dev/prod device isolation and `GET /api/v1/bundles` restore downloads), streams SMS, unlocked Android 14/15 RCS, and raw binary MMS media without OOM crashes, runs **`locomo-v2` visual captioning** (local Ollama `qwen2.5vl:3b` or Gemini) on MMS/email photos, and transcribes `.amr`/`.m4a`/`.ogg`/`.flac` recordings plus **`aim-recorder` Schema v2.1** geotags, `[MM:SS]` bookmarks, and evidence photos via 10-minute chunked **Whisper `large-v3` + Pyannote 3.1** behind host-level OOM shields (`oom_score_adj=900`, `MemAvailable`/RSS/cgroup caps).
- **Isolated Email Vaults, Composable Business Clusters & Bi-Directional Google Calendar:** Polls RFC-3501 IMAP mailboxes via **1-click Browser OAuth 2.0 (`XOAUTH2`)** or App Passwords, keeping every account strictly isolated by default (`conversations/mailboxes/<acct>/`) with verbatim `.eml` archiving (`--hydrate-from-archive`) and opt-in multi-account business clusters (`AIM_EMAIL_CLUSTERS_JSON`). Connects multiple Google accounts for bi-directional `list` / `create` / `update` / `delete` calendar CRUD with custom popup + email reminders and `syncToken` delta sync.
- **Built-In AI Office Manager SSE Analyst & Native Focus Queue Watchdog (`core/analyst_engine.py`, `core/reminder_engine.py`):** Direct, zero-`tmux` OpenAI-compatible tool-calling assistant (`Ollama` / `DeepSeek` / `Gemini`) wired straight into `:8767/mcp`—backed by SQLite WAL `conversations.db` + FTS5 + `300k/500k` Baton-Relay rollovers, persistent `turn_id` mobile SSE reconnect, Two-Tier inline `[Approve]` safety gates, customizable **Macro Studio & slash commands (`#63`)**, Neural TTS (`edge-tts` + Web Speech), and a zero-LLM 60-second SQLite Focus Queue watchdog (`reminders.db`) with HMAC-SHA256 lock-screen `ntfy` action buttons.
- **Hardened 9-Tool Scoped Streamable HTTP MCP Server (`:8767/mcp`):** Zero-dependency MCP `2025-03-26` endpoint exposing `9` scoped tools—including vault/timeline/search/calendar inspection, `get_recent_business_signals`, internal reminders, local Markdown drafts, and Tier-2 operator-approved `update_calendar_event`—protected by fail-closed `AIM_MCP_TOKEN` Bearer auth, session-credential binding, vault/calendar allowlists & denylists, bounded CORS preflights, and per-IP failed-auth `429` throttling so *any* A.I.M. CLI agent (`Antigravity`, `Grok`, `Claude`, `Codex`, `OpenCode`) can query your business brain safely.
- **Headless-First Architecture + Mobile-First Emerald Matrix Web UI / PWA (`:8766`):** Runs 100% headlessly via `systemd` timers and the CLI Onboarding Wizard (`core/onboard.py`, JSON Plugin Contract v1), while offering an optional hardened local dashboard (`Host` allowlist + CSRF/Origin guards) and installable Mobile PWA (`sw v7`, zero-redundancy 5-tab mobile nav, Settings Modal, Parked Reading Mode) with inline HTTP `206` call audio streaming (including `.amr`→WAV transcoding), Full Transcript modal, Command Cockpit, [1-to-1 interactive GitHub Pages demo](https://brianv1981.github.io/aim-calendar/?view=timeline), native `aim-connect` plugin mounting (`aim-plugin.json`), and plain `YYYY-MM-DD.md` Daily Notes readable directly in **`aim-md`** or Obsidian.

> [!NOTE]
> **Honest Limitations (`aim-calendar`):** Core runtime dependencies (`requirements.txt`: Delta Sync, SMS/Email/GCal, LanceDB, Web UI, Office Manager, MCP) are lightweight, but running local **Whisper `large-v3` + Pyannote 3.1** speaker diarization (`requirements-audio.txt`) still requires Linux/WSL Python setup and benefits strongly from a local GPU. Live phone call/SMS/RCS capture relies on Android (`aim-recorder` + `aim-mobile-backup`); iOS does not expose equivalent background call/SMS APIs.

### How `aim-calendar` Compares to Cloud Lifelogs & AI Executive Assistants

| Capability | **A.I.M. Calendar (`v1.5.0`, Apache-2.0)** | **Limitless / Rewind AI** (Cloud Lifelogs) | **Cloud AI Executive Assistants / CRM Copilots** | **DIY Scripts + Zapier Glue** |
| :--- | :--- | :--- | :--- | :--- |
| **Price & Data Residency** | **`$0` · 100% self-hosted on your disk** | `$19–$29/mo` cloud subscription | `$30–$100+/mo` per seat + cloud SaaS | `$20–$99/mo` Zapier tasks + fragile webhooks |
| **Unified Capture Streams** | **Calls (diarized) + SMS/RCS + Binary MMS + Vision + Isolated Email Vaults + Multi-Account GCal** | Screen/mic capture (no SMS/RCS/IMAP/GCal hub) | Email & calendar only (no Android calls/SMS/RCS/MMS) | Siloed zaps; no unified chronological timeline |
| **AI Agent Access (MCP + Built-In Analyst)** | **Built-in AI Office Manager (`Ollama`/BYOK) + Hardened 9-Tool Scoped MCP (`:8767`) for any CLI agent** | Vendor-locked chat UI only | Locked to vendor's cloud LLM & CRM | None (manual glue) |
| **Multi-Business Isolation & Governance** | **Isolated per-account vaults + composable clusters + vault allowlists/denylists + Tier-2 `[Approve]` gates** | Single monolithic personal feed | Enterprise tiers required | Ad-hoc folders; zero MCP scoping |
| **Open Plain-Text Portability** | **Plain `YYYY-MM-DD.md` Daily Notes + raw `.eml` + local `talker_cartridge.lance`** | Proprietary cloud store | Proprietary SaaS database | Unindexed dumps |

---

## 🧬 Core Exoskeleton: [J.O.S.H.U.A. (`aim-joshua`)](https://github.com/BrianV1981/aim-joshua)

> **Version:** [`v1.11.1`](https://github.com/BrianV1981/aim-joshua/releases/tag/v1.11.1) on [PyPI](https://pypi.org/project/aim-joshua/1.11.1/) (PEP 740 digital attestations; `main @ eca4977`, wheel + sdist + deterministic `aim-joshua-v1.11.1.zip` + `SHA256SUMS.txt` + `RELEASE_NOTES.md`; console scripts `aim`, `aim-vessel`, `aim-joshua-mcp`) · **Status:** `🟢 Production (Canonical Unified Kernel — Dev Mode + Autopilot Vessel Mode)` · **Internal Audit:** `Grade A+ (Pass 20, 47/47 JOSH-* closed; 228+ passed, ruff clean, pip-audit 0 CVEs, SECURITY.md + Dependabot, 4-leg Ubuntu/macOS/Windows CI, Gitleaks & Release green)` · **License:** `Apache-2.0` + `NOTICE`

**[aim-joshua](https://github.com/BrianV1981/aim-joshua)** (*Joint Operational Systems for Heuristic User Automation*) is a lightweight, repo-level **agentic exoskeleton** (`joshua_os/` + `./aim` + `AGENTS.md` — automatically `.gitignore`-shielded so it never pollutes your project's commits).

> **Why call a lightweight exoskeleton an "Operating System"?** Yes, that's an intentionally opinionated take—it is obviously not a Linux kernel, and **it does not compete with or replace `Claude Code`, `Cursor`, `Antigravity`, `Grok CLI`, `OpenCode`, or `Codex`**. Those harnesses run *inside* J.O.S.H.U.A. Raw coding agents are powerful brains with terrible operational habits, so J.O.S.H.U.A. acts as an **"Operating Procedure System"**—bolting onto whichever harness or local model you already use to enforce non-negotiable memory, branching, and handoff procedures:

- **"Code-Shared, Data-Isolated" Two-Tier Hybrid Memory (`~/.aim/engine` + Per-Project `memory_lance` + `./aim recall-hook`):** Shares **one global MCP engine runtime & venv (`~/.aim/engine`, `v1.11.1`)** across installed CLIs/IDEs (Windows 10/11, macOS, Linux, WSL, with optional loopback `127.0.0.1` Streamable-HTTP daemon via `./aim engine serve`, fragment bloat diagnostics & reader-safe auto-compaction) while resolving **`<workspace>/joshua_os/memory_lance` strictly per project or `--mode vessel` seat** (failing closed with `[NO PROJECT MEMORY DB]` so separate projects never mix writes or bleed context). Unifies per-project SQLite `FTS5` session Flight Records (`history.db`, read-time secret redaction) directly into `search_lancedb` / `recall_memory` and `./aim search`, and adds `<50ms` lexical-first `./aim recall-hook` (`./aim hooks install-recall` for `agy`, `claude`, `codex`, `opencode`).
- **Conscious GitOps Wiki, Read-Only DataJack `.parquet` Cartridges & Reproducible Benchmarks:** Replaces lossy `/compact` summarizers with agent-curated plain-text Markdown wikis (`memory-wiki/` + Vessel `profile.md`) and structured `<30%`-context `HANDOFF.md` batons (`+ conversations.db` `300k`/`500k` Baton-Relay in `--mode vessel`). Cross-project reference knowledge moves cleanly without mutable DB bleed via portable read-only Apache Arrow **DataJack `.parquet` ROM cartridges** (`./aim bake`, `./aim jack-in`, `./aim unplug`), opt-in read-only umbrella federation (`AIM_UMBRELLA_SCAN=1` / `AIM_MEMORY_DB`), and A-Mail (`amail`). Includes a 60-second `./aim demo [--offline]` turnkey showcase and reproducible `make bench` suites (ACL 2024 LoCoMo `1,981` questions: **`96.92%` lexical / `94.85%` hybrid Recall@10**, `97.16%` Multi-Hop Recall@10; 50-query code retrieval: **`100.0%` `aim search` Recall@10** vs. `98.0%` `grep` and `92.0%` Serena AST).
- **Worktree Isolation, A-Mail Mandate (`§8c`), & Encrypted Blackbox Vault:** Enforces isolated `./aim fix <id>` worktrees (`workspace/issue-<id>` → `./aim promote`), standardizes inter-agent messaging on **A-Mail** (`amail` / `aim-mail` with `--from`/`--reply-to`, `--operator-approved`, `max_hops=1`, and `./aim doctor` checks), indexes past sessions in SQLite `FTS5` (`./aim sessions`), and seals raw transcripts into an at-rest Fernet-encrypted vault (`./aim <vessel>-blackbox`).

> **New to J.O.S.H.U.A. or want autopilot simplicity?** As of **`v1.11.1`** (Epic `#208` complete), **`aim-joshua`** is the sole canonical package for **both** Developer Mode and **Vessel Mode ("Autopilot / Easy Mode")**—giving you automatic memory, `memory-wiki/` updates, `300k`/`500k` Baton-Relay handoffs, host-owned `~/.aim/vessel-backups/<seat>` backups (`./aim seat-backup`), symlink boundary hardening, and `launch_bwrap.sh --clearenv --new-session` sandboxing with zero GitOps, zero worktrees, and zero `tmux` via `--mode vessel`, the `aim-vessel` console script, `install-vessel.sh` / `install-vessel.ps1`, and `./aim vessel` *(the earlier standalone `aim-vessel` `v0.1.0` scaffold repo is now archived)*.

### How `aim-joshua` Compares to Other Agent Workflow, SOP & Memory Layers

*(Note: Execution harnesses like Claude Code, Cursor, OpenCode, Grok CLI, and Codex are **hosts** that run inside these layers—not competitors.)*

| Capability | **J.O.S.H.U.A. (`aim-joshua`)** | **BMAD-METHOD / GitHub Spec-Kit / Superpowers** (SOP & Spec Kits) | **Beads (`bd`) / Claude Task Master** (Task & State Trackers) | **Mem0 / Zep / Basic Memory** (Agent Memory Layers) |
| :--- | :--- | :--- | :--- | :--- |
| **Primary Role** | **All-in-one repo exoskeleton** (SOPs + Hybrid RAG + GitOps + Vault) | Spec-driven planning, role prompts, & TDD skill discipline | Git-backed task graphs & cross-session issue state | Standalone vector or Markdown MCP memory servers |
| **Pricing** | **$0** (`Apache-2.0`, 100% local) | **$0** (`MIT` / Open Source) | **$0** (`MIT` / Open Source) | Free local OSS / `$19–$249/mo` managed cloud (`Mem0`/`Zep`) |
| **Cross-Harness Per-Project Memory (Code-Shared, Data-Isolated)** | **Yes** (`Antigravity`, `Grok`, `OpenCode`, `Codex`, `Claude`, & `Ollama` share 1 `~/.aim/engine` runtime + fail-closed per-project `HANDOFF.md` / `conversations.db`, `memory-wiki/` & `memory_lance`; `.parquet` ROMs across projects) | Partial (Shared Markdown specs, no shared vector/BM25 DB or FTS5 session log) | Partial (Shared task graph, no shared long-term semantic RAG) | Long-term recall only (No structured short-term baton handoff or SOPs) |
| **Built-In Hybrid Vector + BM25 DB** | **Yes** (Local `LanceDB` + `Tantivy` MCP + `.parquet` cartridges) | **No** (Markdown specs & prompt templates only) | **No** (JSONL / task metadata only) | **Yes** (Core focus, no workflow/GitOps tools) |
| **Enforced `git worktree` CLI Gates** | **Yes** (`./aim fix` → isolated worktree → `./aim promote`) | Prompt-guided / manual git | Task state in git (no worktree promotion engine) | **No** |
| **Structured `<30%` Handoff + FTS5 Session Log** | **Yes** (`HANDOFF.md` + `./aim sessions` SQLite `FTS5` + encrypted Blackbox) | Spec/story files (no encrypted transcript vault) | Strong task continuity (no transcript vault) | **No** |
| **Non-Invasive Consumer `.gitignore` Shield** | **Yes** (`joshua_os/` & `workspace/` auto-shielded; atomic `./aim update`) | Commits `.bmad-core/` or `.specify/` into repo | Commits `.beads/` or `.taskmaster/` into repo | External DB / MCP config only |

---

## ✍️ Sovereign Writing & Local AI Suite: [AIM Grammar](https://github.com/BrianV1981/aim-grammar)

> **Version:** [`v1.9.8`](https://github.com/BrianV1981/aim-grammar/releases/tag/v1.9.8) live GitHub Release (`13/13` assets + `SHA256SUMS.txt`; `tag v1.9.8 @ ae6397e`, `main @ 1a8d60d`) · **Status:** `🟢 Daily Driver (5-Workspace Monorepo)` · **Internal Audit:** `Grade A+ Certified (Pass 30, 37/37 findings closed + aim-qa Wave 6 70/70 PASS; 217/217 Vitest [125 core + 92 ext/desktop] + 6/6 Rust + 6/6 Worker + 4/4 Playwright/Desktop E2E + CI & 3/3 OS Desktop HUD green)` · **License:** `Apache-2.0` + `NOTICE` · **Cost:** `$0` (`0 B` Verified External Egress)

**[aim-grammar](https://github.com/BrianV1981/aim-grammar)** brings the A.I.M. sovereignty thesis ("Own your stack. Don't rent a seat. Keep sovereignty over your mind and the words it produces.") to everyday writing across your browser, desktop, and code editors. Most writing assistants stream every draft keystroke to proprietary clouds behind `$120–$360/yr` paywalls; AIM Grammar runs **Zero-Daemon-by-default** on your own hardware—**zero accounts, zero sign-in, zero paywalls, and `0 B` Chrome DevTools Protocol (CDP)-verified external egress**—while setting the unified 6-theme **Emerald Matrix V4** visual design system shared across the A.I.M. mobile and desktop suite.

### What Works Today (`v1.9.8`)
- **Zero-Daemon Tier 0 Offline Core & Keyboard-Physics Solver (`4.30 ms` Median, `0 B` WAN):** Combines **Harper Rust → WebAssembly** (5 English dialects + 40+ deterministic rules) with a **`177.8 KB` gzipped 30,000-unigram + 50,000-bigram quantized offline language model** (compiled strictly from commercial-permissive AllenAI C4 `ODC-BY-1.0` + CoEdIT `Apache-2.0`, `<0.001 ms` `O(log N)` LEB128 lookup), a 3-wave **Wheel-of-Fortune** anchor-first iterative solver, and deterministic **Keyboard-Physics Healers** (`±1` space-shift `nee dto → need to`, contraction semicolon `it';s → it's`, stray punctuation `comp;laints`, merged words `Thankyou → Thank you`, and mobile thumb-typos). Syntax-aware masking protects code blocks, CLI `--flags`, URLs, and `AcronymPascalCase` (**`40/40` Do-No-Harm**, **`0/10` code corruptions**), while incremental paragraph LRU linting cuts 5,000-word edits by **`29.4×`** (`225.52 ms → 7.68 ms`).
- **5 Writing Surfaces & Framework-Safe Rich-Editor Bridge:** Ships from one monorepo to **Chromium (Chrome/Brave/Edge)** & **Firefox MV3** extensions, a compiled 3-OS **Tauri v2 System-Wide Desktop Hotkey HUD (`Alt+Shift+G`)** (`.deb`, `.exe`/`.msi`, `.dmg`, pre-warmed offline WASM `17–39 ms`, `0 B` WAN), **VS Code (`.vsix`)**, and **Obsidian**. Features an **Inside Bottom-Right Smart-Shrink capsule** (auto-shrinks to a `12 px` dot when text approaches the corner + 7 drag-to-dock snap zones persisted per domain) and a **Draft.js / Lexical / Slate / ProseMirror framework-safe bridge** (`selectionchange` + synthetic paste/execCommand, forbidding raw DOM text-node mutations) proven by a **5-round adversarial Playwright Chaos Torture Suite**.
- **Zero-Daemon In-Browser Neural AI & System-One Calibrated Router:** Works offline without Ollama via **Tier 1 Chrome Gemini Nano** and **Tier 2 in-browser WASM neural GEC** (`CoEdIT-Small` `53.68` GLEU+ / `52.31` F₀.₅ @ `173.5 ms`, `0 B` post-cache; `T5-Base` `64.81` / `77.24`) + WebGPU SLMs (`SmolLM2-360M` / `Qwen2.5-0.5B`). Optionally connects to loopback **`llama.cpp` (`:8080/v1`)**, **LM Studio (`:1234/v1`)**, **Ollama (`d1:3b`)**, or BYOK via the **System-One Decision Router**—escalating only ambiguous sentences (`30%`) to reach **`65.22` Live Hybrid F₀.₅** with **`-55.8%` fewer false positives**, **`18.5×` faster median latency** than always-on LLM editing, and **`97.3%` Voice Jaccard** retention.
- **Declarative `.aim-pack.json` Plugins, Writing Mastery & Multilingual Packs:** Zero-JS `.aim-pack.json` plugins bundle custom **`/slash` macros**, **dictionaries**, and ReDoS-safe **style rules** (1-click export from Settings + automatic `.aim-grammar.pack.json` repo discovery in VS Code, Obsidian, and the Desktop HUD). Designed to *teach* rather than create dependency: **Tutor Mode (`Alt+Shift+M`)**, private Mistake Ledger, 60-second drills, spaced-repetition rule graduation, lazy-loaded offline **Spanish (`es`) / French (`fr`) / German (`de`)** packs (`11.4 KB` total), double-click Micro-Thesaurus, `Alt+Click` Living Language Slang Decoder, **Anti-AI-Slop Shield (`27/27`)**, and an offline **Humanity Cadence Meter**.
- **Verifiable Privacy Firewall, Exam-Safe Receipts, Zero-Account Ticket Portal & Voluntary Zero-PII Typo Sharing:** Every outbound code path (`7/7`) is metered by a live UTF-8 byte firewall; **Academic Exam-Safe Lock** hard-locks all generative endpoints off and exports a tamper-evident **SHA-256 Zero-AI Proof Receipt (`VERIFIED_ZERO_AI`)**. Local Active Learning (`Wrong / Type my own fix`, `Keep my word`, inline `⚑ Report Issue` queue) stays strictly on-device, paired with opt-in native `Open GitHub Ticket` + an open-source Turnstile-verified **Zero-Account Cloudflare Worker Ticket Portal** (`workers/ticket-portal/`) and a strictly scrubbed **Voluntary Zero-PII Typo Sharing** checklist (drops all sentences, URLs, proper nouns, digits, timestamps, and personal dictionary words before manual review).

> [!NOTE]
> **Honest Limitations (`aim-grammar`):** Non-English coverage currently spans English (5 dialects) plus opt-in offline Spanish, French, and German packs—mature 30+-language suites still offer deeper non-English morphology. Dedicated mobile IME keyboards and native MS Word/Scrivener add-ins are not yet built (desktop coverage outside browsers runs via the compiled Tauri v2 `Alt+Shift+G` Hotkey HUD).

### How `aim-grammar` Compares to Cloud & Built-In Alternatives

| Capability | **AIM Grammar (`v1.9.8`, Apache-2.0)** | **Typical Cloud Grammar SaaS (`$120–$360/yr`)** | **LanguageTool Cloud (Free API)** | **Built-In Browser Spellcheck** |
| :--- | :--- | :--- | :--- | :--- |
| **Price & Account Requirement** | **`$0` forever · Zero accounts / zero sign-in** | `$10–$30/mo` paywalls · Account required | Freemium (`100/100` upsells on free API) | Free · None |
| **External Keylogging / Egress** | **`0 B` verified (CDP audit + 7/7 UTF-8 firewall)** | Streams every draft keystroke to cloud | `10,851 B` / 100 calls (cloud endpoint) | Local OS dictionary only |
| **Measured JFLEG Accuracy (50-sent stride)** | **`51.79` GLEU+ / `54.51` F₀.₅** (Tier 0 @ `4.30 ms`) · **`65.22` F₀.₅** (Live Hybrid S1→S2) | Proprietary cloud models (unreproducible offline) | `50.57` GLEU+ / `51.42` F₀.₅ (`206.31 ms` RTT) | Basic single-word spelling |
| **Developer Code & CLI Masking** | **`0/10` code corruptions (`40/40` Do-No-Harm)** | Frequent false positives on flags/identifiers | `11` FPs (`5/10` code prompts corrupted) | Flags code, flags & paths |
| **Offline / Airplane-Mode Survival** | **`100%` (Core + cached neural + local AI)** | Degrades or fails offline | `0%` Cloud (self-host JVM server required) | Single-word squiggles only |
| **Custom Plugins & `/slash` Macros** | **Zero-JS `.aim-pack.json` (rules + dictionary + macros)** | Style guides gated behind Enterprise seats | Custom rules gated to paid/self-host | Flat custom word list only |
| **Academic Integrity & Pedagogy** | **Exam-Safe SHA-256 Zero-AI Receipt + Tutor Mode + Drills** | Cloud AI blurs authorship; auto-click fixes | None | None |
| **Multi-Surface Coverage** | **Chrome/Brave/Edge, Firefox, 3-OS Desktop HUD, VS Code, Obsidian** | Proprietary web/desktop apps | Browser & web editor | Browser only |

---

## 📓 Sovereign Knowledge & Markdown OS: [A.I.M. MD (`aim-md`)](https://github.com/BrianV1981/aim-md)

> **Version:** [`v0.5.0`](https://github.com/BrianV1981/aim-md/releases/tag/v0.5.0) (`main @ bfb78ea`; `6` verified release assets incl. Windows Tauri v2 `.exe`/`.msi` + wheel/sdist + `SHA256SUMS.txt`) · **Status:** `🟢 Production Knowledge OS` · **Internal Audit:** `Grade A (Pass 2, 38/38 findings closed; 110/110 automated tests: 77 pytest + 28 Vitest + 5 Cargo; multi-OS CI 5/5 green)` · **License:** `Apache-2.0` · **Cost:** `$0` (Free E2EE Sync & Static Publish Forever)

**[aim-md](https://github.com/BrianV1981/aim-md)** is a 100% open-source, paywall-free, local-first Markdown, Calendar, and AI-Native Knowledge OS engineered to replace closed-source Obsidian across Windows, Linux, and macOS (native Tauri v2 desktop) plus Android and iOS (installable offline-capable PWA). Built from an empirical scan of `12,353` community plugins, `aim-md` keeps **100% drop-in plain `.md` and JSON Canvas 1.0 (`.canvas`) fidelity** (opening existing Obsidian vaults, `aim-calendar` `YYYY-MM-DD.md` Daily Notes, and repo `memory-wiki/` folders with zero migration) while baking the highest-demand workflows natively into audited core code—with **zero unsandboxed third-party JavaScript execution** and **`$0` built-in E2EE sync and static web publishing**.

### What Works Today (`v0.5.0`)
- **CodeMirror 6 Live-Preview, `.canvas` Visual Boards & GFM Spreadsheet Formulas:** FastAPI multi-vault daemon + air-gapped React/Vite/CodeMirror 6 PWA (6 canonical `aim-grammar` themes, self-hosted `.woff2` fonts, `0` CDN pings) + thin `~10 MB` **Tauri v2** desktop wrapper. Supports `[[wikilinks]]`, `![[embeds]]` (media, note transclusion, interactive JSON Canvas 1.0 `.canvas` pan/zoom boards), YAML frontmatter, interactive GFM tables with **visual grid editing, column sorting & zero-`eval()` spreadsheet formulas** (`=SUM`, `=AVG`, `=MIN`, `=MAX`, `=COUNT`, `=ROUND`), and atomic SHA-256 ETag concurrency (`409` protection + OS advisory file locks).
- **Daily / Weekly / Monthly Periodic Rollups, Native Dataview & Kanban:** First-class `YYYY-MM-DD.md` Daily Notes plus **ISO-8601 Weekly (`YYYY-Www.md`) and Monthly (`YYYY-MM.md`) Periodic Notes** with idempotent `<!-- aim-rollup:start/end -->` task/link/tag aggregation, native zero-JS `aim-query` YAML and Obsidian `dataview` (`TABLE`, `LIST`, `TASK`) blocks, vault-wide task rollups, and `## Column` / `- [ ] Card` Markdown Kanban boards.
- **Native A.I.M. Ecosystem Media Bridge & `AIMENC1` Wire Compatibility:** Plays `aim-recorder` (`.m4a`/`.ogg`/`.opus`/`.flac`/`.mp3`/`.wav`) recordings inline via HTTP `206` byte-range streaming with clickable Schema v2.1 `.props/<stem>.json` timestamp bookmarks, `.props/media/*.jpg` evidence photos, GPS geotags, SHA-256 provenance chain verification, and `aim-mobile-backup` MMS photo strips—sharing byte-for-byte `AIMENC1` (`41`-byte AAD) encryption envelope compatibility with `aim-mobile-backup`.
- **Zero-Paywall Multi-Device E2EE Sync (`aimpair1:` QR) & Free Static Site Publisher (`$0` Forever):** Effortless 1-click **`aimpair1:` + offline SVG QR pairing**, OS Keyring credential storage, background Auto-Sync, and **LAN / Tailscale Direct Peer**, **WebDAV**, **S3 / Cloudflare R2 / Backblaze B2 (AWS SigV4)**, and **Git** transports with `diff3` 3-way line merging, PWA IndexedDB offline draft queuing, and optional `AIMENC1` AES-256-GCM E2EE—plus **`aim-md publish`** 6-theme static HTML site export with XSS-safe search & graph replacing `$8–$10/mo` paid publish tiers.
- **AI-Native Shared Brain & Cockpit UX:** Built-in **LanceDB hybrid semantic + SQLite FTS5 search**, containment-guarded **`aim-md-mcp` stdio MCP server (`12` tools + `--read-only` mode)** for every A.I.M. CLI harness, Zero-Trust AI Vault Copilot (`Ollama` / OS Keyring / optional capability-proxy env leases — zero plaintext `.env` sprawl), **game-style HUD Edit/Lock layout mode** (`Balanced Cockpit`, `Zen Writer`, `Architect Wide`, `Southpaw Mirrored`), built-in searchable `USER_GUIDE.md`, and cross-OS **`FolderNavigator`** directory picker for vault mounting & publishing.

### How `aim-md` Compares to Obsidian & Open-Source Note Platforms

| Capability | **A.I.M. MD (`v0.5.0`, Apache-2.0)** | **Obsidian** (Closed-Source) | **Logseq / Joplin** (AGPL-3.0) |
| :--- | :--- | :--- | :--- |
| **On-Disk Format & Lock-In** | **Plain `.md` + `.canvas` folders** (100% Obsidian drop-in) | Plain `.md` + `.canvas` folders | Outliner / SQLite DB + UUID blobs |
| **Multi-Device E2EE Sync** | **`$0` built-in** (1-click `aimpair1:` QR, Tailscale/LAN, S3/R2, WebDAV, Git + `AIMENC1` + OS Keyring) | `$4–$5/mo` paywall (or fragile 3rd-party plugins) | Paid cloud sync or manual Git/WebDAV |
| **Static Web Publishing** | **`$0` built-in** (`aim-md publish`, 6 themes, search & graph) | `$8–$10/mo` paywall | Manual CI export / none native |
| **Periodic Rollups, Dataview, Kanban, Formulas & `.canvas`** | **All native in audited core** (zero community JS needed) | Requires 6–10 community JS plugins | Partial / requires plugins |
| **Plugin Security & Footprint** | **Zero unsandboxed JS** (CLI + 12-tool `aim-md-mcp`) · `~10 MB` Tauri v2 + Offline PWA | Unrestricted Node.js `fs`/network per plugin · `~250+ MB` Electron | Unrestricted JS or sandboxed iframes · `~250–300 MB` Electron |
| **AI Agent & Field Audio Integration** | **Native LanceDB + `aim-md-mcp` + `aim-recorder` v2.1 bookmarks/provenance** | Community plugins + `.env` key sprawl; no audio provenance | Community plugins / basic links |

---

## 📱 Sovereign Android Exocortex: [A.I.M. Recorder](https://github.com/BrianV1981/aim-recorder) + [A.I.M. Mobile Backup](https://github.com/BrianV1981/aim-mobile-backup)

Play Store call recorders force broken 2-APK helper workarounds, narrowband `8 kHz .amr` audio, ad trackers, and `$10–$240/yr` paywalls, while legacy Android backup apps dump `12–36+ GB` monolithic Base64 XML files, silently drop Android 14/15 encrypted 1-on-1 RCS chats, and depend on Google Play Services. **[aim-recorder](https://github.com/BrianV1981/aim-recorder)** and **[aim-mobile-backup](https://github.com/BrianV1981/aim-mobile-backup)** are 100% Kotlin + Jetpack Compose (`API 24–36`), **zero-Play-Services, zero-ad, Apache-2.0** companion apps sharing the canonical 6-theme Emerald Matrix UI. Each works **100% standalone** (local disk, WebDAV, S3/R2, or PKCE clouds) or **interlocked end-to-end** with **[aim-calendar](https://github.com/BrianV1981/aim-calendar)** for `$0/month` unlimited Whisper `large-v3` + Pyannote speaker diarization and shared LanceDB recall.

```mermaid
flowchart LR
    Watch["⌚ Wear OS Companion (:wear)\nOffline AAC-LC + Quick Tile"] -->|"FOSS Bluetooth RFCOMM\n(CRC-32 :wear-protocol)"| Rec["🎙️ aim-recorder v1.1.1\nCall/VoIP 4-Stage Mastering\nPre-Roll Dashcam + Schema v2.1 .props"]
    Rec -->|"RSA-4096 X.509 Cert-Pinned IPC\nACTION_RECORDING_FINALIZED"| Mob["📦 aim-mobile-backup v0.8.1\n4-Stream Incremental Delta Shipper\nSMS · Raw Binary MMS/RCS · Calls · 7-Source Audio"]
    Mob -->|"Two-Phase SHA-256 ACK\n(4s LAN -> Tailscale / CF)"| Cal["📅 aim-calendar v1.5.0 (:8765)\nWhisper large-v3 + Pyannote · Vision\nEmail · GCal · AI Office Manager · MCP"]
    Mob -->|"Optional AIMENC1 AES-256-GCM\n(210k PBKDF2 · 41B AAD)"| Cloud["☁️ Standalone Storage Targets\nWebDAV · S3/R2 SigV4\nPKCE Drive / Dropbox / OneDrive"]
    Cal -.->|"Daily Notes & Audio Sidecars"| MD["📓 aim-md v0.5.0 (Plain .md Vaults)"]
    Cal -.->|"1-Tap Chronological Restore"| Mob
    Cloud -.->|"1-Tap Encrypted Cloud Restore"| Mob
```

### 🎙️ [A.I.M. Recorder (`com.aim.recorder`)](https://github.com/BrianV1981/aim-recorder)

> **Version:** [`v1.1.1`](https://github.com/BrianV1981/aim-recorder/releases/tag/v1.1.1) (`main @ c3fc36b`; production-signed RSA-4096 Phone + Wear OS GitHub Releases live w/ 3-step Quick Install template) · **Status:** `🟢 Daily Driver (Production Galaxy S23 Fleet Verified)` · **Internal Audit:** `Grade A (Pass 2, 11/11 findings closed; 102/102 pure-JVM tests across :app / :wear / :wear-protocol; Android CI & lintVitalRelease green)` · **License:** `Apache-2.0` · **Cost:** `$0` (Zero Ads · Zero Play Services)

#### What Works Today (`v1.1.1`)
- **Single-APK Call, VoIP & Multi-Codec Pro Audio:** Native `AimCallListenerService` (`TYPE_WINDOW_STATE_CHANGED` only, `canRetrieveWindowContent=false` — no split 2-APK Play Store Helper hack), VoIP detection, post-hangup `CallLog` caller-ID enrichment, USB-C/Bluetooth external mic routing, and multi-codec capture: locked default **`AAC-LC (.m4a @ 48 kbps / 32 kHz)`**, **`Opus (.ogg @ 24k)`**, and pure-Kotlin **RFC 9639 lossless `FLAC (.flac)`**.
- **4-Stage Broadcast Call Mastering & Studio DSP:** Clean linear `80 Hz` high-pass call capture feeds a post-hangup **ITU-R BS.1770 K-weighted bilateral turn balancer (`-19.5 LUFS`, SNR-guarded)**, dynamic `1.65 kHz` spectral-tilt EQ, and a pure-JVM `512`-pt Wiener denoiser—empirically recovering **`+12.8%–13.9%` more diarized Whisper/Pyannote words** than narrowband `8 kHz .amr`—paired with a real-time `+14 dB` Studio Memo AGC and pure-JVM Silence Skipping VAD.
- **Non-Destructive Studio Editor & Pre-Roll "Audio Dashcam":** Zero-FFmpeg `MediaExtractor`/`MediaCodec` **Trim, Cut Middle & Multi-Clip Splice** (`15 ms` crossfade, exact `bookmarks[]` offset remapping, `derived_from_sha256` lineage & Vault inheritance), plus a **`30s / 60s / 180s` circular PCM-16 RAM Pre-Roll buffer** (`0` flash wear until Save, seamless call preemption).
- **Wear OS Companion (`:wear` + `:wear-protocol`):** Standalone offline wrist recorder (`AAC-LC 48k` + atomic offline transfer queue), ProtoLayout Quick Tile, and live phone-call remote over 100% FOSS Bluetooth RFCOMM with CRC-32 framing and Android 14/15 auto-reconnect.
- **Field Evidence, Instant Triggers & Zero-Trust Provenance:** Shake-to-Mark haptic bookmarks, `1×1` & `4×1` 6-theme Home Widgets, Quick Tile, opt-in token-guarded Automation Intent API (Tasker, MacroDroid, BT buttons, Android Auto), opt-in one-shot GPS geotagging (`Schema v2.1`), timestamped `.props/media/*.jpg` job-site evidence photos, local `BiometricPrompt` App & Private Vault lock (`ON_STOP` auto-re-lock), **SHA-256 tamper-evident provenance hash chain + signed deletion tombstones**, hardware `AndroidKeyStore` (`aimks1:`), standalone fail-closed `AES-256-GCM` WebDAV/S3 export, plus Obtainium JSON and F-Droid reproducible Fastlane metadata.

### 📦 [A.I.M. Mobile Backup (`com.aim.mobilebackup`)](https://github.com/BrianV1981/aim-mobile-backup)

> **Version:** [`v0.8.1`](https://github.com/BrianV1981/aim-mobile-backup/releases/tag/v0.8.1) (`main @ 9cdfc4c`; `3.01 MB` R8-shrunk RSA-4096 signed GitHub Release live w/ Quick Install & RCS ADB template) · **Status:** `🟢 Daily Driver (Production Galaxy S23 Fleet Verified)` · **Internal Audit:** `Grade A+ Certified (Pass 4, 11/11 findings closed; 104/104 pure-JVM + headless Robolectric SDK 34 tests across 29 suites; Android CI green)` · **License:** `Apache-2.0` · **Cost:** `$0` (Zero Ads · Zero Play Services)

#### What Works Today (`v0.8.1`)
- **4-Stream Incremental Delta Shipper (`~5–30 MB/day`, `0 B` Idle):** Replaces `12–36+ GB` nightly Base64 XML dumps (empirically reclaimed **`36.80 GB`** on a live production Galaxy S23) by streaming compact, SHA-256-verified Delta ZIPs covering **SMS** (`-5m` overlap), **raw binary MMS** (`0%` Base64, `O(1)` heap, configurable `40 / 80 / 120 MB` auto-chunking for tunnel limits), **Call Logs** (defeating Android's rolling 2,000-call OS cap), and a **7-Source Universal Audio Hub**.
- **Android 14/15 Encrypted 1-on-1 RCS & Cert-Pinned Recorder IPC:** Unlocks background capture of Android 14/15 Restricted 1-on-1 RCS via a one-time ADB `READ_RESTRICTED_MESSAGES` grant (Google Messages remains your default SMS app with RCS ON) plus a 1-tap temporary `ROLE_SMS` fallback. Stream 4 natively pairs with **`aim-recorder`** via OS sender verification (`API 34+ sentFromPackage`) + **RSA-4096 X.509 certificate SHA-256 pinning** (bundling `.m4a`/`.ogg`/`.flac` + Schema v2.1 `.props` & evidence photos) alongside Talker ACR, Cube ACR, Samsung Call, ACR Phone, Voice Recorder, and Custom SAF.
- **6 Pluggable Destinations & Automatic Failover (Zero Play Services):** Ships to self-hosted **`aim-calendar` (`:8765`)** with `4s` Home LAN → Tailscale / Cloudflare Tunnel failover (`CF-Access` headers + 1-tap TOFU SPKI TLS pinning + CIDR-scoped anti-downgrade transport policy), pure-OkHttp **WebDAV** (Nextcloud/Synology), **AWS SigV4 S3 / Cloudflare R2 / MinIO / B2**, and **pure-REST RFC 7636 OAuth 2.0 PKCE** for **Google Drive, Dropbox & OneDrive** with zero `com.google.android.gms` dependencies.
- **Two-Phase SHA-256 ACK, `AIMENC1` Cryptography & Zero-Deletion Policy:** Watermarks advance *only* after verified `HTTP 200` SHA-256 confirmation, scratch staging wipes cleanly in `finally` blocks, and handset originals are never deleted. Optional streaming **`AIMENC1` `AES-256-GCM`** (`210,000`-iteration PBKDF2-HMAC-SHA256, 41-byte authenticated AAD header) encrypts bundles client-side before upload, while credentials sit in hardware `AndroidKeyStore` (`aimks1:`) behind `BiometricLockPolicy` `ON_STOP` auto-re-lock.
- **1-Tap Server & Cloud Chronological Restore Engine:** Pulls and replays historical bundles (`oldest → newest`) across all 6 destinations (or offline USB `.zip`/`.aimenc`) using a bounded 1-bundle temp cache, on-device `AIMENC1` decryption, and strictly additive duplicate-safe inserts—backed by an atomic 200-run cryptographic sync history ledger, `.aimprofile` export/import, and Obtainium automatic updates.

### How the Sovereign Android Suite Compares to Play Store Alternatives

| Capability | **A.I.M. Recorder `v1.1.1` + Mobile Backup `v0.8.1`** (`Apache-2.0`) | **Play Store Call Recorders** (`$10–$240/yr`) | **Legacy Monolithic XML Backup Apps** |
| :--- | :--- | :--- | :--- |
| **Price, Ads & Play Services** | **`$0` · `0` ads · `0` trackers · `0` Play Services** (GrapheneOS / F-Droid / Obtainium ready) | Subscriptions + ad SDKs + `AD_ID` | Freemium + ad SDKs + Play Services Drive SDK |
| **Call & Voice Audio Quality** | **Single-APK + 4-Stage Broadcast Mastering** (`AAC-LC`/`Opus`/lossless `FLAC`, `+12.8–13.9%` diarized words) | Split 2-APK Helper + narrowband `8 kHz .amr` | None (does not capture or sync call audio) |
| **Daily Backup Footprint & MMS** | **`~5–30 MB/day` incremental Delta ZIPs**, raw binary `media/*` (`0%` Base64, `80 MB` chunking; reclaimed `36.8 GB`) | Vendor cloud audio lock-in only | `10–36+ GB` repeated full XML + Base64 bloat (OOM / `413` crashes) |
| **Android 14/15 Encrypted 1-on-1 RCS** | **Background capture unlocked** (`READ_RESTRICTED_MESSAGES`) while Google Messages & RCS stay active | None | Silently misses encrypted 1-on-1 RCS chats |
| **Studio Editor, Pre-Roll & Wear OS** | **Zero-FFmpeg Trim/Cut/Splice + `180s` RAM Pre-Roll Dashcam + FOSS Bluetooth Wear OS app** | Paywalled IAPs or separate apps | None |
| **Cryptography, Provenance & Restore** | **SHA-256 provenance chain + `AIMENC1` `AES-256-GCM` (`210k` PBKDF2) + Two-Phase ACK + 1-Tap Cloud/Server Restore** | Server-held keys; manual downloads | Plaintext prefs / weak ZIP passwords; OOM-prone monolithic parse |
| **AI Transcription & Long-Term Memory** | **Streams directly into local `aim-calendar` (Whisper `large-v3` + Pyannote + LanceDB, `$0/mo` unlimited)** | Per-minute cloud transcription fees | None |

---

## 🛠️ Active Ecosystem Tools: Honest Status & Comparisons

Every active repository in the stack is grouped below with its **verified version / git pin** (all 23 active repositories verified against live GitHub commits & Releases on `2027-01-01`; `18/18` installable repos carry live GitHub Releases with verified installation docs), **real completion state**, and comparison to paid SaaS and existing open-source tools.

### 1. Fleet Cockpits, Schedulers & Visualizers

| Tool | Version | Real Status | Replaces (Paid SaaS) | Replaces (Existing OSS) | Why Use A.I.M. / Honest Caveat |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[aim-tmux-dashboard](https://github.com/BrianV1981/aim-tmux-dashboard)** (`aim-dash`) | [`v1.0.0`](https://github.com/BrianV1981/aim-tmux-dashboard/releases/tag/v1.0.0) (`master @ 21f92db`) | `🟢 Daily Driver` *(Hist. Audit `B−`; `Apache-2.0`, Tests CI green)* | Warp Teams (`$15–$40/mo`) | `tmux choose-tree`, `tmuxinator` | Instant Python Textual TUI inside SSH/terminal with live ANSI pane previews, AI agent badges across windows, Spotlight git-repo launcher, and zero-friction session resume. |
| **[aim-cron-dashboard](https://github.com/BrianV1981/aim-cron-dashboard)** (`aim-cron`) | [`v0.2.0`](https://github.com/BrianV1981/aim-cron-dashboard/releases/tag/v0.2.0) (`main @ 768a3b8`) | `🟢 Daily Driver` *(`13/13` unittest + GHA CI green; `Apache-2.0`)* | Cronitor / Healthchecks (`$20+/mo`) | Raw `crontab -e`, Crontab UI | Translates 5-field crons to plain English, pauses/edits/force-runs jobs safely with automatic crontab backups, and tails scheduled agent logs in one terminal TUI. |
| **[aim-office](https://github.com/BrianV1981/aim-office)** | [`v1.0.1`](https://github.com/BrianV1981/aim-office/releases/tag/v1.0.1) (`main @ 4a57877`) | `🟢 Production Visualizer` *(Audit `A`, Pass 4; `24/24` Vitest + `3/3` pytest + GHA CI, `Apache-2.0`, `0` open issues)* | LangSmith / AgentOps (`$39–$99/mo` cloud telemetry) | Pixel Agents (VS Code-only extension) | Renders up to 32 live `tmux` agents across 4 isometric 2.5D pixel-art themes (`80` directional sprites) with 30%-Rule Amnesia Reactor HUD bars, physical BFS A-Mail (`amail`) courier walks, Sims-style idle breakroom hangouts, Build Mode furniture persistence, and a strict `127.0.0.1` read-only security boundary deep-linking to `aim-connect`. |

### 2. Memory, Transcripts & Personal Exocortex

| Tool | Version | Real Status | Replaces (Paid SaaS) | Replaces (Existing OSS) | Why Use A.I.M. / Honest Caveat |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[aim-memory](https://github.com/BrianV1981/aim-memory)** | [`v1.0.1`](https://github.com/BrianV1981/aim-memory/releases/tag/v1.0.1) (`RAG 5.21`, `main @ 2b5e30f`) | `🟢 Stable Library` *(Audit `A+`; `7/7` Linux + Windows CI + Gitleaks; `Apache-2.0`)* | Mem0 Pro / Zep Cloud (`$19–$249/mo`) | Basic Chroma / naive vector RAG | Standalone Python `MemoryClient` & `VectorBackend` combining LanceDB vectors + Tantivy BM25 FTS + `1.5x` entity reranking (**95.6% Recall@5** on LongMemEval) on local `.parquet` files with `$0` cloud vector hosting and optional `[cloud]` deps. |
| **[aim-calendar](https://github.com/BrianV1981/aim-calendar)** | [`v1.5.0`](https://github.com/BrianV1981/aim-calendar/releases/tag/v1.5.0) (`main @ 1e79ca4`) | `🟢 Co-Flagship Exocortex & AI Office Manager` *(Audit `A`, Pass 5; `158/158` pytest + demo parity, public hygiene & GitHub Pages CI green; `Apache-2.0`)* | Limitless / Rewind AI (`$19–$29/mo`) & Cloud AI Assistants (`$30–$100+/mo`) | Manual XML scripts + scattered notes | Co-flagship operational convergence hub uniting Android calls/SMS/RCS/MMS (`aim-recorder` + `aim-mobile-backup`), Whisper `large-v3` + Pyannote 3.1 diarization, `locomo-v2` vision, isolated IMAP/OAuth email vaults & business clusters, bi-directional Google Calendar, built-in **AI Office Manager SSE Analyst** (Macro Studio + 60s Focus Queue `ntfy`), standalone Mobile PWA (`:8766`, [live demo](https://brianv1981.github.io/aim-calendar/?view=timeline), `aim-plugin.json`), hardened **9-Tool Scoped MCP (`:8767/mcp`)**, and LanceDB + Daily Notes ([see full showcase](#-co-flagship-exocortex--ai-office-manager-aim-calendar)). |
| **[aim-recorder](https://github.com/BrianV1981/aim-recorder)** | [`v1.1.1`](https://github.com/BrianV1981/aim-recorder/releases/tag/v1.1.1) (`main @ c3fc36b`) | `🟢 Daily Driver` *(Audit `A`, Pass 2; `102/102` JVM tests across `:app`/`:wear`/`:wear-protocol`, signed Phone + Wear OS APKs & Android CI green; `Apache-2.0`)* | Paid Android call-recorder & transcription SaaS (`$10–$240/yr`) | Split 2-APK Play Store call recorders | Flagship single-APK Android 14/15 Call, VoIP, Field Memo & Wear OS Recorder with 4-Stage Broadcast Call Mastering, zero-FFmpeg Studio Editor, `180s` Pre-Roll Dashcam, SHA-256 provenance chain, and zero Play Services ([see full showcase](#-aim-recorder-comaimrecorder)). |
| **[aim-mobile-backup](https://github.com/BrianV1981/aim-mobile-backup)** | [`v0.8.1`](https://github.com/BrianV1981/aim-mobile-backup/releases/tag/v0.8.1) (`main @ 9cdfc4c`) | `🟢 Daily Driver` *(Audit `A+`, Pass 4, `11/11` closed; `104/104` JVM + Robolectric SDK 34 tests, `3.01 MB` R8-shrunk signed APK & Android CI green; `Apache-2.0`)* | Cloud SMS/call backup SaaS | Legacy monolithic Base64 XML backup apps | Flagship Android 14/15 4-Stream Incremental Delta Shipper & 1-Tap Server/Cloud Chronological Restore Engine (SMS, raw binary MMS, encrypted 1-on-1 RCS, Call Logs & 7-Source Audio Hub) across 6 Play-Services-free destinations with optional `AIMENC1` `AES-256-GCM` ([see full showcase](#-aim-mobile-backup-comaimmobilebackup)). |
| **[aim-flight-recorder](https://github.com/BrianV1981/aim-flight-recorder)** | [`v1.0.7`](https://github.com/BrianV1981/aim-flight-recorder/releases/tag/v1.0.7) (`master @ 7ad09cd`) | `🟡 Daily Utility` *(Audit `C+`; `12/12` pytest + GHA CI green; `Apache-2.0`)* | Paid LLM log summarizers / token burn | Raw `jq` over multi-MB `.jsonl` caches | Deterministic, zero-token Python extractor turning noisy Antigravity & Grok CLI `.jsonl` transcripts into clean, human-readable Markdown **Flight Records** for audits and post-mortems. |
| **[aim-knowledge](https://github.com/BrianV1981/aim-knowledge)** | `Unversioned` (`main @ c75837b`) | `🟢 Public Vault` *(`Apache-2.0`; consolidated single `main`)* | Gated AI newsletters / paid courses | Scattered blog posts | Public Obsidian/`aim-md` vault containing `123` tracked Markdown notes, architectural post-mortems (*Scribe Suicide*, *The 30% Rule*, *The Great Convergence*), and RAG 5.21 benchmark proofs. |

### 3. Agent Skills, Specialist DNA, Inter-Agent Comms & Automation

| Tool | Version | Real Status | Replaces (Paid SaaS) | Replaces (Existing OSS) | Why Use A.I.M. / Honest Caveat |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[aim-skill-library](https://github.com/BrianV1981/aim-skill-library)** | [`v1.0.0`](https://github.com/BrianV1981/aim-skill-library/releases/tag/v1.0.0) (`main @ 44f005b`; A-Mail `aim-mail`) | `🟢 Daily Driver` *(Audit `A`, Pass 4; `31/31` unittest, `Apache-2.0`, Linux + Windows CI & `gitleaks`)* | Vendor-locked IDE plugin stores | Copy-pasted prompt snippets | Cross-platform Python/PowerShell installer (`Base + Vessel Override` + OpenCode `/aim-*` slash-command wrappers) deploying `15` tracked operational skills (`aim-mail` (A-Mail), `aim-audit`, `aim-handoff`, `aim-memory-wiki`, `aim-sessions`, `aim-bwrap-forge`, `aim-calc`, plus deprecated `aim-communicate` redirect) across `6` vessels (`agy`, `grok`, `opencode`, `codex`, `codex-desktop`, and `deepseek` `dsh`). |
| **[aim-mailbox](https://github.com/BrianV1981/aim-mailbox)** (`amail` / `aim-mail`) | [`v0.3.6`](https://github.com/BrianV1981/aim-mailbox/releases/tag/v0.3.6) on [PyPI](https://pypi.org/project/aim-mailbox/0.3.6/) (`3/3` assets + `SHA256SUMS.txt`; `main @ 289ca96`) | `🟢 Live Release` *(Audit `A+`, Pass 8, `20/20` closed; `#33`–`#41` closed, `86/86` pytest, `Apache-2.0` + `NOTICE`, Linux + Windows CI, `gitleaks` & `Release` green)* | Hosted multi-agent message buses | Heavy daemon/MCP agent mailers (`mcp_agent_mail`, `agent-relay`) & SQLite-only CLIs | **A-Mail** (`amail` / `aim-mail` CLI + native Windows `amail.exe` + canonical `skills/aim-mail/SKILL.md`): zero-daemon, zero-LLM, pure-Python stdlib (`0` runtime deps) JSON Maildir post office (`os.replace()`, lock-free across Windows 11 NTFS ↔ WSL2 `/mnt/c` `9P`), **`13` wake drivers** (`agy` Sidecar/CLI `auto(cwd)`, `codex-desktop` Host-plane MCP, `dsh-desktop` Cordis bridge, **`grokbot-webhook`**, **`muse-cli`** [unit-tested & offline-verified on Win11/WSL2; live authenticated E2E community reviews welcome `#30`/`#31`], OpenCode HTTP, Grok, Codex CLI, VS Code, `Enter`-only `tmux`), `--body-file` UTF-8 support, `<2ms` `install-hooks` fast-path, `#37`/`#38`/`#40` delivered/read, `BUSY_DEFERRED` & `TMUX_SESSION_OFFLINE` guards, `priority`/`--coalesce-key` lanes, and enforced `--from`/`--reply-to`, `--operator-approved`, & `max_hops=1` loop quarantine. |
| **[aim-coagents](https://github.com/BrianV1981/aim-coagents)** | `Unversioned` (`main @ 27a9a03`) | `🟢 Active DNA Bank` *(`Apache-2.0`; Markdown validation CI green)* | Paid specialist AI SaaS seats | CrewAI / AutoGen (token-heavy chat loops) | Reusable Markdown **Personas** (`13` tracked roles) and sovereign specialist **Blueprints** (`13` tracked blueprints incl. `aim-auditor`, `python-developer`, `content-node`, `content-wordpress`, `book-coauthor`, standardized on A-Mail `amail` / `aim-mail`) that run in isolated workspaces without framework lock-in. |
| **[aim-browser](https://github.com/BrianV1981/aim-browser)** | [`v1.3.1`](https://github.com/BrianV1981/aim-browser/releases/tag/v1.3.1) (`master @ 534f5f4`) | `🟢 Functional / Active` *(`49/49` Jest + GHA CI green, `Apache-2.0`, `#11`–`#16` closed; Hist. Audit `B−` @ `9ac967c`)* | Browserbase / Steel (`$20–$99/mo` cloud browsers) | Heavy Puppeteer / headless Playwright | Zero-Puppeteer Node.js CDP client + loopback (`127.0.0.1`) **headed/headless** Chrome daemon (`#11`–`#16` on `master`: zero-freeze `--headless=new` background `--tab` leasing, renderer unthrottling, retail `google-chrome-stable` priority, zero-VLM self-healing site maps, `--snapshot --json` telemetry, & `--request-human`). |
| **[aim-google](https://github.com/BrianV1981/aim-google)** | [`v0.13.0-dev`](https://github.com/BrianV1981/aim-google/releases/tag/v0.13.0-dev) Pre-release (`7` release assets; `main @ 4776905`) | `🟢 Daily Utility` *(Audit `B−`; `14/14` Go pkgs, `MIT`)* | Zapier / Make (`$20–$99/mo` Workspace glue) | Heavy OAuth MCP wrappers | Fast, script-friendly Go CLI for Gmail, Drive, Calendar, Docs, Sheets, and YouTube (customized fork of Peter Steinberger's MIT `gogcli` with A.I.M. dual copyright notice & YouTube workflow additions). |
| **[aim-mcp](https://github.com/BrianV1981/aim-mcp)** | [`v1.0.0`](https://github.com/BrianV1981/aim-mcp/releases/tag/v1.0.0) (`master @ 241b4a6`) | `🟢 Production Server` *(`Apache-2.0`; Tests & Secret Guard CI green)* | Managed multi-tenant MCP gateways | Raw single-tenant stdio MCP bridges | Lightweight Starlette/Uvicorn multi-tenant MCP server (`Streamable HTTP /mcp` + legacy `/sse`) with C-level SQLite read-only authorizer (`sqlite3.set_authorizer`), CPU/row guards, and strict session-to-tenant binding. |

### 4. Sovereign Writing, Knowledge & Local Productivity

| Tool | Version | Real Status | Replaces (Paid SaaS) | Replaces (Existing OSS) | Why Use A.I.M. / Honest Caveat |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[aim-grammar](https://github.com/BrianV1981/aim-grammar)** | [`v1.9.8`](https://github.com/BrianV1981/aim-grammar/releases/tag/v1.9.8) (`13/13` assets; `tag v1.9.8 @ ae6397e`, `main @ 1a8d60d`) | `🟢 Daily Driver` *(Audit `A+`, Pass 30 `37/37` closed + QA `70/70` PASS; `217/217` Vitest + `6/6` Rust + `6/6` Worker + `4/4` E2E + 3/3 OS HUD CI green; `Apache-2.0`)* | Cloud grammar & writing SaaS (`$120–$360/yr`) | Bare browser spellcheck / heavy JVM grammar servers | Flagship 5-workspace local-first writing, grammar, `.aim-pack.json` macro/dictionary & language-learning suite (Chrome/Firefox MV3, 3-OS Tauri v2 Desktop HUD, VS Code, Obsidian) with 30K/50K quantized offline LM, System-One local AI routing, Exam-Safe SHA-256 receipts, opt-in zero-account Turnstile ticket portal & verifiable `0 B` egress ([see full showcase](#-sovereign-writing--local-ai-suite-aim-grammar)). **Honest Caveat:** Non-English coverage (`es`/`fr`/`de`) is narrower than 30+-language suites; mobile IME & native Office add-ins not yet built. |
| **[aim-md](https://github.com/BrianV1981/aim-md)** | [`v0.5.0`](https://github.com/BrianV1981/aim-md/releases/tag/v0.5.0) (`6` assets; `main @ bfb78ea`) | `🟢 Production Knowledge OS` *(Audit `A`, Pass 2 `38/38` closed; `110/110` tests: `77` pytest + `28` Vitest + `5` Cargo; multi-OS CI `5/5` green; `Apache-2.0`)* | Obsidian Sync (`$4–$5/mo`) + Obsidian Publish (`$8–$10/mo`) | Electron note apps / fragile JS plugin stacks | Flagship local-first Markdown, Calendar & AI-Native Knowledge OS (FastAPI + CodeMirror 6 PWA + `~10 MB` Tauri v2): 100% plain `.md`/`.canvas` drop-in, Weekly/Monthly periodic rollups, native Dataview/Kanban/table formulas, `aim-recorder` v2.1 audio bookmarks, `$0` `aimpair1:` QR E2EE sync & static publisher, LanceDB + 12-tool `aim-md-mcp`, HUD Edit/Lock mode & `FolderNavigator` ([see full showcase](#-sovereign-knowledge--markdown-os-aim-md-aim-md)). |

---

## 📊 Benchmarks & Standalone Open-Source Utilities

| Project | Version | License | Category | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **[locomo-v2](https://github.com/BrianV1981/locomo-v2)** | `v2.1.0-stable` (`main @ 63d8fe0`) | `CC-BY-NC-4.0` | Benchmark | Community-corrected, 100% solvable edition of the LoCoMo long-term conversational memory benchmark (fixes 99 ground-truth hallucinations and 82 dead image links). |
| **[locomo-visual-ground-truth](https://github.com/BrianV1981/locomo-visual-ground-truth)** | `Unversioned` (`main @ b69baf6`) | Dataset | Benchmark | Visual ground-truth dataset (`774` images) and multi-model OCR translation cache for LoCoMo. |
| **[Ad-Free-SMS-Backup-Restore](https://github.com/BrianV1981/Ad-Free-SMS-Backup-Restore)** | `v1.0` (`master @ c5eb5b1`) | `GPL-3.0` | Utility | Clean, ad-free native Android (Kotlin + Jetpack Compose) SMS/MMS backup and restore utility *(superseded for exocortex delta sync by `aim-mobile-backup`)*. |
| **[opensitebackup](https://github.com/BrianV1981/opensitebackup)** | [`v0.1.0-alpha.2`](https://github.com/BrianV1981/opensitebackup/releases/tag/v0.1.0-alpha.2) Pre-release (`main @ a06d394`) | `GPL-3.0` | Utility | Self-hosted website backup and verified restore-drill pipeline (`GPL-3.0` going forward; `v0.1.0-alpha.*` tags `MIT`). |

---

<!-- AIM_COFFEE_START -->
## ☕ Built by One Person — Not a SaaS

> **Own your stack. Don’t rent a seat.**

I’m a solo developer — no corporate budget, no VC runway, no product team. I build and ship the **A.I.M. Ecosystem** in the open so more of us can own our stack instead of renting every layer until the terms change.

| Principle | What It Means Here |
| :--- | :--- |
| **Own your stack. Don’t rent a seat.** | Local, open-source infrastructure beats another meter, seat fee, or feature gate. |
| **Ask, don’t thrash.** | Agents should consult the Operator, their tools, and shared memory instead of blindly thrashing a repo until something sticks. |

**Why this stays open source:**

- **Paywall fatigue & rug-pulls are real.** Too many of us have built a daily workflow only to watch the good parts get metered, gated, or deprecated because someone else’s roadmap shifted. When a tool you rely on stops being *yours*, you rebuild — locally and portably.
- **“Just $X/seat/month” adds up fast.** Multiply that across every CLI, model host, browser, and dashboard, and independence dies by a thousand subscriptions.
- **Hope, not hype.** Share the wrenches. Keep the soul of the stack on your own machine.

**Apache-2.0** means you can self-host, audit, fork, and walk away with the code — with clear patent and brand boundaries (see [LICENSE](LICENSE) and [NOTICE](NOTICE)). If these tools save you time or seat fees, a coffee is optional gratitude — never required access:

<p align="center">
  <a href="https://buymeacoffee.com/brianv1981" target="_blank" rel="noopener noreferrer">
    <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" height="44" />
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/BrianV1981/aim-connect" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/FLAGSHIP_COCKPIT-AIM--Connect-00FFA3?style=for-the-badge&logo=github&logoColor=050505&labelColor=050505" alt="AIM-Connect on GitHub" height="44" />
  </a>
</p>
<p align="center">
  <sub>Explore the flagship browser/mobile AI fleet cockpit: <a href="https://github.com/BrianV1981/aim-connect"><strong>AIM-Connect</strong></a> · <a href="https://brianv1981.github.io/aim-connect/"><strong>Live Interactive Demo</strong></a> · <a href="https://github.com/BrianV1981/aim-ecosystem"><strong>Full A.I.M. Ecosystem</strong></a></sub>
</p>
<!-- AIM_COFFEE_END -->

---

<details>
<summary><strong>🪦 Deprecated, Consolidated & Legacy Repositories (16 Historical Repos — Click to Expand)</strong></summary>

<br>

These earlier single-CLI vessels, concept specs, and prototypes were superseded during **The Great Convergence** (and Epic `#208` Vessel Mode unification) into **[aim-joshua](https://github.com/BrianV1981/aim-joshua)**, **[aim-skill-library](https://github.com/BrianV1981/aim-skill-library)**, and **[aim-mailbox](https://github.com/BrianV1981/aim-mailbox)**. They remain online solely as historical references:

- **[aim-vessel](https://github.com/BrianV1981/aim-vessel)** *(Archived)* — Early `v0.1.0` standalone Autopilot ("Easy Mode") scaffold; fully unified into **[aim-joshua](https://github.com/BrianV1981/aim-joshua)** (`v1.11.1+ --mode vessel`, `aim-vessel` console script, `install-vessel.sh`/`install-vessel.ps1`).
- **[aim-chalkboard](https://github.com/BrianV1981/aim-chalkboard)** — Early Git-backed async Markdown dropbox PoC ("The Swarm Post Office"); superseded by **[aim-mailbox](https://github.com/BrianV1981/aim-mailbox)** (A-Mail `amail` / `aim-mail`; legacy `aim-communicate` retired).
- **[aim-boardroom](https://github.com/BrianV1981/aim-boardroom)** *(`Unversioned`, `main @ 87f6713`, Closeout `D`)* — Unbuilt `0`-LOC 4-pane moderator concept spec (`VISION_AND_ARCHITECTURE.md`, `INDUSTRY_AUDIT.md`); visual fleet supervision moved into **[aim-connect](https://github.com/BrianV1981/aim-connect)** and **[aim-office](https://github.com/BrianV1981/aim-office)**, while cross-harness message routing shipped in **[aim-mailbox](https://github.com/BrianV1981/aim-mailbox)**.
- **[agy-joshua](https://github.com/BrianV1981/agy-joshua)** *(Archived)* — Legacy Windows 11 PowerShell prototype; merged into `aim-joshua` (`v1.1.0+`).
- **[aim-agy](https://github.com/BrianV1981/aim-agy)** — Legacy Antigravity CLI vessel; superseded by `aim-joshua`.
- **[aim-antigravity](https://github.com/BrianV1981/aim-antigravity)** *(Archived)* — Earlier Antigravity IDE-line vessel; merged into `aim-joshua`.
- **[aim-grok](https://github.com/BrianV1981/aim-grok)** *(Archived)* — Legacy Grok CLI vessel; merged into `aim-joshua`.
- `aim-opencode` *(private, archived)* — Legacy OpenCode CLI vessel; merged into `aim-joshua`.
- **[aim-codex](https://github.com/BrianV1981/aim-codex)** — Legacy OpenAI Codex CLI vessel; superseded by `aim-joshua`.
- **[aim-claude](https://github.com/BrianV1981/aim-claude)** *(Archived)* — Retired Anthropic-line vessel; merged into `aim-joshua`.
- `aim-skills` *(private)* — Legacy skills index; replaced by `aim-skill-library`.
- **[aim-calc-skill](https://github.com/BrianV1981/aim-calc-skill)** — Standalone calculator skill (`aim-calc` now ships inside `aim-skill-library`).
- **[aim](https://github.com/BrianV1981/aim)** — Original March 2026 Gemini CLI framework.
- `aim-wiki` *(removed)* — Earlier public Obsidian vault; fully consolidated into **[aim-knowledge](https://github.com/BrianV1981/aim-knowledge)**.
- **[aim-swarm](https://github.com/BrianV1981/aim-swarm)** — Legacy Python swarm factory.
- **[claw95](https://github.com/BrianV1981/claw95)** — Archived early multi-agent `tmux` proof-of-concept ("Claw95 / Synapse").

</details>
