# 0004: Python 3.12 and Databricks Connect 16.4

**Status:** Accepted

**Context:** Serverless environment 5, DBR 16 and 17 and Databricks
Connect 16.4 all use Python 3.12. `default-python` pins
`requires-python = ">=3.12,<3.13"` and Connect `>=16.4,<16.5`.

**Decision:** Keep both pins. No `python_version` question; `.python-version`
is `3.12`. `sp-repo-review` check `PP004` (no upper cap) is ignored, since
uv must lock Connect for every allowed Python version.

**Consequence:** Raising Python or Connect is a template change made
together with the serverless environment version in the job resource.
