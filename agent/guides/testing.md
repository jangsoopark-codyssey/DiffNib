# Testing, Audit and Acceptance

Use the canonical FR/NFR and TC matrices (sections 3 and 15). Phase gates in `phase-plan.md` determine the required subset.

## Local checks

- Use `python -m unittest discover -s tests -p "test_*.py"` once tests exist; ensure nested test directories are importable/discoverable (add package markers if necessary). Record actual number of tests and failures.
- Use `python -m compileall -q src tests` when those directories exist.
- Check Python 3.10 compatibility, PEP 8 naming/imports/indentation and typing. Optional lint tools may be used if available, but never claim their execution if unavailable.
- Test entry points in an isolated environment via `python -m pip install -e .`, `python -m diffnib --help` and `diffnib --help`. Setup commands are phase 01 onward, not harness-only.
- Use temporary, independent Git repositories for integration tests; configure synthetic local Git identity. Never mutate an existing user repository in automated tests.
- Mock HTTP and test exact normalized payload, usage, error, timeout and call-count behavior; do not use live API calls in automated tests.
- Verify dependency boundary, no API keys in versioned files, and no unsupported external package import.

## Evidence

Record test commands, pass/fail/skip counts, exact reasons for skips, relevant requirements, and remaining risks in handoff. A phase is not complete when a mandatory acceptance criterion remains unresolved. Mark conditional live tests pending until run with valid credentials and permission.

Final audit must independently check all FR-01–FR-24, NFR-01–NFR-09 and TC-01–TC-21 (or documented changed IDs). Include README examples, actual previous-mission PR evidence, convention and safe-mode comparisons, measured benchmark results and known limitations.
