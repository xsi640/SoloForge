# 阶段 6：代码实现

## 这一步做什么

按已确认的任务与接口契约写代码，同步补充并运行测试，真实启动应用做冒烟与集成验证，并把任务状态、缺陷、验证证据和未验证项记录在实现记录中。三档模式都执行本阶段，轻量模式串行实现并在本阶段完成自测验收。

## 输入与输出

- 标准/完整模式输入：已定稿的 `docs/05-tasks.md`、`docs/05-api-design.md`；参考 `docs/04-tech-architecture.md` 与适用的 UX/UI 文档。
- 轻量模式输入：已定稿的 `docs/04-tech-architecture.md` 第 12 节（简版任务与接口概要）。
- 输出：可运行代码、单元/集成/回归测试、冒烟与集成验证脚本、`docs/06-implementation-record.md`；标准/完整模式回填 `05-tasks.md` 任务状态。
- 并行实现（仅标准/完整模式且任务较多时）：先冻结契约、写入范围互斥、协调者集成验证，细则见 [references/parallel-implementation.md](references/parallel-implementation.md)。

## 人工评审重点

- 实现是否严格遵循定稿任务、接口字段和验收标准，没有扩大范围或私改契约。
- 单元/集成/本次改动回归测试是否真实执行并留下证据；真实运行是否覆盖鉴权边界、参数校验、状态派生、错误码、写操作一致性和重复启动幂等。
- 实现记录是否如实区分“已验证”和“未验证”，缺陷是否有修复与回归记录，任务状态是否准确回填。
- 并行实现时，是否每个子代理都有写入白名单、冻结契约和验收标准原文，共享文件是否由协调者持有。

## 推荐 Skill / MCP / 工具

> 全部为可选推荐；未安装或不需要时直接跳过，不得阻塞流程。外部工具只能辅助实现和验证，不能替代任务状态、实现记录和人工确认；涉及密钥、外部写入、数据库或生产环境前先征得用户同意。

| 类型 | 推荐项 | 适用场景 |
|---|---|---|
| Skill | [Superpowers](https://github.com/obra/superpowers)：`executing-plans`、`subagent-driven-development`、`dispatching-parallel-agents`、`using-git-worktrees` | 执行已定稿任务、拆分并行子代理和隔离写入范围；仅标准/完整模式且任务较多时使用。 |
| Skill | [Superpowers](https://github.com/obra/superpowers)：`test-driven-development`、`systematic-debugging`、`requesting-code-review`、`receiving-code-review`、`verification-before-completion` | 落实 TDD、定位缺陷根因、代码审查，并在宣称完成前核验真实结果。 |
| Skill | [Anthropic Skills](https://github.com/anthropics/skills)：`webapp-testing`、`frontend-design` | Web/前端实现时辅助页面还原、浏览器验证与视觉细节检查。 |
| MCP | [Context7](https://github.com/upstash/context7)、[Serena](https://github.com/oraios/serena) | 查询依赖的最新 API；在存量代码中做语义检索、引用分析和精确改动。 |
| MCP | [GitHub MCP Server](https://github.com/github/github-mcp-server)、[Playwright MCP](https://github.com/microsoft/playwright-mcp)、[Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 查看仓库/PR 上下文；真实启动页面并检查交互、网络请求、控制台和截图证据。 |
| MCP | [Supabase MCP](https://github.com/supabase-community/supabase-mcp) 或项目数据库对应的官方 MCP | 检查 schema、日志和开发环境数据；生产写入必须先确认。 |
| 工具 | Playwright CLI、项目既有 formatter/linter/test runner、Git worktree | 做浏览器自动化、质量检查和并行分支隔离。 |

轻量模式保持串行和最小工具集（现有构建/测试命令，必要时再加文档查询或浏览器验证），不启用并行代理和工作树流程。不要把密钥、生产数据或私有日志交给外部工具。

## 下一步

- 轻量模式 → 跳过阶段 7，进入 [阶段 8：发布](../08-release/README.md)。
- 标准/完整模式 → [阶段 7：测试](../07-testing/README.md)。

AI 执行指令见 [AGENTS.md](AGENTS.md)。
