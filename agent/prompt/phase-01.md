# Phase 01 — Package and CLI scaffold

Use this prompt in Codex or Claude Code after Phase 00 gate is verified (or document prerequisite gaps).

> Read AGENTS.md, agent/guides/workflow.md, agent/guides/phase-plan.md and relevant guides. Inspect repository state and latest handoff. Read canonical design sections 2–5, 14–16; focus on FR-01, FR-23; NFR-01, NFR-07, NFR-08.
>
> Create pyproject.toml, src/diffnib, shared CLI entry point and test layout using Python 3.10+ and no runtime third-party dependencies. Define commit and pr argparse subcommands, common options, mutually exclusive scope rules, help, and documented exit codes. Unimplemented actions must fail or clearly indicate pending behavior; do not fake generation. Keep code small; do not implement Git collection or AI integration yet. Install in an isolated environment and verify both diffnib --help and python -m diffnib --help plus subcommand help and invalid argument cases. Add offline CLI tests. Record actual commands and status.
>
> Run the appropriate targeted and regression tests and record concrete outcomes. Follow PEP 8, Python 3.10+, security and authorization rules. Subagents may freely be used for bounded tasks; responsibility remains with the primary agent. Use agent/prompt/finish.md and create a KST timestamped handoff with this prompt, acceptance results and next steps. Stop after this phase. Do not begin Phase 02 automatically.

Verify the gate in [phase-plan.md](../guides/phase-plan.md) before reporting completion.
