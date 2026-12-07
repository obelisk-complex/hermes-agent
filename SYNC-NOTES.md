# Sync notes — 2026-12-07

Updates the fork from the 2026-11-23 sync (`e3e481bee10`) to upstream tip
`48d9f382247` (7,261 commits). Branch: `sync/upstream-2026-12-07` (worktree
`/tmp/sync-2026-12-07`).

## Range

- Pre-sync `origin/main`: `e3e481bee10` (2026-11-23 sync via PR #58)
- Upstream merged: `48d9f382247` (2026-12-07 tip)

## Major upstream restructures handled

- `tools/approval*.py` → new `approval/` package (gate, context, prompt, smart,
  write_approval, detection/, floors, etc.). Old paths are compat shims. Fork's
  dual-signal gate code re-grafted into `approval/gate.py`, `approval/context.py`,
  `approval/smart.py`, `approval/write_approval.py`, `approval/prompt.py`,
  `approval/detection/patterns.py`.
- `tools/mcp_tool*.py` deleted; MCP now lives in `tools/mcp/` package. Upstream's
  `tools/mcp/policy.py` owns readOnlyHint — fork's T12 feature retired (test dropped).
- `tools/delegate_tool_*.py` → `agent/subagents/` package.
- `tools/interrupt.py` → `tools/context.py`.

## Conflicts resolved (defer to upstream unless fork feature)

- 16 workflow files: fork's standard-runner policy kept; `actionlint.yaml` deleted.
- `hermes_cli/plugins_cmd.py`: union (upstream `plugin_identity` + fork mandatory check).
- `tests/hermes_cli/test_profiles_sidebar_cache.py`: union of both test additions.
- All `tools/approval*.py`, `tools/mcp_tool*.py`, `tools/delegate_tool_*.py` paths:
  upstream side (move shims / deletions).

## Fork features preserved

- Dual-signal approval gate (T1-T12): `_smart_gate` with `decide=` callback in
  `approval/gate.py`, `evaluate_dual_signal` in `tools/auto_approval.py`,
  action-tag taxonomy in `tools/action_tags.py` (23 new tags for upstream patterns).
- Mandatory fork plugins (`FORK_MANDATORY_PLUGIN_KEYS`).
- Quality-gate + self-check-enforcer plugins, escalation-ladder + harness skills.
- `/approvals tags` command: `_get_auto_approve_tags`/`_get_auto_approve_mode`
  ported locally into `hermes_cli/approval_mode.py` and `approval/context.py`.
- Audit lines (`action-tags surface=...`) on approval_gate, execute_code_guard,
  mcp_elicitation, write_approval surfaces.

## Verification (all green on HEAD)

- Fork-local tests (39 files diff vs upstream tip): 595 passed, 0 failed, 1 skipped
- `ruff check .`: all checks passed
- `uv lock --check`: pass
- py_compile of all touched files: pass
- No conflict markers remain (except test fixture in test_audit_old_updater_imports.py)
- Tree-diff: fork delta vs upstream = only fork-owned files (plugins, skills, dual-signal
  modules, fork tests/docs, rerere seeds, workflows on fork policy)

## Deliberate deferrals to upstream this sync

- MCP readOnlyHint (T12): upstream's `tools/mcp/policy.py` owns it; fork test retired.
- `tools/approval.py`/`tools/approval_context.py`/`tools/write_approval.py`:
  upstream's shim versions adopted; fork logic ported into the new `approval/` modules.
