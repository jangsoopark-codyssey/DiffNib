# Phase 08 — Context optimization and cache

Use this prompt in Codex or Claude Code after Phase 07 gate is verified (or document prerequisite gaps).

> Read AGENTS.md, agent/guides/workflow.md, agent/guides/phase-plan.md and relevant guides. Inspect repository state and latest handoff. Read canonical design sections 10–12, 13, 15; focus on FR-19–21; TC-15–17.
>
> Implement deterministic full/balanced/compact/minimal policies operating on immutable snapshots. Preserve file/hunk IDs and important changes, summarize generated/lock/binary where appropriate, manage input budget and output reserve, expose inclusion/omission stats and estimates; do not label estimates actual. Reject or explicitly warn on truncation and impossible budget. Implement opt-in cache keyed by normalized snapshot+request/policy/model/config/versions with safe output only, TTL/size, no-cache, and mandatory revalidation. Test deterministic selection, budget boundaries and hit/miss actual API counts. No extra summarizing LLM call.
>
> Run the appropriate targeted and regression tests and record concrete outcomes. Follow PEP 8, Python 3.10+, security and authorization rules. Subagents may freely be used for bounded tasks; responsibility remains with the primary agent. Use agent/prompt/finish.md and create a KST timestamped handoff with this prompt, acceptance results and next steps. Stop after this phase. Do not begin Phase 09 automatically.

Verify the gate in [phase-plan.md](../guides/phase-plan.md) before reporting completion.
