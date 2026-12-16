# 阶段 8：发布

## 这一步做什么

三档模式均执行。把已定稿的开发成果整理为可交付、可部署、可回滚的发布结果：记录版本来源与发布生命周期，完成真实构建与安全检查，编写发布说明、回滚方案和发布后验证清单，并在实际发布或交付后回填真实验证结果。轻量模式简化为交付与运行说明，但不得省略真实结果、已知问题、回退方式与数据恢复要求。

## 输入与输出

- 主输入（标准/完整模式）：`docs/01-requirement-analysis.md`、`docs/04-tech-architecture.md`、`docs/05-tasks.md`、`docs/06-implementation-record.md`、`docs/07-test-record.md`。
- 主输入（轻量模式）：`docs/01-requirement-analysis.md`、`docs/04-tech-architecture.md`（第 12 节含简版任务与接口概要）、`docs/06-implementation-record.md`。
- 参考输入：`docs/03-ui-design.md`、`docs/07-test-plan.md`（仅提取冒烟用例）。
- 输出：
  - `docs/08-release-notes.md`：发布说明、版本来源、构建与安全检查、部署步骤、回滚方案、可观测性与发布后验证记录，以及显式发布生命周期状态和人工确认结论。
  - `deploy/`：仅版本化部署配置与脚本；编译产物与部署包留在 `dist/`、`build/` 等常规构建目录。

## 人工评审重点

- 版本来源、构建命令、产物校验和、依赖锁定与安全检查是否真实完整。
- 未关闭的 S1/S2、未回归项、未验证项和残余风险是否明确；带风险发布是否由用户明确确认。
- 回滚方案是否包含触发条件、决策人、恢复步骤、数据迁移兼容性、备份恢复与回滚验证。
- 部署步骤、配置检查、可观测性、观察窗口和冒烟用例是否可执行。
- 发布后是否在观察窗口内回填真实验证结果与生命周期状态；标准/完整模式是否与上游文档一致，轻量交付是否包含所有必需结论。

## 推荐 Skill / MCP / 工具

> 全部为可选推荐；未安装或不需要时直接跳过，不得阻塞流程。涉及部署、标签/镜像推送、生产配置、数据库、云资源或回滚的操作，必须先说明影响并取得用户明确确认。

| 类型 | 推荐项 | 适用场景 |
|---|---|---|
| Skill | [Superpowers](https://github.com/obra/superpowers)：`verification-before-completion`、`finishing-a-development-branch` | 发布前核验构建与检查证据；整理分支收尾与 PR 前清理。 |
| MCP | [GitHub MCP Server](https://github.com/github/github-mcp-server) | 查看 PR、提交与 Actions 状态；明确授权后创建 Release/Tag。 |
| MCP | [Vercel MCP](https://vercel.com/docs/mcp)、[Cloudflare MCP](https://github.com/cloudflare/mcp-server-cloudflare) | 对应平台部署时检查项目、部署状态、环境与日志。 |
| MCP | [Docker MCP Toolkit](https://docs.docker.com/ai/mcp-catalog-and-toolkit/) | 容器项目构建、检查镜像与本地运行验证。 |
| MCP | [Sentry MCP](https://github.com/getsentry/sentry-mcp)、[Grafana MCP](https://github.com/grafana/mcp-grafana) | 发布后观察错误、指标与告警，判断是否触发回滚条件。 |
| 工具 | GitHub Actions、Docker、Release Please / git-cliff | 复用项目 CI/CD 与容器工具，按需生成版本号、变更日志和发布说明草稿。 |
| 工具 | [Syft](https://github.com/anchore/syft)、[Trivy](https://github.com/aquasecurity/trivy)、[Dependabot](https://docs.github.com/code-security/dependabot) / [Renovate](https://github.com/renovatebot/renovate) | 生成 SBOM、扫描依赖或镜像漏洞、持续检查依赖更新。 |

轻量模式只保留构建/运行、版本记录、回退说明和必要验证，不要求接入部署平台或监控。没有包含数据恢复要求的可执行回滚方案时不得发布。

## 下一步

发布或交付完成且观察窗口验证“通过”后归档发布文档与证据，后续新需求回到 [阶段 1：需求分析](../01-requirement-analysis/README.md) 开始下一轮迭代；发布未通过或触发回滚时执行回滚方案并记录 `rolled back`。

AI 执行指令见 [AGENTS.md](AGENTS.md)。
