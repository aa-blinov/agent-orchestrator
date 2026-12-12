# Changelog

All notable changes to Agent Orchestrator. Versions are ordered newest first.

## [Unreleased]

### Added

- Added a bilingual (English/Russian) GitHub Pages landing in `site/`, deployed to GitHub Pages by `.github/workflows/pages.yml`, with the quick start, mechanism, limits, and links into the repository documentation.
- Added an evidence section to the Pages landing summarizing the published research behind bridge-run acceptance, the one-implementer default, consultation scope, correlated second opinions, and the per-task call budget.
- Added `acceptance_commands` and `acceptance_timeout` to implementation delegation. The bridge runs the fixed argv commands itself in the worktree after the agent finishes, stops at the first failure, and marks the call as an error when acceptance fails.
- Added `record_outcome` for the lead to store its verdict (`accepted`, `rejected`, `needs_rework`) on the latest implementation call of a task.
- The usage ledger now stores `session_id`, profile, base commit, diff hash, acceptance status with per-command exit codes and durations, and verdicts alongside token counters. Existing databases gain the columns by migration; prompts, responses, and acceptance output are still not stored.
- `usage_report` now summarizes acceptance and verdicts per task.

### Fixed

- Documentation described the call budget as per-chat in places; it is enforced per `task_id`, with `session_id` recorded per call for traceability.
- Polished the GitHub Pages landing copy in both languages after a full reread and removed a dead CSS rule.
- Re-ran the humanizer check over the full Russian landing text and removed long-dash constructions and remaining bureaucratic markers without changing any facts or figures.
- Ran Impeccable doctor repairs on the design artifacts: compacted `DESIGN.md` to its map (full text preserved in `.impeccable/design-full.md`), refreshed the `design.json` sidecar, and enabled the design hook.
- Added a Components section to the compact `DESIGN.md` map from the shipped CSS and full original, closing the last doctor coverage finding.
- Adjusted the Pages layout after visual review: narrower 920px container with a 72ch text measure on desktop, a compact stacked mechanism on phones, and code commands that wrap instead of clipping.

## [0.4.5] - 2026-11-27

### Changed

- Moved the hard agent call and peer-agent budget from chat `session_id` to `task_id`, so starting a new task in the same chat gets its own budget.
- Added `max_task_calls` and `max_task_peers` configuration keys (alongside `max_session_calls` and `max_session_peers`).
- Updated `usage_report`, tool descriptions, server `instructions`, and documentation to reflect per-task budgets.

## [0.4.4] - 2026-11-27

### Added

- Added configurable `max_session_calls` and `max_session_peers` in `config.json` (defaulting to 4 and 3).
- Added optional `parser` setting for custom CLI agents to reuse structured output and token-usage parsing.

### Fixed

- Close SQLite connections cleanly via `contextlib.closing` to avoid `ResourceWarning`s.
- Escalate `SIGTERM` to `SIGKILL` for active child process groups on server shutdown, including grandchildren holding `stdout` open.
- Bound CLI `stdout`/`stderr` collection in memory with a 2 MiB ring buffer while preserving the truncation marker.
- Validate `tools/call` against `tools_for_host()` dynamically.

## [0.4.3] - 2026-11-12

### Fixed

- Detect structured Antigravity and Codex failures even when their CLI exits with status zero.
- Return tool validation and execution errors using MCP's `isError` result field.
- Run MCP tool calls concurrently so the server can receive cancellation notifications during long agent calls.
- Stop cancelled child process groups and suppress responses for cancelled requests.

## [0.4.2] - 2026-11-12

### Added

- Added an enforced per-chat budget of four agent CLI calls and three distinct peer agents, keyed by a stable `session_id`.
- Added a local Codex plugin package with bundled MCP configuration and an agent-routing skill.
- Added server-level routing instructions for cost-aware delegation.
- Added selectable MCP hosts through `AGENT_ORCHESTRATOR_HOST`.
- Excluded the active host from peer tools to prevent recursive delegation.
- Renamed the project and bridge to host-neutral names.
- Added a shared JSON configuration for built-in and custom CLIs, preferred models, and per-task model profiles.
- Added separate preferred models for research and implementation roles.
- Published the Codex plugin package with a reusable routing skill.
- Set the maximum consultation and implementation call duration to two hours.

## 0.1.0 (2026)

### Added

- Added a local MCP bridge for consultation and delegated implementation with Antigravity, Claude Code, and OpenCode.
- Added separate Git worktrees for implementation results and reviewable diffs.
