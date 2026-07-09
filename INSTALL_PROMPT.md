# Protocol OS — Install Prompt
(Paste everything below the line into your coding agent, run from inside this cloned `ProtocolOS/` folder. Works the same on Mac, Windows, or Linux.)

---

Install Protocol OS as my global Claude Code skill from this repo. This is v2 ("token-thrift") — the skill files are already final, no interview needed. Steps:

1. **Read first:** `SKILL.md` at the repo root, and every `*.md` reference file next to it (`modes.md`, `flows.md`, `templates.md`, `workstreams.md`, `brain-integration.md`, `delegation.md`) — NOT in a subfolder, they live flat at repo root alongside this file. `CHANGELOG.md` has the version history if you want context.

2. **Brain integration check:** `brain-integration.md` in this repo is already concretely written for my Second Brain Protocol setup (paths like `~/Coding/SecondBrainOS/PROTOCOL.md`). If this machine has the same brain system at the same paths, install it as-is — do not rewrite it. If this machine has no brain system, or a differently-pathed one, tell me and ask before changing it; don't silently strip or fabricate paths.

3. **Install globally:** create `~/.claude/skills/protocol-os/` (on Windows: `C:\Users\<me>\.claude\skills\protocol-os\`) with this exact layout:
   ```
   ~/.claude/skills/protocol-os/
     SKILL.md
     CHANGELOG.md
     references/
       modes.md
       flows.md
       templates.md
       workstreams.md
       brain-integration.md
       delegation.md
   ```
   Copy `SKILL.md` and `CHANGELOG.md` as-is; copy the six reference files into `references/`. If `~/.claude/skills/` didn't exist before, tell me to restart Claude Code once so the directory gets picked up.

   Also copy this repo's `commands/` folder into `~/.claude/commands/` — three tiny slash aliases (`/protocol-os`, `/protocol`, `/s`) that all invoke the skill in the current project. Optional (the skill auto-triggers by its description regardless), but nice to have.

   `delegation.md` assumes the codex plugin (`codex:rescue` etc.) is installed on this machine — it is, on both of mine. If it genuinely isn't reachable here, install anyway; the section deactivates itself.

4. **Verify:** list `~/.claude/skills/protocol-os/` and `references/` to confirm all 8 files landed; confirm `SKILL.md`'s frontmatter parses (`name:` + `description:` present) and its first content line reads "Protocol OS (v2 — token-thrift)". Report back with a simple pass/fail — no dry run needed, this version is already proven on the source machine.

5. Finish with one short status line: what got installed, and that I can now use `/protocol-os` (or just describe project work naturally) in any project on this machine, and amend the protocol from anywhere by saying "change protocol-os: ...".

Rules for you during install: no sub-agents, no artifacts, no questions beyond step 2's brain-path check if it's genuinely ambiguous.
