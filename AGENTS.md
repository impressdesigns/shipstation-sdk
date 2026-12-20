# AGENTS.md

Operational guidance for AI agents working in this SDK. Setup, pull request and release steps: [CONTRIBUTING.md](CONTRIBUTING.md).

## Project Overview

`idi-shipstation-sdk` is a typed Python client for the ShipStation API: shipments, labels, carriers, tags, webhooks and tracking on ShipStation's v2 API.

- **Stack:** Python 3.14 or newer, [uv](https://docs.astral.sh/uv/), Pydantic, niquests; Sphinx with furo and sphinx-autoapi for the docs.
- **Distribution:** `idi-shipstation-sdk`, importable as `shipstation_sdk`, published to PyPI when a GitHub release is published.
- **Docs:** https://impressdesigns.github.io/shipstation-sdk/, built from `docs/` and published by `docs.yaml` from `main`.

## Development & Verification Commands

```bash
# Sync every dependency group (dev, tests, docs)
uv sync --all-groups

# Run linters (prek, ruff format + ruff check --fix, mypy --strict, ty) -- rewrites files
uv run nox -s lints

# Run the test suite
uv run nox -s tests

# Build the docs into site/, warning on every unresolved cross-reference
uv run nox -s docs

# Non-mutating equivalents of what CI runs
uv run prek run --all-files
uv run ruff format --check .
uv run ruff check .
uv run mypy --strict src/ tests/
uv run ty check .
uv run python -m coverage run -m pytest -v
```

## Critical Invariants

- **The SDK knows ShipStation and nothing else.** No caller's business rules, names, IDs or defaults; anything a caller chooses is a parameter.
- **Strict in, typed out.** Requests take typed arguments or validated Pydantic models; responses come back as Pydantic models, never raw dictionaries.
- **ShipStation's real behavior is the reference.** A model follows what the API actually sends, and a test records that payload.
- **niquests is the HTTP client.** httpx is never added.
- **Tests never reach ShipStation.** They hand the client canned responses.
- **A change someone using the package would notice bumps `version` in `pyproject.toml` and adds a curated entry to `docs/changelog.rst`** in the same pull request. An entry (`:feature:`, `:bug:` or `:support:`, from the `releases` Sphinx extension) tells that person what changed and what they need to do, never a commit title; a breaking change says **Breaking:**. The pull request that bumps the version adds its `- :release:` line above the entries it ships, so the changelog is ready before the release is published.
- **This repository is public.** Nothing private goes in it: no customer, employee or account names, no internal hostnames, no links into private repositories, and only made-up credentials and IDs in tests and docs.

## Where Things Live

```
src/shipstation_sdk/
├── client.py           # ShipStationClient: one method per endpoint, iter_* for paged lists
├── models.py           # Pydantic request and response models
└── parameters.py       # Typed query parameters for the list endpoints
tests/                  # test_client.py, test_models.py: canned responses
docs/                   # Sphinx guides and changelog.rst; autoapi builds the module index
noxfile.py              # lints, tests, docs, clean
pyproject.toml          # Package, dependency groups, ruff/mypy/ty/coverage/pytest settings
.github/workflows/      # ci.yaml, docs.yaml (GitHub Pages), python-publish-pypi.yaml
```

## Canonical References

- ShipStation API documentation: https://docs.shipstation.com/
- This SDK's documentation: https://impressdesigns.github.io/shipstation-sdk/
