# 阶段 2：UX 设计

## 这一步做什么

在需求确定后，通过对话把用户流程、页面职责、页面状态、交互反馈和文案规则梳理清楚，为阶段 3 的视觉设计提供稳定输入。本阶段只做 UX，不做视觉风格、配色、字体或技术方案。

轻量模式跳过本阶段；标准模式先生成草稿，再与阶段 3 合并为一次设计确认；完整模式独立确认并定稿。

## 输入与输出

- 输入：`docs/01-requirement-analysis.md`。
- 输出：`docs/02-ux-design.md`（标准模式先标注「状态：草稿」），包含：
  - 用户角色、权限与数据可见范围；
  - `FLOW-###`（步骤 `FLOW-###-##`）主流程、分支、异常与返回路径；
  - `PAGE-###` 页面职责、入口出口与页面关系；
  - `STATE-###` 页面状态与异常覆盖（14 类状态按页面适用性覆盖，不适用写明原因）；
  - `CONTENT-###` 内容与文案规则；
  - UX 验收条件及 `REQ-###` / `AC-###` 追踪、`UX-TBD-###` 处理结果与人工确认结论。

## 人工评审重点

- 主流程能否完整走通，分支、异常、中断、返回和恢复路径是否齐全。
- 角色权限、数据可见范围与越权访问处理是否明确。
- 页面职责是否重叠或空泛，页面入口、出口和跳转是否清楚。
- 状态、交互反馈和文案规则是否完整、一致且不泄露敏感信息。
- 每个核心需求是否都有对应流程或页面，并可通过 `REQ-###` / `AC-###` 独立验收。

## 推荐 Skill / MCP / 工具

> 全部为可选推荐；未安装或不需要时直接跳过，不得阻塞流程。工具输出不能替代 `docs/02-ux-design.md`、编号规则和人工确认；联网、使用账号或安装新工具前先征得用户同意。

| 类型 | 推荐项 | 适用场景 |
|---|---|---|
| Skill | [brainstorming](https://github.com/obra/superpowers)、[doc-coauthoring](https://github.com/anthropics/skills) | 推演多条用户路径、异常与返回方式；把确认后的流程和规则整理成 UX 文档。 |
| MCP | [Notion](https://developers.notion.com/docs/mcp)、[Linear](https://linear.app/docs/mcp) | 读取已收集的用户反馈、需求说明或待办，补充角色、场景与边界。 |
| MCP | [GitHub MCP Server](https://github.com/github/github-mcp-server) | 参考现有页面、Issue 或功能入口，避免流程脱离实际。 |
| 工具 | Mermaid、Excalidraw | 用流程图或手绘图确认主流程、分支、异常与页面关系；文档中保留可维护的文本图或链接。 |

仅标准/完整模式执行。默认用文字和 Mermaid 即可推进，流程复杂或用户习惯图示时再用 Excalidraw。

## 下一步

- 轻量模式 → [阶段 4：技术架构](../04-tech-architecture/README.md)。
- 标准模式 → [阶段 3：UI 设计](../03-ui-design/README.md)，读取 UX 草稿并完成 `02+03` 合并设计确认。
- 完整模式 → [阶段 3：UI 设计](../03-ui-design/README.md)。

AI 执行指令见 [AGENTS.md](AGENTS.md)。
