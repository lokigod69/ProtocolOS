# Session Log
Newest first. Append-only — entries are never rewritten.
When this file exceeds ~300 lines, move the oldest half to `archive/log-2026.md`.

## 2026-08-05 — Sync push: both repos to GitHub main
- **Changed:** Housekeeping only. Committed pending VS Code theme tweak (.vscode/settings.json) and pushed it plus the previously unpushed v2.2 pulse-emitter commit (39d02d2) to origin/main (now 702f60b). Also pushed SecondBrainOS: committed PROJECTS.md registering ~30 new project brains (now f94e306 on lokigod69/SecondBrain). Verified installed skills vs repos: brain-init/save/audit byte-identical; protocol-os SKILL.md differs only by the deliberate Windows/Mac path split (left alone per memory).
- **Files:** .vscode/settings.json; D:\CODING\SecondBrainOS\PROJECTS.md
- **Commits:** 702f60b (theme), f94e306 (SecondBrain)
- **Open:** none from this session.

## 2026-07-09 (later) — v2.1 delegation layer; repo pushed to GitHub
- **Changed:** (1) Repo git-initialized and pushed to github.com/lokigod69/ProtocolOS (public, main) after fixing stale INSTALL_PROMPT.md/README.md (they described a v1 `skill/protocol-os/` subfolder that never matched the flat root layout). Windows install = clone + paste INSTALL_PROMPT.md. (2) v2.1: new `delegation.md` reference + 2-line conditional section in SKILL.md — top-tier main model (Fable/Opus) auto-delegates execution to codex (`codex:rescue`, strongest configured GPT) and sonnet/opus subagents, keeps architecture/prompt-writing/ALL verification/protocol+brain writes itself; deactivates silently on cheap models or executor-less machines; removable with one sentence ("drop delegation"). Motivated by field reports that Fable-as-coordinator matches Fable-as-worker at ≤half the quota. Quality rule explicit: token conservation never outranks output quality.
- **Files:** delegation.md (new), SKILL.md, INSTALL_PROMPT.md, README.md, CHANGELOG.md (+ v1.0 date fix), .gitignore — mirrored to ~/.claude/skills/protocol-os/; memory/*, protocol/*
- **Commits:** 1013fea (v2 initial), 76ecf6f (log line), + v2.1 commit this session
- **Open:** codex plugin must exist on Windows for delegation to activate there (it does, per human). When Fable leaves the subscription: "change protocol-os: drop delegation".

## 2026-07-09 — protocol-os v2 "token-thrift": skill was eating 36% of usage
- **Changed:** Rewrote the global skill after Claude Code usage stats attributed 36% of tokens to /protocol-os. SKILL.md 6.4KB→3.8KB (onboarding flows extracted to new references/flows.md, read only at onboarding/kickoff); all references compressed ~50%; brain hot-path facts (resume reads INDEX+STATE only; checkpoint = brain save first) folded into SKILL.md so brain-integration.md is no longer read every session. Cadence redesign: NEXT_STEP/BOARD rewrites + Status Block now ONLY at checkpoints (context ~70% / session end / human-gate / risky action); between checkpoints one protocol/LOG.md line per step; sessions keep working instead of stop-and-report. Supersede clause auto-upgrades v1 paste blocks in all projects at their next checkpoint. Mirrored to runtime, verified byte-identical.
- **Files:** SKILL.md, modes.md, templates.md, workstreams.md, brain-integration.md, flows.md (new), CHANGELOG.md — root + `~/.claude/skills/protocol-os/`; protocol/{NEXT_STEP,BOARD,LOG}.md; memory/{LOG,STATE,DECISIONS}.md
- **Commits:** none — repo is not under git
- **Decided:** see [[DECISIONS]] 2026-07-09
- **Open:** hot-path instruction load cut ~65%; total usage share should drop far more once fewer sessions/rewrites compound. Re-check the usage panel in ~a week.

## 2026-07-08 (later) — Manual written; this repo decoded (with visual)
- **Changed:** Wrote SKILLS-MANUAL.md (the come-back-later guide: all invocation phrases, output locations, decisions). Ran decoder on this repo itself: decoder/DECODED.md (L0–L3), COMPONENTS.md (7 components, 5 EASY / 1 MEDIUM / 1 TANGLED), DECODED.html (self-contained visual, light+dark, opened in browser for design review). Verified master copies byte-identical to installed skill — removed the ⚠️ unverified divergence flag from STATE.md.
- **Files:** SKILLS-MANUAL.md; decoder/{DECODED.md,COMPONENTS.md,DECODED.html}; memory/STATE.md
- **Commits:** none — repo is not under git
- **Open:** human verdict on DECODED.html design pending; launchctl bootstrap still pending from earlier.

## 2026-07-08 — Builds 1–3 installed system-wide; brain installed in this repo
- **Changed:** Folded Addenda A–C into system-upgrade-prompts.md (Build 4 moved to backlog as its-own-session item). Installed global skills: `decoder` (L0–L3 decode + COMPONENTS.md + `--depth` 1–5 dial + optional `--visual` HTML), `harvest` (+ `~/component-library/` with INDEX.md), `history-miner` (wraps `~/tools/history-miner/miner.py`, built by a Sonnet subagent). History guard: `cleanupPeriodDays: 9999` in ~/.claude/settings.json; `~/tools/history-backup/backup.sh` + launchd plist `com.saya.claude-history-backup` (weekly Mon 11:00, 12 snapshots kept); one manual run verified (353 files → ~/Backups/claude-history/2026-07-08/). Installed Second Brain into this repo.
- **Files:** system-upgrade-prompts.md; ~/.claude/skills/{decoder,harvest,history-miner}/; ~/component-library/INDEX.md; ~/tools/history-backup/backup.sh; ~/Library/LaunchAgents/com.saya.claude-history-backup.plist; memory/*; AGENTS.md; CLAUDE.md
- **Commits:** none — repo is not under git
- **Decided:** see [[DECISIONS]] 2026-07-08 (×3)
- **Open:** launchd job not yet loaded (auto-mode blocked `launchctl bootstrap`; human runs it once). Verbatim (Build 4) pending on the Windows tower.

## 2026-07-07 — Initial install of protocol-os (reconstructed)
- **Changed:** protocol-os skill authored here and installed globally to ~/.claude/skills/protocol-os/ alongside the SecondBrainOS brain skills.
- **Files:** SKILL.md, modes.md, templates.md, workstreams.md, brain-integration.md, INSTALL_PROMPT.md, README.md, CHANGELOG.md
- **Open:** ⚠️ reconstructed from file dates and the user-level memory index; no session record in this repo.
