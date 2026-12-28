# DiffNib — Agent Instructions

DiffNib is a provider-agnostic, token-efficient Python CLI for Git commit and PR drafts.

- The canonical specification is [docs/requirements-and-design.md](docs/requirements-and-design.md). Read relevant sections; do not load the entire document unnecessarily.
- Start every task with [agent/guides/workflow.md](agent/guides/workflow.md); find phase prerequisites in [agent/guides/phase-plan.md](agent/guides/phase-plan.md).
- Follow Python 3.10+, PEP 8, type hints, standard-library-first runtime, and the architecture/testing/security guides.
- Work on the authorized phase and branch only; preserve unrelated changes. Subagents and appropriate skills may be used freely, but the primary agent owns integration and verification.
- Keep product behavior read-only with respect to Git. Never expose credentials, raw private diffs, or silently spend API quota.
- For every task, create a dated handoff in `agent/handoff/YYYY-MM-DD-HHMM-task-title.md` (KST) containing the task prompt, scope, changes, tests, outcomes, and next steps.
- Do not claim completion without evidence. Stop at the phase gate; do not merge, publish a release, or run paid/live API experiments without appropriate authorization.

Detailed rules are indexed in [agent/guides/README.md](agent/guides/README.md).
