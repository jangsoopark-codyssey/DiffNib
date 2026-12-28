# DiffNib

**Turn changes into words.**

DiffNib is a planned Python CLI package that turns Git changes into reviewable commit messages and pull request drafts, using AI APIs without locking the user into a specific provider.

## Design principles

- **Repository-agnostic:** use the tool from any supported Git repository.
- **Provider-agnostic:** Codyssey as the initial live integration; OpenAI-compatible, Anthropic, and Gemini adapters.
- **Convention-agnostic:** project-specific commit and PR conventions via `.diffnib.json`.
- **Token-efficient:** local diff filtering, context optimization, input budgets, and controlled API calls.

## Project status

The repository currently contains the approved-name design specification and shared development harness. Application code, package installation, and live API integration are not implemented yet. Phase 01 begins implementation.

- [Requirements and system design (v1.1)](docs/requirements-and-design.md)
- [Development guides](agent/guides/README.md)
- [Phase plan and gates](agent/guides/phase-plan.md)
- [Start a development session](agent/prompt/start.md)
- [Initial implementation prompt](agent/prompt/phase-01.md)
- [Handoff template](agent/handoff/TEMPLATE.md)

## Planned usage (after implementation)

```bash
git clone https://github.com/jangsoopark-codyssey/DiffNib.git
cd DiffNib
python -m venv .venv
# Activate the environment before installing.
python -m pip install -e .
```

From an independent Git repository:

```bash
diffnib commit
diffnib commit --staged
diffnib pr --base main
diffnib commit --context compact --input-budget 4000
```

Codyssey configuration will be supplied through environment variables. The actual Base URL and model identifier must be confirmed in the Codyssey API console. Never commit API keys.

## Development

Use Python 3.10+ and PEP 8, with no third-party runtime dependencies unless a documented design change is approved. The shared agent entry points are [AGENTS.md](AGENTS.md) and [CLAUDE.md](CLAUDE.md). Develop in small reviewed phases; do not skip verification gates.

The tool will generate text drafts only. It will not automatically commit changes, push a repository, or create a GitHub PR.
