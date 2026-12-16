# 阶段 7：测试阶段

## 目标

确保标准/完整模式的功能可用，并尽早发现问题、跟踪缺陷至修复和回归完成；轻量模式跳过本阶段，由阶段 06 完成自测验收。

## 模式适用性

| 模式 | 本阶段规则 |
|---|---|
| 轻量模式 | 跳过本阶段，不生成 `docs/07-test-plan.md` 与 `docs/07-test-record.md`；自测与验收结果已在阶段 06 的 `docs/06-implementation-record.md` 中记录，完成后直接进入阶段 08。 |
| 标准模式 | 执行本阶段，读取定稿的需求、任务、接口与实现记录，独立确认并定稿测试文档后进入阶段 08。 |
| 完整模式 | 执行本阶段，读取定稿的需求、任务、接口与实现记录，独立确认并定稿测试文档后进入阶段 08。 |

## 固定文件

阶段 7 输入（仅标准/完整模式）：

```text
主输入：
docs/01-requirement-analysis.md
docs/05-tasks.md
docs/05-api-design.md
docs/06-implementation-record.md

参考输入：
docs/04-tech-architecture.md
docs/02-ux-design.md（存在时）
docs/03-ui-design.md（存在时）
```

阶段 7 输出：

```text
docs/07-test-plan.md     测试计划、TC-### 用例（含冒烟标记）与 AI 辅助测试建议转化
docs/07-test-record.md   测试执行记录、BUG-### 缺陷、回归与发布阻塞结论
```

文件名和路径固定不变；阶段 8 会读取 `docs/07-test-record.md` 和 `docs/07-test-plan.md` 中标记的冒烟用例。轻量模式跳过本阶段，不生成这两份文件。

## 执行要点

完整交互流程、文档结构和字段定义见 [AGENTS.md](AGENTS.md)。核心约定：

- 默认测试层级：静态/类型/构建、单元/组件、集成/API、E2E/关键路径、非功能/无障碍/安全/性能（适用时）、人工/探索性测试；裁剪需说明理由。
- 每个 `TC-###` 写明层级、优先级、前置条件、步骤、预期结果、关联编号和冒烟标记；冒烟用例供阶段 08 发布后验证。
- AI 辅助测试建议必须转化为实际 `TC-###` 用例，未采纳的写明理由并归入不测范围。
- 缺陷统一使用 `BUG-###`，与阶段 06 共享编号空间；严重程度为 S1 阻塞 / S2 严重 / S3 一般 / S4 轻微。
- 未关闭的 S1/S2、未通过的关键路径、未回归的修复和未确认的未验证项阻塞发布；带风险发布须由用户确认并记入阶段 08。
- 普通代码修复回到阶段 06，或经用户确认后按阶段 06 规则修复；阶段 06 记录修复，阶段 07 重跑失败用例与回归测试后再关闭 `BUG-###`。
- `TEST-TBD-###` 只存在于 `docs/07-test-plan.md`，不写入 `docs/07-test-record.md`。

## 人的工作

- 制定测试重点和关键路径
- 进行人工或探索性测试，确认功能是否满足目标
- 验证 AI 生成的测试用例是否覆盖正确场景
- 确认是否允许带未验证项或残余风险发布

## AI 可以协助的内容

- 按默认测试层级生成测试用例与可重复的自动化检查
- 检查边界条件、鉴权、异常与恢复路径
- 对照需求成功标准和任务验收标准检查覆盖完整性
- 汇总测试结果、证据与缺陷回归状态

## 推荐 Skill / MCP / 工具

> 全部为可选推荐，按项目需要启用；未安装或不需要时直接跳过，不得因此阻塞流程。工具结果必须核对并写入测试文档，不能替代人工确认；联网、使用账号、外部写入或安装新工具前先征得用户同意。

| 类型 | 推荐项 | 适用场景 |
|---|---|---|
| Skill | [webapp-testing](https://github.com/anthropics/skills) | 编写并运行 Playwright 风格浏览器测试，采集截图与浏览器日志。 |
| Skill | [Superpowers](https://github.com/obra/superpowers)：`systematic-debugging`、`verification-before-completion` | 对缺陷做根因定位与回归；在宣布测试通过前核对命令、输出和未验证项。 |
| MCP | [Playwright MCP](https://github.com/microsoft/playwright-mcp)、[Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 交互式走查关键路径、复现问题，检查网络、控制台和性能并保留验证证据。 |
| MCP | [Postman MCP Server](https://github.com/postmanlabs/postman-mcp-server) | 已有 API 集合时核对请求、鉴权、错误码与边界参数；也可配合 Newman 执行回归。 |
| MCP | [Sentry MCP](https://github.com/getsentry/sentry-mcp)、[GitHub MCP Server](https://github.com/github/github-mcp-server)、[Linear](https://linear.app/docs/mcp) | 项目使用 Sentry 时定位真实错误和发布健康度；按用户授权查询或同步缺陷单。 |
| 工具 | Playwright Test、Jest / Vitest / Pytest / JUnit、Lighthouse / axe | 复用项目既有测试框架；Web 项目按需补性能和无障碍检查。 |

**使用建议：** 仅标准/完整模式执行。“通过”必须有真实执行结果作证据，失败、阻塞和未验证项要如实记录；不要用自动化或 MCP 的返回结果替代人工确认，也不要在测试阶段静默修改需求或接口。

## 检查清单

- 默认测试层级已评估，关键路径与边界已覆盖
- 每个 `TC-###` 字段完整，冒烟用例已标记
- AI 辅助测试建议已转化为 `TC-###` 或有明确不采纳理由
- 缺陷使用 `BUG-###`，严重程度、证据与回归状态准确
- S1/S2、关键路径、未回归修复与未验证项已核对发布阻塞结论
- 功能是否符合成功标准

## 输出示例

### 测试记录

- 测试时间：
- 环境与数据：
- 关联 `TC-###`：
- 测试场景：
- 预期结果：
- 实际结果：
- 结论（通过 / 失败 / 阻塞 / 未执行）：
- 缺陷编号与修复状态（`BUG-###`）：

## 下一步

- 轻量模式：跳过本阶段，由 [阶段 6：代码实现](../06-coding/README.md) 的自测验收结果直接进入 [阶段 8：发布阶段](../08-release/README.md)。
- 标准/完整模式：测试文档定稿并明确发布阻塞结论后，进入 [阶段 8：发布阶段](../08-release/README.md)；阶段 8 会读取 `07-test-record.md` 和 `07-test-plan.md` 中的冒烟用例。
