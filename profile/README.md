# cospi-agent

[English](#english) | [简体中文](#简体中文)

---

<a id="english"></a>

## English

**A version-contract-first Super-Agent foundation for individuals and teams.** Content-addressed (`sha256`) version contracts are the first layer of truth — always verifiable and rollback-ready; Git is the development-domain tool (branches, patches, review) and one content provider among several, never part of runtime semantics.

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
   Supervisor ─► Executors (L0 worktree / L1 quicksand VM / L2 vendor-neutral Runner / external & human pull-based)
        │
        ▼
   ModelGW (multi-provider routing + principals/OIDC + budgets + OTLP + 5D ledger)
```

- **Version contracts first, four-layer responsibilities**: version (`AssetVersionManifest`, content-addressed) → deploy (`validate → prepare → activate`, rollback = re-activate, ≠ revoking sent side effects) → sync (received ≠ deployed) → session (five-piece set pinned to the starting version). Git enters none of the runtime semantics.
- **Thin channels, centralized execution**: Channels translate and deliver outputs without hiding business logic or calling models directly.
- **Tokens, approvals, audit bundles**: `cospi token issue|rotate|revoke` issues `tk_` tickets with admin / panel / chat / worker scopes (rotation rejects the old ticket immediately), `cospi curate` → `cospi review` approval chains with four-tier destructive-action gates, and `cospi audit` exports one ticket's full record (json / jsonl).
- **Capability-declared plugins**: manifests declare `permissions` / `requires_host` / `min_core_version` / `manifest_version` / `requires`·`provides`; unmet host capabilities are skipped with an explicit warning (skip ≠ failure, never a silent downgrade), verified per item by `cospi plugin inspect`.
- **Credentials never leak**: `.env`, MCP, and skills run normally while sensitive files and secrets are blocked/redacted across Git, MRs, backups, archives, and outputs.
- **Two clean extension layers**: Daemon plugins with fail-closed `permissions` whitelists (`PluginHost`), plus per-ticket authorized pi runtime extensions (`pi_ext:<name>`).
- **Ready for multi-device & hub-node collaboration**: declaration sync via version objects + per-node append-only JSONL facts (never syncing SQLite) and NAT-friendly async hub-node messaging via marketplace plugins.

### Repositories

| Repository | Description |
| --- | --- |
| **[cospi](https://github.com/cospi-agent/cospi)** | Core monorepo (`core` / `modelgw` / `kernel` / `router` / `plugin` / `channel` / `cli` / `mcp` / `repofs` / `webview`) |
| **[marketplace](https://github.com/cospi-agent/marketplace)** | Official plugin marketplace (`marketplace.json` + `sha256` verification): personal growth, team governance, channels, and multi-node plugins |
| **[demo-oh-my-game](https://github.com/cospi-agent/demo-oh-my-game)** | Integration example: pull-based external executor + custom marketplace source |
| **[dsh-superagent-prototype](https://github.com/cospi-agent/dsh-superagent-prototype)** | DeepSeek Harness architectural reference mirror |

### Quick Start

```bash
npx @cospi/cli@latest create my-agent --pm pnpm --no-install
cd my-agent && pnpm install
pnpm exec cospi service start && pnpm exec cospi doctor
```

Headless machines can use `cospi tui` as the alternative interaction surface.

Docs: [cospi-agent.github.io/cospi](https://cospi-agent.github.io/cospi/) · [DESIGN.md](https://github.com/cospi-agent/cospi/blob/main/docs/DESIGN.md) · [Plugin Guide](https://github.com/cospi-agent/cospi/blob/main/docs/plugin-dev.md)

---

<a id="简体中文"></a>

## 简体中文

**版本契约优先、Git 为开发域工具 的个人与团队数字员工（Super-Agent）底座。** 内容寻址（sha256）版本契约是第一层真源——永远可核验、可回滚；Git 是开发域工具（分支、补丁、评审）与内容 provider 之一，不进运行时语义。

让 Agent 像真正的团队成员一样领任务、干活、守权限、不泄密、记成本、可审计——基于 **pi** 执行内核、**Mastra + Vercel AI SDK** 前台 Router、自建 **ModelGW** 与单写者状态机 **Engine**（SQLite + Drizzle），从个人笔记本开箱即用，平滑演进到带 OIDC、分组最小权限、审批流与 OTLP 遥测的团队协作体系。

```
渠道（薄适配：WebApp / 飞书 / QQ / Telegram / Slack / 自建网关）
        │  验签、身份翻译、投递，仅此而已
        ▼
   Router（前台分派 + 确定性会话折叠）
        │
        ▼
   Engine（SQLite + Drizzle 状态机：工单 / 审批 / effects / 授权）
        │
        ▼
   Supervisor ─► 执行体（L0 worktree / L1 quicksand VM / L2 平台中立 Runner / 外部与人类拉取）
        │
        ▼
   ModelGW（多厂商路由 + 票据/OIDC + 预算 + OTLP + 五维台账）
```

- **版本契约优先，四层职责分层**：版本层（内容寻址 `AssetVersionManifest`）→ 部署层（validate → prepare → activate，回滚 = re-activate，≠ 撤销已发副作用）→ 同步层（received ≠ deployed）→ 会话层（五件套钉住开跑版本）。Git 不进任何运行时语义。
- **执行集中于内核，渠道皆薄壳**：模型输出统一由内核承担，渠道只负责验签、身份翻译与消息投递，不藏业务逻辑、不私调模型。
- **Token、审批与审计包**：`cospi token issue|rotate|revoke` 管理 `tk_` 票面（admin / panel / chat / worker 分权，轮换旧票即刻拒），`cospi curate` → `cospi review` 审批链配破坏性四档，`cospi audit` 一票拉全记录（json / jsonl）。
- **插件带能力声明**：manifest 声明 `permissions` / `requires_host` / `min_core_version` / `manifest_version` / `requires`·`provides`；宿主能力不满足 = 显式跳过 + 告警（跳过 ≠ 失败、绝不静默降级），`cospi plugin inspect` 逐条核验。
- **凭据绝不外流**：`.env`、MCP、Skill 照常运行，敏感文件与明文凭据在 Git、MR、备份、归档与输出全链路自动拦截脱敏。
- **双层扩展，权限硬闸**：daemon 侧通过 `PluginHost` 声明式权限白名单加载插件；worker 侧通过 `pi_ext` 逐票授权物化 pi 执行期扩展，支持 `required` 启动前 fail-closed。
- **面向多机与主从协同**：声明面同步走版本对象 + 按节点追加式 JSONL 事实（永不同步 SQLite），主从任务下发与反向求助走 NAT 友好异步信封，通过插件按需装配。

### 仓库地图

| 仓库 | 说明 |
| --- | --- |
| **[cospi](https://github.com/cospi-agent/cospi)** | 核心主仓（monorepo）：`core` / `modelgw` / `kernel` / `router` / `plugin` / `channel` / `cli` / `mcp` / `repofs` / `webview` |
| **[marketplace](https://github.com/cospi-agent/marketplace)** | 官方插件市场（`marketplace.json` + `sha256` 校验）：个人成长套件、团队治理套件、多平台渠道与多机协同插件 |
| **[demo-oh-my-game](https://github.com/cospi-agent/demo-oh-my-game)** | 接入示例：外部拉取式执行体 + 自建插件市场源 |
| **[dsh-superagent-prototype](https://github.com/cospi-agent/dsh-superagent-prototype)** | DeepSeek Harness 架构参考原型镜像 |

### 快速起步

```bash
npx @cospi/cli@latest create my-agent --pm pnpm --no-install
cd my-agent && pnpm install
pnpm exec cospi service start && pnpm exec cospi doctor
```

无头环境可用 `cospi tui` 作为备选交互面。

文档站：[cospi-agent.github.io/cospi](https://cospi-agent.github.io/cospi/) · [DESIGN.md](https://github.com/cospi-agent/cospi/blob/main/docs/DESIGN.md) · [插件开发指南](https://github.com/cospi-agent/cospi/blob/main/docs/plugin-dev.md)
