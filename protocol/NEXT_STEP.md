# NEXT STEP — ProtocolOS/main — updated 2026-07-09 (v2.1)

## FOR YOU
1. **Windows machine:** `git clone https://github.com/lokigod69/ProtocolOS.git` (or `git pull` in the existing v1 folder), then paste `INSTALL_PROMPT.md` into the coding agent there → v2.1 with delegation installs system-level.
2. Reload your open Claude Code windows on this Mac so every session runs v2.1 (Fable sessions will then delegate to codex/sonnet automatically — no need to ask).
3. Still pending: arm the weekly history backup —
   `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.saya.claude-history-backup.plist`
4. Still pending: design verdict on `decoder/DECODED.html`.
5. Later, when Fable leaves the subscription: say "change protocol-os: drop delegation" from any project.

## PASTE THIS
Resume ProtocolOS/main under protocol-os.
Read protocol/PROTOCOL.md and this file, plus memory/INDEX.md and memory/STATE.md.
Verify: `grep -c "Delegation" ~/.claude/skills/protocol-os/SKILL.md` — expect ≥1 (v2.1 live); `git -C ~/Coding/ProtocolOS status --short` — expect clean.
Then: nothing is queued — ask the human which upgrade to stage next, or process whatever they brought.
Mode 1. Work in long runs; checkpoint and Status Block only per protocol-os Iron Rules.
