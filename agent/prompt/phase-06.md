# Phase 06 — Repository convention configuration

Use this prompt in Codex or Claude Code after Phase 05 gate is verified (or document prerequisite gaps).

> Read AGENTS.md, agent/guides/workflow.md, agent/guides/phase-plan.md and relevant guides. Inspect repository state and latest handoff. Read canonical design sections 3–4, 9, 11, 15; focus on FR-16; TC-14.
>
> Implement strict .diffnib.json configuration and option precedence. Support language, prefix/scope, tone, optional body and extra PR sections as compatible with mandatory formatting. Reject invalid schema or core-format weakening and never allow repo config to change endpoint/provider/key or execute instruction. Produce baseline vs custom-convention evidence using controlled mock or explicitly authorized safe API case. Analyze an earlier mission repository convention when available; document rules and before/after examples.
>
> Run the appropriate targeted and regression tests and record concrete outcomes. Follow PEP 8, Python 3.10+, security and authorization rules. Subagents may freely be used for bounded tasks; responsibility remains with the primary agent. Use agent/prompt/finish.md and create a KST timestamped handoff with this prompt, acceptance results and next steps. Stop after this phase. Do not begin Phase 07 automatically.

Verify the gate in [phase-plan.md](../guides/phase-plan.md) before reporting completion.
