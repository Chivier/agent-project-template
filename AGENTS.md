# Agent Guide

## Workspace

- Use `.dev/` for development drafts, experiments, and debugging notes. Keep product code and shared documentation in the project's regular tracked directories.
- Use `.plan/pN/PLAN.md` for the iteration goal, scope, design decisions, and acceptance criteria. Use `tasks.json` for independently verifiable tasks and their dependencies.
- Use `.lint/checks.md` for checks beyond unit tests. Record how to run each check and what it showed. In `.lint/corrections.md`, record what went wrong, how to correct it, and how the correction was verified. Reference commands or artifacts where available.

Git ignores all three directories. Commit unit tests and shared check commands alongside the source. Before starting work, read the active plan and corrections relevant to the task.

## Planning and Kanban

```sh
python3 scripts/plan.py new 'Iteration goal'
python3 scripts/plan.py next
python3 scripts/plan.py board
```

Run `new` when starting a new iteration. Keep existing IDs when updating `tasks.json`. Start a task once its dependencies are complete. Fill in `blocked_reason` when blocked. Record `evidence` and mark the task `done` once verification passes. The `board` command renders the task list directly.

After handing off an iteration to Daily Session, record the board link in `PLAN.md`. Maintain task status in Daily Session and keep the local task list as the handoff snapshot. See the [README](README.md#daily-session-handoff) for the export format.

## ContextBase

For projects that use ContextBase, fetch the project home linked in `README.md` or `.dev/contextbase.md` before working from shared project knowledge. Use the ContextBase MCP connector and scope document searches to the verified project collection.

When work changes an accepted decision, a runbook, or a verified finding, update the relevant page within the scope of the task. Fetch its latest text, patch the affected section with `update_document` in `patch` mode, then fetch it again to confirm the edit. Link to the source commit or verification artifact and keep open questions explicit. Add a page under the project home only when the knowledge has no suitable existing home. Set the title in the page's title field and start the body with text or a lower-level heading.

Keep live task status in the active plan or Daily Session board, and leave local logs in the workspace. If the project home or connector is unavailable, record any pending knowledge update in the active plan's handoff section.
