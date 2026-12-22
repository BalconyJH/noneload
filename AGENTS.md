# Repository Guide

This document is the single source of truth for repository structure, development commands, testing, action interface conventions, NoneBot compatibility, changelog, and release rules for both human contributors and coding agents. Keep documented workflows synchronized with structural changes, and run the unit test suite before submitting or handing work back.

For user-facing usage, inputs, outputs, and result JSON examples, see [README.md](README.md).

## Repository Layout

| Path                               | Purpose                                                                                                                               |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `action.yml`                       | Composite GitHub Action entrypoint (`astral-sh/setup-uv` + `src/check_load.py`), defining single-version inputs and outputs.          |
| `src/check_load.py`                | Standalone Python stdlib runner: provisions an isolated `uv` venv, installs the plugin, resolves registry deps, and runs load checks. |
| `tests/test_check_load.py`         | Standard-library `unittest` suite verifying `src/check_load.py` helpers and contracts.                                                |
| `.github/workflows/load-check.yml` | Reusable matrix workflow expanding `python-versions` and forwarding inputs and `PLUGIN_CONFIG` secret to `BalconyJH/noneload@v1`.     |
| `.github/workflows/ci.yml`         | Continuous integration running the unit test suite across Python `3.12`, `3.13`, `3.14`, and `3.15`.                                  |
| `.github/workflows/release.yml`    | Tag-triggered release workflow (`v*.*.*`): runs unit tests, updates the floating major tag `vX`, and creates a GitHub Release.        |
| `README.md`                        | User documentation covering matrix/single-version usage, inputs, outputs, and `result.json` schema.                                   |
| `CHANGELOG.md`                     | User-facing release history following the repository changelog rules.                                                                 |

## Development Workflow

`src/check_load.py` has no third-party runtime dependencies and is executed directly with `uv run --no-project`:

```shell
uv run --no-project --managed-python --python 3.12 python3 -m unittest discover -s tests -v
uv run --no-project --managed-python --python 3.13 python3 -m unittest discover -s tests -v
uv run --no-project --managed-python --python 3.14 python3 -m unittest discover -s tests -v
uv run --no-project --managed-python --python 3.15 python3 -m unittest discover -s tests -v
```

To smoke-test the runner locally against a plugin repository, run `src/check_load.py` from the plugin directory with `INPUT_*` environment variables (such as `INPUT_MODULE_NAME`, `INPUT_PYTHON_VERSION`, and `INPUT_FAIL_ON_ERROR`) and optionally `RUNNER_TEMP`.

Keep `src/check_load.py` strictly Python standard-library only so the composite action never needs to install extra runner dependencies before executing.

## Testing

Unit tests live in `tests/test_check_load.py` and use Python's built-in `unittest` framework.

### Test Design and Restraint

- Load `src/check_load.py` via `importlib.util.spec_from_file_location` as currently structured; do not introduce `pytest` or third-party test dependencies unless the repository explicitly adopts a `pyproject.toml` test environment.
- Test observable contracts (`pyproject.toml` dependency parsing, local package extra merging, registry plugin filtering, runner result parsing, input/config handling) rather than private formatting details or log wording.
- Keep unit tests offline and deterministic: stub network calls (such as `fetch_registry_plugins`) and filesystem state via `tempfile.TemporaryDirectory` rather than contacting external services or mutating the workspace.
- Audit existing test classes before adding tests. Fold related input cases into an existing test class or subtest loop instead of adding near-duplicate test methods.
- Omit trivial tests that merely restate literal constants or default strings.

## Action and Code Conventions

### Input, Output, and Documentation Synchronization

- Keep composite action inputs in `action.yml`, `INPUT_*` environment variables in `src/check_load.py`, forwarded inputs in `.github/workflows/load-check.yml`, and the tables in `README.md` strictly synchronized.
- The only intentional input difference between `action.yml` and `.github/workflows/load-check.yml` is `python-version` (single string) versus `python-versions` (JSON array) plus the reusable workflow's `PLUGIN_CONFIG` secret.
- Keep default values identical across `action.yml`, `.github/workflows/load-check.yml`, `src/check_load.py`, and `README.md`.
- Maintain backward compatibility for all existing input names, output names (`load`, `run`, `version`, `metadata`, `result-file`, `test-env`), and `result.json` keys while releasing under the `v1` major tag.

### Secret Hygiene and Isolation

