# 阶段 8：发布阶段

## 目标
把开发成果以可交付、可部署、可回滚的方式发布，并确保版本来源、数据恢复和发布后状态可验证。本阶段三档模式均执行；轻量模式可简化为交付与运行说明，但仍须真实记录版本来源、构建与验证结果、显式发布状态、已知问题、回退方式和数据恢复要求。

## 模式适用性

| 模式 | 本阶段规则 |
|---|---|
| 轻量模式 | 执行本阶段，读取需求、架构和实现记录，不要求 `05-tasks.md` 与 `07-test-record.md`。`docs/08-release-notes.md` 可简化为交付与运行说明，但必须包含显式发布状态、版本来源、真实构建/运行验证结果、已知问题与未验证项、回退方式（含数据恢复要求）和人工确认结论。 |
| 标准模式 | 执行本阶段，读取定稿的需求、架构、任务、实现记录与测试记录，生成完整发布说明、可数据恢复的回滚方案、可观测性要求和发布后检查清单，经人工确认后定稿并验证交付结果。 |
| 完整模式 | 执行本阶段，读取定稿的需求、架构、任务、实现记录与测试记录，生成完整发布说明、可数据恢复的回滚方案、可观测性要求和发布后检查清单，经人工确认后定稿并验证交付结果。 |

## 固定文件

阶段 8 输入（按工作模式读取）：

标准/完整模式：

```text
主输入：
docs/01-requirement-analysis.md
docs/04-tech-architecture.md
docs/05-tasks.md
docs/06-implementation-record.md
docs/07-test-record.md

可选参考：
docs/03-ui-design.md
docs/07-test-plan.md（仅用于提取冒烟用例）
```

轻量模式：

```text
主输入：
docs/01-requirement-analysis.md
docs/04-tech-architecture.md
docs/06-implementation-record.md
```

阶段 8 输出：

```text
docs/08-release-notes.md   发布说明、回滚方案与发布后检查清单
```

`deploy/` 只保存纳入版本管理的部署配置和脚本；编译产物与部署包留在项目常规构建目录（如 `dist/`、`build/`）中，不放进 `docs/` 或 `deploy/`。

## AI 执行指令

本阶段的交互式执行指令见 [AGENTS.md](AGENTS.md)。AI 应按该文件确认发布计划、记录版本来源与安全检查、准备交付产物、编写包含数据恢复和可观测性的发布说明与回滚方案，并在发布后回填真实验证结果和显式发布状态。

轻量模式不要求 `05-tasks.md` 或 `07-test-record.md`；其自测验收结果从 `06-implementation-record.md` 读取，交付文档可简化为运行与回退说明，但不得省略真实结果、显式发布状态或数据恢复要求。

## 人的工作
- 确认发布内容和发布时间点
- 确认发布阻塞项、残余风险、回滚决策人和数据备份恢复要求
- 检查构建、部署、配置、安全检查和可观测性是否齐全
- 审核发布说明、回滚方案与风险提示
- 发布后在观察窗口内验证，确认功能、指标与告警状态正常

## AI 可以协助的内容
- 记录版本来源、构建证据、产物校验和与安全检查结果
- 生成发布说明、可观测性检查项与可恢复数据的回滚方案
- 对照上游文档检查发布前遗漏项、阻塞项和未验证项

## 必须产出的内容
- 可运行的构建产物，或轻量模式下可复现的运行方式
- 部署包（如项目需要独立部署；留在常规构建目录）
- 含版本来源、显式发布状态、安全检查与可观测性的发布说明
- 含触发条件、决策人、数据备份恢复与回滚验证的回滚方案
- 发布后检查清单与真实验证记录

## 显式发布状态

发布状态必须根据事实填写，不得用“已完成”笼统代替：

- `packaged`：已生成可交付包或可复现运行版本，构建验证和版本来源已记录。
- `delivered`：已有真实交付记录，成果已交付到指定目标。
- `deployed`：已部署到目标环境，且获得用户明确确认。
- `verified`：已在观察窗口内按发布后清单完成真实验证，无未处理阻塞项。
- `rolled back`：已实际执行回滚并完成回滚验证。

