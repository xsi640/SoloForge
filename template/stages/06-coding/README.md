# 阶段 6：代码实现阶段

## 阶段目标

按满足当前模式输入要求的任务文档与 API 文档（轻量模式为架构文档中的简版任务与接口概要）实现代码，边实现边更新任务状态，并留下可追溯的实现与验证记录。

```text
读取当前模式要求的任务与接口约定
→ 确认实现方式（串行或并行）
→ 按任务顺序实现并更新任务状态
→ 补充并执行单元/集成/回归测试
→ 维护 06-implementation-record.md
→ 真实运行并完成冒烟/集成验证
→ 用户确认
```

编码与文档分开：标准/完整模式在阶段 4/5 的文档未定稿时不得开工；轻量模式在阶段 04 未确认前不得开工。发现文档问题先改文档，再改代码。

## 模式适用性

| 模式 | 本阶段规则 |
|---|---|
| 轻量模式 | 执行本阶段。读取 `docs/04-tech-architecture.md` 第 12 节的简版任务清单与接口概要，不要求 `05-tasks.md`、`05-api-design.md`；采用串行实现，不启用并行流程；在 `06-implementation-record.md` 中记录自测与验收结果，完成后直接进入阶段 08，不执行阶段 07。 |
| 标准模式 | 执行本阶段。读取已定稿的 `05-tasks.md` 与 `05-api-design.md`，可采用串行或并行实现；完成后进入阶段 07。 |
| 完整模式 | 执行本阶段。读取已定稿的 `05-tasks.md` 与 `05-api-design.md`，可采用串行或并行实现；完成后进入阶段 07。 |

## 固定文件

阶段输入（按工作模式读取）：

标准/完整模式：

```text
主输入：
docs/05-tasks.md
docs/05-api-design.md

参考输入：
docs/04-tech-architecture.md
docs/02-ux-design.md（存在时）
docs/03-ui-design.md（存在时）
```

轻量模式：

```text
主输入：
docs/04-tech-architecture.md（第 12 节：简版任务清单与接口概要）

参考输入：
docs/04-tech-architecture.md（其余章节）
docs/02-ux-design.md（存在时）
docs/03-ui-design.md（存在时）
```

阶段 6 AI 执行指令：

```text
template/stages/06-coding/AGENTS.md
```

子代理任务书模板（并行实现时使用）：

```text
template/stages/06-coding/templates/agent-task-brief.md
```

阶段 6 输出：

```text
docs/06-implementation-record.md
```

阶段 6 生成的代码放在项目根目录下，各阶段的过程文档放在同一层的 `docs/` 中（直接放在 `docs/` 根层，阶段 3 的设计图在 `docs/design/`）。代码的具体目录结构由阶段 4 的 `04-tech-architecture.md` 确定，项目根目录的典型布局如下：

```text
docs       各阶段的过程文档（01~08 编号的 md 文件，设计图在 docs/design/）
backend    后端
frontend   前端
deploy     纳入版本管理的部署配置与脚本
scripts    可重复运行的冒烟与集成验证脚本
```

过程文档与代码不混放：文档全部在 `docs/` 下，代码在项目根目录的其他目录中。编译产物与部署包放在项目常规构建目录，不放进 `docs/` 或 `deploy/`。

标准/完整模式下，如果 `05-tasks.md` 或 `05-api-design.md` 不存在、未定稿，或仍有未处理的 `TASK-TBD-###`，应先回到阶段 5。轻量模式下，如果 `04-tech-architecture.md` 未定稿、缺少第 12 节或仍有未处理的 `ARCH-TBD-###`，应先回到阶段 4；轻量模式不生成也不要求阶段 5/7 文档。

## 关注范围

阶段 6 关注：

- 按已确认的任务顺序实现代码
- 任务状态跟踪（轻量模式记入实现记录，不要求回填 `05-tasks.md`）
- 文档与实现的一致性
- 单元测试、集成测试及本次改动相关的回归测试
- 实现记录、自测验收与真实运行/集成验证证据

测试归属：阶段 06 负责单元测试、集成测试及本次改动相关的回归测试；阶段 07 负责独立的系统/E2E、探索性、验收与发布回归测试。轻量模式跳过阶段 07，由阶段 06 完成与项目范围相称的自测验收。

阶段 6 不关注：

- 重新做技术选型
- 需求变更
- 任务范围或验收标准的调整
- 已按模式确认的接口与字段的修改
- 用户流程和交互逻辑变更
- 视觉样式设计

## AI 执行指引

AI 按 [AGENTS.md](AGENTS.md) 完成交互式实现，核心顺序是：读取主输入与参考输入并核对文档版本 → 确认串行或并行实现方式 → 按确认顺序实现并更新任务状态 → 补充并执行单元/集成/回归测试 → 按固定结构维护 `06-implementation-record.md` → 真实运行并完成冒烟/集成验证 → 处理待确认事项 → 用户确认后回填任务状态并定稿。

编译通过不等于能运行。真实运行验证至少覆盖鉴权边界、参数校验、状态派生、错误码与接口状态、写操作一致性和重复启动幂等性。标准/完整模式将独立系统/E2E、探索性、验收测试及未做的浏览器端与真机验证列为未验证项，交由阶段 7；轻量模式由阶段 06 完成与项目范围相称的自测验收。

## 实现记录结构

`docs/06-implementation-record.md` 至少包含：

