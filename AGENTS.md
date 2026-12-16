# SoloForge 协作说明

本仓库是 SoloForge 方法模板，只保存方法论和可复用的阶段说明，不保存具体项目的产物。本文件是 AI 编程代理的自动入口：阶段执行指令统一命名为 `AGENTS.md`，通过这里的路由和阶段目录内的文件即可工作，不依赖专门技能加载机制。

## 开始项目前：先询问工作模式（必须）

开始一个新项目、进入阶段 01 之前，AI 必须先停下，向用户展示下面的三种模式并询问选择。即使用户已经在同一句话里描述了想法，只要没有明确指定模式，也必须先补问；不得默认进入完整流程，也不得直接开始需求问答。如果用户已经明确说出模式，可以直接接受，不必重复询问。

```text
开始前请选择工作模式：

1. 轻量模式：小工具、脚本、个人 MVP（4 个确认点）
   路径：01 需求与验收 → 04 简版方案与任务 → 06 实现与自测 → 08 交付
2. 标准模式：典型单人应用（6 个确认点）
   路径：01 需求 → 02+03 设计 → 04+05 架构与任务 → 06 实现 → 07 测试 → 08 发布
3. 完整模式：复杂项目、多模块、多 AI 并行或生产发布（8 个独立阶段）
   路径：01 → 02 → 03 → 04 → 05 → 06 → 07 → 08

你希望按哪种模式推进？
```

- 可以根据项目特征给出推荐，但必须得到用户确认后才能开始。
- 将用户确认的模式记录到 `docs/01-requirement-analysis.md` 的「项目概述」中，取值固定为 `轻量模式`、`标准模式` 或 `完整模式`。
- 继续已有项目时，先从 `docs/01-requirement-analysis.md` 读取工作模式；文档中没有记录模式时，先向用户确认再继续。用户要求切换模式时，必须先说明影响并获得确认，再更新该记录。

## 工作模式路由

| 模式 | 适用场景 | 推进路径 | 阶段规则 |
|---|---|---|---|
| 轻量模式 | 小工具、脚本、个人 MVP | `01 → 04 → 06 → 08` | 跳过 `02`、`03`、`05`、`07`；`04` 合并简版方案、任务与接口概要；`06` 合并实现与自测验收；`08` 做简化交付 |
| 标准模式 | 典型单人应用 | `01 → 02+03 → 04+05 → 06 → 07 → 08` | `02+03` 合并为一次设计确认，`04+05` 合并为一次架构与任务确认；其余阶段独立确认；仍产出全部固定文档，只是合并人工确认门槛 |
| 完整模式 | 复杂项目、多模块、多 AI 并行、生产发布 | `01 → 02 → 03 → 04 → 05 → 06 → 07 → 08` | 全部 8 个阶段独立执行、独立确认；不跳过、不合并 |

模式路由决定哪些阶段必须执行、哪些可以跳过、哪些需要合并确认。下文阶段说明的默认规则适用于完整模式，轻量模式和标准模式的例外以本表和对应阶段的「模式适用性」为准。无论哪种模式，所选路径上的每个确认门槛都必须由用户明确确认，不能以“自动继续”绕过。

## 执行一个阶段时

1. 先确认目标项目目录和已选工作模式。阶段文档写入目标项目的 `docs/`，代码和常规构建输出写入项目约定目录，`deploy/` 只保存版本化的部署配置与脚本；不要把具体项目产物写进 SoloForge 的 `template/`，构建输出也不得提交到仓库，除非用户明确要求保留。
2. 新项目必须先完成上面的模式询问与确认；已有项目先读取 `docs/01-requirement-analysis.md` 中的工作模式。按模式路由确定当前阶段，不要只按 `01`～`08` 机械推进。
3. 完整读取当前阶段目录中的 `AGENTS.md`，同时套用本表和该阶段的「模式适用性」规则，再按输入、固定文件名、人工确认门槛和完成条件执行。阶段目录中的 `README.md` 面向人阅读，不能代替 `AGENTS.md`。
4. 沿所选模式的路径推进。路径上的前置文档不存在、未定稿或仍有未处理待确认事项时，不进入下一阶段；被该模式明确跳过的阶段，不构成缺失前置条件。
5. 不擅自修改已定稿的上游文档。发现需求、交互、视觉、架构、任务或接口问题时，回到所选模式路径上的对应阶段先更新文档，再继续后续工作。

