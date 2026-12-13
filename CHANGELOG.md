# Changelog

All notable changes to this template are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions
follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Generated projects receive these changes with `uvx copier update`.

## [Unreleased]

## [0.1.5] - 2026-12-12

### Security

- Generated projects no longer contain the workspace URL. The
  `workspace_host` question is gone and `databricks.yml` sets no host; the
  CLI uses your login profile, or `DATABRICKS_HOST` in CI (record 0010).
- Generated pytest no longer runs with `--showlocals`. A failing test could
  print local variables, such as API tokens, into public CI logs. Pass `-l`
  locally when you need locals.

### Fixed

- Spark tests run through Databricks Connect on a laptop with a login. The
  `spark` fixture failed with "sdkConfig must not be set when connection
  parameters are explicitly configured".
- `APP_ENV` is case-insensitive, like `LOG_LEVEL`: `APP_ENV=PROD` loads as
  `prod` instead of raising `ConfigError`.
- The settings test fixture removes env variables in any case. On Linux a
  lowercase `app_env` in the shell leaked into `test_defaults`.

### Changed

- The `bundle validate` job in CI needs two secrets, `DATABRICKS_HOST` and
  `DATABRICKS_TOKEN`. Projects that set only the token must add the host;
  until then the job passes with a notice.
- This repo and generated projects: `astral-sh/setup-uv` v10.4.2 and
  check-jsonschema 0.40.0.
- Record 0008 links de-python-template v0.2.6 records, including 0011.

## [0.1.4] - 2026-12-01

### Added

- The secret scan in generated projects and in this repo fails when the
  TruffleHog action tag and the scanner `version:` differ, so a Dependabot
  pull request that bumps only the tag goes red.

### Changed

- This repo only: no Dependabot version updates, since Dependabot cannot
  see `template/.github/workflows/`. Pins are refreshed by hand at release.
  Generated projects keep their own Dependabot. Record 0008 now links
  de-python-template v0.2.5 records, including 0010 for this decision.

## [0.1.3] - 2026-11-30

### Fixed

- CI in generated projects and in this repo no longer cancels a running
  `main` build when a newer commit lands; only superseded pull request runs
  are cancelled, so every `main` commit gets a result.

### Changed

- Pre-commit caches in CI fall back to the last saved cache (`restore-keys`),
  so a single hook bump does not rebuild every hook environment.

## [0.1.2] - 2026-11-30

### Changed

- Generated CI uses `actions/setup-java` v6.3.0, `astral-sh/setup-uv`
  v10.4.0, `databricks/setup-cli` v1.28.0 and TruffleHog v3.100.1.
- Pre-commit hooks in generated projects: ruff v0.17.6, pymarkdown v0.9.42,
  zizmor v1.33.1.
- Dependabot no longer lists `/template` for GitHub Actions: it only reads
  the root `.github/workflows`, so template workflow pins are bumped by hand.

### Security

- Generated CI passes `DATABRICKS_TOKEN` only to the `bundle validate` step,
  not to the whole job, so third-party actions never see it.

### Fixed

- The TruffleHog scanner `version:` now matches the action tag (3.100.1) in
  both `secrets.yml` files; the Dependabot bump had moved only the tag.

## [0.1.1] - 2026-11-30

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

[Unreleased]: https://github.com/pavanmummasani/de-databricks-template/compare/v0.1.5...HEAD
[0.1.5]: https://github.com/pavanmummasani/de-databricks-template/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/pavanmummasani/de-databricks-template/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/pavanmummasani/de-databricks-template/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/pavanmummasani/de-databricks-template/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/pavanmummasani/de-databricks-template/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/pavanmummasani/de-databricks-template/releases/tag/v0.1.0
