# 0010: No workspace URL in generated projects

**Status:** Accepted (since 0.1.5)

**Context:** `default-python` writes the workspace URL into
`databricks.yml`. Copier also saved it in `.copier-answers.yml`. Projects
from this template are public, so anyone could see which workspace they use.

**Decision:** The template does not ask for the URL, and the bundle targets
set no `host`. The Databricks CLI takes it from the login profile on a
laptop and from the `DATABRICKS_HOST` secret in CI.

**Consequence:** Bundle commands go to whichever workspace the active
profile points to; `databricks auth describe` shows it. `dev` and `prod`
can still use different workspaces through `DATABRICKS_CONFIG_PROFILE` or
separate CI secrets. A private project can add `host` to its targets.
