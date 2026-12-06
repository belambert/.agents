# .github

Account-wide GitHub files for my repos: shared GitHub Actions workflows, so CI conventions live in one place instead of being copied into every repo, and default community health files. GitHub applies community health files here, such as `SECURITY.md` or `CONTRIBUTING.md`, to every public repo of mine that doesn't have its own.

## Workflows

| Workflow          | What it does                                                    |
|-------------------|-----------------------------------------------------------------|
| `python-lint.yml` | Checks import order with isort and formatting with black.       |
| `python-test.yml` | Runs `uv sync` and pytest across a matrix of Python versions.   |

Both read tool settings (e.g. `[tool.isort] profile = "black"`) from the calling repo's `pyproject.toml`.

## Usage

Call them from a repo's own workflow files. A `lint.yml`:

```yaml
name: lint

on:
  push:
    branches: [main]
  pull_request:

jobs:
  lint:
    uses: belambert/.github/.github/workflows/python-lint.yml@main
```

A `test.yml` that tests on several Python versions:

```yaml
name: test

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    uses: belambert/.github/.github/workflows/python-test.yml@main
    with:
      python-versions: '["3.13", "3.14", "3.15"]'
```

## Inputs

| Workflow          | Input               | Default      | Description                                   |
|-------------------|---------------------|--------------|-----------------------------------------------|
| both              | `working-directory` | `.`          | Directory containing the project.             |
| `python-lint.yml` | `python-version`    | `"3.13"`     | Python version to lint with.                  |
| `python-test.yml` | `python-versions`   | `'["3.13"]'` | JSON list of Python versions to test on.      |
| `python-test.yml` | `sync-args`         | `""`         | Extra arguments for `uv sync`.                |
| `python-test.yml` | `pytest-args`       | `""`         | Extra arguments for pytest.                   |

## Testing

`self-test.yml` lints the workflows with actionlint and runs both shared workflows against the small package in `tests/fixture/` on every push and PR.

This repo is public so that both public and private repos can call its workflows, and because GitHub only applies the default community health files from a public `.github` repo. Keep anything that names private repos out of it.
