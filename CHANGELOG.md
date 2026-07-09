# Protocol OS — CHANGELOG (append-only)

All amendments to the global skill are logged here with date, requesting context, and what changed. Project-specific deviations do NOT belong here — they go in that project's protocol/PROTOCOL.md.

## v1.0 — <install date>
Initial installation. Brain integration reference generated from the human's Brain OS documentation (or stub created if docs were not available — see references/brain-integration.md header).

## v2.0 — 2026-07-09 (token-thrift)
Requested from ProtocolOS: skill accounted for 36% of Claude Code usage. Changes: (1) SKILL.md compressed ~55% and onboarding flows moved to new references/flows.md (read only at onboarding/kickoff/dial-change); (2) cadence changed from write-every-step to checkpoint-based — NEXT_STEP.md/BOARD.md rewritten and Status Block emitted ONLY at checkpoints (context ~70%, session end, human-gate, risky action); between checkpoints just one protocol/LOG.md line per step; (3) sessions now keep working through steps instead of stop-and-report ("Keep working" is Iron Rule 2); (4) brain hot-path facts (INDEX+STATE resume read, save-before-coordination) folded into SKILL.md so brain-integration.md is read on demand, not per session; (5) token thrift made an Iron Rule, incl. supersede clause: old v1 paste blocks auto-upgrade at next checkpoint; (6) all references compressed ~50-60%.
