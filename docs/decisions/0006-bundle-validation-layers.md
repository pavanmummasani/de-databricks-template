# 0006: Offline schema check plus gated bundle validate

**Status:** Accepted

**Context:** `databricks bundle validate` needs workspace credentials. A
template's own CI and new projects have none. Enterprises validate and
deploy from CI as a service principal, ideally through GitHub OIDC
(workload identity federation); Free Edition has no account console to set
that up.

**Decision:** Every commit and CI run checks `databricks.yml` and
`resources/*.yml` against the bundle JSON schema of the pinned CLI version
(check-jsonschema). A separate CI job runs `bundle validate` for both
targets when the `DATABRICKS_HOST` and `DATABRICKS_TOKEN` secrets exist
(host since 0.1.5, record 0010) and passes with a notice
otherwise. Laptops log in with `databricks auth login` (OAuth); no token
goes in `.env`.

**Consequence:** Projects that can use OIDC should replace the token
secret with a federation policy. The CLI version is pinned in `ci.yml` and
in the schema URL in `.pre-commit-config.yaml`; bump both together.