1. 状态：草稿 / 定稿
2. 输入与文档版本
3. 实现模式与并行批次/写入范围
4. 任务完成表（`TASK-###`、状态、变更文件、验收结果、验证方式）
5. 缺陷记录（`BUG-###`、严重程度、关联任务、状态、修复、回归）
6. 验证证据（命令、环境、时间、结果）
7. 自动化测试归属
8. 未验证项
9. 已知问题
10. 人工确认

字段取值、示例表和执行细节以 [AGENTS.md](AGENTS.md) 的「输出文档结构」为准。

## 并行实现方式

以下并行方式仅适用于标准/完整模式且任务数量较多时；轻量模式采用串行实现，不依赖也不生成 `05-tasks.md`。采用「协调者 + 多个并行子代理」时，核心约束是：

- 协调者先一次性冻结契约层（schema、数据模型、请求响应结构、枚举、跨模块接口、公共层），再分派子代理；
- 一个模块只交给一个代理，模块边界即写入边界，共享文件一律由协调者持有；
- 前端父子组件的 props / 输入参数与 emits / 回调事件必须先冻结成文字契约；
- 子代理只对「自己的文件能编译」负责，跨模块集成、冒烟与集成验证必须由协调者承担；
- 子代理发现契约问题只能上报，不能自行修改。

完整原则、执行流程、集成阶段常见缺陷与子代理任务书模板见 [AGENTS.md](AGENTS.md) 与 [templates/agent-task-brief.md](templates/agent-task-brief.md)。

## 编号规则

阶段 6 不新增任务与接口编号。标准/完整模式复用阶段 5 的 `TASK-###`、`API-###` 及相关 `REQ-###` / `AC-###`；轻量模式复用 `04-tech-architecture.md` 第 12 节的 `TASK-###` 与 `API-###`。实现记录中发现的缺陷统一使用 `BUG-###`，与阶段 07 共享同一编号空间，并关联到具体 `TASK-###`。

## 阶段 6 约束

不能修改已确认的需求、UX、UI 和已按模式确认的接口与任务定义：

- 发现需求问题 → 回到阶段 1
- 发现交互问题 → 标准/完整模式回到阶段 2（轻量模式跳过阶段 2）
- 发现视觉问题 → 标准/完整模式回到阶段 3（轻量模式跳过阶段 3）
- 发现架构问题 → 回到阶段 4
- 发现任务或接口定义问题 → 标准/完整模式回到阶段 5；轻量模式回到阶段 4

编码（阶段 6）与文档分开：标准/完整模式在阶段 4/5 文档未定稿时不得开工，轻量模式在阶段 04 未确认前不得开工；发现文档问题先改文档再改代码。

## 推荐 Skill / MCP / 工具

> 全部为可选推荐，按项目需要启用；未安装或不需要时直接跳过，不得因此阻塞流程。外部工具只能辅助实现和验证，不能替代任务状态、实现记录和人工确认；涉及密钥、外部写入、数据库或生产环境前先征得用户同意。

| 类型 | 推荐项 | 适用场景 |
|---|---|---|
| Skill | [Superpowers](https://github.com/obra/superpowers)：`executing-plans`、`subagent-driven-development`、`dispatching-parallel-agents`、`using-git-worktrees` | 执行已定稿任务、拆分并行子代理和隔离写入范围；仅标准/完整模式且任务较多时按本阶段“并行实现方式”使用。 |
| Skill | [Superpowers](https://github.com/obra/superpowers)：`test-driven-development`、`systematic-debugging`、`requesting-code-review`、`receiving-code-review`、`verification-before-completion` | 落实 TDD、定位缺陷根因、开展代码审查，并在宣称完成前核验真实结果。 |
| Skill | [Anthropic Skills](https://github.com/anthropics/skills)：`webapp-testing`、`frontend-design` | Web/前端实现时辅助页面还原、浏览器验证与视觉细节检查。 |
| MCP | [Context7](https://github.com/upstash/context7)、[Serena](https://github.com/oraios/serena) | 查询依赖的最新 API；在存量代码中做语义检索、引用分析和精确改动。 |
| MCP | [GitHub MCP Server](https://github.com/github/github-mcp-server)、[Playwright MCP](https://github.com/microsoft/playwright-mcp)、[Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 查看仓库/PR 上下文；真实启动页面并检查交互、网络请求、控制台和截图证据。 |
| MCP | [Supabase MCP](https://github.com/supabase-community/supabase-mcp) 或项目数据库对应的官方 MCP | 项目使用对应数据库时检查 schema、日志和开发环境数据；生产写入必须先确认。 |
| 工具 | Playwright CLI、项目既有 formatter/linter/test runner、Git worktree | 没有 MCP 或适合命令行时做浏览器自动化、质量检查和并行分支隔离。 |

**使用建议：** 轻量模式保持串行和最小工具集（现有构建/测试命令，必要时再加 Context7 或浏览器验证），不启用并行代理和工作树流程。标准/完整模式可用并行与审查类 Skill，但必须遵守本阶段“先冻结契约、写入范围互斥、协调者负责集成验证”的约束。不要把密钥、生产数据或私有日志交给外部工具。

## 下一步

按已记录的工作模式进入下一站：

- 轻量模式：跳过阶段 7，直接进入 [阶段 8：发布阶段](../08-release/README.md)，阶段 8 读取需求、架构和实现记录完成简化交付。
- 标准/完整模式：进入 [阶段 7：测试阶段](../07-testing/README.md)，阶段 7 会读取 `01-requirement-analysis.md`、`05-tasks.md`、`05-api-design.md` 与 `06-implementation-record.md` 作为主输入。

阶段 6 的实现过程与验证证据记录在 `docs/06-implementation-record.md`。
