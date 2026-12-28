# Git, PR and Release Workflow

This guide governs developers/agents, not the installed product.

- Default stable branch: `main`. Inspect remote and local status before any work; start from an up-to-date known base if fetching/pulling is permitted. Never directly overwrite protected main or force-push unrelated work.
- Use a descriptive branch such as `feature/phase-01-package-cli`, `fix/validation-error-handling`, or `docs/benchmark-report`. Follow the workflow required by the user or repository protection.
- Commit messages: conventional prefix (feat, fix, docs, test, refactor, chore) optionally with scope; concise imperative subject; no invented test claims. Stage only intended files. The 72-character commit title limit applies to generated product output as well.
- PR template includes Why / What / How to Test and acceptance evidence. Prefer one scoped phase or cohesive fix per PR; include relevant FR/NFR/TC IDs, tests, limitations, handoff link.
- Commit/push/open PR only within authorized scope; do not merge or alter branch protection unless explicitly requested. Handoff must distinguish local commit, remote push, PR creation, merge and tag state.
- Do not upload secrets, unreviewed diffs, raw private snapshots, or API responses.
- Proposed version milestones (not auto-created): `v0.1.0` package scaffold, `v0.2.0` baseline functional CLI, `v1.0.0` verified final release. User approval is required before tagging/publishing; tags refer to reviewed merged commits and an actual completion gate.
- The project is public. Do not choose a software license or publish to PyPI without user authorization; a public GitHub repository alone is not an open-source licensing grant.
