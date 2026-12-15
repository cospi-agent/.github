# cospi-agent

**个人数字员工 / super-agent 底座。** 让 agent 像员工一样领任务、干活、记账、可审计——参考 DeepSeek Harness 的 Super-agent 双层架构（Router/Worker + 事件驱动 + Effects 持久副作用 + 看门狗），以省 token 为第一目标。

## 它是什么

```
对话/IM/webhook/cron ─► Router（对话层，只分派）
        │
        ▼
   Engine（单写者事务状态机：ticket 全生命周期）
        │
        ▼
   Supervisor ─► 执行体（本机 pi worker / L1 VM 沙箱 / L2 Cloudflare / 外部执行体 / 人）
        │
        ▼
   ModelGW（token 计量唯一收口，多 provider 路由）
   + 审计台账（谁、从哪、干了什么、花了多少、耗时多久）
```

- **全程可审计**：ticket / 会话树 / 域事件 / 用量台账逐行落库，agent-git 增量归档成 git 审计历史
- **token 计量**：双口径台账（本地观测 + 对账层），按人 / 渠道 / 用途 / 模型分类
- **插件生态**：权限声明硬闸 + 多源插件市场（官方与自建源并存），渠道即插件（console / 飞书 / QQ …）
- **沙箱分级**：L0 同机 → L1 [quicksand](https://github.com/microsoft/quicksand) 硬件隔离 VM → L2 Cloudflare 一次性 Worker
- **自我进化**：skill / 知识库走候选 → 重放验证 → diff 人批的闭环

## 仓库

| 仓库 | 说明 |
|---|---|
| [cospi](https://github.com/cospi-agent/cospi) | 主仓（monorepo）：core / modelgw / kernel / router / plugin / channel / cli / mcp / repofs / webview |
| [marketplace](https://github.com/cospi-agent/marketplace) | 官方插件市场索引（`marketplace.json`） |
| [demo-oh-my-game](https://github.com/cospi-agent/demo-oh-my-game) | 接入示例：外部执行体 + 自建市场源 |
| [dsh-superagent-prototype](https://github.com/cospi-agent/dsh-superagent-prototype) | DeepSeek 开源原型镜像（架构参考） |

## 入口

- 文档站（能力矩阵 + 快速接入）：[cospi-agent.github.io/cospi](https://cospi-agent.github.io/cospi/)
- 一条命令建仓起服务：`npx @cospi/cli create my-agent`

> 状态：0.2.x 活跃开发中；契约层（CI 阻塞）已冻结，接口面按登记清单受控扩展。
