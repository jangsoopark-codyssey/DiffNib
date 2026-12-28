# Phase 03 — Provider-agnostic AI clients

Use this prompt in Codex or Claude Code after Phase 02 gate is verified (or document prerequisite gaps).

> Read AGENTS.md, agent/guides/workflow.md, agent/guides/phase-plan.md and relevant guides. Inspect repository state and latest handoff. Read canonical design sections 7–8, 10, 15; focus on FR-05–07, FR-18; TC-06–08.
>
> Implement AIRequest/AIResponse and AIClient protocol, injected factory and distinct provider/protocol config. Implement OpenAI-compatible (Codyssey), Anthropic and Gemini HTTP adapters via stdlib, confirming current official request/response details and model limits. Mock HTTP contract tests for auth, normalized body, text, actual/missing usage, invalid responses, timeout and relevant HTTP error codes. Load credentials from environment only; validate trusted HTTPS endpoints and redirects. No actual API request by default; record Codyssey live verification as pending until explicitly authorized. Do not invent URL/model IDs or treat mock coverage as live support.
>
> Run the appropriate targeted and regression tests and record concrete outcomes. Follow PEP 8, Python 3.10+, security and authorization rules. Subagents may freely be used for bounded tasks; responsibility remains with the primary agent. Use agent/prompt/finish.md and create a KST timestamped handoff with this prompt, acceptance results and next steps. Stop after this phase. Do not begin Phase 04 automatically.

Verify the gate in [phase-plan.md](../guides/phase-plan.md) before reporting completion.