- Never print, log, write to `result.json`, or include in `GITHUB_STEP_SUMMARY` the raw contents of `plugin-config`, `plugin-config-file`, or `PLUGIN_CONFIG`. Expose only the boolean `config_present` field.
- Always create a fresh virtual environment under `$RUNNER_TEMP/nonebot-plugin-load-check/.venv` (`uv venv --managed-python --seed`), and run `runner.py` with `cwd=test_dir` so `.env`, `.env.prod`, `fake.py`, and `runner.py` remain isolated from the target repository.
- Pass the configured `timeout` to all Python installation, package installation, inspection, and plugin execution subprocesses.

### Runner Protocol and Action Pinning

- `runner.py` reports structured outcomes to `src/check_load.py` on stdout via the `RESULT_MARKER` (`__NONEBOT_PLUGIN_LOAD_CHECK_RESULT__=`) prefix. Preserve this marker and `SetEncoder` serialization (converting `set` values such as `supported_adapters` into sorted lists).
- Pin third-party GitHub Actions to explicit versions (for example `astral-sh/setup-uv@v10.4.2` and `actions/checkout@v7.0.0`) consistently across `action.yml`, `.github/workflows/load-check.yml`, `.github/workflows/ci.yml`, and `.github/workflows/release.yml`.

## NoneBot and NoneFlow Compatibility

`noneload` mirrors the official NoneBot plugin load check in [`nonebot/noneflow`](https://github.com/nonebot/noneflow) (`src/providers/docker_test/`). When `nonebot2` or `noneflow` updates its driver interface or load-check rules, verify alignment across:

- **Fake driver (`write_fake_driver`)**: Match `noneflow`'s `fake.py.jinja` and `nonebot.internal.driver.abstract` so `Driver(BaseDriver, ASGIMixin, HTTPClientMixin, WebSocketClientMixin)` implements every required abstract property and method.
- **Load runner (`write_runner`)**: Match `noneflow`'s `runner.py.jinja` sequence — `init()`, `load_plugin(module_name)`, metadata extraction (`name`, `desc`, `usage`, `type`, `homepage`, `supported_adapters`), `issubclass(plugin.metadata.config, BaseModel)` validation, and `require(dep)` for installed registry plugin dependencies.
- **Registry mapping**: Default `registry-url` points to `https://raw.githubusercontent.com/nonebot/registry/results/plugins.json`, mapping canonicalized `project_link` to `module_name`.

Intentional divergences from `noneflow` that must be preserved unless explicitly changed:

- Uses `uv pip install` (with optional `install-command` override) instead of Docker + Poetry.
- Inspects direct `[project].dependencies` (and `[project.optional-dependencies]` when `check-optional-dependencies` is enabled) from `pyproject.toml`, intersecting with installed distributions.
- Records `config_present` as a boolean rather than echoing raw `.env.prod` content into outputs or summaries.

## Changelog

- Update `CHANGELOG.md` in the same pull request for significant user-visible changes. Compare the final behavior with the latest release tag rather than recording the sequence of commits that produced it.
- Include breaking changes, new action/workflow inputs or outputs, compatibility changes, and observable bug fixes or behavior improvements. Exclude tests, internal refactors, documentation, CI, tooling, and routine dependency maintenance unless they change supported or observable behavior.
- Keep the permanent `## Unreleased` section at the top. Group entries under `### Breaking changes`, `### Notable changes`, `### New features`, `### Improvements`, `### Performance improvements`, and `### Bug fixes` in that order, adding only categories that contain entries.
- Write one bullet for each coherent behavior from the user's perspective: name the affected action input, workflow option, output, or `result.json` field, state the observable result, and give the required migration for breaking changes. Do not include pull request numbers, issue numbers, discarded intermediate designs, or implementation history.
- During release preparation, insert `## vX.Y.Z` without a date immediately below `## Unreleased` and move the accumulated entries into it. Add the actual UTC release date in `YYYY-MM-DD` format after the release; do not guess it in advance or remove `## Unreleased`.

## Commits and Releases

- Keep commits atomic and scoped to one logical change (for example, separating action version bumps from CI matrix changes). Use concise, imperative English commit subjects.
- Releases are triggered by pushing a semantic version tag (`vX.Y.Z`), which runs `.github/workflows/release.yml` to verify unit tests, force-update the floating major tag `vX`, and publish a GitHub Release with generated notes.
- Do not introduce breaking changes to `action.yml`, `.github/workflows/load-check.yml`, or `result.json` without a major version bump.
