# Agent Project Template

An agent skill for planning and tracking work in any Git repository. It combines a reference guide with a small helper script. The skill lives outside your project, and everything it creates inside the project is ignored by Git.

## Install

Clone the repository once, then link it into your agent's skills directory:

```sh
git clone https://github.com/Chivier/agent-project-template.git
ln -s "$PWD/agent-project-template" ~/.claude/skills/agent-project-template
```

For Codex, link it into `~/.codex/skills/` instead. Run `git pull` in the clone to update.

## Use

Ask the agent to start an iteration, show the board, or pick the next task. You can also run the script yourself from the target project, with Git and Python 3.9 or later:

```sh
python3 ~/.claude/skills/agent-project-template/scripts/plan.py new 'Deliver a verifiable milestone'
python3 ~/.claude/skills/agent-project-template/scripts/plan.py board
python3 ~/.claude/skills/agent-project-template/scripts/plan.py next
```

## What It Adds to a Project

| Path | In Git |
| --- | --- |
| `.dev/`, `.plan/`, `.lint/` | Ignored |
| `.gitignore` | `new` appends entries for the three directories if they are not already ignored |

No `AGENTS.md`, script, or template is copied into the project. If an earlier version of this template left workspace files tracked, `new` prints the `git rm --cached` command that untracks them and keeps them on disk.

## Contents

- [SKILL.md](SKILL.md): workspace conventions, commands, and the task format
- [scripts/plan.py](scripts/plan.py): the `new`, `board`, `next`, and `export` commands
- [templates/plan/PLAN.md](templates/plan/PLAN.md): the plan template
- [references/daily-session.md](references/daily-session.md): exporting an iteration to Daily Session
- [references/contextbase.md](references/contextbase.md): maintaining shared knowledge in ContextBase

The task model borrows IDs, dependencies, and verification steps from [Task Master](https://github.com/eyaltoledano/claude-task-master/blob/main/docs/task-structure.md).
