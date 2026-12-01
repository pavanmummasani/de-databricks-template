# 0003: Serverless only; one job, one pipeline, no notebooks

**Status:** Accepted

**Context:** `default-python` asks whether to include a notebook, a
pipeline and a wheel, whether to use serverless, and supports classic
clusters and `hive_metastore`. Databricks Free Edition has serverless
compute and Unity Catalog only. Notebooks are hard to lint, type-check and
review.

**Decision:** Always generate one job (wheel task, then pipeline refresh)
and one serverless pipeline on Unity Catalog. Drop the include toggles, the
classic-cluster and `hive_metastore` branches, the sample notebooks,
`AGENTS.md`, `.vscode/` and the `fixtures/` helper. Pipeline files are thin
wrappers; logic lives in the package as pure DataFrame functions.

**Consequence:** Fewer questions and one tested shape. Projects that need
classic compute or notebooks add them by hand, with a record.
