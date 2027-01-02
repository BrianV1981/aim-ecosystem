# YouTube & Content Strategy

Living playbook for promoting the A.I.M. Ecosystem across the A.I.M. YouTube channel and companion content formats. Update this page via `/aim-memory-wiki` as the Operator locks in channel voice, formats, metrics, and published episodes.

## Channel Profile & Production Model (Locked `2027-01-01`)
- **Channel Name / Handle:** **Actual Intelligent Memory (`@ActualIntelligentMemory`)** — https://www.youtube.com/@ActualIntelligentMemory
- **Target Audience:** Builders, indie developers, homelab / self-hosters, and AI power users tired of SaaS seat fees and vendor lock-in.
- **Production Architecture (Dedicated Local `aim-studio` `v2.0.0` Ultimate Unified Video Studio on `:8792`):** Code-driven, **Code-Shared / Data-Isolated** Python video factory (`~/aim-agents/aim-studio`, `36/36` `pytest` green, pluggable `--profile-config <json>` across `emerald-matrix`, `slate-amber`, `mahogany-gold`, `b2b-navy` palettes so `aim-ecosystem` stays a clean public catalog with zero cross-project data bleed).
  - **Stage 1 (Default Baseline — 100% Feature-Matched Live Action + 30fps Animated Data Charts, Zero Camera, Zero AI-Slop Voiceovers):** Real 30fps `.mp4` captures of working A.I.M. tools in live action (`aim-connect` `CHAT VIEW` ↔ `RAW TERM` flip, Co-Pilot `BROWSER` `:9222` split-pane streaming, `HANDOFF.md`/`Wiki Index`/Monaco/`GIT DIFF`, `FORENSICS` + Baton-Relay `HISTORY`, `aim-grammar` 1-click live typo healing + `0 B` firewall, `aim-calendar` Exocortex, and `aim-joshua` CLI hybrid recall) paired with **pure-Python `Pillow` + `NumPy` → `30fps` `rgb24` FFmpeg animated motion-graphic charts** (`charts.py`: `comparative_bars`, `criteria_matrix`, `thermal_trajectory`, `evolution_timeline`). Composited inside **zero-occlusion Emerald Matrix bezels** (`1568x882` `16:9` & centered eye-level `1040x585` `9:16` with integrated header `18px` above and **one single streamlined widescreen-matched bottom infographic card** `31px` below — zero duplicate vertical bullet stacks!), 5-preset `120s` `48 kHz` stereo synth bank (`<3s` lossless `-c:v copy` remuxing on `:8792`), and a mandatory **`[OPERATOR-GREENLIT PUBLISH]`** review gate on `http://127.0.0.1:8792/` before `aim-social-studio` publishes anywhere.
  - **Stage 2 (Optional Narrated Walkthroughs & Voiced Vertical Shorts):** Pre-GPU dual-copy (`display_script` vs `tts_script`) dialogue & pronunciation linter (`linter.py`), isolated 1-process-per-voice Windows `RX 9070 XT` ROCm `Qwen3-TTS-1.7B` baker (`voice_baker.py`: `max_new_tokens=300` on native NVMe temp, 3-pass BS.1770 `-16.0 LUFS` mastering, `<= -40 dBFS` final-30ms EOS-cliff gate, `160`-bar `[1]–[6]` hotkey waveform casting deck, and `0ms` master-clock `-28 LUFS` sidechain-ducked BGM + `-46 LUFS` room-air mixer), and locked **`9:16` Vertical Voice Caption Pill Engine** (`captions.py`: `1080x260` RGBA pills @ `strip_y=1142`, `y <= 1360` TikTok bottom safe floor, `safe_cx=47.5%` clamped to `x in [28..940]` clearing Shorts/TikTok right-rail icons `x > 945`, `42px` bold + `3px` black stroke, punch-word & karaoke modes, humanized `.srt` + `_autosync.txt` sidecars).
- **Link-Throttled Social Rule (e.g., Facebook Groups):** Publish zero-link, zero-dot-TLD posts directing readers to search Google for `"aim-ecosystem brianv1981"` (or specific project names like `"aim-joshua brianv1981"` / `"aim-calendar brianv1981"`).

