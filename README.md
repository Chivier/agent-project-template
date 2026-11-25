# Agent Project Template

通过 GitHub 的 **Use this template** 建仓并克隆。使用 Git 和 Python 3.9 或更新版本，在仓库中执行以下命令。

```sh
python3 scripts/plan.py new '交付一个可验证的目标'
python3 scripts/plan.py board
python3 scripts/plan.py next
```

`new` 初始化 `.dev/`、`.lint/` 和 `.plan/p1/`。后续按已有最大编号创建 `p2`、`p3` 等目录。一个 Git clone 的 worktree 共用主工作区里的计划。同一项目有多台机器时，选择一个 clone 新建轮次，其他工作区按任务 ID 交接。

## 本轮怎么维护

把目标、边界和设计写进 `.plan/pN/PLAN.md`，把可独立验收的工作填入同目录的 `tasks.json`。

```json
[
  {
    "id": 1,
    "title": "编写并运行导入样例",
    "status": "todo",
    "depends_on": [],
    "verify": "同一份样例重复导入后只出现一张任务卡"
  }
]
```

任务 ID 是本轮内的正整数，引用时用 `p1.1`。依赖填写同轮的任务 ID。`next` 按清单顺序给出第一个依赖已完成的 `todo`。看板有 `todo`、`doing`、`blocked` 和 `done` 四列。卡在外部条件时填写 `blocked_reason`，完成后填写 `evidence`。`board`、`next` 和 `export` 默认读最新已初始化的轮次，也可以显式传 `p1`。

这个模型借用了 Task Master 的任务 ID、依赖和验收策略。足够独立的子任务直接拆成卡片。参见 [Task Master 的任务结构](https://github.com/eyaltoledano/claude-task-master/blob/main/docs/task-structure.md)。

## Daily Session 交接

```sh
python3 scripts/plan.py export p1 > .plan/p1/board.json
```

导出在本地完成。v1 交接包包含 `version`、从 GitHub `origin` 的 HTTPS 或 SSH 地址归一化得到的 `project_key`、`iteration` 和 `tasks`。每张卡导出 `id`、`title`、`status` 和 `depends_on`。准备导入时检查卡片标题，验收细节、纠错和开发内容留在项目工作区。

站点接入以部署进度为准。导入完成后，在 `PLAN.md` 记下看板链接，以站点中的任务状态为准。本地 `board` 仍可查看导入时的快照。

已有项目可先采用 [AGENTS.md](AGENTS.md) 和 `.gitignore` 的目录约定，再从项目工作区运行此仓库的 `scripts/plan.py`。新建计划会使用本模板的 [PLAN.md](templates/plan/PLAN.md)。
