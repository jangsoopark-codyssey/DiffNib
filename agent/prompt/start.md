# Start a DiffNib Work Session

Use this prompt with Codex or Claude Code when starting a task:

> Work in the DiffNib repository. Read AGENTS.md, the guide index, workflow and phase plan. Inspect the current branch, tree, status and relevant handoff records. Read the relevant canonical specification sections before implementing anything. Identify the requested phase/task and acceptance IDs, then plan and execute only that scope. You may use subagents freely for bounded implementation, review and testing. Follow Python 3.10+, PEP 8 and the shared security and cost rules. Verify the result, record the actual working prompt and evidence in a dated handoff, and stop at the phase gate. Do not auto-merge or proceed to another phase. If credentials, live API usage, or external mutation are necessary, respect the authorization and explicitly bounded scope.

Append the selected phase or concrete issue/bug and any additional user constraints. For initial implementation use `agent/prompt/phase-01.md`.
