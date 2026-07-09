# Your System, Explained — the come-back-later manual
Written 2026-07-08. If you're reading this months from now: everything below is installed **globally** on the Mac. You don't install anything per project — you just say the magic words in any Claude Code session.

---

## The big picture

Two **layers** run every project, three **tools** work across all of them:

| | What it is | You say | It lives at |
|---|---|---|---|
| 🧠 Brain | Per-project memory: what happened, what was decided, why | "brain init" / "save the brain" / "audit the brain" | `memory/` in each project |
| 📋 Protocol | Per-project coordination: what's next, what YOU must do | "onboard this project into protocol-os" / "show me the board" / "what's next" | `protocol/` in each project |
| 🔍 Decoder | Explains any project in layers, finds what's reusable | "decode this project" | writes `decoder/` in the project |
| 🌾 Harvest | Extracts a component into your personal library | "harvest \<component\>" | `~/component-library/` |
| ⛏️ History Miner | Mines ALL your Claude Code sessions for patterns | "mine my history" | `~/tools/history-miner/out/` |

The brain remembers, the protocol coordinates, the decoder explains, harvest reuses, the miner learns from your own behavior.

---

## 🔍 Decoder — "what is this project, really?"

**In any project, say:** `decode this project`

You get (in a `decoder/` folder inside that project):
- **DECODED.md** — four layers: L0 one metaphor for a 10-year-old → L1 your user manual → L2 the pipeline + every AI prompt in the project + the **choke points** (the few places that govern output quality) → L3 builder detail with every jargon term glossed.
- **COMPONENTS.md** — everything extractable, rated EASY / MEDIUM / TANGLED. This is harvest's shopping list.
- **HIDDEN FEATURES** at the top if the project can do things no doc mentions.

**More ways to say it:**
- `decode this project --visual` → also writes **DECODED.html**, a self-contained page (double-click, opens in any browser, works offline) with the pipeline diagram and choke points highlighted.
- `decode the prompt generator --depth 2` → drill into ONE part, at teaching depth 1–5:
  1 = one metaphor, 3 sentences · 2 = the metaphor as a story · 3 = inputs→steps→outputs · 4 = real mechanisms, jargon glossed · 5 = full builder detail.
- `explain the scoring logic at depth 3` → same dial, natural phrasing.

**A strong opener for a complex project:**
> Run decoder on this project. I want the L0 metaphor, the choke points that govern output quality, and the component registry — flag anything UNVERIFIED rather than guessing. Add --visual.

Decoder never modifies the project. Re-running updates `decoder/` in place.

---

## 🌾 Harvest — "I want that piece in my other project"

**Inside a project that's been decoded, say:** `harvest <component name from COMPONENTS.md>`

You get a folder in `~/component-library/<name>/`:
- **README.md** — plain language: what it is, in → out, one example. Screams `⚠️ COSTS MONEY` if it uses paid APIs.
- the cleaned files (your keys/paths replaced by `{{PLACEHOLDERS}}`)
- **INSTALL.md** — a ready-to-paste prompt for the agent in the RECEIVING project. That's the whole transfer: open the other project's session, paste INSTALL.md, done.
- **PROVENANCE.md** — where it came from, when, which version.

Scan everything you own in 30 seconds: `~/component-library/INDEX.md`.
If a component is rated TANGLED, harvest shows you an untangling plan first and waits for your go. Harvest copies, never moves — the source project is never touched.

---

## ⛏️ History Miner — "what do I keep asking for?"

**Anywhere, say:** `mine my history`

The agent runs `~/tools/history-miner/miner.py` (all local, nothing leaves the machine) over every Claude Code transcript on this Mac, then writes `~/tools/history-miner/out/PATTERNS.md`:
1. Your top repeated request types, with real frequencies
2. Recurring friction → what should become a skill / script / saved prompt
3. Agent mistakes you keep correcting → ready-to-paste CLAUDE.md rules
4. Which projects are alive, which are abandoned

**Also:** `check history backup` → verifies the protection layer:
- `~/.claude/settings.json` has `cleanupPeriodDays: 9999` (⚠️ NEVER set it to 0 — a known bug makes 0 delete everything)
- a weekly launchd job (`com.saya.claude-history-backup`, Mondays 11:00) snapshots `~/.claude/projects/` → `~/Backups/claude-history/<date>/`, keeping the last 12 weeks.

---

## Where everything lives

```
~/.claude/skills/            ← the skills themselves (decoder, harvest, history-miner,
                                protocol-os, brain-init/save/audit) + their CHANGELOGs
~/component-library/         ← harvested components + INDEX.md
~/tools/history-miner/       ← miner script + out/ (STATS, DIGEST, PATTERNS)
~/tools/history-backup/      ← backup.sh (run weekly by launchd)
~/Backups/claude-history/    ← dated transcript snapshots + backup.log
~/Coding/ProtocolOS/         ← THIS folder: master copy of protocol-os +
                                system-upgrade-prompts.md (rebuilds all of this on a new machine)
~/Coding/SecondBrainOS/      ← the brain spec + PROJECTS.md (index of every project with a brain)
<each project>/memory/       ← that project's brain
<each project>/protocol/     ← that project's coordination files (NEXT_STEP.md is your remote control)
<each project>/decoder/      ← that project's decode, once you've run one
```

## Decisions on record (2026-07-08, details in memory/DECISIONS.md)

1. **Decoder stays a skill** — no standalone dashboard app. `decode --visual` (one beautiful HTML per project) is the compromise; revisit only if you crave a cross-project view after real use.
2. **Skills are global, prompts are staged here** — `system-upgrade-prompts.md` is the canonical rebuild kit for other machines (the Windows tower still needs Builds 1–3 run there).
3. **History retention 9999 + weekly backup** — the backup is the real safety net, the setting alone can't be trusted.
4. **Build 4 "verbatim"** (push-to-talk dictation, RTX 5090) is NOT built — it's a Windows desktop app for its own session on the tower. Its prompts: this folder's `system-upgrade-prompts.md` backlog + Addendum C.

## If a skill misbehaves

Say, from any project: `change decoder: <what's not serving you>` (same for harvest / history-miner / protocol-os). The agent edits the global skill and logs it in that skill's CHANGELOG.md. That's also the audit trail of every change ever made.
