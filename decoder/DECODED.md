# DECODED — ProtocolOS
Decoded: 2026-07-08 · decoder v1.0 · This folder was read-only for this decode; only `decoder/` was written.

## HIDDEN FEATURES
- **Self-amendment from anywhere.** You can change the global protocol from ANY project by saying "change protocol-os: \<what's not serving us\>" — the agent edits `~/.claude/skills/protocol-os/` directly and logs it in CHANGELOG.md. You never need to open this folder to evolve the rules. (SKILL.md → "Self-amendment")
- **Machine-migration kit.** `system-upgrade-prompts.md` + `INSTALL_PROMPT.md` together rebuild your entire skill ecosystem on a fresh machine — they're not just history, they're the installer for the Windows tower.
- **Context self-preservation.** Iron Rule 7: when a chat's context fills to ~70%, the agent must stop starting new work, checkpoint, and tell you it's safe to close the chat. You never lose work to a dying session by design.
- **Anti-collision handshakes.** With parallel workstreams, agents leave `HANDSHAKE:` instructions in each other's NEXT_STEP.md instead of touching each other's files (workstreams.md rule 3). Two chats can't corrupt each other.
- **Stale-state detection.** Timestamp mismatches between NEXT_STEP.md and BOARD.md are treated as corruption and audited against LOG.md before any work continues (workstreams.md rule 6).

## L0 — THE METAPHOR
This folder is the head office where the rulebook for all your workshops was written. Every workshop got the same rulebook posted on its wall, and by the door each one keeps a small clipboard that always says what was just finished, what happens next, and whether the boss needs to do anything. Workers change shifts constantly, but the clipboard means a brand-new worker can walk in cold and continue perfectly. The head office also keeps recipe cards for building new tools that every workshop can then use. Once the rulebook was distributed, the office went quiet — you only return to write a new recipe card or change the rules everywhere at once.

## L1 — THE OPERATOR VIEW
This project has no runtime — its "features" are the phrases you say in any Claude Code session:

| You want | Say (in any chat) | You should see |
|---|---|---|
| Start a brand-new project under the protocol | "New project: \<idea\>. Use protocol-os." | One short interview round → foundation docs + `protocol/` folder → first Status Block |
| Put an existing project under the protocol | "Onboard this project into protocol-os." | Agent reads first, adds `protocol/` without restructuring, seeds BOARD from reality |
| Continue after a dead/closed chat | Open the project's `protocol/NEXT_STEP.md`, do what `FOR YOU` says (usually nothing), paste the `PASTE THIS` block into a fresh chat | Agent verifies the claimed state before working — never trusts blindly |
| See status across everything | "Show me the board." | BOARD.md rendered: what's waiting on YOU at the top |
| Change how involved you are | "Set this project to mode \<0–3\>." | 0 Glasshouse (you only paste & supply keys) · 1 Autopilot · 2 Milestone · 3 Co-Design |
| Change the rules globally | "Change protocol-os: \<complaint\>." | Skill edited + CHANGELOG entry, effective in every project |
| Rebuild everything on a new machine | Paste `INSTALL_PROMPT.md`, then the Builds in `system-upgrade-prompts.md` | Skills land in `~/.claude/skills/`, dry-run shown before going live |

Guarantees you can hold it to: every working reply ends with a Status Block (done / next / what you must do); NEXT_STEP.md is updated after every step, not at session end; "done" always means verified with evidence; new sessions audit the old session's claims.

## L2 — THE SYSTEMS VIEW

**Pipeline A — installing (happened once, 2026-07-07):**
1. You paste `INSTALL_PROMPT.md` in a session inside this folder →
2. agent reads the contract + references, wires in your Brain OS (rewrites `brain-integration.md` from stub to concrete) →
3. copies everything to `~/.claude/skills/protocol-os/` →
4. dry-runs a fake onboarding for your approval →
5. output: the protocol is live in every project; this folder becomes archive.

**Pipeline B — every working session in any project (the loop that runs daily):**
1. Input: you paste a `PASTE THIS` block (or just say "continue") →
2. agent reads `protocol/PROTOCOL.md` (the dial) → `NEXT_STEP.md` (the save file) → brain `memory/STATE.md` if present →
3. runs the verification line — if reality ≠ claimed state, fixes the record first →
4. works; after EVERY completed step rewrites `NEXT_STEP.md` →
5. output: Status Block + updated BOARD/LOG; the chat can die at any moment losing nothing.

