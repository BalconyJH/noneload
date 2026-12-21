# Changelog

## Unreleased

## v1.0.2 - 2026-12-21

## v1.0.1 - 2026-07-10

### Improvements

- Added GitHub Marketplace branding metadata (`icon` and `color`) to `action.yml`.

## v1.0.0 - 2026-07-10

### New features

- Added the `BalconyJH/noneload` composite GitHub Action (`action.yml`) for installing and loading a NoneBot plugin in an isolated `uv` virtual environment, validating plugin metadata and `BaseModel` config subclasses, and checking installed NoneBot plugin dependencies from the registry.
- Added the reusable matrix workflow (`.github/workflows/load-check.yml`) supporting `python-versions` JSON matrices and the `PLUGIN_CONFIG` secret.
- Added optional dependency testing via `check-optional-dependencies` and structured action outputs (`load`, `run`, `version`, `metadata`, `result-file`, `test-env`) alongside GitHub Step Summary reporting.
