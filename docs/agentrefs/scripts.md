# Python Scripts

All paths below are repository-root-relative unless noted otherwise.

Python source for the CI scripts invoked by the workflows in [`.github/`](../../.github/). Layout:

- `scripts/src/` - Python packages implementing certification logic, called in GitHub Actions workflows.

## Setup and validation

Everything runs through `scripts/Makefile` using two virtualenvs in `scripts/`: `.venv` (the CI scripts package and its test dependencies) and `venv.lint` (Black and Ruff, used by `format`/`lint`), both installed with uv from `scripts/uv.lock`. Run these commands from `scripts/`:

```bash
make install    # Installs CI scripts and test dependencies to .venv
make format     # Installs dependencies before running style tools
make lint       # Installs dependencies before running lint tools
```

Code style is checked with Ruff (configured in `scripts/ruff.toml`); run `make format` before submitting.

Unit tests for `scripts/src/` run with pytest. To run them locally, run `make install` from `scripts/` and run pytest from the environment it creates:

```bash
./.venv/bin/pytest src/
```

## Conventions

- CI logic in `scripts/` is released into the charts and stage repositories - keep public interfaces (entry points, function signatures used by workflows) backwards compatible where practical.

## Cautions

- Changes to `scripts/src/` trigger the sandbox-based Behave tests on PRs from approvers (see [Functional tests](functional-tests.md)).
- See [Python tooling README](../../scripts/README.md) for cluster token/secret management (`scripts/get-secrets`) - never commit credentials.
