# System Upgrade Prompts

Four build prompts, in the order you should run them. Each one is self-contained — open a fresh Claude Code (or Codex) session, paste the whole block, and let it run under Protocol OS. Build 1 unlocks understanding, Build 2 unlocks reuse, Build 3 unlocks self-analysis, Build 4 is the quality-of-life win.

---

## BUILD 1 — "Decoder": a skill that explains any project to me in layers

**Why first:** you can't improve, extract from, or trust what you can't see. This turns every black-box project into something you can reason about.

**Paste this:**

```
This project runs under protocol-os (read protocol/PROTOCOL.md if present; otherwise onboard per the skill).

Build me a global Claude Code skill called "decoder" at ~/.claude/skills/decoder/.

WHO I AM: I'm a vibe coder. I direct AI agents but I don't read code. Explanations must work for someone who thinks in systems, metaphors, and inputs/outputs — not syntax.

WHAT THE SKILL DOES when I invoke it inside any project (by saying "decode this project" or "run decoder"):

1. Explore the whole repo: entry points, docs, CLAUDE.md, skills, prompts, configs, scripts. Do NOT modify anything.

2. Produce decoder/DECODED.md with exactly these four layers:
   - L0 — THE METAPHOR (5 sentences max): explain the whole project as if to a smart 10-year-old, using one central metaphor (a kitchen, a post office, a factory line...). No technical words at all.
   - L1 — THE OPERATOR VIEW: what this project does, every feature it has, how I actually use each one (the exact command/click/prompt), and what I should expect to see when it works. This is my user manual.
   - L2 — THE SYSTEMS VIEW: the moving parts and how data flows between them, as a numbered pipeline (input → step → step → output). Include a full inventory of every system prompt and LLM prompt in the project: where it lives, what it's told to do, quoted in plain summary. This is where I decide "could we do this differently?"
   - L3 — THE BUILDER VIEW: file map, tech stack, external services, costs/keys involved. Jargon allowed here, but every jargon term gets a one-line plain gloss in parentheses the first time it appears.

3. Produce decoder/COMPONENTS.md — a registry of every extractable component in the project (prompt generators, scoring logic, SEO module, auth setup, anything self-contained). For each: name, one-line plain description, what it takes in / puts out, portability rating (EASY / MEDIUM / TANGLED — tangled means it's woven into this project and would need rework), and which of my other projects it might benefit.

4. If the project has undocumented capabilities (things it can do that no doc mentions), list them in a "HIDDEN FEATURES" section at the top of DECODED.md.

RULES: The skill must scale its output to project size. It must never invent features — if unsure what something does, mark it "UNVERIFIED" rather than guessing. Re-running decoder updates the files rather than duplicating them.

Register the skill, add a CHANGELOG.md in the skill folder, then test it by running it on THIS repo and showing me the L0 metaphor for approval before finishing.
```

---

## BUILD 2 — "Harvest": extract a component from one project into a portable module

**Why second:** it consumes the COMPONENTS.md files that Build 1 produces. This is how the prompt generator from one app ends up in your music studio.

**Paste this:**

```
This runs under protocol-os.

Build me a global Claude Code skill called "harvest" at ~/.claude/skills/harvest/, plus a personal component library at ~/component-library/.

WHAT IT DOES when I say "harvest <component name>" inside a project that has a decoder/COMPONENTS.md (from my decoder skill):

1. Locate everything that component needs: code, prompts, configs, dependencies. If the component is rated TANGLED, first show me a short plain-language plan of what must be untangled and wait for my go.

2. Package it into ~/component-library/<component-name>/ containing:
   - README.md — plain language: what it is, what goes in, what comes out, one usage example
   - the actual code/prompt files, cleaned of anything project-specific (hardcoded names, keys, paths become clearly marked placeholders)
   - INSTALL.md — a ready-to-paste prompt addressed to a coding agent in the RECEIVING project, telling it exactly how to integrate this component there. Written so the receiving agent needs zero other context.
   - PROVENANCE.md — which project it came from, date, version

3. Update ~/component-library/INDEX.md — one line per component so I can scan my whole library in 30 seconds.

RULES: Never break the source project — harvest copies, never moves. Every harvest must end with a verification: the packaged component runs (or the prompt files are complete) standalone. If a component depends on paid APIs, say so loudly in the README.

Create the skill and the empty library structure now, and show me INDEX.md's format.
```

---

## BUILD 3 — "History Guard + Miner": stop losing your Claude Code history, then learn from it

**Why third:** your instinct was right and the missing files are explained — Claude Code deletes local session transcripts after 30 days of inactivity by default. Fix retention first, then mine what's left.

