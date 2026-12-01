# 0005: Databricks Connect on laptops, local PySpark in CI

**Status:** Accepted

**Context:** `default-python` tests run through Databricks Connect, so
every Spark test needs a workspace, and CI has none. Local PySpark needs
Java and about 1 GB of RAM; Connect runs compute in the workspace.

**Decision:** Two conflicting uv dependency groups: `connect` (default) and
`spark` (`pyspark>=4.0,<4.1`, matching serverless Spark). The `spark`
fixture in `tests/conftest.py` uses Connect when installed and skips with a
message when there is no Databricks login; otherwise it starts local Spark.
CI installs `dev` and `spark`, adds Java 17, and sets `UV_NO_SYNC=1` so
`uv run` keeps that environment.

**Consequence:** Laptops need no Java. Local Spark tests run only after
`databricks auth login`; CI always runs them. Code must use APIs common to
Spark Connect 16.4 and PySpark 4.0.
