# Guide Index

Use `AGENTS.md` as the shared entry point. These documents explain workflow and implementation discipline; the canonical product specification is [docs/requirements-and-design.md](../../docs/requirements-and-design.md).

| Guide | Read when |
|---|---|
| [Workflow](workflow.md) | Every task: planning, delegation, handoffs, completion |
| [Phase plan](phase-plan.md) | Selecting a phase; prerequisites and exit gates |
| [Architecture and Python](architecture.md) | Designing, changing or reviewing application code |
| [API and security](api-security.md) | Git collection, APIs, secrets, configuration, safety |
| [Testing and verification](testing.md) | Adding functionality, auditing, completing a phase |
| [Context optimization and benchmark](benchmark.md) | Context selection, token estimates, empirical comparison |
| [Git and release](git-workflow.md) | Creating branches, commits, PRs, tags and release evidence |

The canonical specification takes precedence for product behavior; these guides provide implementation and workflow details. If a requested change conflicts with the specification, document it and obtain an explicit decision rather than silently weakening requirements.
