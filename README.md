# Protocol OS

The operating protocol between you and the AI, installed once at system level, adapted per project. Companion to Brain OS: **the brain remembers, the protocol coordinates.** Its whole purpose: you never have to guess what happened, what's next, or what YOU need to do — across any number of parallel projects and chats.

Current version: **v2.1 "token-thrift + delegation"** (2026-07-09) — checkpoint-based cadence instead of write-every-step, plus an orchestrator layer: when a top-tier model (Fable/Opus) runs a session, it automatically delegates execution to cheaper models (codex, sonnet subagents) and keeps the architect/reviewer/guarantor role itself. Quality is unchanged — every executor result is verified by the orchestrator before it counts. Remove the delegation layer later with one sentence ("change protocol-os: drop delegation"). See `CHANGELOG.md`.

## Install (once per machine)
1. `git clone` this repo anywhere (e.g. `~/dev/ProtocolOS`), or `git pull` if already cloned.
2. Open your coding agent inside it, paste the contents of `INSTALL_PROMPT.md`.
3. Done. The skill now lives at `~/.claude/skills/protocol-os/` and works in every project via `/protocol-os` or automatically. This clone can stay — it's also the SOURCE copy; re-run the install prompt after a `git pull` to pick up future versions.

## Daily use — your entire job
- **Start something new:** "New project: <idea>. Use protocol-os." → short interview → docs + protocol files appear.
- **Onboard an existing project:** "Onboard this project into protocol-os." → it reads first, then adds `protocol/` without restructuring anything.
- **New feature in an onboarded project:** "New feature under protocol-os: <vision>." → feature plan + its own workstream.
- **Continue after a context reset:** open `protocol/NEXT_STEP.md` (or the workstream's one), do whatever `FOR YOU` says (usually nothing), paste the `PASTE THIS` block into a fresh chat. That's it.
- **Lost track of everything:** "Show me the board." (any chat, any time)
- **Change your involvement:** "Set this project/workstream to mode 1." (0 Glasshouse · 1 Autopilot · 2 Milestone · 3 Co-Design)
- **Improve the protocol itself, from anywhere:** "Change protocol-os: <what's not serving us>." It edits the global skill, mirrors it back here, and logs it in `CHANGELOG.md`.

## The guarantees it enforces on the AI
- Sessions work in long runs and checkpoint only when it matters (context ~70% full, session end, a real human decision, or before something risky) — not after every step.
- At each checkpoint: `NEXT_STEP.md` is refreshed and the reply ends with a Status Block (done / next / what you need to do), so a chat can die at any moment and nothing is lost.
- "Done" always means verified with evidence, logged in `protocol/LOG.md`; each new session audits the previous one's claims before continuing.
- In low-involvement modes it may not ask you questions; in Glasshouse mode your only job is pasting and supplying keys.
- Parallel chats can't collide: one chat per workstream, scope locks, one aggregate `BOARD.md`.

## What's in here
```
ProtocolOS/
  README.md                 ← this file
  INSTALL_PROMPT.md         ← paste into your coding agent once per machine
  SKILL.md                  ← the contract & iron rules (installs to ~/.claude/skills/protocol-os/SKILL.md)
  CHANGELOG.md               ← every global amendment, logged
  modes.md                  ← the involvement dial (0–3)
  flows.md                  ← onboarding / kickoff / dial-change flows
  templates.md               ← exact file templates (NEXT_STEP, BOARD, ...)
  workstreams.md             ← parallel chats without collisions
  brain-integration.md       ← wired to this human's Second Brain Protocol
  delegation.md              ← orchestrator layer: top-tier model delegates, reviews, guarantees (removable)
  system-upgrade-prompts.md  ← staged prompts for other global-skill upgrades (decoder, harvest, history-miner, ...)
  memory/                    ← this repo's OWN Second Brain (about ProtocolOS itself, not a template)
  protocol/                  ← this repo's OWN protocol state (about ProtocolOS itself, not a template)
  decoder/                   ← output of running the decoder skill on this repo
```
The six `references/*` files above (`modes.md` … `delegation.md`) live flat at repo root; the install step nests them under `references/` only in the installed copy at `~/.claude/skills/protocol-os/references/`.
