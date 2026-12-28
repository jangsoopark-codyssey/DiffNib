# Phase Plan and Gates

The authoritative product design is `docs/requirements-and-design.md`. Each phase has a prompt in `agent/prompt/`. Run one phase at a time. The harness is Phase 00 (documentation/bootstrap), not an implemented CLI.

| Phase | Scope | Gate / evidence |
|---|---|---|
| 00 | Naming and shared harness | Versioned design, entry points, guides, prompts, handoff, repository setup |
| 01 | Package and CLI scaffold | Python 3.10+ src layout, runtime dependencies empty, install help and module help, option/exit-code contract, local tests |
| 02 | Git adapter | FR-01–04; TC-01–05 targeted, temporary repos for HEAD/staged/base/unborn/untracked/clean; no mutation |
| 03 | AI providers | FR-05–07,18; TC-06–08 contract tests; one-call policy, normalized real/missing usage; mock all adapters |
| 04 | Prompt and services | FR-08–09,24; TC-09–10 core generation via mock, Why/What/How to Test; no fabricated test claims |
| 05 | Validation and errors | FR-10–12; TC-11 plus regression; 72/80 hard title limit, section rules, optional bounded retry, deterministic formatting |
| 06 | Convention | FR-16; TC-14; .diffnib.json schema, precedence, no API endpoint overrides, before/after evidence |
| 07 | Safety | FR-13,17; TC-12–13; no real secrets; synthetic ON/OFF and numeric policy evidence |
| 08 | Optimization and cache | FR-19–21; TC-15–17; deterministic strategies, budget and usage warnings, opt-in cache |
| 09 | Benchmark | FR-22; TC-18; reproducible paired benchmark, offline first, explicitly bounded authorized live runs and quality checklist/results |
| 10 | Final audit and practical use | FR-14–15, all remaining tests incl. TC-19–21; live Codyssey commit/PR smoke, actual prior mission PR + 5–10 lines correction summary, convention/safety comparisons, measured results, README and submission evidence |

Phase prerequisites: prior implementation/test evidence and review of pending limitations; a live test can remain pending only if clearly separated from an offline implementation gate. Phase 09/10 completion requires actual measurements or explicit documented revised scope approved by user. Never advance silently.

For a newly assigned task, load `start.md` plus the phase prompt. At the end, use `finish.md` and write a dated handoff. Keep ID traceability rather than duplicating requirements in multiple files.
