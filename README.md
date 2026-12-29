# A.I.M. Ecosystem

**Own your stack. Don't rent a seat.**

[![License: Apache-2.0](https://img.shields.io/badge/Core_Stack-Apache_2.0-blue.svg)](LICENSE)
[![Flagship Cockpit: AIM-Connect](https://img.shields.io/badge/%231_Daily_Driver-AIM--Connect_v2.0.2-00d4ff.svg)](https://github.com/BrianV1981/aim-connect)
[![Agent Exoskeleton: J.O.S.H.U.A.](https://img.shields.io/badge/Exoskeleton_OS-J.O.S.H.U.A._v1.8.0-10b981.svg)](https://github.com/BrianV1981/aim-joshua)
[![Versions Synced](https://img.shields.io/badge/Versions_Synced-2026--12--28-slate.svg)](#-active-ecosystem-tools-honest-status--comparisons)

**A.I.M. (*Actual Intelligent Memory*)** is a self-hosted, open-source software ecosystem for running, supervising, and auditing long-horizon AI coding agents on your own hardware—from any browser or phone—where **every model and every CLI/IDE harness shares the exact same short-term and long-term project memory (`LanceDB` + `memory-wiki/` + `HANDOFF.md`)** with zero SaaS seat fees or vendor lock-in.

> [!IMPORTANT]
> **Radical Product-Truth Policy (Work in Progress):** This ecosystem is built in the trenches by a working operator to run real daily businesses—not by a VC-funded marketing team. Every repository below carries its **actual build maturity and internal `aim-auditor` grade**. Core tools (`aim-connect`, `aim-joshua`, `aim-mailbox`, `aim-memory`, `aim-office`, `aim-skill-library`) are audited Grade `A` / `A+` releases, partial multi-phase tools (`aim-calendar`) explicitly call out what is unbuilt, and retired/unbuilt specs (`aim-boardroom`, `aim-chalkboard`) are archived below; inter-agent messaging is standardized on A-Mail (`amail` / `aim-mail`). Nothing here pretends to be finished when it isn't.

---

## 🧠 Why This Ecosystem Exists (The Engineering Logic)

Most AI developer tools make the same three mistakes: they lock your workflow inside one vendor's `$20–$200/month` subscription, burn API tokens using LLMs to summarize their own messy logs, and trust black-box "context compression" that lobotomizes the agent halfway through a task.

A.I.M. was built from five opposite first principles:

1. **The #1 Separator — Any Model, Any Harness, One Shared Short-Term & Long-Term Project Brain:** Normally, every AI tool traps your history in its own silo (`~/.gemini/`, `~/.grok/`, `~/.codex/`, `.cursor/`). Switch harnesses or hit a quota wall mid-feature and your next agent wakes up with total amnesia. **[aim-joshua](https://github.com/BrianV1981/aim-joshua)** breaks those silos completely by binding every harness (`Antigravity`, `Grok CLI`, `OpenCode`, `Codex`, `Claude Code`, `Cursor`, or local `Ollama` models) to the **exact same two-tier project memory**:
   - **Shared Short-Term Memory (`HANDOFF.md` + `./aim sessions` SQLite `FTS5`):** Scope a feature in Antigravity at 10:00 AM, seal a structured handoff, and wake up Grok CLI, Codex, or local OpenCode at 10:01 AM with the exact tactical state and searchable session log intact.
   - **Shared Long-Term Memory (`memory_lance/` LanceDB + `memory-wiki/`):** Every installed CLI and IDE auto-connects to the **same local LanceDB hybrid vector + BM25 database** (`search_lancedb` MCP + `./aim search` fallback). What Gemini learns on Monday, Grok, GPT, Claude, or a local Ollama model recalls in milliseconds on Tuesday.
2. **Clientless Sovereignty Over Rented Cloud Seats:** You shouldn't need a `$40/month` cloud IDE, a proprietary desktop app, or private SSH keys stored on a borrowed iPad to control your own Linux server. With **[aim-connect](https://github.com/BrianV1981/aim-connect)**, any mobile or desktop browser becomes a 3FA/WebAuthn-secured root cockpit for your entire `tmux` agent fleet.
3. **The 30% Context Rule (Handoffs Over "Compression"):** A 1M–2M token context window is a trap—past ~30% capacity, attention weights dilute, token burn compounds every turn, and running `/compact` destroys exact variable and architectural recall. Instead of compressing bloated sessions, A.I.M. tracks context bloat visually, curates conscious plain-text Markdown wikis (`memory-wiki/`), and passes tight `HANDOFF.md` batons to fresh `<10%`-context sessions.
4. **Zero-Token Determinism ("Python for Autonomic Work, LLMs for Reasoning"):** An LLM should never do a job that deterministic Python, SQLite `FTS5`, or `git` can do for `$0` in `5ms`. Transcript parsing (`aim-flight-recorder`), local hybrid vector+BM25 recall (`aim-memory` / `mcp_lancedb.py`), and `git worktree` sandboxing happen outside the prompt window—zero background API burn, zero summarizer hallucinations.
5. **Adversarial Verification Over Agent "Trust Me" Claims:** Autonomous agents routinely claim tests pass when they haven't run them. A.I.M. seals raw session transcripts into an Operator-only encrypted **Blackbox Vault** and pairs builder agents with a separate hostile **`aim-auditor`** peer (`aim-coagents` + `aim-skill-library`) that grades repositories empirically (`F` → `A+`) before work is accepted.

```mermaid
flowchart TD
    Browser["📱 Phone / Laptop Browser (Anywhere)"] -->|"3FA + WebAuthn + Optional AES-256-GCM E2EE"| Connect["🛸 AIM-Connect (#1 Daily Driver Cockpit)"]
    Connect -->|"Live PTY + Fleet Control + Context-Bloat Telemetry"| Tmux["🖥️ Host Linux / WSL tmux Fleet"]
    Dash["⌨️ aim-tmux-dashboard / aim-cron-dashboard"] --> Tmux
    Office["🏢 aim-office (2.5D Pixel Visualizer - v1.0.1)"] -.->|"Read-Only Telemetry"| Connect
    Tmux --> Harnesses["⚡ Swap Any Harness / Model Anytime (Grok · Antigravity · OpenCode · Codex · Claude · Local Ollama)"]
    Harnesses --> Joshua["🧬 aim-joshua (Shared Repo Exoskeleton & SOPs)"]
    Joshua --> ShortTerm["⚡ Shared Short-Term Memory (HANDOFF.md + SQLite FTS5 Sessions)"]
    Joshua --> LongTerm["🧠 Shared Long-Term Memory (Project LanceDB MCP + memory-wiki/)"]
    Joshua --> Vessel["🛟 aim-vessel (Autopilot Training-Wheels Edition — v0.1.0)"]
    Joshua --> Tools["🧰 aim-skill-library · aim-mailbox · aim-coagents · aim-browser · aim-google · aim-calendar"]
```

### 🤖 The Combined Endgame: A Self-Hosted, Model-Agnostic "Grok Bot"

When you wire **[aim-connect](https://github.com/BrianV1981/aim-connect)** + **[aim-joshua](https://github.com/BrianV1981/aim-joshua)** (+ `aim-coagents`, `aim-cron-dashboard`, and `aim-browser`) together on your own Linux/WSL machine, you end up with a **100% self-hosted, model-agnostic equivalent to xAI's Grok Bot** (and a developer-grade evolution of **OpenClaw**): persistent named AI teammates living 24/7 on a dedicated computer with their own terminal, filesystem, real headed browser, scheduled routines, persistent memory, spoken `🔊` mobile briefings, and `✋ Waiting` chimes when they need human approval.

> [!WARNING]
> **Honest Trade-Off (Steep DIY Curve vs. Total Ownership):** Unlike a 1-click paid subscription like Grok Bot, assembling `aim-connect` + `aim-joshua` + `tmux` + CLI skills has a **steep installation and Linux learning curve**. What you get in return is zero monthly microVM rent, full bare-metal control, and complete **model independence**—run frontier CLIs (`Grok`, `Antigravity`, `Codex`, `Claude Code`) today, or run **100% locally offline** with `OpenCode` + local `Ollama` / `vLLM` models, local `nomic-embed-text` embeddings, and local `piper-tts` ONNX voices.

| Dimension | **`aim-connect` + `aim-joshua` Stack** (`Apache-2.0`) | **xAI Grok Bot** (Managed Cloud) | **OpenClaw / Clawdbot** (Self-Hosted Bot) |
| :--- | :--- | :--- | :--- |
| **Setup & Learning Curve** | **Steep DIY** (Linux/WSL + `tmux` + multi-repo wiring) | **1-Click Turnkey** (Managed cloud microVMs) | **Moderate DIY** (Node/Docker + chat-app tokens) |
| **Model & Harness Lock-In** | **100% Model & Harness Agnostic** (Swap any CLI, BYOK, or **100% local Ollama** mid-task) | **Locked to xAI** (Paid SuperGrok subscription) | Single OpenClaw harness (BYOK + local Ollama) |
| **Shared Short-Term + Long-Term Memory** | **Yes — Across Every Harness & Model** (`HANDOFF.md` + `FTS5` short-term + shared local `LanceDB` & `memory-wiki/` long-term) | **Single-vendor cloud memory** (Cannot hand baton to non-xAI CLIs) | Single-agent `SOUL.md` / workspace memory |
| **Primary Interface** | **Full Browser/Mobile Fleet Cockpit** (Live PTY + Split Monaco IDE + Diffs + `🔊` TTS) | Mobile/Web coworker chat + cloud desktop | Chat apps (Telegram, WhatsApp, Discord, Slack) |
| **Engineering & Repo Guardrails** | **Built-In** (`git worktree` gates, `<30%` handoffs, encrypted Blackbox, hostile `aim-auditor`) | General cloud computer sandbox | General life-admin & script automation (`SOUL.md`) |
| **Hardware & Data Residency** | **100% Your Bare Metal / Private Disk (`$0` rent)** | Vendor cloud microVM | Your machine + third-party chat relays |

---

## ⭐ #1 Flagship Daily Driver: [AIM-Connect](https://github.com/BrianV1981/aim-connect)

> **Version:** `v2.0.2` (`master @ 2503ab0`) · **Status:** `🟢 Daily Driver` · **Internal Audit:** `Grade A (837+ automated tests: 737 backend pytest + 100 frontend/Demo Parity Gate; GHA Tests & Secret Guard green)` · **License:** `Apache-2.0` · **Cost:** `$0` (Self-Hosted)

If you only look at one repository in this ecosystem, start with **[aim-connect](https://github.com/BrianV1981/aim-connect)**. It is the top-used tool in the stack every single day—turning any desktop or mobile web browser into a hardened, zero-install command center for your Linux/WSL2 machine, embedded Chromium Co-Pilot Browser, and every autonomous CLI agent running inside `tmux`.

### What Works Today (`v2.0.2` @ `2503ab0`)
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

## 🧬 Core Exoskeleton: [J.O.S.H.U.A. (`aim-joshua`)](https://github.com/BrianV1981/aim-joshua)

> **Version:** `v1.8.0` (`main @ 34d4b38c` · Published on PyPI) · **Status:** `🟢 Production (Deployed Across 21/21 Local Workspaces)` · **Internal Audit:** `Grade A+ (Pass 17, 0 open audit findings; 139+ pytest, Linux + Windows CI & Gitleaks green)` · **License:** `Apache-2.0`

**[aim-joshua](https://github.com/BrianV1981/aim-joshua)** (*Joint Operational Systems for Heuristic User Automation*) is a lightweight, repo-level **agentic exoskeleton** (`joshua_os/` + `./aim` + `AGENTS.md` — automatically `.gitignore`-shielded so it never pollutes your project's commits).

> **Why call a lightweight exoskeleton an "Operating System"?** Yes, that's an intentionally opinionated take—it is obviously not a Linux kernel, and **it does not compete with or replace `Claude Code`, `Cursor`, `Antigravity`, `Grok CLI`, `OpenCode`, or `Codex`**. Those harnesses run *inside* J.O.S.H.U.A. Raw coding agents are powerful brains with terrible operational habits, so J.O.S.H.U.A. acts as an **"Operating Procedure System"**—bolting onto whichever harness or local model you already use to enforce non-negotiable memory, branching, and handoff procedures:

- **Two-Tier Local Hybrid Memory (`~/.aim/engine` + `./aim search`):** Auto-registers a shared, versioned LanceDB vector + Tantivy BM25 `search_lancedb` MCP engine across your installed CLIs/IDEs (Windows 10/11, macOS, Linux, WSL) with strict per-project DB resolution, zero-vector offline indexing guards, and a deterministic `./aim search` CLI fallback.
- **Conscious GitOps Wiki & Datajack Cartridges (`memory-wiki/` + `.parquet`):** Replaces lossy `/compact` summarizers with agent-curated plain-text Markdown wikis (`memory-wiki/`), structured `<30%`-context `HANDOFF.md` batons, and mountable Apache Arrow `.parquet` knowledge cartridges (`bake`, `jack-in`, `unplug`).
- **Worktree Isolation, A-Mail Mandate (`§8c`), & Encrypted Blackbox Vault:** Enforces isolated `./aim fix <id>` worktrees (`workspace/issue-<id>` → `./aim promote`), standardizes inter-agent messaging on **A-Mail** (`amail` / `aim-mail` with `--from`/`--reply-to`, `--operator-approved`, `max_hops=1`, and `./aim doctor` checks), indexes past sessions in SQLite `FTS5` (`./aim sessions`), and seals raw transcripts into an at-rest Fernet-encrypted vault (`./aim <vessel>-blackbox`).

> **New to J.O.S.H.U.A. or want autopilot simplicity?** If you want an assistant that handles memory, `memory-wiki/` updates, and `300k`/`500k` Baton-Relay handoffs **automatically**—with zero GitOps, zero worktrees, and zero `tmux`—start with **[aim-vessel](https://github.com/BrianV1981/aim-vessel)** (*Autopilot / Training-Wheels Edition*, `v0.1.0`), then graduate to Flagship `aim-joshua` whenever you want full developer control.

### How `aim-joshua` Compares to Other Agent Workflow, SOP & Memory Layers

*(Note: Execution harnesses like Claude Code, Cursor, OpenCode, Grok CLI, and Codex are **hosts** that run inside these layers—not competitors.)*

| Capability | **J.O.S.H.U.A. (`aim-joshua`)** | **BMAD-METHOD / GitHub Spec-Kit / Superpowers** (SOP & Spec Kits) | **Beads (`bd`) / Claude Task Master** (Task & State Trackers) | **Mem0 / Zep / Basic Memory** (Agent Memory Layers) |
| :--- | :--- | :--- | :--- | :--- |
| **Primary Role** | **All-in-one repo exoskeleton** (SOPs + Hybrid RAG + GitOps + Vault) | Spec-driven planning, role prompts, & TDD skill discipline | Git-backed task graphs & cross-session issue state | Standalone vector or Markdown MCP memory servers |
| **Pricing** | **$0** (`Apache-2.0`, 100% local) | **$0** (`MIT` / Open Source) | **$0** (`MIT` / Open Source) | Free local OSS / `$19–$249/mo` managed cloud (`Mem0`/`Zep`) |
| **Cross-Harness Shared Memory (Short + Long Term)** | **Yes** (`Antigravity`, `Grok`, `OpenCode`, `Codex`, `Claude`, & `Ollama` all share 1 `HANDOFF.md` + `FTS5` log + 1 local `LanceDB`) | Partial (Shared Markdown specs, no shared vector/BM25 DB or FTS5 session log) | Partial (Shared task graph, no shared long-term semantic RAG) | Long-term recall only (No structured short-term baton handoff or SOPs) |
| **Built-In Hybrid Vector + BM25 DB** | **Yes** (Local `LanceDB` + `Tantivy` MCP + `.parquet` cartridges) | **No** (Markdown specs & prompt templates only) | **No** (JSONL / task metadata only) | **Yes** (Core focus, no workflow/GitOps tools) |
| **Enforced `git worktree` CLI Gates** | **Yes** (`./aim fix` → isolated worktree → `./aim promote`) | Prompt-guided / manual git | Task state in git (no worktree promotion engine) | **No** |
| **Structured `<30%` Handoff + FTS5 Session Log** | **Yes** (`HANDOFF.md` + `./aim sessions` SQLite `FTS5` + encrypted Blackbox) | Spec/story files (no encrypted transcript vault) | Strong task continuity (no transcript vault) | **No** |
| **Non-Invasive Consumer `.gitignore` Shield** | **Yes** (`joshua_os/` & `workspace/` auto-shielded; atomic `./aim update`) | Commits `.bmad-core/` or `.specify/` into repo | Commits `.beads/` or `.taskmaster/` into repo | External DB / MCP config only |

---

## 🛠️ Active Ecosystem Tools: Honest Status & Comparisons

Every active repository in the stack is grouped below with its **verified version / git pin** (last synced `2026-12-28` so version drift is immediately obvious), **real completion state**, and comparison to paid SaaS and existing open-source tools.

### 1. Fleet Cockpits, Schedulers & Visualizers

| Tool | Version | Real Status | Replaces (Paid SaaS) | Replaces (Existing OSS) | Why Use A.I.M. / Honest Caveat |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[aim-tmux-dashboard](https://github.com/BrianV1981/aim-tmux-dashboard)** (`aim-dash`) | `v1.0.0` (`master @ e86329c`) | `🟢 Daily Driver` *(Hist. Audit `B−`; `Apache-2.0`, Tests CI green)* | Warp Teams (`$15–$40/mo`) | `tmux choose-tree`, `tmuxinator` | Instant Python Textual TUI inside SSH/terminal with live ANSI pane previews, AI agent badges across windows, Spotlight git-repo launcher, and zero-friction session resume. |
| **[aim-cron-dashboard](https://github.com/BrianV1981/aim-cron-dashboard)** (`aim-cron`) | `v0.2.0` (`main @ 79e19e5`) | `🟢 Daily Driver` *(`13/13` unittest + GHA CI green; `Apache-2.0`)* | Cronitor / Healthchecks (`$20+/mo`) | Raw `crontab -e`, Crontab UI | Translates 5-field crons to plain English, pauses/edits/force-runs jobs safely with automatic crontab backups, and tails scheduled agent logs in one terminal TUI. |
| **[aim-office](https://github.com/BrianV1981/aim-office)** | `v1.0.1` (`main @ c26e1b1`) | `🟢 Production Visualizer` *(Audit `A`, Pass 4; `24/24` Vitest + `3/3` pytest + GHA CI, `Apache-2.0`, `0` open issues)* | LangSmith / AgentOps (`$39–$99/mo` cloud telemetry) | Pixel Agents (VS Code-only extension) | Renders up to 32 live `tmux` agents across 4 isometric 2.5D pixel-art themes (`80` directional sprites) with 30%-Rule Amnesia Reactor HUD bars, physical BFS A-Mail (`amail`) courier walks, Sims-style idle breakroom hangouts, Build Mode furniture persistence, and a strict `127.0.0.1` read-only security boundary deep-linking to `aim-connect`. |

### 2. Memory, Transcripts & Personal Exocortex

| Tool | Version | Real Status | Replaces (Paid SaaS) | Replaces (Existing OSS) | Why Use A.I.M. / Honest Caveat |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[aim-memory](https://github.com/BrianV1981/aim-memory)** | `v1.0.1` (`RAG 5.21`, `main @ f2f9a6c`) | `🟢 Stable Library` *(Audit `A+`; `7/7` Linux + Windows CI + Gitleaks; `Apache-2.0`)* | Mem0 Pro / Zep Cloud (`$19–$249/mo`) | Basic Chroma / naive vector RAG | Standalone Python `MemoryClient` & `VectorBackend` combining LanceDB vectors + Tantivy BM25 FTS + `1.5x` entity reranking (**95.6% Recall@5** on LongMemEval) on local `.parquet` files with `$0` cloud vector hosting and optional `[cloud]` deps. |
| **[aim-calendar](https://github.com/BrianV1981/aim-calendar)** | `v1.4.0` (`main @ 0deb445`) | `🟡 WIP — Phase 1 Live` *(Audit `A`; `131/131` pytest + GHA CI green; `Apache-2.0`)* | Limitless / Rewind AI (`$19–$29/mo` cloud lifelog) | Manual XML scripts + scattered notes | Local-first communications exocortex (`131/131` tests): syncs Android SMS/MMS XML backups + call recordings via delta ingest / `rclone`, interleaves diarized call transcripts into Obsidian Daily Notes, indexes into LanceDB, and auto-prunes `190+ GB` of superseded XMLs. **Unfinished:** Phase 2 MMS vision/translation (`#13`) and Phase 3 Gemini + Google Calendar sync (`#14`) are not built yet. |
| **[aim-recorder](https://github.com/BrianV1981/aim-recorder)** | `Unversioned` (`main @ 892ef63`) | `🟢 Daily Driver` *(`40/40` JVM unit tests + Android CI green; `Apache-2.0`)* | Paid Android call-recorder subscriptions (`$30–$60/yr`) | Ad-ridden Play Store call recorders | Sovereign, zero-ad, zero-paywall, single-APK Android 14/15 Call, VoIP, and Field Voice Memo Recorder with Whisper-first DSP and open v2 sidecar metadata feeding `aim-calendar`. |
| **[aim-mobile-backup](https://github.com/BrianV1981/aim-mobile-backup)** | `Unversioned` (`main @ 1299d0f`) | `🟢 Daily Driver` *(`61/61` unit tests + Android CI green; `Apache-2.0`)* | Cloud SMS/call backup SaaS | Manual full-dump XML exports | Sovereign Android 14/15 Incremental Delta Shipper (SMS, Binary MMS, Call Logs, and TalkerACR/AIM Recorder audio) streaming directly to `aim-calendar` over Tailscale/LAN. |
| **[aim-flight-recorder](https://github.com/BrianV1981/aim-flight-recorder)** | `v1.0.7` (`master @ 0de0aab`; `ROADMAP` `v1.0.0`) | `🟡 Daily Utility` *(Audit `C+`; `12/12` pytest + GHA CI green; `Apache-2.0`)* | Paid LLM log summarizers / token burn | Raw `jq` over multi-MB `.jsonl` caches | Deterministic, zero-token Python extractor turning noisy Antigravity & Grok CLI `.jsonl` transcripts into clean, human-readable Markdown **Flight Records** for audits and post-mortems. |
| **[aim-knowledge](https://github.com/BrianV1981/aim-knowledge)** | `Unversioned` (`main @ abe324f`) | `🟢 Public Vault` *(`Apache-2.0`; consolidated single `main`)* | Gated AI newsletters / paid courses | Scattered blog posts | Public Obsidian vault containing `123` tracked Markdown notes, architectural post-mortems (*Scribe Suicide*, *The 30% Rule*, *The Great Convergence*), and RAG 5.21 benchmark proofs. |

### 3. Agent Skills, Specialist DNA, Inter-Agent Comms & Automation

| Tool | Version | Real Status | Replaces (Paid SaaS) | Replaces (Existing OSS) | Why Use A.I.M. / Honest Caveat |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[aim-skill-library](https://github.com/BrianV1981/aim-skill-library)** | `Unversioned` (`main @ 8202b18`; A-Mail `aim-mail`) | `🟢 Daily Driver` *(Audit `A`, Pass 4; `31/31` unittest, `Apache-2.0`, Linux + Windows CI & `gitleaks`)* | Vendor-locked IDE plugin stores | Copy-pasted prompt snippets | Cross-platform Python/PowerShell installer (`Base + Vessel Override` + OpenCode `/aim-*` slash-command wrappers) deploying `15` tracked operational skills (`aim-mail` (A-Mail), `aim-audit`, `aim-handoff`, `aim-memory-wiki`, `aim-sessions`, `aim-bwrap-forge`, `aim-calc`, plus deprecated `aim-communicate` redirect) across `6` vessels (`agy`, `grok`, `opencode`, `codex`, `codex-desktop`, and `deepseek` `dsh`). |
| **[aim-mailbox](https://github.com/BrianV1981/aim-mailbox)** (`amail` / `aim-mail`) | `v0.3.5` (`main @ 404534e`) | `🟢 Live Release` *(Audit `A+`, Pass 6; `#33`–`#36` closed, `78/78` pytest, `Apache-2.0`, Linux + Windows CI & `gitleaks` green)* | Hosted multi-agent message buses | Heavy daemon/MCP agent mailers (`mcp_agent_mail`, `agent-relay`) & SQLite-only CLIs | **A-Mail** (`amail` / `aim-mail` CLI + canonical `skills/aim-mail/SKILL.md`): zero-daemon, zero-LLM, pure-Python stdlib (`0` runtime deps) JSON Maildir post office (`os.replace()`, lock-free across Windows 11 NTFS ↔ WSL2 `/mnt/c` `9P`), `11` wake drivers (`agy` Sidecar/CLI `auto(cwd)`, `codex-desktop` Host-plane MCP, `dsh-desktop` Cordis bridge, OpenCode HTTP, Grok, Codex CLI, VS Code, `Enter`-only `tmux`), `<2ms` `install-hooks` fast-path, `priority`/`--coalesce-key` lanes, and enforced `--from`/`--reply-to`, `--operator-approved`, & `max_hops=1` loop quarantine. |
| **[aim-vessel](https://github.com/BrianV1981/aim-vessel)** | `v0.1.0` (`main @ aba60d6`) | `🟡 Early Scaffold` *(`6/6` unittest + `bwrap` smoke + GHA CI green; `Apache-2.0`)* | Managed personal/concierge bot SaaS (`$20–$99/mo`) | Single-harness / vendor-locked bot wrappers | **Autopilot ("Training-Wheels") Edition of J.O.S.H.U.A.** for novices and SaaS product seats: harness-agnostic seat workspace (`profile.md`, `memory-wiki/`, `HANDOFF.md`, `conversations.db`), automatic **300k warn / 500k cliff** Baton-Relay (`GEN 1..N`) + SQLite FTS5 recall, pluggable Domain Toolpacks with Two-Tier Autonomy & `inbound_email` firewall, `personal`/`concierge`/`analyst` templates, and Linux `bwrap` launcher (`0` required deps; optional `aim-joshua` RAG). **Unfinished:** Built-in SSE chat server & live LanceDB bridge wiring are next on the roadmap. |
| **[aim-coagents](https://github.com/BrianV1981/aim-coagents)** | `Unversioned` (`main @ 4403126`) | `🟢 Active DNA Bank` *(`Apache-2.0`; Markdown validation CI green)* | Paid specialist AI SaaS seats | CrewAI / AutoGen (token-heavy chat loops) | Reusable Markdown **Personas** (`13` tracked roles) and sovereign specialist **Blueprints** (`13` tracked blueprints incl. `aim-auditor`, `python-developer`, `content-node`, `content-wordpress`, `book-coauthor`, standardized on A-Mail `amail` / `aim-mail`) that run in isolated workspaces without framework lock-in. |
| **[aim-browser](https://github.com/BrianV1981/aim-browser)** | `v1.3.1` (`master @ c6f8072`) | `🟢 Functional / Active` *(`49/49` Jest + GHA CI green, `Apache-2.0`, `#11`–`#16` closed; Hist. Audit `B−` @ `9ac967c`)* | Browserbase / Steel (`$20–$99/mo` cloud browsers) | Heavy Puppeteer / headless Playwright | Zero-Puppeteer Node.js CDP client + loopback (`127.0.0.1`) **headed/headless** Chrome daemon (`#11`–`#16` on `master`: zero-freeze `--headless=new` background `--tab` leasing, renderer unthrottling, retail `google-chrome-stable` priority, zero-VLM self-healing site maps, `--snapshot --json` telemetry, & `--request-human`). |
| **[aim-google](https://github.com/BrianV1981/aim-google)** | `v0.13.0-dev` (`main @ d7f49f4`) | `🟢 Daily Utility` *(Audit `B−`; `14/14` Go pkgs, `MIT`)* | Zapier / Make (`$20–$99/mo` Workspace glue) | Heavy OAuth MCP wrappers | Fast, script-friendly Go CLI for Gmail, Drive, Calendar, Docs, Sheets, and YouTube (customized fork of Peter Steinberger's MIT `gogcli` with A.I.M. YouTube & workflow additions). *(Install from source via `make`.)* |
| **[aim-mcp](https://github.com/BrianV1981/aim-mcp)** | `Unversioned` (`master @ 371eec1`) | `🟢 Production Server` *(`Apache-2.0`; Tests & Secret Guard CI green)* | Managed multi-tenant MCP gateways | Raw single-tenant stdio MCP bridges | Lightweight Starlette/Uvicorn multi-tenant MCP server (`Streamable HTTP /mcp` + legacy `/sse`) with C-level SQLite read-only authorizer (`sqlite3.set_authorizer`), CPU/row guards, and strict session-to-tenant binding. |

---

## 📊 Benchmarks & Standalone Open-Source Utilities

| Project | Version | License | Category | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **[aim-grammar](https://github.com/BrianV1981/aim-grammar)** | `v1.7.0` (`main @ f14ad7f`) | `Apache-2.0` | Utility | Free, local-first replacement for Grammarly — Harper WASM (`5.2ms`), WebGPU/Ollama AI, Voice DNA, Anti-AI-Slop Shield, Living Language packs & verifiable `0 B` external egress. |
| **[locomo-v2](https://github.com/BrianV1981/locomo-v2)** | `v2.1.0-stable` (`main @ 63d8fe0`) | `CC-BY-NC-4.0` | Benchmark | Community-corrected, 100% solvable edition of the LoCoMo long-term conversational memory benchmark (fixes 99 ground-truth hallucinations and 82 dead image links). |
| **[locomo-visual-ground-truth](https://github.com/BrianV1981/locomo-visual-ground-truth)** | `Unversioned` (`main @ b69baf6`) | Dataset | Benchmark | Visual ground-truth dataset (`774` images) and multi-model OCR translation cache for LoCoMo. |
| **[aim-aerospace-benchmark](https://github.com/BrianV1981/aim-aerospace-benchmark)** | `v1.53.0` (`main @ 7b7c3fa`) | `MIT` | Benchmark | Empirical aerospace orbital-mechanics debugging benchmark sandbox. |
| **[aim-benchmark-oracle](https://github.com/BrianV1981/aim-benchmark-oracle)** | `Unversioned` (`main @ 2d2fea8`) | `MIT` | Benchmark | Orbital Delta-V ($\Delta v$) reference calculator and oracle test suite. |
| **[Ad-Free-SMS-Backup-Restore](https://github.com/BrianV1981/Ad-Free-SMS-Backup-Restore)** | `v1.0` (`master @ c5eb5b1`) | `GPL-3.0` | Utility | Clean, ad-free native Android (Kotlin + Jetpack Compose) SMS/MMS backup and restore utility. |
| **[opensitebackup](https://github.com/BrianV1981/opensitebackup)** | `v0.1.0-alpha.2` (`main @ a06d394`) | `GPL-3.0` | Utility | Self-hosted website backup and verified restore-drill pipeline (`GPL-3.0` going forward; `v0.1.0-alpha.*` tags `MIT`). |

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
<summary><strong>🪦 Deprecated, Consolidated & Legacy Repositories (15 Historical Repos — Click to Expand)</strong></summary>

<br>

These earlier single-CLI vessels, concept specs, and prototypes were superseded during **The Great Convergence** into **[aim-joshua](https://github.com/BrianV1981/aim-joshua)**, **[aim-skill-library](https://github.com/BrianV1981/aim-skill-library)**, and **[aim-mailbox](https://github.com/BrianV1981/aim-mailbox)**. They remain online solely as historical references:

- **[aim-chalkboard](https://github.com/BrianV1981/aim-chalkboard)** — Early Git-backed async Markdown dropbox PoC ("The Swarm Post Office"); superseded by **[aim-mailbox](https://github.com/BrianV1981/aim-mailbox)** (A-Mail `amail` / `aim-mail`; legacy `aim-communicate` retired).
- **[aim-boardroom](https://github.com/BrianV1981/aim-boardroom)** *(`Unversioned`, `main @ 87f6713`, Closeout `D`)* — Unbuilt `0`-LOC 4-pane moderator concept spec (`VISION_AND_ARCHITECTURE.md`, `INDUSTRY_AUDIT.md`); visual fleet supervision moved into **[aim-connect](https://github.com/BrianV1981/aim-connect)** and **[aim-office](https://github.com/BrianV1981/aim-office)**, while cross-harness message routing shipped in **[aim-mailbox](https://github.com/BrianV1981/aim-mailbox)**.
- **[agy-joshua](https://github.com/BrianV1981/agy-joshua)** *(Archived)* — Legacy Windows 11 PowerShell prototype; merged into `aim-joshua` (`v1.1.0+`).
- **[aim-agy](https://github.com/BrianV1981/aim-agy)** — Legacy Antigravity CLI vessel; superseded by `aim-joshua`.
- **[aim-antigravity](https://github.com/BrianV1981/aim-antigravity)** — Earlier Antigravity IDE-line vessel; superseded by `aim-joshua`.
- **[aim-grok](https://github.com/BrianV1981/aim-grok)** — Legacy Grok CLI vessel; superseded by `aim-joshua`.
- `aim-opencode` *(private)* — Legacy OpenCode CLI vessel; superseded by `aim-joshua`.
- **[aim-codex](https://github.com/BrianV1981/aim-codex)** — Legacy OpenAI Codex CLI vessel; superseded by `aim-joshua`.
- **[aim-claude](https://github.com/BrianV1981/aim-claude)** — Retired Anthropic-line vessel; superseded by `aim-joshua`.
- `aim-skills` *(private)* — Legacy skills index; replaced by `aim-skill-library`.
- **[aim-calc-skill](https://github.com/BrianV1981/aim-calc-skill)** — Standalone calculator skill (`aim-calc` now ships inside `aim-skill-library`).
- **[aim](https://github.com/BrianV1981/aim)** — Original March 2026 Gemini CLI framework.
- `aim-wiki` *(removed)* — Earlier public Obsidian vault; fully consolidated into **[aim-knowledge](https://github.com/BrianV1981/aim-knowledge)**.
- **[aim-swarm](https://github.com/BrianV1981/aim-swarm)** — Legacy Python swarm factory.
- **[claw95](https://github.com/BrianV1981/claw95)** — Archived early multi-agent `tmux` proof-of-concept ("Claw95 / Synapse").

</details>
