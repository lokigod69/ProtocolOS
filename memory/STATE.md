# Current State
Last updated: 2026-07-09

## What this is
Master copy of the global protocol-os skill + staging ground for system-wide upgrade prompts. The live skill runs from `~/.claude/skills/protocol-os/`; edits here do nothing until copied there.

## Working now
- Global skill installed at `~/.claude/skills/protocol-os/` (2026-07-07) and active in every project. **v2 "token-thrift" since 2026-07-09**: checkpoint-based cadence (no per-step NEXT_STEP/BOARD rewrites, Status Block only at checkpoints, sessions run long), onboarding in references/flows.md, brain-integration.md read on demand. v1 paste blocks in other projects self-upgrade at their next checkpoint via the supersede clause (Iron Rule 7). Reason: /protocol-os was 36% of all Claude Code usage.
- **v2.1 delegation layer (2026-07-09, removable):** references/delegation.md + conditional SKILL.md section — a top-tier main model (Fable/Opus) auto-delegates execution to codex/sonnet/opus executors and keeps architect+reviewer+guarantor duties; silently inactive elsewhere. Remove when Fable leaves the subscription: "change protocol-os: drop delegation".
- Repo is now a **git repo pushed to github.com/lokigod69/ProtocolOS** (public). Install on any machine: clone, paste INSTALL_PROMPT.md. Windows machine still runs v1 → pull + reinstall pending.
- `system-upgrade-prompts.md` Builds 1–3 executed on the Mac (2026-07-08): **decoder** (with `--depth` dial), **harvest** (+ `~/component-library/`), **history-miner** (+ retention guard `cleanupPeriodDays: 9999`, weekly backup script `~/tools/history-backup/backup.sh`, miner at `~/tools/history-miner/`). Addenda A–C folded into the prompts file.
- **SKILLS-MANUAL.md** — the human's come-back-later guide to the whole ecosystem (phrases, paths, decisions).
- This repo is decoded: `decoder/DECODED.md` + `COMPONENTS.md` + `DECODED.html` (the visual-mode design reference — first ever `--visual` output).

## In progress
- launchd backup job `com.saya.claude-history-backup`: plist + script created and verified by one manual run, but **not yet loaded** — auto-mode blocked `launchctl bootstrap`; human must run it once (see Next actions).

## Known problems
- Git commits are attributed to the auto-detected identity `saya@Quans-Mac-mini.local`, not the GitHub account email — cosmetic.

## Open questions
- Should decoder get a real visual dashboard app, or is the built-in `decode --visual` (self-contained HTML per project) enough? (Current stance: skill is enough; revisit after a few decodes.)

## Next actions
1. Human: on the Windows machine, `git clone https://github.com/lokigod69/ProtocolOS.git` (or pull into the existing v1 folder) and paste INSTALL_PROMPT.md into the coding agent → v2.1 installed system-level there.
2. Human: `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.saya.claude-history-backup.plist` to arm the weekly backup.
3. Watch the Claude Code usage panel ~1 week: /protocol-os share should fall from 36% well under 10% with the v2 cadence; tighten further if not. Also watch whether delegation holds the quality bar — if executor output disappoints, sharpen delegation.md's keep-list.
3. Run "decode this project" + "mine my history" in a couple of real projects to shake out the new skills.
4. Build 4 "verbatim" (Windows dictation app) in its own session on the tower — Addendum C is its launcher spec.
