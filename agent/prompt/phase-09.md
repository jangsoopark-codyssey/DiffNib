# Phase 09 — Paired Token Optimization Benchmark

Use this prompt in Codex or Claude Code after Phase 08 gate is verified (or document prerequisite gaps).

> Read AGENTS.md, agent/guides/workflow.md, agent/guides/phase-plan.md and relevant guides. Inspect repository state and latest handoff. Read canonical design sections 10, 13, 15–17; focus on FR-22; TC-18.
>
> Implement scripts/benchmark.py and experiment configs/fixtures/result metadata. Reuse a single safe diff snapshot across E0/E1/E2/E3, task separately, identical model/parameters/rules, repeat/order controlled, cache/retry off. Baseline is safe full context; remove enhanced safe-mode limits equally for the comparison and exclude over-budget baseline pairs. Record actual usage separately from estimates/unknown, latency, calls, file/line counts, validation and quality checklist. Ensure offline tests pass; before live runs set approved fixture, explicit max request count, provider/model and quality rubric. Never fabricate measured numbers, claim API success from mock, or store raw private data. If actual API access/permission is missing, record measured experiment as pending.
>
> Run the appropriate targeted and regression tests and record concrete outcomes. Follow PEP 8, Python 3.10+, security and authorization rules. Subagents may freely be used for bounded tasks; responsibility remains with the primary agent. Use agent/prompt/finish.md and create a KST timestamped handoff with this prompt, acceptance results and next steps. Stop after this phase. Do not begin Phase 10 automatically.

Verify the gate in [phase-plan.md](../guides/phase-plan.md) before reporting completion.