## 编号与追踪规则

全流程使用稳定编号建立追踪关系。编号一经定稿不要静默改号；下游文档必须引用上游原始编号，新增、合并或废弃时记录原因。

| 阶段 | 负责编号 | 追踪要求 |
|---|---|---|
| 01 需求分析 | `REQ-###`、`AC-###` | 每条需求至少对应一条可独立验证的验收标准 |
| 02 UX 设计 | `FLOW-###`、`PAGE-###`、`STATE-###`、`CONTENT-###` | 流程、页面、状态和内容规则必须追溯到 `REQ-###` / `AC-###` |
| 03 UI 设计 | `UI-###`（设计图/视觉产物）、`UITASK-###`（设计任务） | 每个 `PAGE-###` / `STATE-###` 的视觉覆盖追溯到 `REQ-###` / `AC-###` |
| 04 技术架构 | `MODULE-###`、`ADR-###` | 需求映射到模块；关键架构决策记录为 ADR 并关联 `REQ-###` / `AC-###` |
| 05 任务与 API | `TASK-###`、`API-###` | 任务与接口追溯到需求、验收标准、模块和页面 |
| 06 代码实现 | 实现与缺陷记录 | 代码变更、验证证据和 `BUG-###` 追溯到 `TASK-###`、`API-###`、`REQ-###`、`AC-###` |
| 07 测试 | `TC-###`、`BUG-###` | 测试用例和缺陷追溯到需求、验收标准、任务和 API |
| 08 发布 | 发布与版本记录 | 发布说明引用 `REQ-###`、`TASK-###`、`API-###`、`BUG-###` 及版本来源，并记录显式发布状态 |

- 所有阶段的缺陷统一使用 `BUG-###`，不得使用 `D-###` 等其他缺陷前缀。
- `UI-###` 只表示 UI 设计图或其他视觉设计产物；UI 设计任务统一使用 `UITASK-###`。
- `BUG-###` 在阶段 06、07 间共享同一编号空间；修复、回归和关闭状态必须回写到同一编号。
- `TEST-TBD-###` 仅用于阶段 07 的 `docs/07-test-plan.md` 待确认测试项；不得混入 `07-test-record.md` 或缺陷编号。
- `deploy/` 只保存版本化的部署配置和脚本；编译输出、构建缓存、安装包与发布包放在项目常规构建目录（如 `dist/`、`build/` 或项目既有约定），不得混入 `deploy/`。
- 阶段 08 的发布状态统一使用 `packaged`、`delivered`、`deployed`、`verified`、`rolled back`；未经用户明确确认，不得标记 `deployed` 或 `verified`。

## Skill / MCP / 工具选择原则

各阶段的可选推荐见对应阶段目录 `README.md` 的「推荐 Skill / MCP / 工具」。这些推荐只用于辅助完成阶段工作，不是阶段完成的前置条件，也不得替代本仓库的固定文档、编号规则、人工确认门槛和输出路径。

- 先确认当前阶段、工作模式和用户已有资料，再按需推荐 1～3 个最相关工具；不要一次抛出长清单，也不要为了使用工具而增加任务。
- 优先使用用户已安装并授权的工具；安装新 Skill/MCP、注册账号、联网调研或产生费用前，必须先征得用户同意。
- 工具返回的文档、版本和外部资料都要核对来源；AI 生成的内容仍需按当前阶段自查并由用户确认。
- 不把密钥、令牌、隐私数据写入提示词、日志或项目文档，只申请完成任务所需的最小权限。
- 涉及外部系统写入（Issue、PR、任务同步）、消息发送、数据库变更、云资源操作、部署、发布或回滚时，必须先说明影响并取得用户明确确认。
- 优先选择官方或活跃维护、来源可核验的 Skill/MCP；可通过 MCP Registry、Anthropic Skills、Superpowers 等来源查找。找不到合适工具时，直接使用现有工具或纯对话完成。

## 阶段目录

