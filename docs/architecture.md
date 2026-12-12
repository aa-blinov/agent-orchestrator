# Architecture

The bridge is a single Python 3 process using only the standard library. The selected host communicates with it over JSON-RPC on stdin and stdout. The bridge launches each provider's native command-line client rather than proxying its model API.

## The shape

| Module | Responsibility |
| --- | --- |
| `src/agent_orchestrator.py` | MCP tool catalog, argument validation, child process lifecycle, Git worktree preparation, and result formatting. |
| `tests/test_agent_orchestrator.py` | Focused checks for protocol handling and CLI argument construction. |

## The data flow

```text
Selected host CLI
  → JSON-RPC request
  → bridge validates agent, task, mode, and project path
  → native agent CLI
  → text and Git status/diff
  → bridge runs acceptance_commands in the worktree (implementation mode)
  → JSON-RPC tool result with acceptance outcome
  → The selected host reviews, integrates, and records its verdict
```

The default routing policy is one lead and one implementer. The lead inspects the result and runs relevant checks; for high-risk changes it can ask one other agent for a focused read-only review. For a material unresolved question, it can ask one agent for research. Parallel consultation is reserved for cases where comparing two or three independent opinions could change a high-stakes decision, and replaces a single research call. Retry only after a failed call or a concrete finding. By default, the bridge enforces at most four agent CLI launches and three distinct peer agents per caller-supplied `task_id`, shared by both delegation tools, while `session_id` identifies the chat. Start a new `task_id` for a new task in the same chat; the limit is hard for that `task_id`, not an authenticated host identity.

Consultation starts up to three planning calls in a thread pool, each as a separate process group. Implementation records the source repository's `HEAD`, creates a unique branch and worktree under `~/.agent-orchestrator/worktrees/`, then runs one agent in that worktree. New files are included by `git add -N` before the bridge collects the diff. The bridge hashes the full diff, then runs any `acceptance_commands` the lead fixed in the request — argv arrays without a shell, in order, in the worktree root, stopping at the first failure. A failed acceptance marks the tool result as an error even when the agent exited successfully; acceptance never runs on a failed or timed-out agent call, and with no commands supplied the result says so instead of implying a pass.

Each CLI runs in its machine-readable output mode where available. The bridge extracts its reported token usage and keeps the final answer separate from the usage ledger. The ledger is a local SQLite database under the user's data directory; it stores task IDs, `session_id`, agent/model/mode, profile, exit status, duration, counters, base commit, diff hash, acceptance status with per-command argv/exit code/duration, and the lead's recorded verdict, but no prompts, responses, or acceptance output. Older databases gain the outcome columns by an idempotent migration on first use. Absent usage fields stay unavailable. Provider counters can differ in how they account for cache and reasoning tokens, so reports sum counters only within one agent and requested model, never across agents, and the sums are informational rather than converted to cost. `usage_report` summarizes acceptance and verdicts per task; `record_outcome` writes the verdict for the latest implementation call of a task and launches no agent.

## Decisions worth knowing about

### Keep provider authentication native

Each agent CLI reads its own login configuration. The bridge only starts the executable and does not read or copy authentication files. An optional model ID can be supplied from the shared model profile; otherwise the CLI's own model choice applies. The cost is that each CLI must already be installed and logged in.

### Keep long calls cancellable

The selected host waits for a result and receives the diff in the same tool call. The bridge handles requests concurrently, so it can still read MCP cancellation notifications while an agent is running. A cancellation stops the associated child process groups and suppresses the cancelled request's response. Both research and implementation calls can run for up to 7200 seconds, so configure the host MCP timeout to 7200 seconds or more.

### A worktree is not a sandbox

The separate branch prevents ordinary edits from mixing with the main checkout. It does not restrict access to other files or Git metadata. OpenCode implementation uses automatic approval to run unattended. Do not treat this as a security boundary or delegate untrusted tasks.

### Start from committed state

Worktrees are created from the source repository's `HEAD`. Uncommitted changes are deliberately not copied; the bridge reports that fact. This avoids copying ignored secrets or temporary artifacts into a delegated checkout.

### Judge by execution, not by the author's framing

The lead writes the task and reviews the diff, so its review shares the framing it delegated from. Acceptance therefore runs in the bridge, not in the lead's judgment: criteria are fixed in the request before the agent starts, executed without a shell in the worktree, and recorded next to the token counters. Reviewing the returned output remains useful, but a pass the bridge did not run is reported as `not run`, never as success. Symmetrically, the lead's final verdict (`record_outcome`) is stored on the call it judges; without recorded outcomes the ledger could only ever optimize price and speed.

## Boundaries

- The bridge must not merge, push, or delete a user's branch.
- Provider credentials remain in their provider's CLI.
- Agent commands and model preferences can be extended in `~/.config/agent-orchestrator/config.json` without editing the bridge.
- The selected host is the integration owner; it reviews the returned diff and runs project checks.
- The bridge has no hosted endpoint, telemetry, API key store, or network client of its own.
