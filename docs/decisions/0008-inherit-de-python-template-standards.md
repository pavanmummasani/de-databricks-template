# 0008: Inherit standards from de-python-template

**Status:** Accepted

**Context:** `de-python-template` holds the shared standards for this
portfolio. Its records explain each choice. Copies here would drift from
the originals.

**Decision:** Adopt these de-python-template v0.2.6 records unchanged:

- [0003: Pre-commit runs fast checks only](https://github.com/pavanmummasani/de-python-template/blob/v0.2.6/docs/decisions/0003-pre-commit-scope.md)
- [0006: poe as the task runner](https://github.com/pavanmummasani/de-python-template/blob/v0.2.6/docs/decisions/0006-poe-task-runner.md)
- [0007: Lint Markdown structure and prose](https://github.com/pavanmummasani/de-python-template/blob/v0.2.6/docs/decisions/0007-markdown-and-prose-linting.md)
- [0008: Force LF line endings](https://github.com/pavanmummasani/de-python-template/blob/v0.2.6/docs/decisions/0008-force-lf-line-endings.md)
- [0009: Layered secret scanning](https://github.com/pavanmummasani/de-python-template/blob/v0.2.6/docs/decisions/0009-layered-secret-scanning.md)
- [0010: No Dependabot version updates in the template repo](https://github.com/pavanmummasani/de-python-template/blob/v0.2.6/docs/decisions/0010-no-dependabot-in-template-repo.md)
  (since 0.1.4; generated projects keep their own Dependabot)
- [0011: No `--showlocals` in generated pytest options](https://github.com/pavanmummasani/de-python-template/blob/v0.2.6/docs/decisions/0011-no-showlocals.md)
  (since 0.1.5)

Only additions are recorded here: pre-commit also checks bundle files
against the Databricks schema (record 0006), and Spark tests stay out of
hooks because they need Java or a workspace (record 0005).

**Consequence:** A change to a shared standard is made in de-python-template
first, then adopted here by updating the links.
