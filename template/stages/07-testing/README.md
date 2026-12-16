# 阶段 7：测试

## 这一步做什么

在阶段 06 完成静态检查、单元/组件测试、集成测试和改动相关回归之后，独立验证关键路径、验收标准与非功能要求，跟踪缺陷到回归关闭，并给出是否阻塞发布的结论。仅标准/完整模式执行；轻量模式跳过，自测验收见阶段 06 实现记录。

## 输入与输出

- 主输入：`docs/01-requirement-analysis.md`、`docs/05-tasks.md`、`docs/05-api-design.md`、`docs/06-implementation-record.md`。
- 参考输入：`docs/04-tech-architecture.md`、`docs/02-ux-design.md`、`docs/03-ui-design.md`（存在时）。
- 输出：
  - `docs/07-test-plan.md`：测试范围与环境、测试层级覆盖、`TC-###` 用例（含层级、优先级、前置条件、步骤、预期结果、关联编号与冒烟标记）、覆盖矩阵、AI 建议转化、`TEST-TBD-###`。
  - `docs/07-test-record.md`：执行记录、`BUG-###` 清单、修复与回归记录、未验证项、发布阻塞结论、人工确认。

## 人工评审重点

- 测试是否聚焦 E2E/关键路径、验收测试、自动化回归、非功能/安全/无障碍与人工/探索性测试，阶段 06 未验证项是否全部有结论。
- 每个 `TC-###` 是否可独立执行判定，冒烟用例是否标记；AI 建议是否转为用例或写明不采纳理由。
- 缺陷是否使用 `BUG-###` 并完成修复与回归闭环；S1/S2、关键路径、未回归修复与未确认未验证项是否准确反映在发布阻塞结论中。
- 带风险发布是否由用户明确确认，并将在阶段 08 记录。

## 推荐 Skill / MCP / 工具

> 全部为可选推荐；未安装或不需要时直接跳过，不得阻塞流程。工具结果必须核对并写入测试文档，不能替代人工确认；联网、使用账号、外部写入或安装新工具前先征得用户同意。

| 类型 | 推荐项 | 适用场景 |
|---|---|---|
| Skill | [webapp-testing](https://github.com/anthropics/skills) | 编写并运行 Playwright 风格浏览器测试，采集截图与浏览器日志。 |
| Skill | [Superpowers](https://github.com/obra/superpowers)：`systematic-debugging`、`verification-before-completion` | 对缺陷做根因定位与回归；在宣布测试通过前核对命令、输出和未验证项。 |
| MCP | [Playwright MCP](https://github.com/microsoft/playwright-mcp)、[Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 交互式走查关键路径、复现问题，检查网络、控制台和性能并保留证据。 |
| MCP | [Postman MCP Server](https://github.com/postmanlabs/postman-mcp-server) | 已有 API 集合时核对请求、鉴权、错误码与边界参数，也可配合 Newman 执行回归。 |
| MCP | [Sentry MCP](https://github.com/getsentry/sentry-mcp)、[GitHub MCP Server](https://github.com/github/github-mcp-server)、[Linear](https://linear.app/docs/mcp) | 定位真实错误和发布健康度；按用户授权查询或同步缺陷单。 |
| 工具 | Playwright Test、Jest / Vitest / Pytest / JUnit、Lighthouse / axe | 复用项目既有测试框架；Web 项目按需补性能和无障碍检查。 |

“通过”必须有真实执行结果作证据；不要用自动化或 MCP 返回结果替代人工确认，也不要在测试阶段静默修改需求或接口。

## 下一步

测试文档定稿并明确发布阻塞结论后，进入 [阶段 8：发布](../08-release/README.md)。

AI 执行指令见 [AGENTS.md](AGENTS.md)。
