# Decisions
Newest first. Never delete a decision — mark it `⚠️ superseded → [[#the newer one]]` instead.
Wrong turns are part of the memory.

## 2026-07-09 — Delegation lives in the skill, not CLAUDE.md; conditional by capability, not by model name alone
**Status:** active
**Decision:** The Fable-era orchestrator layer is `references/delegation.md` + a 2-line conditional section in SKILL.md. It activates only when the main model is top-tier AND executors are reachable, so the same skill files run unmodified under Codex, Sonnet, or on machines without the codex plugin. It is NOT written into per-project CLAUDE.md files or NEXT_STEP paste blocks.
**Why:** protocol-os already loads in every session of every project — one edit propagates everywhere, including the 20-window parallel workflow, with zero per-project maintenance. A self-contained file + marked section makes later removal one sentence. Capability-based activation means no divergent per-runtime variants of the protocol.
**Rejected:** Putting it in each project's CLAUDE.md (N copies to maintain and later strip); a separate "protocol-os-fable" skill (two skills to keep in sync); 50+ subagent swarms from the X posts (speed theater — the human optimizes for quality and efficiency, not wall-clock).

## 2026-07-09 — protocol-os v2: checkpoint cadence replaces write-every-step
**Status:** active
**Decision:** Protocol state files (NEXT_STEP.md, BOARD.md) are rewritten and the Status Block emitted only at checkpoints — context ~70%, session end, human-gate, or before risky actions. Between checkpoints: one protocol/LOG.md line per step, and sessions continue working instead of stopping to report. Onboarding flows live in references/flows.md; brain-integration.md is read on demand, not per session. Token thrift is Iron Rule 7, including a supersede clause so v1 paste blocks upgrade themselves at each project's next checkpoint.
**Why:** Usage stats showed 36% of all Claude Code tokens going to /protocol-os — the v1 design paid a ~11KB instruction load every session plus per-step file rewrites plus per-turn Status Blocks, and its stop-and-report loop spawned extra sessions that each re-read state that could have stayed in context.
**Rejected:** Dropping LOG.md per-step lines (the audit trail is cheap and is what makes trust-but-verify work); running the skill on a cheaper model via frontmatter (the skill is instructions for the main session, not a delegable subtask).

## 2026-07-08 — Decoder stays a skill; no standalone decoding app or dashboard for now
**Status:** active
**Decision:** The decoder remains a global Claude Code skill. Visualization is handled by an optional `decode --visual` mode that writes a self-contained `decoder/DECODED.html` per project — no separate frontend app, no Claude Code/Codex-connected decoding service.
**Why:** The skill already does the pointing-at-a-folder job inside any Claude Code session; a standalone app would duplicate the agent runtime for marginal gain. The HTML file gives the visual payoff with zero infrastructure.
**Rejected:** Central dashboard app that auto-populates from decoder runs — revisit only if per-project HTML proves insufficient after real use.

## 2026-07-08 — System upgrades staged in this repo, installed globally
**Status:** active
**Decision:** `system-upgrade-prompts.md` (Builds 1–4 + addenda) lives in this repo as paste material; Builds 1–3 were installed directly on the Mac as global skills (decoder incl. Addendum A's `--depth` dial, harvest, history-miner). Build 4 "verbatim" is excluded — it's a Windows 11 desktop app, built in its own session.
**Why:** One canonical file survives machine wipes and seeds fresh installs on other machines; skills belong in `~/.claude/skills/`, not per project.
**Rejected:** Installing skills per-project (defeats reuse); putting addendum files inside `~/.claude/skills/protocol-os/` (Addendum B explicitly forbids it).

## 2026-07-08 — History retention: cleanupPeriodDays 9999, never 0, backup as real safety net
**Status:** active
**Decision:** `~/.claude/settings.json` sets `cleanupPeriodDays: 9999`; a weekly launchd job snapshots `~/.claude/projects/` to `~/Backups/claude-history/<date>/` (12 snapshots kept).
**Why:** Claude Code deletes transcripts after 30 days by default; a known bug makes `0` disable transcript saving entirely, and other bugs can delete transcripts despite long retention — so the backup, not the setting, is the guarantee.
**Rejected:** `cleanupPeriodDays: 0` (the bug); backup-only without the setting (loses history between weekly runs).

## 2026-07-07 — Protocol OS as global skill, one per machine (reconstructed from repo docs)
**Status:** active
**Decision:** The protocol is installed once at `~/.claude/skills/protocol-os/` and adapted per project via `protocol/PROTOCOL.md`; this folder is archived after install.
**Why:** Per README.md — never guess what happened / what's next / what the human must do, across parallel projects, without per-project reinstallation.
**Rejected:** ⚠️ unverified — alternatives not documented in the repo.
