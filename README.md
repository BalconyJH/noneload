# NoneBot Plugin Load Check Action

A GitHub Action that verifies a NoneBot plugin can be installed and loaded in an isolated `uv` virtual environment. It installs the target package, initializes NoneBot with a generated fake driver, loads the plugin module, validates its metadata and Pydantic `BaseModel` config class, and calls `require()` on detected NoneBot plugin dependencies from the official registry.

## Quick Start

Add `BalconyJH/noneload@v1` to your workflow after `actions/checkout`.

### Single Python Version

```yaml
name: Load Check

on:
  pull_request:
  push:

jobs:
  load-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7.0.0
      - uses: BalconyJH/noneload@v1
        with:
          python-version: "3.12"
          module-name: nonebot_plugin_example
```

### Multiple Python Versions (Matrix)

Use a standard `strategy.matrix` to test multiple Python versions and read step outputs when needed:

```yaml
name: Load Check

on:
  pull_request:
  push:

jobs:
  load-check:
    name: Python ${{ matrix.python-version }}
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        python-version: ["3.12", "3.13", "3.14", "3.15"]
    steps:
      - uses: actions/checkout@v7.0.0
      - id: check
        uses: BalconyJH/noneload@v1
        with:
          python-version: ${{ matrix.python-version }}
          module-name: nonebot_plugin_example
      - name: Print test environment
        run: echo "Loaded=${{ steps.check.outputs.load }} Env=${{ steps.check.outputs.test-env }}"
```

> **Note:** `module-name` can be omitted if it can be auto-detected from `pyproject.toml` (`[tool.nonebot].plugins` or `[project].name`) or a single `nonebot_plugin_*` package directory, though setting it explicitly is recommended.

## Common Configurations

### Passing Plugin Configuration (`.env.prod`)

If your plugin requires configuration values during loading, pass them via `plugin-config` (inline string or secret) or `plugin-config-file` (file path). If both are provided, `plugin-config-file` is appended to `plugin-config`.

```yaml
      - uses: BalconyJH/noneload@v1
        with:
          python-version: "3.12"
          module-name: nonebot_plugin_example
          plugin-config: ${{ secrets.PLUGIN_CONFIG }}
```

Raw configuration content is never printed, logged, written to `result.json`, or included in `GITHUB_STEP_SUMMARY`; only the boolean `config_present` field is recorded.

### Testing Optional Dependencies

Choose one of the following depending on what you want to test:

- **Test all optional dependency groups**: Set `check-optional-dependencies: true` and keep `package: "."` (the default). The action reads every extra under `[project.optional-dependencies]` in `pyproject.toml`, merges them into the local install target automatically, records those requirements in `optional_dependencies`, and includes any installed optional NoneBot plugins in the `require()` check when `load-dependencies` is enabled.
  - Requires a local `package` spec (such as `.` or `./subdir`) and cannot be combined with `install-command`.
- **Test a specific extra only**: Leave `check-optional-dependencies: false` and set `package` explicitly, e.g. `package: ".[postgres]"`.

```yaml
      - uses: BalconyJH/noneload@v1
        with:
          python-version: "3.12"
          module-name: nonebot_plugin_example
          check-optional-dependencies: true
```

### Custom Installation Command

When `install-command` is set, it replaces the default `uv pip install` invocation (and overrides `package`, `editable`, and `install-extra-args`). It runs in `working-directory` with `VIRTUAL_ENV` set and the virtual environment's `bin` (or `Scripts`) directory prepended to `PATH`:

```yaml
      - uses: BalconyJH/noneload@v1
        with:
          python-version: "3.12"
          module-name: nonebot_plugin_example
          install-command: uv pip install --python "$VIRTUAL_ENV/bin/python" --prerelease=allow -e .
```

## Reusable Workflow (Optional)

If you prefer not to write `actions/checkout` and `strategy.matrix` yourself, you can call the repository's reusable workflow directly at the job level. It accepts `python-versions` as a JSON array string, checks out your repository automatically, and runs `BalconyJH/noneload@v1` once per version with `fail-fast: false`.

```yaml
name: Load Check

on:
  pull_request:
  push:

jobs:
  load-check:
    uses: BalconyJH/noneload/.github/workflows/load-check.yml@v1
    with:
      python-versions: '["3.12", "3.13", "3.14", "3.15"]'
      module-name: nonebot_plugin_example
    secrets:
      PLUGIN_CONFIG: ${{ secrets.PLUGIN_CONFIG }}
```

Because the reusable workflow expands into multiple matrix jobs, it does not expose a single aggregate `result-file` output; inspect each job's step summary and logs instead.

## How It Works

1. The composite action uses `astral-sh/setup-uv` to install `uv`, configure the requested Python version, and manage the uv cache.
2. It launches `src/check_load.py` with `uv run --no-project --managed-python --python "$INPUT_PYTHON_VERSION"`.
3. In `working-directory`, `src/check_load.py` provisions a fresh virtual environment under `$RUNNER_TEMP/nonebot-plugin-load-check/.venv`:
   ```bash
   uv python install <python-version>
   uv venv --managed-python --seed --python <python-version> "$RUNNER_TEMP/nonebot-plugin-load-check/.venv"
   uv pip install --python "$RUNNER_TEMP/nonebot-plugin-load-check/.venv/bin/python" -e .
   ```
