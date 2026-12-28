# Phase 04 — Commit/PR services and prompts

Use this prompt in Codex or Claude Code after Phase 03 gate is verified (or document prerequisite gaps).

> Read AGENTS.md, agent/guides/workflow.md, agent/guides/phase-plan.md and relevant guides. Inspect repository state and latest handoff. Read canonical design sections 3–5, 7–9, 11–12; focus on FR-08, FR-09, FR-24; TC-09–10.
>
> Implement application services, prompt builder and typed draft models with mock AI. Keep context and convention injectable, use JSON output contract, support user reason, and require facts grounded in the diff. Enforce one normal API attempt; clean/no analyzable diff and dry-run use zero. Ensure Commit and PR draft flows produce reviewable output, never git commit/push or create PR, and do not claim tests passed without evidence. Test both commands end-to-end with mocks.
>
> Run the appropriate targeted and regression tests and record concrete outcomes. Follow PEP 8, Python 3.10+, security and authorization rules. Subagents may freely be used for bounded tasks; responsibility remains with the primary agent. Use agent/prompt/finish.md and create a KST timestamped handoff with this prompt, acceptance results and next steps. Stop after this phase. Do not begin Phase 05 automatically.

Verify the gate in [phase-plan.md](../guides/phase-plan.md) before reporting completion.
