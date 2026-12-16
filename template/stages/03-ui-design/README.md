# 阶段 3：UI 设计

## 这一步做什么

在 UX 确定后建立视觉系统，并把每个页面和状态落成可直接查看的设计图（默认由 AI 直接渲染），或按用户要求交付逐页提示词。UI 阶段只做视觉与交互的视觉表达，不修改流程、页面职责或业务逻辑。

轻量模式跳过本阶段；标准模式读取 UX 草稿，与阶段 2 合并为一次设计确认；完整模式独立确认。

## 输入与输出

- 输入：`docs/02-ux-design.md`（完整模式已定稿；标准模式为无未处理 `UX-TBD-###` 的草稿）。
- 输出：
  - `docs/03-ui-design.md`：设计范围与追踪、全局设计系统、覆盖矩阵、页面提示词、视觉产物清单、UI 验收标准、版本记录与确认结论。
  - `docs/design/UI-###-<短名称>.<扩展名>`：设计图，`UI-###` 仅表示视觉产物。
  - `docs/design/source/`：直接出图时的可复现渲染源码，仅作为设计渲染载体，不是生产代码。

## 人工评审重点

- 视觉方向、主色、字体、组件和整体气质是否符合预期。
- 每个 `PAGE-###` 是否都有对应设计和提示词，覆盖矩阵是否覆盖适用的 `STATE-###`。
- 可访问性基线：正文对比度 ≥ 4.5:1、大号文字 ≥ 3:1、组件与图形 ≥ 3:1；可见键盘聚焦；触控目标 ≥ 44×44 CSS px；状态不只靠颜色区分。
- 响应式断点、明暗主题和组件各状态是否按适用性覆盖并写明不适用原因。
- UI 是否忠实于已确认的 UX，没有擅自新增页面、功能或修改流程。

## 推荐 Skill / MCP / 工具

> 全部为可选推荐；未安装或不需要时直接跳过，不得阻塞流程。工具输出不能替代 `docs/03-ui-design.md`、设计图编号和人工确认；联网、使用账号或安装新工具前先征得用户同意。

| 类型 | 推荐项 | 适用场景 |
|---|---|---|
| Skill | [frontend-design](https://github.com/anthropics/skills)、[theme-factory](https://github.com/anthropics/skills)、[webapp-testing](https://github.com/anthropics/skills) | 建立有辨识度的视觉方向与主题规范；本地预览页面并截图检查实际渲染效果。 |
| MCP | [Figma MCP](https://developers.figma.com/docs/figma-mcp-server/) | 用户已有 Figma 设计系统、组件库或设计稿时读取颜色、字体与组件上下文；不是必需项。 |
| MCP | [Playwright MCP](https://github.com/microsoft/playwright-mcp) 或 [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 生成本地 HTML 预览后截图，检查布局、响应式效果和控制台问题。 |
| 工具 | 浏览器 DevTools、Playwright CLI | 没有 MCP 时用现有浏览器截图或 Playwright 命令做渲染检查。 |

默认由 AI 给出规范、提示词并直接出图，不强制使用 Figma 等外部设计工具；只有用户已有设计系统或明确要求时再接入。

## 下一步

- 轻量模式 → [阶段 4：技术架构](../04-tech-architecture/README.md)。
- 标准模式 → 完成 `02+03` 合并设计确认并定稿后进入 [阶段 4：技术架构](../04-tech-architecture/README.md)。
- 完整模式 → 定稿后进入 [阶段 4：技术架构](../04-tech-architecture/README.md)。

AI 执行指令见 [AGENTS.md](AGENTS.md)。
