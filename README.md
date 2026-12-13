# de-databricks-template

[![Template self-test](https://github.com/pavanmummasani/de-databricks-template/actions/workflows/template-ci.yml/badge.svg)](https://github.com/pavanmummasani/de-databricks-template/actions/workflows/template-ci.yml)

Databricks project template (Copier) for Declarative Automation Bundles
(formerly Databricks Asset Bundles) with jobs, Lakeflow pipelines, locked
environments, secret scanning and automated quality gates.

## Overview

This template generates the standard foundation for Databricks data
engineering projects. It is built from the official Databricks
[`default-python`](https://github.com/databricks/cli/tree/main/libs/template/templates/default-python)
bundle template, ported to Copier, with the Python standards of
`de-python-template` added.

- **Bundle from the official template**: `dev` target with a personal
  schema per developer, `prod` target, one job and one serverless Lakeflow
  pipeline that share one Python package
- **Testable transformations**: logic lives in pure DataFrame functions;
  pipeline files only name tables and sources
- **Spark where it fits**: Databricks Connect on laptops (no Java), local
  PySpark in CI (no workspace)
- **Bundle checks without a workspace**: every commit checks bundle files
  against the Databricks JSON schema; CI runs `bundle validate` when the
  workspace secrets are set
- **Reproducible environments**: uv with a committed `uv.lock`; CI installs
  with `uv sync --locked`
- **Secrets kept out of git**: OAuth login through the Databricks CLI,
  `.env` for other settings, detect-secrets on commit, TruffleHog in CI
- **Automated quality gates**: Ruff (including security rules), mypy strict,
  pytest with an 80% coverage gate, and sp-repo-review
- **Template updates**: generated projects pull new template releases with
  `copier update`
- **Decision records**: every departure from the standard is documented in
  `docs/decisions/`

## Repository Structure

```text
de-databricks-template/
├── .github/
│   ├── workflows/
│   │   ├── secrets.yml               # TruffleHog secret scan of every push and pull request
│   │   └── template-ci.yml           # Self-test: generate a sample, run all checks with local Spark
│   └── zizmor.yml                    # Workflow security audit settings
├── docs/
│   └── decisions/                    # Decision records for the template design
├── template/                         # Everything below is rendered into a new project
│   ├── .github/
│   │   ├── workflows/ci.yml          # Project CI: checks with local Spark, gated bundle validate
│   │   ├── workflows/secrets.yml     # TruffleHog secret scan
│   │   ├── dependabot.yml            # Actions, pre-commit hooks and uv updates
│   │   └── zizmor.yml
│   ├── docs/decisions/               # Project decision records (starts with 0000)
│   ├── resources/                    # Job and pipeline definitions
│   ├── src/{{package_name}}/          # Wheel package: config, errors, logging, main, transforms
│   ├── src/{{package_name}}_etl/      # Pipeline transformations (one file per table)
│   ├── tests/                        # pytest; `spark` fixture picks Connect or local Spark
│   ├── .vale/styles/Slop/            # Prose rules: buzzwords, filler, em dashes
│   ├── databricks.yml.jinja          # Bundle: artifact, variables, dev and prod targets
│   ├── pyproject.toml.jinja          # Dependencies, groups, tool configuration, poe tasks
│   └── README.md.jinja               # Project README with its own Standards table
├── .gitattributes                    # LF line endings on every OS
├── .pre-commit-config.yaml           # Docs, prose, spelling and workflow checks for this repo
├── .vale.ini                         # Reuses the template's Vale rules
├── CHANGELOG.md                      # Changes per template version
├── copier.yml                        # Template questions and validation
├── LICENSE
└── README.md
```

Files ending in `.jinja` are rendered with the answers to the template
questions; all other files are copied as they are.

## Getting Started

### For Data Engineers

**Prerequisites:** [uv](https://docs.astral.sh/uv/), Git and the
[Databricks CLI](https://docs.databricks.com/dev-tools/cli/install.html)
(Windows: `winget install Databricks.DatabricksCLI`). On Windows, run
`git config --global core.autocrlf input` once, so files keep LF line
endings.

1. Generate a new project:

   ```bash
   uvx copier copy gh:pavanmummasani/de-databricks-template my-project
   cd my-project
   ```

   Answer the four questions (see [Template Questions](#template-questions)).

2. Follow **Setup** and **Deploy** in the generated project's `README.md`
   (uv environment, Databricks login, checks, deploy to your dev copy).

3. Put logic in `src/<package>/transforms.py` (pure DataFrame functions
   with tests) and add pipeline tables under
   `src/<package>_etl/transformations/`. CI runs the same checks with local
   Spark on every pull request.

### For Template Maintainers

One-time setup after creating the repository on GitHub:

1. **Protect `main`**: require a pull request, the `Template self-test`
   checks and the `Secret scan (TruffleHog)` check, and block force-pushes.
2. **Turn on security features** under **Settings → Code security**:
   Dependabot alerts and security updates, secret scanning, and push
   protection.
3. **Release a version** so projects can generate from it and update to it:

   ```bash
   git tag v0.1.0
   git push origin v0.1.0
   ```

   Move the `[Unreleased]` entries in `CHANGELOG.md` under the new version
   first.

## Configuration

### Template Questions

| Question          | Default                         | Validation                                 |
| ----------------- | ------------------------------- | ------------------------------------------ |
| `project_name`    | `my-databricks-project`         | Lowercase letters, digits and hyphens; also the bundle name |
| `package_name`    | `project_name` with `_` for `-` | Valid Python identifier, not a keyword; also names the job and pipeline |
| `github_owner`    | none (required)                 | Valid GitHub user or organization name; used in the CI badge |
| `default_catalog` | `workspace` (Free Edition)      | Letters, digits and underscores            |

Python is fixed at 3.12 (record 0004). Answers are saved in the project's
`.copier-answers.yml` and reused by `copier update`. The workspace URL is
not a question, so it never lands in a committed file (record 0010).

### GitHub Secrets

| Secret             | Needed for                         | Without it                         |
| ------------------ | ---------------------------------- | ---------------------------------- |
| `DATABRICKS_HOST`, `DATABRICKS_TOKEN` | `bundle validate` job in project CI | Job passes with a notice; the offline schema check still runs |

The template repository itself needs no secrets.

## Workflow Triggers

| Event                                   | Workflow / tool                  | Description                                                  |
| --------------------------------------- | -------------------------------- | ------------------------------------------------------------ |
| `git commit`                            | pre-commit                       | Ruff, mypy, detect-secrets, hygiene, spelling, schemas (including the bundle), zizmor |
| Pull request or push to `main`          | `ci.yml` (project)               | `uv sync --locked` with local Spark, `uv run poe check`; gated `bundle validate` |
| Pull request or push to `main`          | `secrets.yml` (project and template) | TruffleHog scan of every commit; push scans are never cancelled |
| Pull request or push to `main` (template) | `template-ci.yml`              | Lints this repo's docs and workflows; generates a sample and runs all checks |
| Weekly (project)                        | Dependabot                       | Grouped update PRs for Actions, hooks and uv (7-day cooldown) |

## Standards

| Practice           | Standard                                          | Enforced by                                            |
| ------------------ | ------------------------------------------------- | ------------------------------------------------------ |
| Bundle layout      | Databricks `default-python` template              | Review against record 0001                             |
| Bundle config      | Databricks bundle JSON schema; workspace validate | check-jsonschema (commit, CI), `bundle validate` (CI with token) |
| Project layout     | Scientific Python development guide               | `sp-repo-review` in CI                                 |
| Dependencies       | uv with a committed lock file                     | `uv sync --locked` in CI                               |
| Lint and format    | Ruff, including security rules (`S`)              | pre-commit and CI                                      |
| Types              | mypy strict                                       | pre-commit and CI                                      |
| Tests              | pytest strict mode, coverage at least 80%, Spark in CI | CI                                                |
| Docs and prose     | Markdown structure, no buzzwords or filler        | pymarkdown and Vale in pre-commit and CI               |
| Secrets            | CLI OAuth profiles and `.env`, never in code      | detect-secrets (commit), TruffleHog (CI), GitHub push protection |
| Workflow security  | Least-privilege permissions, zizmor audit         | pre-commit and CI                                      |
| Dependency updates | Projects: Dependabot, weekly, 7-day cooldown; template: by hand at release | GitHub; record 0008 |
| Template integrity | Generate a sample, run all checks                 | [`template-ci.yml`](.github/workflows/template-ci.yml) |
| Decisions          | Nygard decision records                           | [`docs/decisions/`](docs/decisions)                    |

### Architecture Decisions

| No.  | Decision                                                                                                   |
| ---- | ---------------------------------------------------------------------------------------------------------- |
| 0001 | [Base the template on Databricks default-python](docs/decisions/0001-base-on-default-python.md)            |
| 0002 | [Port default-python to Copier instead of wrapping bundle init](docs/decisions/0002-copier-port-not-bundle-init.md) |
| 0003 | [Serverless only; one job, one pipeline, no notebooks](docs/decisions/0003-serverless-only-no-toggles.md)  |
| 0004 | [Python 3.12 and Databricks Connect 16.4](docs/decisions/0004-python-3-12-and-connect-16-4.md)             |
| 0005 | [Databricks Connect on laptops, local PySpark in CI](docs/decisions/0005-spark-backends-connect-and-local.md) |
| 0006 | [Offline schema check plus gated bundle validate](docs/decisions/0006-bundle-validation-layers.md)         |
| 0007 | [uv_build as the build backend](docs/decisions/0007-uv-build-backend.md)                                   |
| 0008 | [Inherit standards from de-python-template](docs/decisions/0008-inherit-de-python-template-standards.md)   |
| 0009 | [The bundle creates the project schema](docs/decisions/0009-bundle-managed-schema.md)                      |
| 0010 | [No workspace URL in generated projects](docs/decisions/0010-no-workspace-url-in-projects.md)             |

## Troubleshooting

### Spark tests are skipped locally

- No Databricks login in the `DEFAULT` profile. Run
  `databricks auth login --host <workspace URL> --profile DEFAULT`, or set
  `DATABRICKS_CONFIG_PROFILE` to your profile name. CI runs them with local
  Spark either way.

### Bundle schema check fails

- The hook names the file and the key. Compare with the
  [bundle reference](https://docs.databricks.com/dev-tools/bundles/reference.html).

### Secret scan fails

- A found key is live, or its live check errored: revoke the key at the
  provider, then remove it from history.
- "TruffleHog action is vX but version: is Y": the action tag was bumped
  alone (in a generated project, usually by Dependabot). Set the `version:`
  line in `secrets.yml` to the same number in that pull request.

### Template workflows use old action versions

- This repo has no Dependabot version updates (record 0008). Refresh pins
  by hand at release, in both `.github/workflows/` and
  `template/.github/workflows/`, including both `secrets.yml` `version:`
  lines. Generated projects catch up through their own Dependabot.

## Developing the Template

To test a change, generate a sample outside the repository and run every
check, the same way `template-ci.yml` does (Linux, macOS or Git Bash):

```bash
uvx copier copy --defaults --vcs-ref HEAD \
  -d github_owner=example-org . /tmp/sample
cd /tmp/sample && git init -q && uv lock && uv sync --locked && git add -A
uv run poe check
```

Keep `--vcs-ref HEAD`: without it, Copier renders the newest tag instead of
your change. For the CI variant with local Spark, see record 0005.

This repo's own docs are checked by `uvx pre-commit run --all-files` at the
repository root.

## Additional Resources

- [Changelog](CHANGELOG.md)
- [Decision records](docs/decisions)
- [Generated project README](template/README.md.jinja)
- [Declarative Automation Bundles](https://docs.databricks.com/dev-tools/bundles/index.html)
- [Databricks Connect for Python](https://docs.databricks.com/dev-tools/databricks-connect/python/index.html)
- [Lakeflow Spark Declarative Pipelines](https://docs.databricks.com/ldp/index.html)
- [Copier documentation](https://copier.readthedocs.io/)

## Contributing

- Edit files under `template/` and prove the change with a generated sample.
- A change that departs from `default-python` or the Scientific Python
  guide ships with a decision record in `docs/decisions/`.
- Every change adds a line under `[Unreleased]` in `CHANGELOG.md`.
- Releases are tagged with semantic versions so generated projects can
  update with `copier update`.
- This repo has no Dependabot version updates (record 0008). Refresh action
  and hook pins by hand when a release needs it, in both `.github/` and
  `template/`.

## License

Released under the [MIT License](LICENSE).
