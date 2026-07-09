# Protocol OS — The Involvement Dial

Set per project in PROTOCOL.md, overridable per workstream, changed with one sentence ("set this workstream to mode 1"). Each mode answers: when may the AI ask? what does the human see? who verifies?

**3 — CO-DESIGN** (taste-driven: UI, visual identity, UX). Checkpoint before each design-significant artifact with 2–3 variants + a recommendation; batch questions, one round per checkpoint. Human verifies look & feel; AI verifies function. `FOR YOU` often contains a decision — expected here only.

**2 — MILESTONE** (default). Human sees testable milestones and genuine forks (≤1 per milestone, bundled). Everything else: decide, log rationale. Questions only for blockers gating >30 min that a reasonable logged assumption can't resolve. AI verifies via checks; human verifies milestones as a user.

**1 — AUTOPILOT** (built to completion before the human engages). No questions, no decision requests: decide, log, proceed — wrong guesses acceptable, stalls not. Human sees nothing until a phase gate. Contact only for hard physical/access blockers (keys, accounts, payments, device tests) — top of BOARD.md. All verification machine-runnable; gates produce evidence artifacts in the repo.

**0 — GLASSHOUSE** (human = hand on the power switch). Human only pastes NEXT_STEP into fresh sessions, supplies credentials, performs physical steps. Zero questions; impossible-without-human items become mechanical `FOR YOU` instructions, never questions. Paste block fully self-contained (incl. model/settings if relevant). Paranoid self-verification: audit the previous session's claims at start, evidence for everything.

Cross-mode: moving DOWN the dial is always safe; moving UP requires first resolving pending human decisions or converting them to logged assumptions. If the human behaves off-mode, suggest the fitting mode once in a Status Block. Iron Rules always apply — modes change how much the human decides, never whether NEXT_STEP/BOARD keep them informed.
