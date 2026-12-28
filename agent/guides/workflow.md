# Agent Workflow

## 1. Start

1. Read the shared entry point, this guide, the phase-plan and the assigned prompt.
2. Inspect the current branch, status, repository tree, and latest relevant handoffs before changing files. Do not assume a prior phase was merged merely because a handoff exists.
3. Read only the relevant numbered sections of the canonical specification. Its FR/NFR/TC IDs are the product contract.
4. Establish the intended task, applicable phase, acceptance criteria, dependencies, and verification commands. Report blockers or changes to important scope decisions.
5. Use the current authorized work branch, or create a descriptive branch from a verified base when asked to work in Git. Never overwrite uncommitted unrelated work.

## 2. Execute

- Work in small changes. Inspect existing implementations before adding new modules or duplicate tests.
- Subagents are allowed without an arbitrary role limit; use implementation, independent review or testing roles if helpful. Provide bounded tasks, relevant files/requirements, explicit ownership of changes, and test expectations. The primary agent resolves conflicts, integrates results, reruns verification, and owns the final report.
- Use skills when relevant. Store shared durable instructions in guides rather than duplicating provider-specific rules. Optional tool-specific skills may be added only if useful; they must not contradict this harness.
- Follow Python 3.10+, PEP 8, standard-library-first runtime and public interfaces. No unauthorized dependencies.
- Use local offline fixtures first. If a live API request, external publication, credential use, or meaningful expenditure is necessary, obtain the appropriate authorization and honor the request bound. Never record secrets.
- Keep the development harness distinct from the product: developer Git operations are permitted when authorized; the product itself may use only read-only status/diff as specified.

## 3. Verify

Run targeted tests and the appropriate regression suite. Demonstrate requirement IDs and acceptance criteria with recorded commands, outcomes and known gaps. Do not replace real verification with a claim. If the environment prevents a check, record it as not run and identify the exact blocker.

## 4. Handoff

Create one file per completed or blocked task from [the template](../handoff/TEMPLATE.md). Format:
`agent/handoff/YYYY-MM-DD-HHMM-short-kebab-case-task-title.md` (KST; use a different minute or meaningful suffix if collision). Record the actual task prompt or a faithful redacted copy and the canonical prompt path; omit secrets, private diff and authentication data. Record work even when no code changed.

Report branch/commit/PR state only as verified. If a commit is created after writing the handoff, the handoff can record the intended commit scope and the final report can provide the actual SHA; do not invent a self-referential SHA.

Stop at the assigned phase gate. Do not automatically start the next phase or describe pending live experiments as complete.
