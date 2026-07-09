# Current State
Last updated: 2026-07-09

## What this is
Master copy of the global protocol-os skill + staging ground for system-wide upgrade prompts. The live skill runs from `~/.claude/skills/protocol-os/`; edits here do nothing until copied there.

## Working now
- Global skill installed at `~/.claude/skills/protocol-os/` (2026-07-07) and active in every project. **v2 "token-thrift" since 2026-07-09**: checkpoint-based cadence (no per-step NEXT_STEP/BOARD rewrites, Status Block only at checkpoints, sessions run long), SKILL.md 3.8KB, onboarding in references/flows.md, brain-integration.md read on demand. v1 paste blocks in other projects self-upgrade at their next checkpoint via the supersede clause (Iron Rule 7). Reason: /protocol-os was 36% of all Claude Code usage.
- `system-upgrade-prompts.md` Builds 1–3 executed on the Mac (2026-07-08): **decoder** (with `--depth` dial), **harvest** (+ `~/component-library/`), **history-miner** (+ retention guard `cleanupPeriodDays: 9999`, weekly backup script `~/tools/history-backup/backup.sh`, miner at `~/tools/history-miner/`). Addenda A–C folded into the prompts file.
- **SKILLS-MANUAL.md** — the human's come-back-later guide to the whole ecosystem (phrases, paths, decisions).
- This repo is decoded: `decoder/DECODED.md` + `COMPONENTS.md` + `DECODED.html` (the visual-mode design reference — first ever `--visual` output).

## In progress
- launchd backup job `com.saya.claude-history-backup`: plist + script created and verified by one manual run, but **not yet loaded** — auto-mode blocked `launchctl bootstrap`; human must run it once (see Next actions).

## Known problems
- README.md describes a `skill/protocol-os/` subfolder layout, but the repo actually keeps SKILL.md etc. at the root — docs drift, harmless. Installed copy verified byte-identical to these master files (2026-07-08).
- Repo is not a git repository — no history, no remote backup of the master copy.

## Open questions
- Should decoder get a real visual dashboard app, or is the built-in `decode --visual` (self-contained HTML per project) enough? (Current stance: skill is enough; revisit after a few decodes.)

## Next actions
1. Human: `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.saya.claude-history-backup.plist` to arm the weekly backup.
2. Watch the Claude Code usage panel ~1 week: /protocol-os share should fall from 36% well under 10% with the v2 cadence; tighten further if not.
3. Run "decode this project" + "mine my history" in a couple of real projects to shake out the new skills.
4. Build 4 "verbatim" (Windows dictation app) in its own session on the tower — Addendum C is its launcher spec.