## Proposed Content Pillars
1. **A.I.M. Stack Spotlights & Live Demos:** End-to-end walkthroughs of real tools (`aim-connect` mobile cockpit, `aim-calendar` Exocortex & AI Office Manager, `aim-joshua` cross-harness memory baton pass + `--mode vessel` autopilot, `aim-office` pixel visualizer, `aim-grammar` `0 B` privacy replacement, `aim-md` `$0` Knowledge OS).
2. **AI Engineering Architecture & Principles:** Deep dives on *The 30% Context Rule*, *Why `/compact` Causes Amnesia*, *Zero-Token Determinism*, *Adversarial Agent Auditing*, and *"Code-Shared, Data-Isolated" Sovereign Per-Project Memory* (`~/.aim/engine` shared runtime + fail-closed per-project `memory_lance` + DataJack `.parquet` ROMs & A-Mail).
3. **Honest Comparisons (Self-Hosted vs. Cloud SaaS):** Product-truth teardowns comparing A.I.M. tools against paid alternatives (Grok Bot, OpenClaw, Mem0/Zep, Termius, Grammarly) — always stating honest DIY trade-offs alongside wins.
4. **AI News, Benchmarks & Build-in-Public:** Covering major AI model/CLI releases, live benchmark tests (e.g., LoCoMo / LongMemEval / JFLEG), and real multi-agent workflows built live.

## Radical Product-Truth Editorial Rules
- **Verify Every Claim:** Never quote outdated version numbers, test counts, or benchmark numbers from memory — check [README.md](../../README.md) or run the repo live before scripting.
- **J.O.S.H.U.A. Memory Framing Guardrail ("Code-Shared, Data-Isolated"):** Never describe `aim-joshua` as wiring separate projects into one global writable LanceDB. Always emphasize that **only `~/.aim/engine` is shared globally**, while **every project / `--mode vessel` seat owns its own fail-closed short-term (`HANDOFF.md` / `conversations.db`) and long-term (`memory-wiki/` → isolated per-project `memory_lance`) brain** shared across CLIs *within* that project (with cross-project knowledge moving via read-only DataJack `.parquet` ROM cartridges, opt-in `AIM_UMBRELLA_SCAN=1`, and A-Mail).
- **Feature-Matched Live Action Only:** Every beat in a promo video must show that exact feature actively happening on screen (`30fps` live capture with zero top/bottom HUD occlusion and zero private client/personal leaks).
- **No Vaporware:** Explicitly label alpha/pre-release or DIY limitations (e.g., `opensitebackup` `v0.1.0-alpha.2`, Linux/`tmux` setup curves) rather than presenting roadmap items as shipped.
- **Public Repo Hygiene:** Keep all scripts, outlines, and notes in this repo free of private client verticals, credentials, or local host user paths.

## Episode & Campaign Pipeline (Wave 1 — 6 Flagships First)
*(Executed by the local `aim-studio` video factory agent; release updates routed via A-Mail.)*

| # | Working Title / Topic | Pillar | Status | Notes |
|---|---|---|---|---|
| 0 | **`ep00-aim-ecosystem-live-tour` — Full Ecosystem Live Tour** | Channel Intro | Rendered (`:8792` Review Gate) | 7 real 30fps live-action clips + 30fps animated `chart_01` economics bars (`90.1s` 16:9 / `72.2s` 9:16), streamlined eye-level `9:16`, `02_obsidian_pulse_104bpm.wav` |
| 1 | **`ep01-aim-connect` (`v2.1.0`) — Flagship Cockpit** | Flagship Spotlight | Rendered (`:8792` Review Gate) | Real authenticated live-action `clip_01`–`clip_04` + 30fps animated `chart_02` diagnostic matrix (`73.0s` 16:9 / `64.0s` 9:16), streamlined eye-level `9:16` |
| 2 | **`ep02-aim-calendar` (`v1.5.0`) Co-Flagship Exocortex** | Convergence Hub | Queued | Live Exocortex + AI Office Manager & Scoped MCP convergence story |
| 3 | **`ep03-aim-joshua` (`v1.11.1`) Code-Shared, Data-Isolated Brains** | Architecture / Demo | Queued | Live CLI capture (`./aim demo`, `./aim search`, `--mode vessel`, DataJack `.parquet` ROMs) |
| 4 | **`aim-grammar` (`v1.9.8`) `0 B` Egress Writing Suite** | Honest Comparison | Queued | Offline Rust/WASM typing + `0 B` CDP egress proof vs. cloud grammar SaaS |
| 5 | **`aim-md` (`v0.5.0`) Paywall-Free Knowledge OS** | Flagship Spotlight | Queued | Local PWA + Tauri v2 + `.canvas` + `$0` QR E2EE sync & `aim-md-mcp` |
| 6 | **`aim-recorder` (`v1.1.1`) + `aim-mobile-backup` (`v0.8.1`)** | Android Exocortex | Queued | Zero-Play-Services call mastering + 4-stream delta pipeline into local Whisper |

## Related Pages
- [Ecosystem Overview](ecosystem-overview.md)
- [Memory Wiki Index](../index.md)
