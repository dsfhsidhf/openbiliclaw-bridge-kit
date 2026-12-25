# OpenBiliClaw 拆解（本地快照 v0.3.237）

> 阅读对象：第一次接触这个仓库、想搞懂「它到底怎么跑」的开发者。
> 依据：本地 `0.3.237` 快照（2026-11-12）的源码 / docs；引用请以[上游 main](https://github.com/whiteguo233/OpenBiliClaw) 为准。
> 上游文档已经非常详尽（`docs/architecture-overview.md`、`docs/modules/` 等），这篇只是**一张导读地图**。

## 0. 一句话

> **本地优先的个性化内容发现 Agent**：从你的跨平台行为 + 反馈 + 对话里，持续建立五层画像，然后主动到 B 站、小红书、抖音、YouTube、X、知乎、Reddit、Linux.do、V2EX、微博、GitHub、Instagram 等平台（+ 任意网站 / RSS）找「你大概会想看」的内容，并解释为什么。

关键在设计取向：

- **local-first**：SQLite、画像、反馈、库存都在本机；没有云端主账号。
- **不是端到端生成式推荐**：它是「规则/多策略发现 → LLM/Jev 评估 → 过滤 / 精算 / 表达 → 真实反馈」，大量状态有显式持久化与 CAS。
- **可解释**：每张卡片带「为什么推给你」；`dislike` 会即时隐藏并写回。
- **不假装成功**：区分「空」「没数据」「待授权」「待插件在线」「失败」；数据状态有 provenance。

## 1. 尺度感（0.3.237 快照实测）

| 项目 | 数字 |
|---|---:|
| `src/` Python 文件 | 414 个 |
| `src/` Python 行数 | ~282,440 |
| `tests/` 测试文件 | 635 |
| `docs/` 文件 | 975 个（~46MB） |
| 本地 `.venv` | ~400MB |
| `[sources.*]` 配置节 | 16 |
| Agent Bridge skill | 26 个（protocol `agent-bridge/v2`） |

> 这个体量意味着：**不要试图一次读完**。按下面的「06 入门阅读路线」走。

## 2. 分层结构

```text
┌─ 客户端 / 入口 ────────────────────────────────────────────────┐
│ 浏览器扩展 (Chrome / Firefox / Safari, MV3)                     │
│ Desktop Web (/web) · Mobile Web (/m) · 原生 App · CLI            │
│ Agent Bridge (JSON CLI) · OpenClaw / Hermes / WorkBuddy skill  │
└───────────────────────┬────────────────────────────────────────┘
                        │ HTTP / WebSocket（FastAPI + SQLite）
┌───────────────────────▼────────────────────────────────────────┐
│ 编排 / 运行时 Runtime                                          │
│  · interactive gate (默认 4) / background admission (默认 3)    │
│  · Agent loop（聊一聊，多跳工具循环、L2 审批门）                 │
│  · 配置保存 → 统一 apply 队列 → 安全排空 / 热重载                │
│  · durable cursor / checkpoint / 事件 / worker                 │
├────────┬──────────┬──────────────┬────────────────────────────┤
│ Soul   │ Memory   │ Discovery    │ Recommendation             │
│ 画像   │ 5 层记忆   │ 多源发现/候选  │ 过滤 → Top10% 惊喜 / 普通   │
├────────┴──────────┴──────────────┴────────────────────────────┤
│ 评估 Evaluation（LLM 默认 / 可选 Jev 完整评估）                   │
│ Source adapters（B站、小红书、抖音、YouTube、TikTok、X、知乎、    │
│ Reddit、Linux.do、Bangumi、V2EX、微博、GitHub、Instagram、Web）    │
│ LLM 适配层（Provider registry / 模型链 / embedding / 预算）       │
│ Saved Sync（本地收藏 ↔ 六平台 extension native save）           │
│ Storage（SQLite + 迁移 / .obcbackup）                          │
└────────────────────────────────────────────────────────────────┘
```

### 2.1 入口层

- **浏览器扩展**：读你已登录会话里的行为信号、同步 Cookie；抓评论/弹幕（MAIN-world tap）；执行平台任务；侧边栏推荐。
- **Desktop Web / Mobile Web / 原生 App**：看推荐、踩反馈、管理画像、配置。
- **CLI**：`openbiliclaw …`（Typer 入口）。
- **Agent Bridge**：给其他 Agent 宿主的 JSON CLI（见 `integrations/openclaw/cli.py`）。它和 API/CLI 共享同一个 runtime / soul / recommendation / saved_sync 业务所有者。
- 所有入口 -> 同一个 FastAPI app（默认 `0.0.0.0:8420`）；可选 HTTPS / tailnet / 反向代理。

### 2.2 画像 = 5 层（Memory / Soul）

上游 `docs/modules/memory.md` 的明确定义：

| 层 | 回答的问题 | 例子 |
|---|---|---|
| Event | 发生了什么 | 看了哪个视频、搜索了什么、点 dislike、聊天说了什么 |
| Preference | 你喜欢什么 / 不喜欢什么 | 兴趣、深度偏好、避雷 |
| Awareness | 最近在变化什么 | 「最近在看高信息密度国际议题」 |
| Insight | 你可能是为什么 | 「可能在用深度内容建立判断确定性」 |
| Soul | 整体像谁 / 怎么看世界 | 长期人格化描述 |

- 画像写入不是单一入口：`ProfileUpdatePipeline`、对话学习、反馈批处理、consolidation 等都有路径（这就是上游 TD-001 / TD-004 的来源——见 OPTIMIZATIONS）。
- 还有 **兴趣探针 / 避雷探针**（`interest.probe` / `avoidance.probe`）——Agent 可 `next-probe`，用确认 / 拒绝 / 暂缓 / 聊一聊来学习。
- 近期新增：**免费模型初始画像完整性**、**awareness / insight prompt view**、**推测兴趣生命周期**等（见 `soul.md` 顶部 changelog）。

### 2.3 发现 Discovery

- 多源适配：`SourceAdapter` 协议；每个平台有自己的策略（search / explore / related_chain / trending / season / direct…）。
- 源适配文件在 `src/openbiliclaw/sources/` 与 `discovery/strategies/`；`config.example.toml` 有 16 个 `[sources.*]`。
- **候选池**：`discovery_candidates`（持久化）；每个候选带 `provenance`、`candidate pool`、已看 ledger。
- **评估**：
  - LLM 完整评估（默认）——画像 + 负反馈 + 候选文本 → 期望度/时效等 → 元数据校验 → 入池；
  - **Jev** 可选（独立凭证 / 固定模型 / 预算）——完整评估 + 时效证据；
  - 时效 / 已看 / 不喜欢的硬过滤；过滤后的「可推」内容才进入推荐。
- **时效**：发布时间 / 原文证据 / 时效 class / review clock——过时内容可 `temporal_review_hold` 或过期。
- **补给**：`refill: expression > evaluation > supply`；低库存时关键词探索 / 来源抽取；有独立 lane、份额、退避。
- **可配置**：发布日期偏好（`recommendation_date_*`）、平台定向、关键词 planner、来源权重等。

### 2.4 推荐 Recommendation

- 候选 → 过滤（未读 / 当前 dislike / 时效 / 历史）→ 排名 → **Top 10%（`ceil` 且至少 1 条）→ delight queue**，其余 → 普通 feed。
- `view` → `shown` → 原子提交 `recommendations` + `shown`（**同一 commit**），同时更新「已看」账本；这样重读/换屏不会重复推荐。
- `dislike` → 立刻隐藏该卡片 + 写主题 → 后续生成 / 历史 / 通知都复核。
- 排序既有规则，也有 **可选 Director**（默认关闭）：请求时用画像 + 最近三屏真实行为，按屏做 Agent 预排 / Jev 对 / Agent+Jev 修补 → 原子提交整屏，等可见 ACK。
- 推荐结果附带「为什么推」的文案；评估 / 表达失败有 typed failure，不会把没评估的当通过。
- 维护 `recommendation`、`shown`、candidate pool 等 SQLite 表；库存接口按平台精确计数。

### 2.5 反馈闭环 / 学习

- 普通事件 → durable cursor；内容反馈 → `content_feedback` cursor；两者和 buffer、cursor 同一原子 checkpoint。
- 用户动作：like / dislike / 点开 / 换一批 / 聊聊 / 探针回答；
- 聊天学习 / 反馈批处理 → `ProfileSignal` → `ProfileUpdatePipeline` → Soul / preference。
- 反馈有 10s 可撤销窗口（写入前）。
- `saved_sync`：本地收藏先成功；真实平台写入要显式 `allow_state_changing` / 用户授权，经 extension broker；各平台返回真实状态，不把本地保存伪装成平台成功。

### 2.6 Runtime / 并发 / 配置热重载

- 两个闸门：**interactive**（对话/配置探测/agent.chat/agent.task，默认总并发 4）和 **background**（refill/maintenance，默认 3）。
- 后台优先级：`expression > evaluation > supply`；缺货会 borrow；当 main queue 等时保住最低份额。
- 配置保存：事务落盘 → HTTP 202 queued → 统一 apply 队列 → latest-wins；可能排空旧 worker → 重建 runtime / recommendation / images → 用 `revision` / `apply-status` 回执。
- 外部进程：推荐有独立 recommendation 进程（受 auth/proof）；图片服务、worker、前台的库存观察等；runtime-stream 20s heartbeat 保持在线态。
- 结果：持久化 durable tasks / retry / CAS 防重复；UI 的「已收到」与真实「本次可见」分开。

### 2.7 LLM / Embedding 层

- 多 provider 适配（OpenAI / Anthropic / Gemini / DeepSeek / OpenRouter / Ollama / 自由 OpenAI-compatible 等）；`llm.instances.<id>` 配置 + `default` / per-module 实例链。
- embedding 独立（BGE-M3 云端 或 Ollama 本地）；有 provenance（provider/model/dim）。
- 预算管理：请求时间预算、token 预算、batch packing；Jev 有独立模型 / 双容量。
- 当 `provider` 或模型变化 → 需要重建 registry / re-index；有相关配置热重载逻辑。
- 所有外部调用统一网络策略（system proxy / direct / custom）。

### 2.8 Storage / 本地数据

- **SQLite** 为标准存储（事件、已看账本、候选池、推荐、保存、任务、移除快照等）。
- 有 `.obcbackup` 迁移：导出时去掉 `api.auth` 的配置 + SQLite 在线快照 + 可移植文件；导入需要 `request_id`、校验、重启 / 回滚。**明文**（见优化）。
- 数据库写入有 WAL / 批量维护（≤50 行/批等），但很多状态不同步（见 TD）。
- `runtime/`、`data/` 是可写的运行时数据目录；不要提交。

### 2.9 Agent Bridge（另一个入口，不是新业务）

- 协议：`agent-bridge/v2`；host 兼容名 `openclaw` / `hermes` / `workbuddy`。
- 关键代码：`src/openbiliclaw/integrations/agent.py`（协议中立）与 `integrations/openclaw/`（兼容适配器 / CLI）。
- **26 个 skill**（2026-11-12 实测）覆盖：
  - `capabilities`、`get-profile`、`recommend`、`reshuffle`、`append/restore/present recommendations`
  - `submit-feedback`、delight / interest probe / avoidance probe
  - `runtime-status`、`activity-feed`、`platform-availability`、`chat` / history
  - `profile edit state` / edit profile
  - saved local / remove / list / sync saved
- 入口：`python -m openbiliclaw.integrations.openclaw.cli <command>`；上游 `skills/openbiliclaw-adapter/SKILL.md` 供宿主发现。
- 调用纪律：**capabilities 协商 → get-profile → next-probe → recommend → submit-feedback → doctor 排障**；`recommend` 默认快路径，不要默认 `--refresh-if-needed`；`request_id` 要稳定复用；状态变更（sync-saved）要显式授权。

## 3. 一次「看见推荐」的端到端流向（简化）

```text
你刷 B 站 / 点赞 / 点开
  → 扩展采集（或 account sync）→ /api/events（幂等去重 + durable cursor）
  → 事件 →（反馈 / 画像写入队列）→ preference / awareness / insight / soul
  → discovery：多源 producer（关键词 / 热门 / 相关链 / 账号画像 / 自定义源…）
      → 候选池 → 时效 / 安全 / 已看过滤 → LLM/Jev 评估 → 可推库存
  → recommendation：过滤 → 排序 → Top10% delight / 普通队列
      → 原子 commit（recommendations + shown）→ 返回卡片 + pool_counts
  → 你 like / dislike / 看完 / 聊聊
      → 反馈事件 → 10s 可撤销写回 → 画像学习 → 下一轮
```

## 4. 设计上值得抄的几点

1. **每个状态都有明确 owner + 持久化**：candidate / recommendation / shown / memory / saved task……不靠进程内 dict 硬撑。
2. **"不假装"原则**：对「没有 / 不知道 / 待授权 / 待人工」都有状态；推荐有 provenance；效果声明有 acceptance docs。
3. **并发 / 预算闸门**：不是简单 semaphore；有 interactive vs background、borrow、owner、timeout。
4. **配置热重载与 revision**：用户改模型后不会半途乱掉；新旧 worker 排空 / 替换；错误可见。
5. **Agent Bridge 作为正式入口**：不是加一个「MCP 适配」草草了事；capability 协商 + 26 skill 注册表 + JSON contract。
6. **文档先行**：975 个 docs、模块文档、验收单、technical-debt；可以批评它冗长，但确实能追责。

## 5. 值得先看的上游文件

1. [`docs/architecture-overview.md`](https://github.com/whiteguo233/OpenBiliClaw/blob/main/docs/architecture-overview.md) — 全局图；
2. [`docs/modules/memory.md`](https://github.com/whiteguo233/OpenBiliClaw/blob/main/docs/modules/memory.md) — 五层画像；
3. [`docs/modules/recommendation.md`](https://github.com/whiteguo233/OpenBiliClaw/blob/main/docs/modules/recommendation.md) / [`discovery.md`](https://github.com/whiteguo233/OpenBiliClaw/blob/main/docs/modules/discovery.md) — 推荐 / 发现引擎；
4. [`docs/modules/runtime.md`](https://github.com/whiteguo233/OpenBiliClaw/blob/main/docs/modules/runtime.md) — 状态机 / 并发；
5. [`docs/modules/integrations.md`](https://github.com/whiteguo233/OpenBiliClaw/blob/main/docs/modules/integrations.md) — Agent Bridge；
6. [`docs/openclaw-quickstart.md`](https://github.com/whiteguo233/OpenBiliClaw/blob/main/docs/openclaw-quickstart.md) — 部署 / init / 接入；
7. [`docs/technical-debt.md`](https://github.com/whiteguo233/OpenBiliClaw/blob/main/docs/technical-debt.md) — 上游自己列的已确认债务；
8. `src/openbiliclaw/` — 先按上面的模块名找目录；不要从头顺着 414 个文件读。
