# SoloForge 协作说明

本仓库是 SoloForge 方法模板，只保存方法论和可复用的阶段说明，不保存具体项目的产物。本文件是 AI 编程代理的自动入口：阶段执行指令统一命名为 `AGENTS.md`，通过这里的路由和阶段目录内的文件即可工作，不依赖专门技能加载机制。

## 执行一个阶段时

1. 先确认目标项目目录。阶段产物写入目标项目的 `docs/`、代码和部署产物写入目标项目根目录，不要把具体项目产物写进 SoloForge 的 `template/`。
2. 根据用户指定的阶段，完整读取下表中对应的阶段执行指令，再按其中的输入、固定文件名、人工确认门槛和完成条件执行。阶段目录中的 `README.md` 面向人阅读，不能代替 `AGENTS.md`。
3. 严格按阶段顺序推进。前置阶段文档不存在、未定稿或仍有未处理待确认事项时，不进入下一阶段。
4. 不擅自修改已定稿的上游文档。发现需求、交互、视觉、架构、任务或接口问题时，回到对应阶段先更新文档，再继续后续工作。

## 阶段路由

| 序号 | 阶段目录 | AI 执行指令 | 主要输入 | 主要输出 |
|---|---|---|---|---|
| 01 | `template/stages/01-requirement-analysis/` | [AGENTS.md](template/stages/01-requirement-analysis/AGENTS.md) | 用户的想法 | `docs/01-requirement-analysis.md` |
| 02 | `template/stages/02-ux-design/` | [AGENTS.md](template/stages/02-ux-design/AGENTS.md) | `docs/01-requirement-analysis.md` | `docs/02-ux-design.md` |
| 03 | `template/stages/03-ui-design/` | [AGENTS.md](template/stages/03-ui-design/AGENTS.md) | `docs/02-ux-design.md` | `docs/03-ui-design.md`、`docs/design/UI-###-*`（或设计图提示词） |
| 04 | `template/stages/04-tech-architecture/` | [AGENTS.md](template/stages/04-tech-architecture/AGENTS.md) | `docs/01-requirement-analysis.md`、可选的阶段 2/3 文档 | `docs/04-tech-architecture.md` |
| 05 | `template/stages/05-task-design/` | [AGENTS.md](template/stages/05-task-design/AGENTS.md) | `docs/04-tech-architecture.md` | `docs/05-tasks.md`、`docs/05-api-design.md` |
| 06 | `template/stages/06-coding/` | [AGENTS.md](template/stages/06-coding/AGENTS.md) | `docs/05-tasks.md`、`docs/05-api-design.md` | 代码、`docs/06-implementation-record.md`、回填任务状态 |
| 07 | `template/stages/07-testing/` | [AGENTS.md](template/stages/07-testing/AGENTS.md) | `docs/01-requirement-analysis.md`、`docs/05-tasks.md`、`docs/05-api-design.md`、`docs/06-implementation-record.md` | `docs/07-test-plan.md`、`docs/07-test-record.md` |
| 08 | `template/stages/08-release/` | [AGENTS.md](template/stages/08-release/AGENTS.md) | `docs/05-tasks.md`、`docs/06-implementation-record.md`、`docs/07-test-record.md` | `docs/08-release-notes.md`、`deploy/` 下的构建与部署产物 |

用户只说“继续”或“下一步”时，结合目标项目已有文档判断当前阶段（`01`、`02`、`03`、`04`、`05`、`06`、`07`、`08`），不确定时先向用户确认，不要猜测。

## 维护本仓库时

- 每个阶段一个独立文件夹，目录名以阶段序号开头（`01`、`02`、`03`、`04`、`05`、`06`、`07`、`08`），并同时提供面向人的 `README.md` 和面向 AI 的 `AGENTS.md`。
- 阶段执行指令、文档引用和交叉链接中统一使用 `AGENTS.md`，不要恢复旧的文件命名方式。
- 新增或调整流程时，同步检查根 `README.md`、`template/AI-Development-Framework.md`、对应阶段的 `README.md` 与 `AGENTS.md`，避免固定文件名、编号规则和阶段边界互相矛盾。
- 固定产物名称与目录以各阶段 `AGENTS.md` 的“固定文件”一节为准。
