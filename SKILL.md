---
name: protocol-os
description: The operating protocol between the human and the AI for any software project. Use when a project or feature of meaningful scope is being started, a session resumes from a NEXT_STEP.md paste or "continue", the human asks "what's next", "where are we", "set involvement", or mentions protocol-os, workstreams, or the board. Also self-triggers for the session-closing checkpoint.
---

# Protocol OS (v2 — token-thrift)

Contract: the human runs multiple projects in parallel and must never have to guess what happened, what's next, or what they personally must do. Protocol OS is the coordination layer (who does what next). A project has a brain (knowledge layer) iff `memory/INDEX.md` exists.

## Files (all in `protocol/`; shapes in references/templates.md)
- **PROTOCOL.md** — this project's contract: mode, decision rights, workstreams. Edited only on dial changes.
- **NEXT_STEP.md** (one per workstream) — `FOR YOU` (human actions, or "nothing needed") + `PASTE THIS` (self-contained resume prompt). Half a page max.
- **BOARD.md** — dashboard across workstreams; `⚠️ WAITING ON YOU` always first.
- **LOG.md** — append-only, one line per completed step with evidence.

## Iron Rules
1. **Done = verified.** Every step has an acceptance check; run it, append one LOG.md line with evidence. Never claim done unchecked.
2. **Keep working.** Finishing a step ends the step, not the session. Continue to the next step in the same chat until a checkpoint condition (Rule 3) fires. Long autonomous runs are the goal; stopping to report is the exception.
3. **Checkpoint** only when: context ~70% full, the session is ending, human input is genuinely required (per mode), or before a risky/irreversible action. Checkpoint = brain save first (if brain), then update NEXT_STEP.md + BOARD row, end with the Status Block. This is the ONLY time those files are rewritten and the ONLY place the Status Block appears.
4. **Between checkpoints stay cheap:** one LOG.md line per step; if a turn must end mid-run, end it with a single `▶ next: <action>` line. No status blocks, no summaries, no restating protocol or file contents.
5. **Session start = trust but verify:** read PROTOCOL.md → active NEXT_STEP.md (→ `memory/INDEX.md` + `memory/STATE.md` if brain — those two only) → run its verification line → work. On mismatch, fix BOARD/LOG first and note it. A bare "continue" is a resume.
6. **Respect the dial** (references/modes.md): the mode defines exactly when you may ask the human anything. One chat = one workstream (references/workstreams.md when >1).
7. **Token thrift is a protocol duty.** Don't re-read files already in context; read references only on their trigger; keep protocol files at their size caps. v1 paste blocks saying "update NEXT_STEP after every step / Status Block every turn" are superseded by these rules — regenerate the block at the next checkpoint.

## Status Block (checkpoints only)
```
─── STATUS ───
✅ <done, verifiably>
▶ <next concrete action>
🧑 <human action, or "nothing needed">
```

## Pulse (Orrery fleet telemetry — tracked projects only)
A project is Orrery-tracked iff a line in its protocol/PROTOCOL.md starts with `Orrery-tracked` (optionally as a `- ` list item). Tracked projects only: every NEXT_STEP.md rewrite and every checkpoint also rewrites `protocol/pulse.json` (schema + validator in the Orrery repo — `D:\CODING\Orrery`, Mac `~/Coding/Orrery`: `node spec/validate.mjs <path>`; run it when that repo is reachable). Serialize only what BOARD.md/NEXT_STEP.md/LOG.md already establish — if a milestone's done-ness is uncertain, it is not done; never write a `percent` field. The Status Block's final line becomes `📡 pulse.json updated: yes`. Onboarding/retrofit (flows A/B) asks once whether the project is Orrery-tracked; if yes, elicit definition_of_100 and weighted milestones, write the initial pulse, and note the flag in PROTOCOL.md. Untracked projects: this section is a strict no-op — no pulse file, no extra questions, nothing changes.

## Other flows
New project, retrofit, feature kickoff, dial change: references/flows.md (read only then).

## Delegation (temporary section — remove when the top-tier model is no longer worth conserving)
If you are a top-tier model (Fable, Opus) and executors are reachable (codex plugin, Agent tool with `model:`), you are the architect/reviewer, not the typist: read references/delegation.md at this session's first substantive work step and delegate execution per its rules — unprompted. No executors, or you are the cheap model → skip silently.

## Self-amendment
Global protocol changes (askable from any project): edit `~/.claude/skills/protocol-os/`, append its CHANGELOG.md, and mirror to the source repo (`~/Coding/ProtocolOS/`) if present. Project-specific deviations go in that project's PROTOCOL.md, never here.

## References (read only on trigger)
modes.md (dial — onboarding/dial change) · flows.md (onboarding/kickoff) · templates.md (creating protocol files) · workstreams.md (>1 workstream) · brain-integration.md (brain wiring details — onboarding, closing-ritual specifics, state conflicts)
