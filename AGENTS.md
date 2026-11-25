# Agent 工作约定

## 工作目录

- `.dev/` 保存开发草稿、实验和调试笔记。产品代码和共享文档提交到项目的常规目录。
- `.plan/pN/PLAN.md` 写本轮目标、范围、设计决策和验收。`tasks.json` 记录可独立验收的任务和依赖。
- `.lint/checks.md` 记录单测之外的检查、运行方式和结果。`.lint/corrections.md` 记录纠错，写清观察、正确做法和复验结果。有对应命令或产物时附上引用。

这三个目录由 Git 忽略。单测和团队共用的检查入口随源码提交。开工前读本轮的计划及与任务有关的纠错记录。

## 计划与看板

```sh
python3 scripts/plan.py new '本轮目标'
python3 scripts/plan.py next
python3 scripts/plan.py board
```

只有开始新一轮时执行 `new`。在现有轮次内更新 `tasks.json`，保留已有编号。等依赖完成再开始任务，卡住时写 `blocked_reason`，验收通过后写 `evidence` 并标为 `done`。`board` 从任务清单生成，无需手写另一份看板。

进入站点管理的轮次在 `PLAN.md` 记录站点链接。以站点状态为准，本地任务清单保留为交接时的快照。字段说明和交接格式见 [README](README.md)。
