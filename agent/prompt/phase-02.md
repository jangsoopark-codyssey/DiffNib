# Phase 02 — Git repository adapter

Use this prompt in Codex or Claude Code after Phase 01 gate is verified (or document prerequisite gaps).

> Read AGENTS.md, agent/guides/workflow.md, agent/guides/phase-plan.md and relevant guides. Inspect repository state and latest handoff. Read canonical design sections 3–7, 15; focus on FR-01–04; TC-01–05.
>
> Implement root/path validation and typed Git change snapshot via subprocess argument arrays, with cwd, timeouts, status/diff only, no external diff/textconv, no shell. Distinguish tracked HEAD working changes, staged, PR --base committed changes, initial unborn HEAD, untracked-only, clean, binary, rename, merge conflicts and missing base. Use temporary Git repositories and assert no mutation. Provide normalized file/hunk data and scope warnings without exposing secrets; no live AI. Verify status and diff semantics rather than relying on git command return codes alone.
>
> Run the appropriate targeted and regression tests and record concrete outcomes. Follow PEP 8, Python 3.10+, security and authorization rules. Subagents may freely be used for bounded tasks; responsibility remains with the primary agent. Use agent/prompt/finish.md and create a KST timestamped handoff with this prompt, acceptance results and next steps. Stop after this phase. Do not begin Phase 03 automatically.

Verify the gate in [phase-plan.md](../guides/phase-plan.md) before reporting completion.
