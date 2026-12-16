# 阶段 5：任务拆解与 API 设计

## 这一步做什么

把定稿架构转化为可执行的施工图：明确实现顺序和最小可运行闭环，拆出有写入边界、验收标准和验证方式的任务，并冻结接口契约。标准/完整模式执行本阶段；轻量模式跳过，使用阶段 4 第 12 节的简版任务与接口概要。

## 输入与输出

- 输入：`docs/04-tech-architecture.md`（完整模式已定稿；标准模式可为草稿）。
- 输出：
  - `docs/05-tasks.md`：实现顺序、任务总览与详情、依赖、并行分组、关键路径、写入白名单、`TASK-TBD-###` 与确认结论。
  - `docs/05-api-design.md`：通用约定、`API-###` 清单与详情、校验、错误、兼容性与追踪关系。

## 人工评审重点

- 任务是否覆盖全部 `MODULE-###`，粒度是否可一次完成并独立验证。
- 每个任务是否有明确输入输出、写入白名单、验收标准与验证证据，并能追溯到 `REQ-###` / `AC-###`。
- 并行分组是否写入互斥，跨模块契约是否在并行前冻结。
- API 文档是否与架构约定一致，是否覆盖鉴权、校验、幂等/并发、错误和版本兼容，或明确说明无接口。

## 推荐 Skill / MCP / 工具

> 全部为可选推荐；未安装或不需要时直接跳过，不得阻塞流程。外部任务板或 API 平台不能替代 `docs/05-tasks.md` 与 `docs/05-api-design.md`；联网、使用账号、外部写入或安装新工具前先征得用户同意。

| 类型 | 推荐项 | 适用场景 |
|---|---|---|
| Skill | [writing-plans](https://github.com/obra/superpowers) | 参考计划编写方法，把架构拆成有顺序、有依赖、有验收标准的任务。 |
| MCP | [Postman MCP Server](https://github.com/postmanlabs/postman-mcp-server) | 已有 Postman 集合或 API 工作区时读取接口定义，辅助生成和核对 API 文档。 |
| MCP | [GitHub MCP Server](https://github.com/github/github-mcp-server)、[Linear](https://linear.app/docs/mcp) | 读取已有 Issue、PR 或任务作为拆解参考，或在用户明确确认后同步任务；外部系统只是镜像。 |
| 工具 | OpenAPI / Swagger 校验器、Redocly CLI | 校验 API 文档语法、术语和结构一致性。 |
| 工具 | Mermaid、DBML | 表示任务依赖与关键路径、核对数据模型；简单项目用表格即可。 |

先把 `05-tasks.md` 和 `05-api-design.md` 定稿，再考虑同步到外部任务或 API 平台；同步前说明将写入的系统、范围和字段并取得确认。

## 下一步

- 轻量模式 → 跳过本阶段，从阶段 04 简版任务与接口概要进入 [阶段 6：代码实现](../06-coding/README.md)。
- 标准模式 → 完成 `04+05` 合并确认并定稿三份文档后进入 [阶段 6：代码实现](../06-coding/README.md)。
- 完整模式 → 两份文档定稿后进入 [阶段 6：代码实现](../06-coding/README.md)。

AI 执行指令见 [AGENTS.md](AGENTS.md)。