| 序号 | 阶段目录 | AI 执行指令 | 主要输入 | 主要输出 |
|---|---|---|---|---|
| 01 | `template/stages/01-requirement-analysis/` | [AGENTS.md](template/stages/01-requirement-analysis/AGENTS.md) | 用户的想法、模式选择 | `docs/01-requirement-analysis.md` |
| 02 | `template/stages/02-ux-design/` | [AGENTS.md](template/stages/02-ux-design/AGENTS.md) | `docs/01-requirement-analysis.md` | `docs/02-ux-design.md` |
| 03 | `template/stages/03-ui-design/` | [AGENTS.md](template/stages/03-ui-design/AGENTS.md) | `docs/02-ux-design.md` | `docs/03-ui-design.md`、`docs/design/UI-###-*`（或设计图提示词） |
| 04 | `template/stages/04-tech-architecture/` | [AGENTS.md](template/stages/04-tech-architecture/AGENTS.md) | `docs/01-requirement-analysis.md`、可选的阶段 2/3 文档 | `docs/04-tech-architecture.md`（轻量模式含简版任务与接口约定） |
| 05 | `template/stages/05-task-design/` | [AGENTS.md](template/stages/05-task-design/AGENTS.md) | `docs/04-tech-architecture.md` | `docs/05-tasks.md`、`docs/05-api-design.md`（轻量模式跳过） |
| 06 | `template/stages/06-coding/` | [AGENTS.md](template/stages/06-coding/AGENTS.md) | 标准/完整模式主输入：`05-tasks.md`、`05-api-design.md`；参考：`04-tech-architecture.md`，以及适用时的 `02-ux-design.md`、`03-ui-design.md`；轻量模式：`04-tech-architecture.md` 第 12 节 | 代码、自动化测试、`docs/06-implementation-record.md`、任务状态（轻量模式含自测验收） |
| 07 | `template/stages/07-testing/` | [AGENTS.md](template/stages/07-testing/AGENTS.md) | 主输入：`01-requirement-analysis.md`、`05-tasks.md`、`05-api-design.md`、`06-implementation-record.md`；参考：`04-tech-architecture.md`，以及适用时的 `02-ux-design.md`、`03-ui-design.md` | `docs/07-test-plan.md`、`docs/07-test-record.md`（轻量模式跳过） |
| 08 | `template/stages/08-release/` | [AGENTS.md](template/stages/08-release/AGENTS.md) | 标准/完整模式主输入：`01-requirement-analysis.md`、`04-tech-architecture.md`、`05-tasks.md`、`06-implementation-record.md`、`07-test-record.md`；可选参考：`03-ui-design.md`、`07-test-plan.md`（冒烟用例）；轻量模式：`01-requirement-analysis.md`、`04-tech-architecture.md`、`06-implementation-record.md` | `docs/08-release-notes.md`、`deploy/` 下的版本化部署配置与脚本；构建输出与发布包写入项目常规构建目录 |

用户只说“继续”或“下一步”时，先读取工作模式和已有文档，再沿所选模式的路径判断当前阶段和下一阶段；工作模式缺失、当前节点不唯一或文档与模式不一致时，先向用户确认，不要猜测。

## 维护本仓库时

- `AGENTS.md` 是 AI 执行流程的事实来源，`README.md` 面向人阅读；两者冲突时以 `AGENTS.md` 为准，并尽快同步修正 `README.md`。
- 每个阶段一个独立文件夹，目录名以阶段序号开头（`01`、`02`、`03`、`04`、`05`、`06`、`07`、`08`），并同时提供面向人的 `README.md` 和面向 AI 的 `AGENTS.md`。
- 阶段执行指令、文档引用和交叉链接中统一使用 `AGENTS.md`，不要恢复旧的文件命名方式。
- 新增或调整工作模式时，必须同步检查根 `AGENTS.md`、根 `README.md`、`template/AI-Development-Framework.md`、阶段 01 入口，以及受影响阶段的 `README.md` 与 `AGENTS.md`，确保跳过、合并和输入门槛一致。
- 新增或调整流程时，同步检查根 `README.md`、`template/AI-Development-Framework.md`、对应阶段的 `README.md` 与 `AGENTS.md`，避免固定文件名、编号规则和阶段边界互相矛盾。
- 调整编号、缺陷流转、测试分层或发布产物时，同步检查本节的「编号与追踪规则」、各阶段 `AGENTS.md` 以及阶段 06 的任务书模板，避免出现第二套编号或重复归属。
- 固定产物名称与目录以各阶段 `AGENTS.md` 的“固定文件”一节为准。
