# SoloForge

SoloForge 是一个以 AI 时代软件开发工作方法为核心的项目文档与实践仓库，目标是把“想法 → 产品设计 → 研发 → 测试 → 发布”这条链路整理成一套简单、可复用、适合长期坚持的开发方法。

## 项目概览

这个项目的核心目标是：

- 把软件开发过程整理成一套稳定、可复用的工作方法
- 用 AI 提升需求拆解、产品设计、任务分解、测试辅助和文档生成能力
- 让每个阶段都有明确输出，便于执行、协作、复盘与迭代
- 在不追求复杂流程的前提下，尽量保持简单、可验证、可持续

## 为什么建立这个项目

在 AI 时代，软件开发并不是简单地让 AI 直接写代码，而是要把 AI 变成一个真正能帮助人提高效率的协作工具。

SoloForge 的价值在于：

- 把开发过程从“感觉式”切换为“结构化”
- 把任务从“模糊需求”变成“可执行清单”
- 把设计、研发、测试、发布串成一个完整闭环
- 让工作方法可以被反复复用，而不是每次都重做一套流程

## 文档结构

当前仓库中的主要内容如下：

- [template/AI-Development-Framework.md](template/AI-Development-Framework.md)：总框架文档，说明 AI 时代软件开发的总体工作方法、阶段划分、AI 协作方式和关键输出。
- [AGENTS.md](AGENTS.md)：AI 协作入口与阶段路由，说明 AI 如何自动发现并执行各阶段指令。
- [template/stages/01-requirement-analysis/README.md](template/stages/01-requirement-analysis/README.md)：阶段 1：需求分析阶段。通过交互式对话把一个想法逐步整理成需求分析文档。
- [template/stages/02-ux-design/README.md](template/stages/02-ux-design/README.md)：阶段 2：UX 设计阶段。交互式梳理用户流程、页面职责、页面状态和交互反馈，定稿 UX 文档。
- [template/stages/03-ui-design/README.md](template/stages/03-ui-design/README.md)：阶段 3：UI 设计阶段。基于已确认的 UX 建立 UI 设计规范，生成页面提示词并直接产出设计图（也可只输出设计图提示词）。
- [template/stages/04-tech-architecture/README.md](template/stages/04-tech-architecture/README.md)：阶段 4：技术架构选型阶段。对比候选方案并锁定技术栈、分层、模块划分、数据与接口约定。
- [template/stages/05-task-design/README.md](template/stages/05-task-design/README.md)：阶段 5：任务拆解与文档编写阶段。把架构拆成可执行、可验证的任务，并定稿任务文档与 API 文档。
- [template/stages/06-coding/README.md](template/stages/06-coding/README.md)：阶段 6：代码实现阶段。按已定稿的任务与 API 文档实现代码，记录实现过程并做端到端验证；任务数量较多时先冻结契约、再按模块并行交给多个 AI 子代理。
- [template/stages/07-testing/README.md](template/stages/07-testing/README.md)：阶段 7：测试阶段。制定测试计划与分层策略，管理用例、缺陷修复回归和发布阻断判断。
- [template/stages/08-release/README.md](template/stages/08-release/README.md)：阶段 8：发布阶段。核对版本来源与发布条件，准备部署配置、观察方案、发布说明和可数据恢复的回滚方案。

每个阶段独立放在 `template/stages/` 下的编号文件夹中（`01`、`02`、`03`、`04`、`05`、`06`、`07`、`08`），并统一包含两类文件：

- `README.md`：面向人阅读，说明阶段目标、操作步骤和固定产物。
- `AGENTS.md`：面向 AI 的阶段执行指令，支持交互式推进、人工确认门槛、固定输出与阶段约束。阶段 6 的 `AGENTS.md` 还包含并行实现方式，并配套 `templates/agent-task-brief.md` 子代理任务书模板。

根目录的 `AGENTS.md` 是自动入口和阶段路由表；AI 读取目标阶段的 `AGENTS.md` 即可工作，不需要额外的技能加载机制。

`template/` 只放方法模板，不含任何具体项目的产物。用这套模板推进一个项目时，各阶段的过程文档统一放在该项目根目录下的 `docs/` 目录，直接放在 `docs/` 根层（如 `docs/01-requirement-analysis.md`、`docs/05-tasks.md`、`docs/06-implementation-record.md`），文件名以阶段编号开头；阶段 3 的设计图放在 `docs/design/` 子目录，文件名以 `UI-###` 编号开头（如 `UI-001-login.png`）；阶段 6 生成的代码放在项目约定源码目录。`deploy/` 只保存版本化的部署配置与脚本，编译输出、安装包和发布包放在项目常规构建目录（如 `dist/`、`build/`），构建输出默认不提交。

## 编号与追踪

