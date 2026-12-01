# Changelog

All notable changes to this template are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions
follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Generated projects receive these changes with `uvx copier update`.

## [Unreleased]

### Fixed

- Spark tests in CI no longer fail on an unclosed py4j socket left by local
  PySpark (pytest turned it into an error). Only loopback (`127.0.0.1`)
  socket warnings are ignored; leaks to other hosts still fail.

### Changed

- This repo's lint job no longer sets up a uv cache, which had no lock file
  to key on and warned on every run.

## [0.1.0] - 2026-11-30

### Added

- Copier template based on the Databricks `default-python` bundle template
  (CLI v1.28.0): `databricks.yml` with `dev` and `prod` targets, one job
  (wheel task, then pipeline refresh) and one serverless Lakeflow pipeline.
- Python standards from `de-python-template` v0.2.3: uv with `uv.lock`,
  Ruff (including `S`), mypy strict, pytest with an 80% coverage gate,
  typed settings, poe tasks, sp-repo-review, pre-commit, Dependabot,
  zizmor, Vale, pymarkdown, codespell.
- Spark tests through Databricks Connect on laptops and local PySpark in CI.
- Offline bundle schema check on every commit; `databricks bundle validate`
  in CI when the `DATABRICKS_TOKEN` secret is set.
- Layered secret scanning: detect-secrets, TruffleHog, GitHub push
  protection.
- A bundle-managed schema, so the first deploy and run work in a fresh
  workspace.
- Decision records 0001 to 0009; shared standards link to
  de-python-template's records (0008).

[Unreleased]: https://github.com/pavanmummasani/de-databricks-template/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/pavanmummasani/de-databricks-template/releases/tag/v0.1.0
