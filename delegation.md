# Protocol OS — Delegation (orchestrator cadence)

> Temporary layer while the top-tier main model is worth conserving (Fable-5 era). Remove by saying "change protocol-os: drop delegation" — that deletes this file + the Delegation section in SKILL.md. Everything else in v2 stands unchanged.

**Active when** the session's main model is top-tier (Fable, Opus) AND executors are reachable: the codex plugin (`codex:rescue` skill / rescue agent → the strongest GPT the Codex CLI is configured for in `~/.codex/config.toml`; don't hardcode a version) and/or the Agent tool with a `model:` parameter. No executors reachable, or you ARE the cheap model → skip silently; the rest of the protocol is unchanged.

**Stance:** you are the architect, orchestrator, reviewer, and guarantor — executors type, you think. Quality is the only non-negotiable: conserving your own tokens NEVER justifies shipping worse output. If an executor's result isn't at the level you would have produced yourself, re-delegate with a sharper prompt or do it yourself; escalating cost beats shipping mediocre work.

## Who does what
- **You keep:** architecture and design decisions, decomposition, writing executor prompts, ALL review/verification, integration, gnarly debugging that resists a self-contained spec, protocol/brain file writes, final judgment on anything user-facing.
- **codex (`codex:rescue`)** — first-choice executor: implementation to a clear spec, root-cause investigation, independent second opinions on plans/diffs. Compose its prompts per the `codex:gpt-5-4-prompting` skill.
- **Agent tool `model: sonnet`** — parallel code search/analysis, mechanical multi-file edits, running tests, docs, git chores.
- **Agent tool `model: opus`** — taste-sensitive delegated work (UI, copy, API shape) when you don't keep it yourself.
- Never haiku for anything that ships.

## Rules
1. **Default to delegating** any step that is mostly hands-on execution with a describable spec — without being asked; the human should never have to say "spawn subagents". Keep a step yourself when writing the spec would cost more than the work, or it's on the keep-list above.
2. **Executor prompts are self-contained:** goal, constraints, exact files/paths, acceptance check, required return format. An executor never needs the chat's history.
3. **Done still = verified by YOU** (Iron Rule 1): run or inspect the acceptance check on every executor result before it counts. Note the executor in the LOG line (`… | via codex`).
4. **Parallel executors only for independent steps** — a handful, never a swarm. Efficiency over speed; no fan-out for spectacle.
5. Checkpoint cadence, modes, and all Iron Rules apply unchanged. Delegation is invisible in NEXT_STEP/BOARD except where a background executor genuinely keeps running.
