# Agent Project Template

Create a repository using **Use this template** on GitHub, then clone it. Run these commands from the clone with Git and Python 3.9 or later.

```sh
python3 scripts/plan.py new 'Deliver a verifiable milestone'
python3 scripts/plan.py board
python3 scripts/plan.py next
```

`new` initializes `.dev/`, `.lint/`, and `.plan/p1/`. Each subsequent run allocates the next number after the highest existing iteration. Linked worktrees share the plan directories in the primary worktree. For projects with separate clones, use one clone to create iterations and refer to tasks by ID across workspaces.

## Maintain an Iteration

Write the goal, scope, and design in `.plan/pN/PLAN.md`. Put independently verifiable tasks in `tasks.json` in the same directory.

```json
[
  {
    "id": 1,
    "title": "Write and run an import example",
    "status": "todo",
    "depends_on": [],
    "verify": "Import the same example twice and confirm that only one task card appears"
  }
]
```

Task IDs are positive integers within an iteration. Refer to tasks as `p1.1`, and list dependencies by their IDs within the same iteration. `next` returns the first `todo` item whose dependencies are complete. The four board columns are `todo`, `doing`, `blocked`, and `done`. Add `blocked_reason` when blocked and `evidence` when done. `board`, `next`, and `export` default to the latest initialized iteration and also accept an explicit iteration such as `p1`.

The model borrows task IDs, dependencies, and verification steps from Task Master. Give independent subtasks their own cards. See [Task Master's task structure](https://github.com/eyaltoledano/claude-task-master/blob/main/docs/task-structure.md).

## Daily Session Handoff

```sh
python3 scripts/plan.py export p1 > .plan/p1/board.json
```

The export runs locally. The v1 payload contains `version`, `project_key`, `iteration`, and `tasks`. The project key comes from the HTTPS or SSH URL of the GitHub `origin` remote. Each card exports `id`, `title`, `status`, and `depends_on`. Review the titles before import and keep verification details, corrections, and development notes in the workspace.

Import is available once the Daily Session deployment supports it. After import, record the board link in `PLAN.md` and manage the iteration's status in Daily Session. The local `board` command continues to show the handoff snapshot.

## ContextBase

If your project uses ContextBase, add a **ContextBase project home** link here to the project's collection or index. Use `.dev/contextbase.md` for a link meant only for the local workspace. The ContextBase MCP connector can read and update that project's durable knowledge. Local planning commands work independently.

Keep accepted decisions, runbooks, and verified findings in ContextBase. Link each update to its supporting evidence. Refer to the active plan or Daily Session for task status. The agent workflow for fetching, patching, and verifying pages is in the [agent guide](AGENTS.md#contextbase).

## Use in an Existing Repository

Adopt the workspace conventions in [AGENTS.md](AGENTS.md) and `.gitignore`, then run this repository's `scripts/plan.py` from the target working copy. New iterations use the [plan template](templates/plan/PLAN.md).
