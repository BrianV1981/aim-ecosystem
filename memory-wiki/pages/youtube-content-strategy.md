# YouTube & Content Strategy

Living playbook for promoting the A.I.M. Ecosystem across the A.I.M. YouTube channel and companion content formats. Update this page via `/aim-memory-wiki` as the Operator locks in channel voice, formats, metrics, and published episodes.

## Channel Profile & Production Model (Locked `2027-01-01`)
- **Channel Name / Handle:** **Actual Intelligent Memory (`@ActualIntelligentMemory`)** — https://www.youtube.com/@ActualIntelligentMemory
- **Target Audience:** Builders, indie developers, homelab / self-hosters, and AI power users tired of SaaS seat fees and vendor lock-in.
- **Production Architecture (Dedicated Local `aim-studio` Agent):** Code-driven **Automated Video Factory** (isolated local co-agent repo so `aim-ecosystem` stays a clean public catalog).
  - **Stage 1 (Default Baseline — Zero Camera, Zero AI-Slop Voiceovers):** Automated scripted Playwright/Chromium captures of live synthetic demos (`aim-connect`, `aim-calendar`) and deterministic terminal captures (`vhs`/`asciinema` for `aim-joshua` `./aim demo`) wrapped in **Emerald Matrix** kinetic captions, honest SaaS comparison cards, and bespoke royalty-free **Google Flow** music (`60–90s` launch clips for YouTube Shorts, Reddit, X, Facebook, and GitHub READMEs).
  - **Stage 2 (Optional Narrated YouTube Walkthroughs, `2–4 min`):** Same declarative storyboard schema with an optional voice/avatar track — openly stylized **J.O.S.H.U.A. System Briefing** host (Google Flow character bookend/HUD + calm, dry local Qwen voice synthesis). Never generic "fake human YouTuber" AI narration.
- **Link-Throttled Social Rule (e.g., Facebook Groups):** Publish zero-link, zero-dot-TLD posts directing readers to search Google for `"aim-ecosystem brianv1981"` (or specific project names like `"aim-joshua brianv1981"` / `"aim-calendar brianv1981"`).

## Proposed Content Pillars
1. **A.I.M. Stack Spotlights & Live Demos:** End-to-end walkthroughs of real tools (`aim-connect` mobile cockpit, `aim-calendar` Exocortex & AI Office Manager, `aim-joshua` cross-harness memory baton pass + `--mode vessel` autopilot, `aim-office` pixel visualizer, `aim-grammar` `0 B` privacy replacement, `aim-md` `$0` Knowledge OS).
2. **AI Engineering Architecture & Principles:** Deep dives on *The 30% Context Rule*, *Why `/compact` Causes Amnesia*, *Zero-Token Determinism*, *Adversarial Agent Auditing*, and *Cross-Harness Shared Memory*.
3. **Honest Comparisons (Self-Hosted vs. Cloud SaaS):** Product-truth teardowns comparing A.I.M. tools against paid alternatives (Grok Bot, OpenClaw, Mem0/Zep, Termius, Grammarly) — always stating honest DIY trade-offs alongside wins.
4. **AI News, Benchmarks & Build-in-Public:** Covering major AI model/CLI releases, live benchmark tests (e.g., LoCoMo / LongMemEval / JFLEG), and real multi-agent workflows built live.

## Radical Product-Truth Editorial Rules
- **Verify Every Claim:** Never quote outdated version numbers, test counts, or benchmark numbers from memory — check [README.md](../../README.md) or run the repo live before scripting.
- **No Vaporware:** Explicitly label alpha/pre-release or DIY limitations (e.g., `opensitebackup` `v0.1.0-alpha.2`, Linux/`tmux` setup curves) rather than presenting roadmap items as shipped.
- **Public Repo Hygiene:** Keep all scripts, outlines, and notes in this repo free of private client verticals, credentials, or local host user paths.

## Episode & Campaign Pipeline (Wave 1 — 6 Flagships First)
*(Executed by the local `aim-studio` video factory agent; release updates routed via A-Mail.)*

| # | Working Title / Topic | Pillar | Status | Notes |
|---|---|---|---|---|
| 1 | **`aim-connect` (`v2.1.0`) — Pilot #1** | Flagship Spotlight | Next Up (`aim-studio`) | Automated capture of live GitHub Pages demo + Emerald Matrix kinetic captions + Google Flow music |
| 2 | **`aim-calendar` (`v1.5.0`) Co-Flagship Exocortex** | Convergence Hub | Queued | Live interactive demo + AI Office Manager & Scoped MCP convergence story |
| 3 | **`aim-joshua` (`v1.11.1`) Shared Cross-Harness Brain** | Architecture / Demo | Queued | Scripted terminal capture (`./aim demo`, `./aim search`, `--mode vessel`) |
| 4 | **`aim-grammar` (`v1.9.8`) `0 B` Egress Writing Suite** | Honest Comparison | Queued | Offline Rust/WASM typing + `0 B` CDP egress proof vs. cloud grammar SaaS |
| 5 | **`aim-md` (`v0.5.0`) Paywall-Free Knowledge OS** | Flagship Spotlight | Queued | Local PWA + Tauri v2 + `.canvas` + `$0` QR E2EE sync & `aim-md-mcp` |
| 6 | **`aim-recorder` (`v1.1.1`) + `aim-mobile-backup` (`v0.8.1`)** | Android Exocortex | Queued | Zero-Play-Services call mastering + 4-stream delta pipeline into local Whisper |

## Related Pages
- [Ecosystem Overview](ecosystem-overview.md)
- [Memory Wiki Index](../index.md)
