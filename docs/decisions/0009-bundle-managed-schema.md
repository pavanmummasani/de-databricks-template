# 0009: The bundle creates the project schema

**Status:** Accepted

**Context:** `default-python` points the job and pipeline at a schema
(`<user>` in dev, `prod` in prod) but never creates it, so the first run
in a fresh workspace fails with "schema not found". Its job-level
`parameters` block feeds only the notebook task, which this template drops.

**Decision:** Add a `schemas` resource built from the `catalog` and
`schema` variables; `schema` defaults to the package name. The pipeline
and the wheel task read catalog and schema from that resource
(`${resources.schemas.<package>_schema.*}`), so the bundle creates it first.
Development mode prefixes the schema per developer (`dev_<user>_<package>`),
which replaces upstream's `<user>` schema; prod uses `<package>`, not
`prod`, so projects in one workspace don't share a schema. Drop the unused
job `parameters` block.

**Consequence:** `databricks bundle destroy` drops the schema and its
tables, in prod too. Run destroy against prod only on purpose. Check the
dev schema name on the first deploy.
