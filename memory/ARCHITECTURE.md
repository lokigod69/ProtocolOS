# Architecture
Last verified: 2026-07-08

## Overview
Not a program — a documentation system. This repo is the master copy of a Claude Code *skill* (a markdown contract that steers agent behavior) plus the paste-prompts that built the wider skill ecosystem. There is no build step, no runtime, no dependencies; "deployment" means copying files into `~/.claude/skills/protocol-os/`.

## Key components
| Area | Where | Notes |
|---|---|---|
| Skill contract | SKILL.md | The iron rules: status block, NEXT_STEP.md discipline, verified-done, session-start audit |
| References | modes.md, templates.md, workstreams.md, brain-integration.md | Installed as `references/` inside the global skill; README claims a `skill/protocol-os/` subfolder that doesn't exist here (docs drift) |
| Installer | INSTALL_PROMPT.md | Paste-once prompt that performs the global install + dry run |
| Upgrade staging | system-upgrade-prompts.md | Builds 1–4 + Addenda A–C; Builds 1–3 executed 2026-07-08 |
| Skill changelog | CHANGELOG.md | Append-only log of global skill amendments (still shows v1.0 placeholder date) |

## Data flow
Human pastes INSTALL_PROMPT.md → agent installs skill globally → in any project, the skill materializes `protocol/` (PROTOCOL.md, NEXT_STEP.md, BOARD.md, LOG.md) → sessions read protocol files at start, update them after every step. Upgrades flow: prompt staged here → executed in a session → lands in `~/.claude/skills/<name>/` → this repo's prompts file annotated as installed.

## External services & dependencies that matter
- None. Everything is local markdown. Sibling system: SecondBrainOS (`~/Coding/SecondBrainOS`) — the memory layer this protocol coordinates with via brain-integration.md.

## Conventions
- Prompts in system-upgrade-prompts.md are fenced paste-blocks, self-contained, one per build; addenda marked with install status and date.
- The live skill at `~/.claude/skills/` is the runtime; this repo is source. Change the skill → mirror the change here (or note the divergence in STATE.md).
