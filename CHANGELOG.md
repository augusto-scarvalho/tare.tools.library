# Changelog

Notable changes to `tare.tools.library` are recorded here, newest first.

## Unreleased

- Retire insecure legacy `tools/mesh/lean_mcp_gateway.py` (unconfined/unfinished MCP prototype) and outdated `tools/governance/round_table_engine.py` (superseded by `tare.tools.os/relay/round_table_engine.py`), and harden `tools/mesh/mesh.py` (`sync()` validates archive members against ZipSlip/symlinks before extraction; `daemon("stop")` requires explicit `TARE_MESH_DAEMON_STOP` instead of running `pkill -f llama-server`).
- The pre-push hook now checks unpublished commits' author and committer emails via `tools/push_preflight.py`, refusing any non-GitHub-noreply address before pushing branches or tags (and cleanly ignoring an empty line forwarded by a hook wrapper).
- First public release. The repository starts from a single commit; earlier history is not published. It contains the
  Library-owned research in `docs/research/` and the derived, rebuildable retrieval index (lexical search and an
  incremental SQLite vector index) with its tools and tests.