**Paste this:**

```
This runs under protocol-os. Two phases; verify each before moving on.

PHASE A — PROTECT THE HISTORY (do this on this machine; give me a NEXT_STEP.md block so I can repeat it on my other machine):
1. Open ~/.claude/settings.json (create if missing) and set "cleanupPeriodDays": 9999.
   CRITICAL: do NOT set it to 0 — there is a known bug where 0 disables transcript saving entirely instead of disabling cleanup.
2. Set up a simple scheduled backup (Task Scheduler on Windows / launchd on macOS) that copies ~/.claude/projects/ to a dated backup folder weekly. There are known bugs where transcripts get deleted even with long retention set, so the backup is the real safety net.
3. Verify: show me the settings file content and prove the backup job ran once.

PHASE B — THE MINER:
Build a script at ~/tools/history-miner/ that reads all JSONL transcripts in ~/.claude/projects/ (each file = one session; each line = one turn: my prompts, the agent's replies, every tool call) and produces PATTERNS.md with:
1. My top 20 most repeated request types, in plain language ("you ask agents to write deploy scripts ~2x/week")
2. Recurring friction: things I ask for repeatedly that could become a skill, a script, or a saved prompt — each with a one-line recommendation
3. Recurring agent mistakes I keep correcting (so we can add rules to CLAUDE.md files to prevent them)
4. A per-project activity summary: which projects are alive, which are abandoned
Keep the analysis local — nothing leaves my machine. Make it re-runnable ("mine my history") via a small global skill that wraps the script.
```

---

## Not built yet, on purpose (your future backlog)

- **VPS as agent home:** moving OpenClaw/Hermes + trader bots to the Hetzner box so nothing depends on your PC being on. Do this after Build 1 has decoded the trader bot — never deploy something to run unattended with real money before you can explain it at L1.
- **Cross-machine sync beyond git:** Syncthing or Tailscale between the tower, MacBook, and Mac Mini. Cheap win, but not urgent while git push/pull works for you.
- **Build 4 "Verbatim" (local dictation):** moved to its own session — it's a Windows 11 / RTX 5090 app, not a skill. Addendum C below belongs to it.
- **Teaching skill ("explain X at strength 1–5"):** DONE — folded into decoder as `decode --depth` (Addendum A), already baked into the installed skill.

---

# ADDENDA

> Installed on the Mac 2026-07-08: Builds 1–3 with Addendum A already baked into decoder. Everything below is kept as paste material for fresh installs on other machines.

## ADDENDUM A — decoder gains `--depth` (the teaching dial)

Paste in any session after decoder exists (skip if the skill was installed from this file on/after 2026-07-08 — it's already in):

```
Upgrade my global decoder skill (~/.claude/skills/decoder/):

Add a teaching dial: "decode --depth N" (or "explain <topic> at depth N") where N is 1–5:
1 = one central metaphor, 3 sentences, zero technical words
2 = the metaphor extended into a story covering all major parts
3 = plain-language systems view: inputs → steps → outputs
4 = the real mechanisms, jargon allowed but every term glossed in parentheses on first use
5 = full builder detail

Rules: each depth must be SELF-CONTAINED (I might read only one), and depths must be consistent — depth 4 may never contradict the metaphor at depth 1; if it would, the metaphor is wrong and must be replaced. Add "decode <specific component> --depth N" so I can drill into one part (e.g. the prompt generator) instead of the whole project. Update the skill's CHANGELOG.md.
```

## ADDENDUM B — housekeeping for Builds 1–4

- The line "This runs under protocol-os" in the build prompts is optional. It only instructs the *building agent* to follow your status-block/NEXT_STEP rituals during the build; it creates nothing in your protocol folder. Keep or delete, your call.
- Addendum prompts are paste-material, not installs — save this file anywhere (e.g. next to system-upgrade-prompts.md), never inside ~/.claude/skills/protocol-os/.

## ADDENDUM C — verbatim gets a launcher (belongs to Build 4, in its own session)

Append to the Build 4 prompt (or paste after phase 3):

```
Add a launcher: on Windows, create a desktop shortcut (and Start Menu entry) that starts verbatim with one double-click — a single .exe or a silent .bat/.ps1 wrapper, no console window flashing. Also add "start with Windows" as an installer option, ON by default. Add verbatim --status and verbatim --quit commands, and make double-clicking while it already runs just focus/notify instead of starting a second instance. Deliver a 5-line USAGE.md: how to start it, the hotkey, how to change the hotkey, how to quit.
```
