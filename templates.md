# Protocol OS — File Templates

Copy these shapes; fill the brackets. Size caps are part of the contract: NEXT_STEP fits a phone screen, BOARD scans in 30 seconds, LOG is one line per step.

## protocol/PROTOCOL.md
```markdown
# Protocol — <project>
Mode: <0 Glasshouse | 1 Autopilot | 2 Milestone | 3 Co-Design>  (set <date>)
Brain: <none | memory/ — coordination here, memory there>
Definition of v1-done: <one paragraph, testable>
Decision rights: <mode-standard | custom deviations>
Human's standing duties: <e.g. "paste NEXT_STEP on context resets; test milestones">
Workstreams: <main>[, <feature-x> …]
Custom rules for this project: <or "none">
```

## protocol/NEXT_STEP.md  (or protocol/workstreams/<name>/NEXT_STEP.md)
```markdown
# NEXT STEP — <project>/<workstream> — updated <timestamp>

## FOR YOU
<"Nothing needed. Paste the block below into a fresh chat to continue."
 OR numbered concrete actions/decisions, one sentence each.>

## PASTE THIS
Resume <project>/<workstream> under protocol-os.
Read protocol/PROTOCOL.md and this file<; if brain: plus memory/INDEX.md and memory/STATE.md>.
Verify: run `<command>` — expect <what green looks like>.
Then: <next concrete action, executable blind>. Mode <N>.
Work in long runs; checkpoint and Status Block only per protocol-os Iron Rules.
```

## protocol/BOARD.md
```markdown
# BOARD — <project> — updated <timestamp>

## ⚠️ WAITING ON YOU        ← always first; "nothing" if empty
- <workstream>: <what & since when>

## Workstreams
| Workstream | Phase/Gate | Last done | Next | State |
|---|---|---|---|---|
| main | <phase> | <one line> | <one line> | 🟢 active / 🟡 paused / 🔴 blocked |

## Recently finished (last 5)
- <date> <one line>
```

## protocol/LOG.md
```markdown
# LOG — append only
<ISO timestamp> | <workstream> | <step done> | evidence: <command / artifact / gate report>
```
