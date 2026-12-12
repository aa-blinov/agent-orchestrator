---
name: agent-orchestration
description: Route difficult coding work to installed local CLI agents with a small, reviewable call budget. Use when the active coding assistant needs implementation help, a second opinion, or an independent code review through the local-agents MCP server.
---

# Local agent routing

Use the smallest team that can complete the task reliably.

1. The active coding assistant is the lead. Usually delegate to one implementer, then inspect the returned diff and run the relevant project checks yourself.
2. Before delegating implementation, fix `acceptance_commands` (argv arrays, no shell) in the request. The bridge runs them in the worktree after the agent finishes and records the result; a failed acceptance marks the call as an error. Do not add checks only after seeing the diff.
3. Ask one agent for read-only research or review only when a concrete uncertainty or the cost of a defect justifies the extra call.
4. Use `consult_agents` with two or three agents only when comparing independent opinions could materially change a high-stakes decision. It consumes one call per agent and replaces a single research call; do not also ask the same question through `delegate_agent`.
5. Retry only after a failed call or a concrete finding that needs correction. Reuse an existing agent when practical.
6. After you review the diff and integrate or reject it, record the verdict with `record_outcome` for that `task_id`. The call launches no agent and consumes no budget.

## Task call limit

At the start of a chat, create one stable `session_id` such as `chat-<random-uuid>` and keep using that exact value in every `delegate_agent` and `consult_agents` call for the rest of the chat. This ID is supplied by the caller because most MCP clients do not provide the host chat ID to this local server; the bridge records it on each call for traceability but cannot authenticate it.

The bridge enforces a combined maximum of four agent CLI launches and three distinct peer agents per `task_id`, shared by both delegation tools. A parallel consultation with two agents consumes two launches. The bridge rejects an over-budget request before starting any agent. Use a separate `task_id` for each logical task in the same chat and reuse it when inspecting that task's `usage_report` or recording its outcome. Never mint a new `task_id` to continue the same logical task just to reset the budget; the server cannot independently authenticate task boundaries.

MCP calls that do not launch agents, such as `usage_report` and `record_outcome`, do not consume this quota.

## Delegation details

- Pass the repository directory as `cwd`.
- For implementation, give one bounded deliverable and explicit acceptance checks, and pass them as `acceptance_commands` in the same request so the bridge runs them itself.
- The implementation agent works in a separate Git worktree. Review its branch, status, diff, and acceptance result before integration, then record your verdict with `record_outcome`.
- Do not ask the bridge to repeat an already successful review without a new finding.
