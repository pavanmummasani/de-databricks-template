# 0001: Base the template on Databricks default-python

**Status:** Accepted

**Context:** Databricks publishes `default-python`, the bundle template
behind `databricks bundle init`, with jobs, a Lakeflow (Spark Declarative)
pipeline and a Python wheel. Its layout is what Databricks docs and other
teams expect.

**Decision:** Start from `default-python` as shipped in Databricks CLI
v1.28.0: `databricks.yml` with `dev` (development mode, per-developer copies)
and `prod` targets, `catalog` and `schema` variables, a wheel artifact built
with `uv build`, one job in `resources/`, one serverless pipeline that
globs `src/<package>_etl/transformations/`. Add the Python standards from
`de-python-template`.

**Consequence:** Changes upstream are reviewed by hand when the CLI version
is bumped. Departures are listed in records 0002 onward.
