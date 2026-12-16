# 阶段 4：技术架构

## 这一步做什么

把需求转化为可落地的技术方案：确认交付形态、技术栈、模块边界、数据、接口、安全可靠性与可度量 NFR，并明确环境搭建、构建运行、部署方式和质量门禁。

三种模式都执行本阶段：轻量模式在这里合入简版任务与接口概要；标准模式先生成草稿，与阶段 5 合并确认；完整模式独立定稿。

## 输入与输出

- 输入：`docs/01-requirement-analysis.md`；标准/完整模式另参考 `docs/02-ux-design.md`、`docs/03-ui-design.md`。
- 输出：`docs/04-tech-architecture.md`，包含技术栈与分层、`MODULE-###` 映射、数据/迁移/备份恢复、接口与鉴权约定、安全可靠性基线、可度量 NFR、工程结构与环境门禁、`ADR-###`、风险与确认结论；轻量模式额外包含第 12 节简版任务与接口概要（`TASK-###`、`API-###`）。

## 人工评审重点

- 选型是否符合团队能力与维护精力，版本是否明确可复现，代价与放弃理由是否写清。
- 每条 `REQ-###` / `AC-###` 是否映射到模块，适用的页面与状态是否有模块和接口承载。
- NFR 是否可度量、可验证；安全、密钥管理、日志脱敏与故障恢复是否覆盖。
- 数据迁移、备份恢复以及 RTO/RPO 是否有明确方案或不适用理由。
- 环境搭建、构建运行、部署方式与质量门禁是否可实际执行；`deploy/` 只放版本化配置与脚本。

## 推荐 Skill / MCP / 工具

> 全部为可选推荐；未安装或不需要时直接跳过，不得阻塞流程。工具输出不能替代 `docs/04-tech-architecture.md`、`ADR-###` 和人工决策；联网、使用账号或安装新工具前先征得用户同意。

| 类型 | 推荐项 | 适用场景 |
|---|---|---|
| Skill | [writing-plans](https://github.com/obra/superpowers)、[doc-coauthoring](https://github.com/anthropics/skills) | 把候选架构落成可执行计划与决策记录；整理架构约束、取舍和待确认事项。 |
| MCP | [Context7](https://github.com/upstash/context7) | 查询框架、库和云服务的最新文档与 API，核对版本、兼容性和弃用信息。 |
| MCP | [Serena](https://github.com/oraios/serena)、[GitHub MCP Server](https://github.com/github/github-mcp-server) | 存量项目语义检索、理解现有模块和仓库现状；绿地项目可跳过。 |
| 工具 | MarkItDown | 读取已有技术文档、规范或附件并转为可检索的 Markdown。 |
| 工具 | Mermaid、Structurizr、DBML / dbdiagram | 画系统上下文、组件关系、关键流程或数据模型；简单项目用文字和 Mermaid 足够。 |

轻量模式只保留按需查文档和必要的文字/简图，不引入完整 C4 或建模工具链；工具不能替代候选方案对比与用户拍板。

## 下一步

- 轻量模式 → [阶段 6：代码实现](../06-coding/README.md)。
- 标准模式 → [阶段 5：任务拆解](../05-task-design/README.md)，完成 `04+05` 合并确认。
- 完整模式 → [阶段 5：任务拆解](../05-task-design/README.md)。

AI 执行指令见 [AGENTS.md](AGENTS.md)。
