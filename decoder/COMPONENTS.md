# COMPONENTS — ProtocolOS
Decoded: 2026-07-08. Registry for the `harvest` skill — names are stable across re-runs.

| Component | What it is (plain) | In → Out | Portability | Could benefit |
|---|---|---|---|---|
| status-block-ritual | The end-of-turn block (done / next / you / file-updated) that makes "are you finished?" unnecessary | any working AI turn → 4-line footer | EASY | any AI workflow outside Claude Code (Codex sessions, OpenClaw/Hermes agents) |
| paste-this-resume-pattern | The self-contained resume prompt shape: read X, verify with command Y expecting Z, then do A | dying chat → a block that cold-starts a fresh chat perfectly | EASY | any long-running agent system; the trader bots' restart procedure |
| involvement-dial | The 4-mode contract (Glasshouse/Autopilot/Milestone/Co-Design): when may the AI ask, what must it show, who verifies | one sentence from you → consistent agent autonomy level | EASY | LaunchOS, ScoutBot — anywhere agents over- or under-ask |
| workstream-scope-locks | Parallel-chat traffic rules: SCOPE.md soft locks + HANDSHAKE items instead of file collisions | N parallel chats → zero collisions, one BOARD | MEDIUM (assumes protocol/ file layout) | any project where you run 2+ chats at once |
| one-shot-skill-installer | INSTALL_PROMPT.md's pattern: read → integrate with what exists → copy global → verify → DRY RUN before live | a skill folder → safely installed global skill | EASY | installing anything on the Windows tower |
| system-upgrade-recipes | The Builds 1–4 prompt format: self-contained paste blocks with quality bars and phase gates | one paste → a whole tool built to spec | EASY | template for every future "build me a tool" request |
| brain-protocol-treaty | The integration spec keeping memory and coordination from duplicating or contradicting | two overlapping doc systems → clean division of labor | TANGLED (written specifically for SecondBrainOS paths and rituals) | conceptually reusable if you ever add a third doc system; needs rewrite to move |
