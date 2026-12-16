# SoloForge

SoloForge 是一套面向 AI 协作时代的单人软件开发方法：把“想法 → 设计 → 架构与任务 → 实现 → 测试 → 发布”整理成按阶段推进、可验证、可追踪的工作流。

它不追求重型流程，而是让 AI 承担整理、生成和重复劳动，让人专注于目标、取舍和最终交付。

## 快速开始

1. 开始新项目时，先让 AI 询问并确认工作模式：`轻量模式`、`标准模式` 或 `完整模式`。
2. AI 从根目录 [AGENTS.md](AGENTS.md) 读取公共规则，再按模式进入对应阶段的 `AGENTS.md`。
3. 人只需要说出想法、回答问题、审阅草案，并在确认门槛处明确拍板。
4. 之后可以说“继续”或“下一步”；AI 会依据工作模式和已有文档判断当前节点，信息不足时先确认。

## 仓库内容

- [AGENTS.md](AGENTS.md)：AI 公共执行规则的唯一来源，包含模式询问、路由、编号、确认门槛和工具原则。
- [template/AI-Development-Framework.md](template/AI-Development-Framework.md)：方法总览，说明模式、阶段地图、原则、固定产物和 AI 边界。
- `template/stages/01`～`08`：按序号独立组织的八个阶段，每个阶段包含面向人的 `README.md` 和面向 AI 的 `AGENTS.md`。
- `template/stages/06-coding/references/`：阶段 6 的并行实现指南；`templates/` 提供子代理任务书模板。

`template/` 只保存方法模板，不保存具体项目产物。`AGENTS.md` 是执行依据，`README.md` 是阅读入口。

## 目标项目目录

```text
docs/
  01-requirement-analysis.md
  02-ux-design.md
  03-ui-design.md
  04-tech-architecture.md
  05-tasks.md
  05-api-design.md
  06-implementation-record.md
  07-test-plan.md
  07-test-record.md
  08-release-notes.md
  design/
    UI-###-*.png
    source/
deploy/                  # 仅版本化部署配置与脚本
```

过程文档直接放在目标项目的 `docs/` 根层；阶段 3 的设计图与可复现渲染源码位于 `docs/design/`；代码位于项目约定源码目录。编译输出、安装包和发布包放在常规构建目录（如 `dist/`、`build/`），默认不提交，也不放入 `docs/` 或 `deploy/`。

## 工作模式

| 模式 | 适用场景 | 推进路径 | 确认与裁剪 |
|---|---|---|---|
| 轻量模式 | 小工具、脚本、个人 MVP | `01 → 04 → 06 → 08` | 跳过 `02`、`03`、`05`、`07`；`04` 第 12 节含简版任务与接口概要；`06` 完成自测验收；`08` 简化交付 |
| 标准模式 | 典型单人应用 | `01 → 02+03 → 04+05 → 06 → 07 → 08` | `02+03` 合并一次设计确认，`04+05` 合并一次架构与任务确认；固定文档仍全部产出 |
| 完整模式 | 复杂项目、多模块、多 AI 并行、生产发布 | `01 → 02 → 03 → 04 → 05 → 06 → 07 → 08` | 每个阶段独立执行和确认 |

## 阶段入口

| 阶段 | 目录 | 核心目标 | 固定产物 |
|---|---|---|---|
| 01 需求分析 | [01-requirement-analysis](template/stages/01-requirement-analysis/README.md) | 把想法收敛为可验证的需求与验收标准 | `docs/01-requirement-analysis.md` |
| 02 UX 设计 | [02-ux-design](template/stages/02-ux-design/README.md) | 明确流程、页面职责、状态与内容规则 | `docs/02-ux-design.md` |
| 03 UI 设计 | [03-ui-design](template/stages/03-ui-design/README.md) | 建立视觉系统并产出设计图或逐页提示词 | `docs/03-ui-design.md`、`docs/design/UI-###-*` |
| 04 技术架构 | [04-tech-architecture](template/stages/04-tech-architecture/README.md) | 锁定技术栈、模块边界、数据与质量基线 | `docs/04-tech-architecture.md` |
| 05 任务拆解 | [05-task-design](template/stages/05-task-design/README.md) | 拆分可执行任务并冻结接口契约 | `docs/05-tasks.md`、`docs/05-api-design.md` |
| 06 代码实现 | [06-coding](template/stages/06-coding/README.md) | 按契约实现、测试并完成真实运行验证 | 代码、`docs/06-implementation-record.md` |
| 07 测试 | [07-testing](template/stages/07-testing/README.md) | 独立验证关键路径、验收与非功能要求 | `docs/07-test-plan.md`、`docs/07-test-record.md` |
| 08 发布 | [08-release](template/stages/08-release/README.md) | 形成可交付、可观察、可回滚的发布结果 | `docs/08-release-notes.md`、`deploy/` |

## 追踪约定

全流程使用稳定编号追踪：`REQ-###` / `AC-###`、`FLOW-###` / `PAGE-###` / `STATE-###` / `CONTENT-###`、`UI-###`、`MODULE-###` / `ADR-###`、`TASK-###` / `API-###`、`TC-###` / `BUG-###`。完整规则与工具使用原则见 [AGENTS.md](AGENTS.md)。

`docs/` 中所有固定文档都由对应阶段的 `AGENTS.md` 生成；人工确认点不可省略。各阶段推荐的可选 Skill、MCP 和工具见阶段 `README.md`，它们不是流程的前置条件。