打包前草稿写“待打包”。未经用户明确确认，不得标记 `deployed` 或 `verified`；未经实际执行，不得标记 `delivered` 或 `rolled back`。

## 推荐 Skill / MCP / 工具

> 全部为可选推荐，按项目需要启用；未安装或不需要时直接跳过，不得因此阻塞流程。涉及部署、标签/镜像推送、生产配置、数据库、云资源或回滚的操作，必须先说明影响并取得用户明确确认。

| 类型 | 推荐项 | 适用场景 |
|---|---|---|
| Skill | [Superpowers](https://github.com/obra/superpowers)：`verification-before-completion`、`finishing-a-development-branch` | 发布前核验构建与检查证据；整理分支收尾、合并或 PR 前的清理事项。 |
| MCP | [GitHub MCP Server](https://github.com/github/github-mcp-server) | 查看 PR、提交和 Actions 状态，或在明确授权后创建 Release/Tag；写操作前先确认。 |
| MCP | [Vercel MCP](https://vercel.com/docs/mcp)、[Cloudflare MCP](https://github.com/cloudflare/mcp-server-cloudflare) | 部署目标使用对应平台时，检查项目、部署状态、环境和日志。 |
| MCP | [Docker MCP Toolkit](https://docs.docker.com/ai/mcp-catalog-and-toolkit/) | 容器化项目构建、检查镜像与本地运行验证；生产发布仍需单独确认。 |
| MCP | [Sentry MCP](https://github.com/getsentry/sentry-mcp)、[Grafana MCP](https://github.com/grafana/mcp-grafana) | 发布后观察错误、指标和告警，确认是否触发回滚条件。 |
| 工具 | GitHub Actions、Docker、Release Please / git-cliff | 复用项目 CI/CD 与容器工具，按需自动生成版本号、变更日志和发布说明草稿。 |
| 工具 | [Syft](https://github.com/anchore/syft)、[Trivy](https://github.com/aquasecurity/trivy)、[Dependabot](https://docs.github.com/code-security/dependabot) / [Renovate](https://github.com/renovatebot/renovate) | 生成 SBOM、扫描依赖或镜像漏洞、持续检查依赖更新。 |

**使用建议：** 三种模式都执行；轻量模式只保留构建/运行、版本记录、回退说明和必要验证，不要求接入部署平台或监控。部署、打标签、推送镜像、合并/删除分支、修改生产配置、数据库或执行回滚前，必须向用户说明影响并取得明确确认；没有包含数据恢复要求的可执行回滚方案时不得发布。

## 检查清单
- 版本来源、产物校验和与构建结果是否真实记录
- 依赖、配置和资源是否齐全，依赖锁定或校验和是否记录
- 密钥、依赖与安全检查是否完成且无未处理阻塞项
- 数据迁移兼容性、备份和恢复步骤是否明确
- 发布说明、显式发布状态和已知风险是否完整
- 回滚方案是否包含触发条件、决策人、可执行步骤和数据恢复
- 健康检查、日志、指标、告警、观察窗口和冒烟用例是否明确
- 发布后结果是否已真实验证并回填

## 输出示例

### 发布说明
- 发布状态：`packaged`
- 版本来源：`<commit SHA / tag>`，构建时间：`<时间>`，产物校验和：`<校验和>`
- 发布内容：
- 发布时间：
- 变更影响：
- 安全检查：
- 回滚方式与数据恢复：
- 发布后观察窗口与可观测性事项：
- 已知问题、未验证项与残余风险：
- 人工确认结论：

## 下一步

- 发布状态为 `verified` 后归档本次发布文档与验证证据；后续新需求回到 [阶段 01：需求分析](../01-requirement-analysis/README.md) 开始下一轮迭代。
- 发布未通过或观察窗口内触发回滚条件时，按 `docs/08-release-notes.md` 的回滚方案执行，验证数据恢复并记录 `rolled back`；涉及代码或测试缺陷时，按当前模式路径回到阶段 06 或阶段 07 处理。