全流程用稳定编号串联需求、设计、实现、测试和发布，详细规则见 [AGENTS.md](AGENTS.md) 的「编号与追踪规则」。核心约定：需求与验收使用 `REQ-###` / `AC-###`；UX 与 UI 使用 `FLOW-###`、`PAGE-###`、`STATE-###`、`CONTENT-###` 和 `UI-###`（仅表示视觉设计产物，设计任务使用 `UITASK-###`）；架构、任务和接口使用 `MODULE-###`、`ADR-###`、`TASK-###`、`API-###`；测试和缺陷使用 `TC-###`、`BUG-###`。

## 工作模式

开始一个新项目时，AI 必须先询问用户希望按哪种模式推进，得到明确选择后再进入阶段 01；如果用户一开始已经明确指定模式，则直接采用，不重复询问。模式选择会记录在 `docs/01-requirement-analysis.md` 的「项目概述」中，后续“继续”或“下一步”都按该模式和已有文档判断。

| 模式 | 适用场景 | 推进路径 | 执行方式 |
|---|---|---|---|
| 轻量模式 | 小工具、脚本、个人 MVP | `01 → 04 → 06 → 08` | 跳过阶段 `02`、`03`、`05`、`07`；阶段 04 合并简版任务与接口概要，阶段 06 合并实现与自测验收，阶段 08 做简化交付 |
| 标准模式 | 典型单人应用 | `01 → 02+03 → 04+05 → 06 → 07 → 08` | 阶段 02+03 合并为一次设计确认，阶段 04+05 合并为一次架构与任务确认；仍产出全部固定文档，共 6 个确认点 |
| 完整模式 | 复杂项目、多模块、多 AI 并行、生产发布 | `01 → 02 → 03 → 04 → 05 → 06 → 07 → 08` | 8 个阶段独立执行、独立确认；适合需要严格边界和完整可追溯文档的项目 |

AI 可以在询问时根据项目特征给出推荐，但必须由用户确认，不能自行默认进入完整流程。继续已有项目时，如果 `01-requirement-analysis.md` 没有记录工作模式，AI 应先补问；用户要求切换模式时，也应先说明影响并确认。

## 阶段推荐 Skill / MCP / 工具

SoloForge 不绑定任何工具，但每个阶段都可以按需接入成熟的 Skill、MCP 和辅助工具。下表是速查入口，详细适用场景和官方链接见各阶段目录的 `README.md`。

| 阶段 | 主要用途 | 推荐摘选 | 详细清单 |
|---|---|---|---|
| 01 需求分析 | 想法收敛、外部调研、旧资料整理 | `brainstorming`、`doc-coauthoring`、Firecrawl/Tavily、Notion/Linear、MarkItDown | [阶段 01](template/stages/01-requirement-analysis/README.md) |
| 02 UX 设计 | 流程推演、边界梳理、图表表达 | `brainstorming`、`doc-coauthoring`、Notion/Linear、Mermaid/Excalidraw | [阶段 02](template/stages/02-ux-design/README.md) |
| 03 UI 设计 | 视觉方向、设计上下文、渲染检查 | `frontend-design`、`theme-factory`、Figma MCP、Playwright/Chrome DevTools MCP | [阶段 03](template/stages/03-ui-design/README.md) |
| 04 技术架构 | 最新技术文档、存量代码分析、架构图 | `writing-plans`、Context7、Serena、GitHub MCP、Mermaid/Structurizr | [阶段 04](template/stages/04-tech-architecture/README.md) |
| 05 任务与 API | 任务规划、API 校验、任务同步 | `writing-plans`、Postman MCP、GitHub/Linear MCP、OpenAPI/Redocly、Mermaid | [阶段 05](template/stages/05-task-design/README.md) |
| 06 代码实现 | 计划执行、并行协作、调试与验证 | Superpowers 执行/并行/TDD/审查 skills、Context7、Serena、Playwright MCP | [阶段 06](template/stages/06-coding/README.md) |
| 07 测试 | 浏览器/API 测试、缺陷定位、可访问性 | `webapp-testing`、`systematic-debugging`、Playwright/Chrome DevTools/Sentry MCP、axe/Lighthouse | [阶段 07](template/stages/07-testing/README.md) |
| 08 发布 | CI/CD、部署平台、监控与发布验证、依赖与漏洞检查 | `verification-before-completion`、GitHub/Vercel/Cloudflare/Docker/Grafana/Sentry MCP、GitHub Actions、Syft/Trivy/Dependabot | [阶段 08](template/stages/08-release/README.md) |

所有工具都是可选辅助：按已选工作模式和当前任务按需启用，未安装时直接跳过，不得阻塞流程。轻量模式只保留最小组合；安装工具、联网使用账号、产生费用、外部写入、数据库变更、云资源操作和生产发布前，必须先取得用户确认。工具输出不能替代 SoloForge 的固定文档、编号规则和人工确认。

