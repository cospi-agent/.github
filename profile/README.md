# cospi-agent

[English](#english) | [简体中文](#简体中文)

---

<a id="english"></a>

## English

**A Git-and-local-file-first Super-Agent foundation for individuals and teams.**

cospi turns agents into auditable, permission-scoped digital employees—built on the **pi** worker runtime, **Mastra + Vercel AI SDK** front-desk Router, in-house **ModelGW**, and a single-writer transactional **Engine** (SQLite + Drizzle). Start in seconds on a laptop and scale smoothly to a team deployment with OIDC, budgets, approvals, and OTLP telemetry.

```
Channels (thin adapters: WebApp / Feishu / QQ / Telegram / Slack / Custom Gateway)
        │  signature verification, identity translation, delivery only
        ▼
   Router (front-desk dispatch + deterministic history folding)
        │
        ▼
   Engine (SQLite + Drizzle state machine: tickets / approvals / effects / grants)
        │
        ▼
   Supervisor ─► Executors (L0 worktree / L1 quicksand VM / L2 Cloudflare / External)
        │
        ▼
   ModelGW (multi-provider routing + principals/OIDC + budgets + OTLP + 5D ledger)
```

- **Thin channels, centralized execution**: Channels translate and deliver outputs without hiding business logic or calling models directly.
- **Git as truth, credentials never leak**: Configs, skills, and grants live in Git; `.env`, MCP, and skills run normally while sensitive files and secrets are blocked/redacted across Git, MRs, backups, archives, and outputs.
- **Two clean extension layers**: Daemon plugins with fail-closed `permissions` whitelists (`PluginHost`), plus per-ticket authorized pi runtime extensions (`pi_ext:<name>`).
- **Ready for multi-device & hub-node collaboration**: Git declarations + per-node append-only JSONL facts (never syncing SQLite) and NAT-friendly async hub-node messaging via marketplace plugins.

### Repositories

| Repository | Description |
| --- | --- |
| **[cospi](https://github.com/cospi-agent/cospi)** | Core monorepo (`core` / `modelgw` / `kernel` / `router` / `plugin` / `channel` / `cli` / `mcp` / `repofs` / `webview`) |
| **[marketplace](https://github.com/cospi-agent/marketplace)** | Official plugin marketplace (`marketplace.json` + `sha256` verification): personal growth, team governance, channels, and multi-node plugins |
| **[demo-oh-my-game](https://github.com/cospi-agent/demo-oh-my-game)** | Integration example: pull-based external executor + custom marketplace source |
| **[dsh-superagent-prototype](https://github.com/cospi-agent/dsh-superagent-prototype)** | DeepSeek Harness architectural reference mirror |

### Quick Start

```bash
npx @cospi/cli create my-agent
cd my-agent && pnpm install
cospi service start && cospi doctor
```

Docs: [cospi-agent.github.io/cospi](https://cospi-agent.github.io/cospi/) · [DESIGN.md](https://github.com/cospi-agent/cospi/blob/main/docs/DESIGN.md) · [Plugin Guide](https://github.com/cospi-agent/cospi/blob/main/docs/plugin-dev.md)

---

<a id="简体中文"></a>

## 简体中文

**以 Git 与本地文件为唯一真源的个人与团队数字员工（Super-Agent）底座。**

让 Agent 像真正的团队成员一样领任务、干活、守权限、不泄密、记成本、可审计——基于 **pi** 执行内核、**Mastra + Vercel AI SDK** 前台 Router、自建 **ModelGW** 与单写者状态机 **Engine**（SQLite + Drizzle），从个人笔记本开箱即用，平滑演进到带 OIDC、分组最小权限、审批流与 OTLP 遥测的团队协作体系。

- **执行集中于内核，渠道皆薄壳**：模型输出统一由内核承担，渠道只负责验签、身份翻译与消息投递，不藏业务逻辑、不私调模型。
- **Git 即真源，凭据绝不外流**：配置、技能、权限清单全在仓库里版本化；`.env`、MCP、Skill 照常运行，敏感文件与明文凭据在 Git、MR、备份、归档与输出全链路自动拦截脱敏。
- **双层扩展，权限硬闸**：daemon 侧通过 `PluginHost` 声明式权限白名单加载插件；worker 侧通过 `pi_ext` 逐票授权物化 pi 执行期扩展，支持 `required` 启动前 fail-closed。
- **面向多机与主从协同**：数据同步走 Git 声明 + 按节点分片追加日志（永不同步 SQLite），主从任务下发与反向求助走 NAT 友好异步信封，通过插件按需装配。

### 仓库地图

| 仓库 | 说明 |
| --- | --- |
| **[cospi](https://github.com/cospi-agent/cospi)** | 核心主仓（monorepo）：`core` / `modelgw` / `kernel` / `router` / `plugin` / `channel` / `cli` / `mcp` / `repofs` / `webview` |
| **[marketplace](https://github.com/cospi-agent/marketplace)** | 官方插件市场（`marketplace.json` + `sha256` 校验）：个人成长套件、团队治理套件、多平台渠道与多机协同插件 |
| **[demo-oh-my-game](https://github.com/cospi-agent/demo-oh-my-game)** | 接入示例：外部拉取式执行体 + 自建插件市场源 |
| **[dsh-superagent-prototype](https://github.com/cospi-agent/dsh-superagent-prototype)** | DeepSeek Harness 架构参考原型镜像 |

### 快速起步

```bash
npx @cospi/cli create my-agent
cd my-agent && pnpm install
cospi service start && cospi doctor
```

文档站：[cospi-agent.github.io/cospi](https://cospi-agent.github.io/cospi/) · [DESIGN.md](https://github.com/cospi-agent/cospi/blob/main/docs/DESIGN.md) · [插件开发指南](https://github.com/cospi-agent/cospi/blob/main/docs/plugin-dev.md)
