# Phase 07 — Safety filtering

Use this prompt in Codex or Claude Code after Phase 06 gate is verified (or document prerequisite gaps).

> Read AGENTS.md, agent/guides/workflow.md, agent/guides/phase-plan.md and relevant guides. Inspect repository state and latest handoff. Read canonical design sections 2–3, 6, 10–11, 15; focus on FR-13, FR-17; TC-12–13.
>
> Implement base denylist, secret-pattern masking, path/reason/context/final-payload checks and advanced file/line limits. Use only synthetic secrets/public fixtures. Safe-mode OFF disables enhanced limits but preserves base secret protection/hard bounds. Ensure no raw secrets in logs, output or artifacts; use robust redaction and warnings. Verify numeric limits and safe on/off comparison. Test prompt injection as untrusted text; document limits of heuristic detection.
>
> Run the appropriate targeted and regression tests and record concrete outcomes. Follow PEP 8, Python 3.10+, security and authorization rules. Subagents may freely be used for bounded tasks; responsibility remains with the primary agent. Use agent/prompt/finish.md and create a KST timestamped handoff with this prompt, acceptance results and next steps. Stop after this phase. Do not begin Phase 08 automatically.

Verify the gate in [phase-plan.md](../guides/phase-plan.md) before reporting completion.
