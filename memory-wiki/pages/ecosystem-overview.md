# A.I.M. Ecosystem Overview

> **Source of Truth:** Always cross-check exact versions, test counts, audit grades, and comparisons against the root [README.md](../../README.md) before publishing any script, graphic, or claim.

## Core Thesis
**"Own your stack. Don't rent a seat."**

A.I.M. (*Actual Intelligent Memory*) is a self-hosted, Apache-2.0 open-source ecosystem (with brand/trademark boundaries via `NOTICE`; `aim-google` remains `MIT` per upstream `gogcli`) for running, supervising, and auditing long-horizon AI coding agents on your own hardware—from any browser or phone—with zero vendor lock-in or monthly seat fees.

## Five Differentiating Principles (High-Signal Video Hooks)
1. **Any Model, Any Harness, One Shared Project Brain:** Bind Antigravity, Grok CLI, OpenCode, Codex, Claude Code, Cursor, or local Ollama to the exact same `HANDOFF.md` + SQLite `FTS5` short-term memory and local `LanceDB` + `memory-wiki/` long-term memory (`aim-joshua`).
2. **Clientless Sovereignty:** Control your bare-metal `tmux` agent fleet, split Monaco IDE, diffs, embedded Co-Pilot Browser, and `🔊` neural TTS from any phone or desktop browser behind 3FA/WebAuthn and optional E2EE (`aim-connect`).
3. **The 30% Context Rule:** Replace lossy `/compact` context compression with conscious Markdown wikis (`memory-wiki/`) and crisp `HANDOFF.md` baton passes to fresh `<10%` context sessions.
4. **Zero-Token Determinism:** "Python for autonomic work, LLMs for reasoning" — deterministic transcript parsing (`aim-flight-recorder`), local hybrid vector+BM25 recall (`aim-memory`), and `git worktree` isolation run at `$0` token cost.
5. **Adversarial Verification:** Seal raw session transcripts into an encrypted Blackbox Vault and grade repositories empirically (`F` → `A+`) with a hostile peer auditor (`aim-coagents` + `aim-skill-library`).

## Core Stack Map
| Layer | Flagship Repo | Role |
| :--- | :--- | :--- |
| **Daily Driver Cockpit** | `aim-connect` (`v2.1.0`, Grade `A`) | #1 Flagship browser/mobile cockpit for `tmux` fleets, Co-Pilot Browser, VS Code-grade File Browser, Monaco IDE, and `🔊` TTS |
| **Operational Exocortex & AI Office Manager** | `aim-calendar` (`v1.5.0`, Pass 5 Grade `A`) | Co-Flagship convergence hub (`main @ 1e79ca4`, `158/158` pytest): unites `aim-recorder` + `aim-mobile-backup` (`:8765` Delta Sync v1.1), OOM-shielded Whisper `large-v3` + Pyannote 3.1, `locomo-v2` vision, isolated IMAP/OAuth email vaults & business clusters, bi-directional Google Calendar, built-in **AI Office Manager SSE Analyst** (Macro Studio `#63`, `300k/500k` Baton-Relay, Two-Tier `[Approve]` gates, 60s Focus Queue + `ntfy`), standalone Emerald Matrix Web UI/PWA (`:8766`, `aim-plugin.json`), hardened **9-Tool Scoped MCP (`:8767/mcp`)**, and LanceDB + plain `YYYY-MM-DD.md` Daily Notes |
| **Repo Exoskeleton OS** | `aim-joshua` (`v1.11.0` PyPI & GitHub Release, Grade `A+`) | Unified kernel (`tag v1.11.0 @ ce0b50c`, `main @ ef555f6`, console scripts `aim`, `aim-vessel`, `aim-joshua-mcp`): natively unifies Vessel Mode (`--mode vessel`, `install-vessel.sh`/`install-vessel.ps1`, `./aim vessel`, `./aim seat-backup`), shared `~/.aim/engine` (`v1.11.0`, WSL2 + Win11) LanceDB MCP + unified `history.db` FTS5 session recall, `<50ms` `./aim recall-hook`, `./aim engine serve` loopback Streamable-HTTP daemon & auto-compaction, `./aim demo`, `make bench` (LoCoMo `96.92%` lex / `94.85%` hybrid Recall@10; code retrieval `100%`), `memory-wiki/`, `HANDOFF.md`, GitOps worktrees, Blackbox Vault (`228` passed / `1` skipped, `56.89%` cov, `pip-audit 0` CVEs, `SECURITY.md`, 4-leg CI, PEP 740 PyPI, Apache-2.0 + `NOTICE`) |
| **Autopilot Edition** | `aim-vessel` (`v0.1.0` Pre-release; unified into `aim-joshua v1.11.0`) | Training-wheels / autopilot edition of J.O.S.H.U.A. (auto `300k/500k` Baton-Relay, zero GitOps) — now unified natively into `aim-joshua --mode vessel` |
| **Inter-Agent Mail** | `aim-mailbox` (`v0.3.6` PyPI & GitHub Release, Grade `A+`) | A-Mail (`amail` / `aim-mail`) zero-daemon cross-OS Maildir post office (`13` wake drivers incl. `grokbot-webhook` & offline-verified `muse-cli`, `86/86` pytest, `SHA256SUMS.txt`, `#37`/`#38`/`#40` ghost-doorbell, `BUSY_DEFERRED` & `TMUX_SESSION_OFFLINE` guards) |
| **2.5D Fleet Visualizer** | `aim-office` (`v1.0.1`, Grade `A`) | Isometric pixel-art visualizer for live `tmux` agents, 30% context HUD, and A-Mail couriers |
| **Memory & Android Capture** | `aim-memory` (`v1.0.1`), `aim-recorder` (`v1.1.1`, Grade `A`), `aim-mobile-backup` (`v0.8.1`, Grade `A+`) | Standalone RAG 5.21 engine (`95.6%` LongMemEval) + zero-Play-Services Android/Wear OS capture (`aim-recorder`) and 4-stream incremental Delta Shipper (`aim-mobile-backup`) feeding directly into `aim-calendar` |
| **Writing, Knowledge & Local Tools** | `aim-grammar` (`v1.9.7`, Pass 28 `A+`), `aim-md` (`v0.4.0`, Grade `A`), `aim-browser` (`v1.3.1`), `aim-google` (`v0.13.0-dev`), `aim-mcp` (`v1.0.0`) | 5-workspace zero-daemon local writing/grammar/`.aim-pack.json` macro suite (`209/209` Vitest, `13/13` assets, `0 B` egress), Obsidian-compatible paywall-free Markdown/`.canvas` Knowledge OS (`109/109` tests, `aimpair1:` QR E2EE sync, `$0` static publish, 12-tool `aim-md-mcp`), CDP browser engine, Go Workspace CLI (`7` assets), multi-tenant MCP |
| **Skills, DNA & Lore** | `aim-skill-library`, `aim-coagents`, `aim-knowledge` | Cross-vessel skill packs, specialist blueprints/personas, and public architectural vault |

## Related Pages
- [YouTube & Content Strategy](youtube-content-strategy.md)
- [Memory Wiki Index](../index.md)
