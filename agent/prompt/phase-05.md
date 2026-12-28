# Phase 05 — Output verification and failure handling

Use this prompt in Codex or Claude Code after Phase 04 gate is verified (or document prerequisite gaps).

> Read AGENTS.md, agent/guides/workflow.md, agent/guides/phase-plan.md and relevant guides. Inspect repository state and latest handoff. Read canonical design sections 3–4, 8, 11–12, 15; focus on FR-06, FR-10–12; TC-07, TC-11.
>
> Implement normalized output parsing, validation and formatting: one-line Commit title <=72 Unicode characters (50 preferred), optional body evidence, PR title <=80, Why/What/How to Test with nonempty bullets. Enforce team rules and deterministic safe normalization; never fabricate text or truncate meaning to satisfy length. Map expected errors to documented exit codes and user-facing hints. Ensure retry-invalid is opt-in and adds at most one API attempt only on format failure; no implicit network retries. Test malformed/overlength/empty drafts and call counts.
>
> Run the appropriate targeted and regression tests and record concrete outcomes. Follow PEP 8, Python 3.10+, security and authorization rules. Subagents may freely be used for bounded tasks; responsibility remains with the primary agent. Use agent/prompt/finish.md and create a KST timestamped handoff with this prompt, acceptance results and next steps. Stop after this phase. Do not begin Phase 06 automatically.

Verify the gate in [phase-plan.md](../guides/phase-plan.md) before reporting completion.
