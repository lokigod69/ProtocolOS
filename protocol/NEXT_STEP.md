# NEXT STEP — ProtocolOS/main — updated 2026-07-09

## FOR YOU
1. Reload your open VS Code / Claude Code windows so they pick up protocol-os v2 (other projects then self-upgrade at their next checkpoint).
2. Still pending from before: arm the weekly history backup — run once in any terminal:
   `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.saya.claude-history-backup.plist`
3. Still pending: design verdict on `decoder/DECODED.html`.
4. In ~a week, check the usage panel — /protocol-os should be well under 10%; say "tighten protocol further" if not.

## PASTE THIS
Resume ProtocolOS/main under protocol-os.
Read protocol/PROTOCOL.md and this file, plus memory/INDEX.md and memory/STATE.md.
Verify: `head -8 ~/.claude/skills/protocol-os/SKILL.md` — expect "Protocol OS (v2 — token-thrift)"; and `launchctl print gui/$(id -u)/com.saya.claude-history-backup | head -3` — expect the job loaded (if not, that's the pending human step).
Then: nothing is queued — ask the human which upgrade to stage next, or process whatever they brought.
Mode 1. Work in long runs; checkpoint and Status Block only per protocol-os Iron Rules.
