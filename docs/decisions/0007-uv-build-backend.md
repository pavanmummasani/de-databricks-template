# 0007: uv_build as the build backend

**Status:** Accepted

**Context:** `default-python` builds the wheel with hatchling.
`de-python-template` uses `uv_build`. The bundle artifact runs
`uv build --wheel`, which works with either backend.

**Decision:** Use `uv_build` with `module-name` set to the package name.

**Consequence:** One backend across the portfolio templates. The
`<package>_etl` folder is not part of the wheel; pipelines read it as
source files.
