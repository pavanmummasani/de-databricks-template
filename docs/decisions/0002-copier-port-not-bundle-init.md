# 0002: Port default-python to Copier instead of wrapping bundle init

**Status:** Accepted

**Context:** `databricks bundle init` renders Go templates and needs a
logged-in workspace (it reads the host, user name and node types). It has
no update path for projects already generated. The other templates in this
portfolio use Copier, which supports `copier update`.

**Decision:** Re-express the needed `default-python` files as Copier
(Jinja) files. The catalog becomes a question (`default_catalog`); the
workspace URL was one until 0.1.5 (see record 0010). The user name is
resolved at deploy time with `${workspace.current_user.*}`. Workflow files
stay non-`.jinja` so GitHub `${{ }}` expressions stay literal.

**Consequence:** Generation works offline and in CI. `bundle.uuid` is not
set (optional). The prod target's hard-coded `permissions` block is dropped;
access is set on the deploying identity instead.
