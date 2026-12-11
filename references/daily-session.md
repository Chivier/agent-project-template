# Daily Session Handoff

Run from the target project:

```sh
python3 <skill-dir>/scripts/plan.py export p1 > .plan/p1/board.json
```

The export runs locally. The v1 payload contains `version`, `project_key`, `iteration`, and `tasks`. The project key comes from the HTTPS or SSH URL of the GitHub `origin` remote. Each card exports `id`, `title`, `status`, and `depends_on`. Review the titles before import and keep verification details, corrections, and development notes in the workspace.

Import is available once the Daily Session deployment supports it. After import, record the board link in `PLAN.md` and maintain the iteration's task status in Daily Session. The local task list stays as the handoff snapshot, and `board` continues to show it.
