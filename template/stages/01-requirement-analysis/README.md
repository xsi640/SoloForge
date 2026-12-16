# 阶段 1：需求分析

## 这一步做什么

把一句话想法通过交互式对话收敛为清晰、可执行、可验证的需求。AI 负责复述、追问、查漏补缺和起草，产品目标、范围取舍与最终结论由你拍板。

开始前先确认工作模式（`轻量模式` / `标准模式` / `完整模式`），结果记录在需求文档的项目概述中。三种模式都从这一阶段开始。

## 输入与输出

- 输入：你的想法、已有资料、模式选择与问答确认。
- 输出：`docs/01-requirement-analysis.md`，包含：
  - 带 `P0/P1/P2` 优先级的 `REQ-###` 需求清单；
  - 每条需求对应的可独立验证的 `AC-###` 验收标准；
  - 模块边界、范围与非目标、假设与依赖、数据/隐私/合规约束、约束与风险；
  - `REQ-TBD-###` 未确定事项处理结果与人工确认结论。

## 人工评审重点

- 核心问题、目标用户和成功标准是否真实且可验证。
- 每条需求是否有优先级、明确归属和至少一条 `AC-###`，能否独立验收。
- 模块之间是否有重叠、遗漏或空泛定义；范围之外的内容是否明确排除或延后。
- 未确定事项是否都已确认、排除或明确延后（记录后续阶段、负责人和时机），没有“仍在澄清”项。

## 推荐 Skill / MCP / 工具

> 全部为可选推荐；未安装或不需要时直接跳过，不得阻塞流程。工具输出不能替代需求文档和人工确认；联网、使用账号或安装新工具前先征得用户同意。

| 类型 | 推荐项 | 适用场景 |
|---|---|---|
| Skill | [brainstorming](https://github.com/obra/superpowers)、[doc-coauthoring](https://github.com/anthropics/skills) | 把模糊想法展开并收敛；协作整理需求、范围和决策记录。 |
| MCP | [Firecrawl](https://github.com/mendableai/firecrawl-mcp-server)、[Tavily](https://github.com/tavily-ai/tavily-mcp) | 了解竞品、市场或公开资料；只采纳可核验来源，区分外部事实与用户偏好。 |
| MCP | [Notion](https://developers.notion.com/docs/mcp)、[Linear](https://linear.app/docs/mcp)、[Atlassian Remote MCP](https://www.atlassian.com/platform/remote-mcp-server) | 读取已有需求文档、反馈或工单，避免重复提问。 |
| MCP | [GitHub MCP Server](https://github.com/github/github-mcp-server) | 查看现有仓库的 README、Issue 和能力，判断需求边界。 |
| 工具 | [MarkItDown](https://github.com/microsoft/markitdown) | 把旧 PDF、Word、PPT 或表格转成 Markdown 便于整理。 |

轻量模式保留对话澄清即可，确实需要时再加资料转换或联网调研。

## 下一步

- 轻量模式 → [阶段 4：技术架构](../04-tech-architecture/README.md)（合并简版任务与接口概要）。
- 标准模式 → [阶段 2：UX 设计](../02-ux-design/README.md) + [阶段 3：UI 设计](../03-ui-design/README.md)（一次设计确认）。
- 完整模式 → [阶段 2：UX 设计](../02-ux-design/README.md)。

AI 执行指令见 [AGENTS.md](AGENTS.md)。
