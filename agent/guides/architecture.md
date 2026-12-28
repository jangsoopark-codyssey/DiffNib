# Architecture and Python Guide

Read canonical specification sections 2–12 and 14 as relevant.

## Boundaries

- Presentation: argparse, CLI validation, formatter and exit codes.
- Application: Commit/PR use cases orchestrate ports and policy.
- Domain: dataclasses, Protocol interfaces, typed errors, validation rules.
- Context/Safety: deterministic local transformations; no separate LLM summarization calls.
- Infrastructure: status/diff subprocess, REST clients, config and optional local cache.

Application code depends on domain ports, not concrete HTTP clients. Adapter selection is injected via a factory. Codyssey defaults to the OpenAI-compatible protocol; other compatible services reuse the adapter. Keep provider identity distinct from protocol. Use a Mock AIClient for offline tests.

## Python

- Python 3.10+; use PEP 8 (four-space indentation, readable names, sensible line lengths, imports grouped); apply type hints and concise docstrings. Do not require newer Python features without changing supported versions.
- Prefer dataclasses and Protocol where useful; keep functions cohesive and deterministic. Avoid premature abstraction and empty placeholder packages.
- Runtime dependencies remain empty unless the user explicitly approves a spec change. Build tooling is separate from runtime; use `pyproject.toml`, src layout, and console script `diffnib = "diffnib.cli:main"`.
- `python -m diffnib` and `diffnib` must reach the same CLI controller. Do not duplicate implementation in a root wrapper.
- Unit tests accompany behavior; prefer unittest, tempfile, unittest.mock. No network in routine unit tests.
- Parse paths and subprocess arguments without shell invocation; preserve tracked diff scope semantics. Never run Git mutations from the installed product.
- Format only verified draft data. Cache and safety must not leak raw inputs or keys. Maintain user-visible warnings for omitted information.

## Change control

Preserve FR/NFR/TC IDs. When an interface, default, dependency or behavior differs from the canonical design, update the affected specification section only after making the decision explicit; describe the rationale and validation in the handoff.