**Pipeline C — upgrading the system (what happened today):**
1. A build prompt is staged in `system-upgrade-prompts.md` →
2. you paste it in a session → 3. a new global skill lands in `~/.claude/skills/` →
4. the prompts file is annotated with install status → output: new capability in every project.

**Prompt inventory** (this project is MADE of prompts — these files ARE the machine):
| Prompt | Lives at | What it instructs |
|---|---|---|
| The contract | SKILL.md (mirrored at `~/.claude/skills/protocol-os/SKILL.md`) | The 7 Iron Rules, 5 entry flows (new/retrofit/feature/resume/meta), self-amendment. The constitution every agent turn obeys. |
| The dial | modes.md | Per mode 0–3: when the AI may ask you anything, what it must show you, who verifies. |
| The shapes | templates.md | Exact templates for PROTOCOL/NEXT_STEP/BOARD/LOG + the Status Block. NEXT_STEP's `PASTE THIS` is the resume-prompt generator. |
| Traffic rules | workstreams.md | One chat = one workstream, SCOPE.md soft locks, handshakes, stale detection, git hygiene. |
| The treaty | brain-integration.md | Brain = memory, protocol = coordination; resume order; closing ritual is brain-save FIRST; conflict arbitration. |
| The installer | INSTALL_PROMPT.md | One-shot global install incl. brain wiring and dry run. |
| The recipes | system-upgrade-prompts.md | Builds 1–4 + Addenda A–C; 1–3 installed on Mac 2026-07-08. |

**Choke points — the places that govern everything downstream:**
1. **SKILL.md's `description:` frontmatter** — this one sentence decides whether the protocol auto-triggers at all. If your phrasing drifts from it, the whole system silently doesn't load.
2. **The Iron Rules block (SKILL.md)** — every guarantee you rely on (status blocks, verified-done, fresh-session audits) comes from these ~30 lines.
3. **The `PASTE THIS` template (templates.md)** — session continuity lives or dies on this shape; a vague paste block = a corrupted save file.
4. **The mode definitions (modes.md)** — they set when agents ask vs. decide alone; a blurry mode definition turns Autopilot into twenty questions or Co-Design into silence.
5. **The closing-ritual order (brain-integration.md §2)** — "memory before coordination"; inverted, the protocol would claim things the brain never recorded.

## L3 — THE BUILDER VIEW
**Stack:** none. Pure markdown; the "runtime" is Claude Code's skill loader (the mechanism that reads `~/.claude/skills/*/SKILL.md` frontmatter (the `---` header block) and injects the file into a session when its description matches what you said). No dependencies, no keys, no costs.

**File map:**
```
ProtocolOS/
├── SKILL.md                  ← master copy of the contract (byte-identical to installed copy, verified 2026-07-08)
├── modes.md / templates.md / workstreams.md / brain-integration.md
│                             ← master copies of the installed references/ folder
├── INSTALL_PROMPT.md         ← one-shot installer prompt
├── CHANGELOG.md              ← global-amendment log (v1.0 entry still has a "<install date>" placeholder)
├── README.md                 ← ⚠️ docs drift: describes a skill/protocol-os/ subfolder layout that
│                                doesn't exist — files actually sit flat at the repo root
├── system-upgrade-prompts.md ← Builds 1–4 + Addenda; the rebuild kit for other machines
├── SKILLS-MANUAL.md          ← your come-back-later manual (2026-07-08)
├── memory/                   ← this repo's own brain (Second Brain Protocol)
├── protocol/                 ← this repo's own coordination files (Mode 1, workstream: main)
└── decoder/                  ← this decode
```
**External touchpoints:** `~/.claude/skills/` (deploy target), `~/Coding/SecondBrainOS` (the brain spec this integrates with), and the skills built FROM here: decoder, harvest (+`~/component-library/`), history-miner (+`~/tools/`, `~/Backups/claude-history/`). Not a git repository (no history, no remote — single-machine risk).
