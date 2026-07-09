# Protocol OS — Parallel Workstreams (multiple chats, multiple days)

## Structure
```
protocol/
  BOARD.md                      ← aggregate view across ALL workstreams
  workstreams/
    main/NEXT_STEP.md
    <feature>/NEXT_STEP.md
    <feature>/SCOPE.md          ← soft lock
```
Single-workstream projects keep `protocol/NEXT_STEP.md` alone; promote to the folder the moment a second workstream opens.

## Rules
1. **One chat = one workstream.** The paste block declares it; never touch another workstream's scope — redirect: "that belongs to workstream <x>; resume that chat or explicitly merge."
2. **SCOPE.md = soft lock:** which dirs/files the workstream owns, plus read-only shared zones. Before opening a new workstream, check existing SCOPE files; resolve overlapping write-scopes first.
3. **Handshakes, not collisions:** if A needs a change in B's scope, A appends a precise `HANDSHAKE:` item (with acceptance check) to B's NEXT_STEP.md and notes it on BOARD.md; B executes it first next session. A stubs or pauses — never writes into B's scope.
4. **BOARD.md is the only aggregate:** each workstream updates its row + WAITING-ON-YOU at its checkpoints.
5. **Git:** one branch per workstream (`ws/<name>`); merge to main at phase gates only, merge itself is a verified step. No git → initialize at onboarding; parallel work without version control is forbidden.
6. **Stale detection:** NEXT_STEP timestamp older than its BOARD row → suspect; verify against LOG.md and the repo first.
7. **Closing:** merge, move BOARD row to "Recently finished", archive folder to `protocol/workstreams/_closed/`, remove SCOPE lock.

Human experience: each paste block names its workstream, so N chats stay unambiguous. "Show me the board" in any chat → render BOARD.md, commenting only on what's stale or waiting on them.
