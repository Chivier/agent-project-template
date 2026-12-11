---
name: agent-project-template
description: Plan and track agent work in a Git repository through local, git-ignored workspace files - numbered iterations in .plan/, development drafts in .dev/, and checks and corrections in .lint/. Use when starting a new iteration, creating or updating PLAN.md or tasks.json, showing the local Kanban board, finding the next ready task, exporting an iteration to Daily Session, or working in a repository that already has a .plan/ directory.
---

# Agent Project Template

This skill is a reference guide plus a helper script. It stays outside the project it is used on. The only files it adds there are the three workspace directories below, and Git ignores all of them.

## Keep the workspace out of Git

- Put everything created for this workflow under `.dev/`, `.plan/`, or `.lint/`. Never stage these files, including with `git add -f`.
- `plan.py new` adds any missing entries to the project's `.gitignore` before it creates the directories. That `.gitignore` edit is the only change to a tracked file.
- Do not copy this skill's files into the project, and do not create an `AGENTS.md` or `CLAUDE.md` for this workflow. If the project has its own agent instructions, follow them.
- If `new` warns that workspace files are already tracked, show the user the suggested `git rm --cached` command and let them decide.

Product code, unit tests, and shared documentation are not workspace files. Keep them in the project's regular tracked directories.

## Workspace

| Path | Contents |
| --- | --- |
| `.dev/` | Development drafts, experiments, and debugging notes |
| `.plan/pN/PLAN.md` | Iteration goal, scope, design decisions, and acceptance criteria |
| `.plan/pN/tasks.json` | Independently verifiable tasks and their dependencies |
| `.lint/checks.md` | Checks beyond unit tests: how to run each one and what it showed |
| `.lint/corrections.md` | What went wrong, how to correct it, and how the correction was verified |

Before starting work, read the active plan and the corrections relevant to the task.

## Commands

Run these from the target project, not from this skill's directory. `<skill-dir>` is the directory that contains this file. Git and Python 3.9 or later are required.

```sh
python3 <skill-dir>/scripts/plan.py new 'Iteration goal'
python3 <skill-dir>/scripts/plan.py next
python3 <skill-dir>/scripts/plan.py board
```

- `new` allocates the number after the highest existing iteration and fills `PLAN.md` from the [plan template](templates/plan/PLAN.md). Keep earlier iterations.
- `next` prints the first `todo` task whose dependencies are done.
- `board` prints the tasks in four columns.

`next` and `board` use the latest iteration unless you pass one, such as `p1`. Linked worktrees share the workspace in the primary worktree. With separate clones, create iterations in one clone only.

## Tasks

`tasks.json` is a list:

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

- IDs are positive integers, unique within the iteration. Keep them stable when editing, and refer to tasks as `p1.1`.
- `depends_on` lists IDs from the same iteration. Start a task once its dependencies are `done`.
- `status` is `todo`, `doing`, `blocked`, or `done`. A `blocked` task needs `blocked_reason`. Mark a task `done` only after its verification passes, and record the result in `evidence`.
- Give independently verifiable subtasks their own entries.

## Optional integrations

- To hand an iteration to Daily Session, read [references/daily-session.md](references/daily-session.md).
- If the project uses ContextBase, read [references/contextbase.md](references/contextbase.md).