想继续查找工具，可从 [MCP Registry](https://registry.modelcontextprotocol.io/)、[Anthropic Skills](https://github.com/anthropics/skills) 和 [Superpowers](https://github.com/obra/superpowers) 中筛选；优先选官方或活跃维护、来源可核验的版本。

## 当前推荐的开发方法

下面 8 节展示完整的 8 阶段流程，对应完整模式；标准模式与轻量模式按上面的模式表合并或跳过相应阶段。无论哪种模式，所选路径上的关键确认点都不能省略。

### 1. 需求分析阶段
- 开始前先选择工作模式（轻量 / 标准 / 完整）并记录
- 明确要解决的问题
- 确定目标用户和核心价值
- 设定成功标准
- 审核 AI 生成的 idea 草案

### 2. UX 设计阶段
- 明确用户角色、核心任务、页面结构和交互流程
- 梳理分支、异常、返回路径以及页面状态和用户反馈
- 产出并确认 UX 文档，作为 UI 设计输入

### 3. UI 设计阶段
- 基于已确认的 UX 建立视觉规范和全局设计系统
- 产出 UI 文档、页面提示词和设计图（或设计图提示词）
- 保持设计图与页面、状态编号一致

### 4. 技术架构选型阶段
- 对比候选架构方案，锁定技术栈、分层、模块划分与接口约定
- 明确数据、构建、运行和部署方式
- 输出并确认技术架构文档
- 轻量模式在此合并简版任务清单与接口概要

### 5. 任务拆解与文档编写阶段
- 按模块拆解可独立执行、可验证的任务并明确依赖
- 产出 API 文档与任务文档，用于 AI 并发开发与任务进度跟踪
- 文档定稿后才进入编码
- 轻量模式跳过此阶段，简版任务与接口归入阶段 04

### 6. 代码实现阶段
- 按已定稿的任务文档实现代码，每完成一个任务回填状态
- 记录实现过程与集成阶段发现的缺陷
- 真实运行并完成端到端验证
- 轻量模式在此合并自测与验收记录，不单独执行阶段 07

### 7. 测试阶段
- 制定测试重点和关键路径
- 让 AI 生成测试用例与辅助建议
- 进行人工测试与问题修复
- 轻量模式跳过此阶段，由阶段 06 自测覆盖

### 8. 发布阶段
- 记录版本来源、构建时间、工具与运行时版本、依赖锁定和产物校验和
- 执行密钥、依赖与安全检查，明确数据迁移兼容性与备份恢复要求
- 生成发布说明、可观测性清单和包含触发条件、决策人、数据恢复与验证步骤的回滚方案
- 显式记录发布状态（`packaged` / `delivered` / `deployed` / `verified` / `rolled back`），未经确认不得标记 `deployed` 或 `verified`
- 发布后在观察窗口内验证健康检查、核心路径、冒烟用例与告警，失败时按方案回滚并记录结果
- 轻量模式可简化为交付与运行说明，但不得省略真实结果、显式状态、已知问题、回退与数据恢复要求

## AI 的使用方式

AI 在这个项目中主要承担：

- 需求拓展与梳理
- UX 流程、页面结构与交互说明的生成
- UI 设计规范、提示词与设计图生成
- 技术架构方案对比与架构文档生成
- API 文档草案
- 任务拆解与并发开发任务的组织
- 任务进度汇总与状态跟踪
- 测试用例生成与问题汇总
- 发布说明与回滚建议

AI 不承担最终决策，最终判断和责任仍然由人来负责。

## 设计原则

- 简单优先：不要为了流程而流程
- 可复用：每个阶段都有明确可复用输出
- 可验证：每个目标都有验收标准
- 可迭代：每次迭代都留下可追踪记录
- 可协作：AI 能协助，人负责判断与交付

## 适用场景

这个工作方法适用于：

- 一个人维护的小型项目
- 需要 AI 协作开发的场景
- 希望把开发过程标准化但又不想过度复杂化的团队或个人
- 需要长期积累开发经验、模板和文档的项目

## 维护方式

本仓库当前以文档为主，后续可以继续扩展：

- 提供可直接演练的示例项目
- 增加 Markdown 链接、编号与输入门槛的自动检查
- 根据使用反馈继续精简阶段说明，保持 `AGENTS.md` 与 `README.md` 一致

## 使用建议

如果你要直接用这个方法，建议按下面的顺序推进：

1. 开始新项目时，先选择工作模式（轻量 / 标准 / 完整），并记录到 `docs/01-requirement-analysis.md`
2. 轻量模式按「需求与验收 → 简版方案与任务 → 实现与自测 → 交付」推进
3. 标准模式按「需求 → 设计（02+03）→ 架构与任务（04+05）→ 实现 → 测试 → 发布」推进
4. 完整模式按 `01`～`08` 逐阶段推进，每个阶段单独确认
5. 说“继续”或“下一步”时，由 AI 按已记录模式与已有文档确定当前节点；模式缺失或需要切换时先确认

## 结论

SoloForge 的目标不是做一个复杂的开发体系，而是建立一个足够简单、足够实用、能够长期坚持的 AI 时代开发方法。

如果你希望把这个仓库继续扩展成一个真正可执行的项目模板，下一步最值得做的事情就是：

- 从一个真实小项目开始，按所选模式完整跑通 `01` 到 `08`
- 把实际使用中反复出现的检查项沉淀为各阶段 `AGENTS.md` 规则，并同步更新对应 `README.md`

---