4. It resolves installed direct dependencies from `pyproject.toml` (plus optional dependencies when `check-optional-dependencies` is `true`) against the NoneBot plugin registry.
5. In the isolated temporary directory (`$RUNNER_TEMP/nonebot-plugin-load-check`), it writes `.env` (`DRIVER=fake`), `.env.prod` (when configured), `fake.py`, and `runner.py`, then executes `runner.py` to run `nonebot.init()`, `nonebot.load_plugin(module_name)`, validate `plugin.metadata.config` against `pydantic.BaseModel`, and `require()` each detected NoneBot plugin dependency.
6. Finally, it writes `result.json`, sets action outputs, and appends a GitHub Step Summary.

## Inputs

### Composite Action Inputs

#### Plugin & Package

- **`module-name`** *(default: `""`)* — Plugin module import path (e.g. `nonebot_plugin_foo`). Auto-detected from `[tool.nonebot].plugins`, `project-link`, or a single `nonebot_plugin_*` directory when omitted.
- **`project-link`** *(default: `""`)* — Distribution name (e.g. `nonebot-plugin-foo`). Defaults to `[project].name` in `pyproject.toml`, or the package name parsed from `package`.
- **`package`** *(default: `.`)* — Local package spec passed to `uv pip install` when `install-command` is not set (e.g. `.`, `.[extra]`).
- **`working-directory`** *(default: `.`)* — Repository subdirectory containing the plugin project.

#### Python & `uv` Environment

- **`python-version`** *(default: `3.12`)* — Python version installed and used by `uv`.
- **`uv-version`** *(default: `""`)* — Version passed to `astral-sh/setup-uv`. When empty, `setup-uv` resolves it from `uv.toml`/`pyproject.toml` or installs the latest version.
- **`uv-cache`** *(default: `true`)* — Enables the `astral-sh/setup-uv` cache. Accepts `true`, `false`, or `auto`.

#### Installation

- **`editable`** *(default: `true`)* — Installs local package specs in editable mode (`-e`) when `install-command` is not set.
- **`install-extra-args`** *(default: `""`)* — Extra arguments appended to `uv pip install` (e.g. `--extra-index-url URL`).
- **`install-command`** *(default: `""`)* — Custom installation command executed with the created venv at the front of `PATH`. Overrides `package`, `editable`, and `install-extra-args`.

#### Plugin Configuration & Dependencies

- **`plugin-config`** *(default: `""`)* — Inline `.env.prod` content used while loading the plugin. Never written to `result.json` or the step summary.
- **`plugin-config-file`** *(default: `""`)* — Path to a file appended to `.env.prod`, relative to `working-directory` unless absolute. Never written to `result.json` or the step summary.
- **`registry-url`** *(default: [NoneBot registry `plugins.json`](https://raw.githubusercontent.com/nonebot/registry/results/plugins.json))* — URL of the NoneBot `plugins.json` registry used to map package dependencies to plugin module names.
- **`load-dependencies`** *(default: `true`)* — Calls `require()` on detected, installed dependent NoneBot plugins after loading the target plugin.
- **`check-optional-dependencies`** *(default: `false`)* — Installs all optional dependency groups from `[project.optional-dependencies]` in `pyproject.toml` and includes installed optional NoneBot plugins in the load check. Cannot be used with `install-command`.

#### Execution & Reporting

- **`timeout`** *(default: `600`)* — Timeout in seconds for Python installation, package installation, inspection, and plugin loading commands.
- **`fail-on-error`** *(default: `true`)* — Fails the action when plugin loading fails.
- **`summary`** *(default: `true`)* — Writes a GitHub Step Summary.

### Reusable Workflow Inputs & Secrets

The reusable workflow accepts every composite action input above (with identical defaults), except it replaces `python-version` with `python-versions` and adds the `PLUGIN_CONFIG` secret:

- **`python-versions`** *(input, default: `'["3.12"]'`)* — JSON array of Python versions. Each entry runs as an independent matrix job.
- **`PLUGIN_CONFIG`** *(secret, default: `""`)* — Secret `.env.prod` content. Takes precedence over the `plugin-config` input.

## Outputs

Available from a composite action step:

- **`load`** — `"true"` if the plugin loaded successfully, `"false"` otherwise.
- **`run`** — `"true"` if the isolated runner was reached, `"false"` if setup or installation failed beforehand.
- **`version`** — Installed plugin distribution version, if detected.
- **`metadata`** — Plugin metadata as compact JSON (`{}` when not detected).
- **`result-file`** — Absolute path to the generated `result.json` file.
- **`test-env`** — Resolved test environment, e.g. `python==3.12.13 nonebot2==2.5.0 pydantic==2.13.4`.

## Result File

The `result-file` output points to a JSON file containing the full check outcome:

```json
{
  "metadata": {
    "name": "Example",
    "desc": "Example plugin",
    "usage": "...",
    "type": "application",
    "homepage": "https://github.com/nonebot/example",
    "supported_adapters": null
  },
  "output": "...",
  "load": true,
  "run": true,
  "version": "0.1.0",
  "config_present": true,
  "test_env": "python==3.12.13 nonebot2==2.5.0 pydantic==2.13.4",
  "module_name": "nonebot_plugin_example",
  "project_link": "nonebot-plugin-example",
  "dependencies": [],
  "optional_dependencies": ["httpx>=0.28"],
  "result_file": "/tmp/nonebot-plugin-load-check/result.json"
}
```

## License

This project is licensed under the [MIT License](LICENSE).
