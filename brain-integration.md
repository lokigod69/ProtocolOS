# Protocol OS ↔ Brain — Integration

> From the human's **Second Brain Protocol** (canonical: `~/Coding/SecondBrainOS/PROTOCOL.md`). Global skills: `/brain-init`, `/brain-save`, `/brain-audit`. Project index: `~/Coding/SecondBrainOS/PROJECTS.md`.

**Division of labor (do not blur):** Brain = memory — what happened, decisions + why, accumulated knowledge; long-form, for the AI's future self. Protocol = coordination — what's next, who does it; short-form, half for the human. Never duplicate: NEXT_STEP may *point* into brain files, never restate them. Rationale → brain (or protocol/LOG.md if no brain); sequencing consequence → protocol.

**Brain shape:** `memory/` with INDEX.md (front door), STATE.md (current truth, <100 lines), DECISIONS.md (dated, superseded-not-deleted), ARCHITECTURE.md (structural changes only), LOG.md (prose session journal), raw/ notes/ archive/.
⚠️ Name collision: `memory/LOG.md` (prose journal) ≠ `protocol/LOG.md` (one-line step audit). Write both, never merge.

**Wiring:**
1. **Resume reads** `memory/INDEX.md` + `STATE.md` only (already in Iron Rule 5). Everything else pay-per-read: DECISIONS.md before changing direction, ARCHITECTURE.md before touching structure. Paste blocks in brain projects must include the INDEX+STATE read.
2. **Checkpoint order — memory before coordination:** brain save (= `/brain-save` or its steps: prepend memory/LOG.md → refresh STATE.md → append DECISIONS.md → ARCHITECTURE.md only if structure changed → harvest raw/ → bump INDEX.md if files changed), THEN NEXT_STEP.md → BOARD row → protocol/LOG.md → Status Block. Coordination claims never ahead of memory.
3. **Onboarding:** brain present → seed BOARD/NEXT_STEP from INDEX+STATE (STATE's "Next actions" → `▶ Next`). New project wanting a brain → `/brain-init` first, then protocol on top; CLAUDE.md carries both blocks.
4. **Human phrases:** "install the brain" → `/brain-init`; "save the brain"/"checkpoint" → `/brain-save`; "audit the brain" → `/brain-audit`. A protocol checkpoint in a brain project IS a brain-save — never do only the protocol half.
5. **Conflicts:** repo + `protocol/LOG.md` are the arbiters; fix both, note the discrepancy in protocol/LOG.md, mark wrong brain claims `⚠️ superseded` / `⚠️ stale?`.
6. **Honesty markers carry over:** protocol assertions from unverified brain claims inherit `⚠️ unverified` until the verification line has run.
