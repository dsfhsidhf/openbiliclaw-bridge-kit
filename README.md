# OpenBiliClaw · 拆解与 Agent Bridge 接入套件

> **先说明：OpenBiliClaw 本体已经是开源项目** —— [`whiteguo233/OpenBiliClaw`](https://github.com/whiteguo233/OpenBiliClaw)，MIT，3.9k+ stars。
> 所以这里**没有**把整份代码换个仓库冒充新项目；这是一个**非官方**的「拆解 + 本地 Agent Bridge 接入」companion kit。
> 上游本体请直接克隆 / star：<https://github.com/whiteguo233/OpenBiliClaw>

![OpenBiliClaw in 10 seconds](screenshots/01-openbiliclaw-in-10-seconds.png)

*图来自上游仓库 `docs/images/hero-demo.png`（MIT），此处仅用于介绍上游。*

## 这是什么

本地有一份 OpenBiliClaw `0.3.237` 的 checkout（2026-11-12）和一份未提交的 Agent Bridge 接入笔记。本仓库把它拆成三样可分享的东西：

1. **拆解报告** — 这个 28 万行的推荐 Agent 到底由什么组成、数据如何流动；
2. **Agent Bridge 接入套件** — 不依赖 `uv` 的通用启动器、部署 / 用法的简明指南；
3. **优化项清单** — 哪些是上游已承认的技术债，哪些是我们本地踩到的坑。

目标读者：想读懂 OpenBiliClaw 的开发者、想在本地接 Agent Bridge 的人、想在 DSH / WorkBuddy / OpenClaw 里接它的宿主维护者。

> 上游：v0.3.237 本地快照（2026-11-12）。检查上游时最新 release 是 v0.3.242（2026-12-20）；请以上游 `main` 为准。

## 仓库结构

```
README.md
docs/
  ARCHITECTURE.md     # 架构拆解：分层、五大记忆层、发现→评估→推荐→反馈闭环
  AGENT_BRIDGE.md     # Agent Bridge：部署、能力协商、26 个 skill、推荐调用顺序
  LOCAL_SETUP.md      # macOS / Python venv / 硬编码路径 / DSH python 签名坑
  OPTIMIZATIONS.md    # 12 项优化（含上游 TD 证据）
scripts/
  obc-bridge          # 通用 launcher（无需 uv，自动找 .venv / OBC_PYTHON）
  obc-status          # capabilities + doctor 自检
screenshots/          # 上游公开截图（MIT，用于介绍）
THIRD_PARTY_NOTICES.md
LICENSE
```

## 拆解摘要（30 秒版）

- **定位**：本地优先的个性化内容发现 Agent；不是「又一个 AI 摘要器」，而是 **采集 → 画像 → 发现 → 评估 → 推荐 → 反馈 → 再学习** 的闭环。
- **规模**（本地 `0.3.237` 快照）：`src/` 约 **414 个 Python 文件 / 28.2 万行**，**635 个测试文件**，`docs/` 975 个文件（约 46MB）。这是一个成熟的、极度自描述的系统。
- **入口**：浏览器扩展（Chrome / Firefox / Safari）+ Desktop Web + Mobile Web / App + CLI + **Agent Bridge**，全部指向同一个 FastAPI 本地后端 + SQLite。
- **画像（Soul / Memory）五层**：`Event`（发生什么）→ `Preference`（喜欢什么）→ `Awareness`（最近变化）→ `Insight`（为什么）→ `Soul`（长期画像）。
- **发现 / 推荐**：16 个 `[sources.*]`（B站、小红书、抖音、YouTube、TikTok、X、知乎、Reddit、Linux.do、Bangumi、V2EX、微博、GitHub、Instagram、Web、browser）→ 候选池 → LLM / Jev 评估 → Top 10% 惊喜队列 + 普通队列 → 推荐卡 → 反馈学习。
- **治理**：交互 / 后台两套并发闸门（默认 4 / 3）；配置写入后统一排队热重载；清理旧 worker；持久化 cursor / checkpoint / 事件；有 `.obcbackup` 迁移。
- **Agent Bridge**：`agent-bridge/v2`，**26 个 skill**，JSON CLI；上游 `skills/openbiliclaw-adapter/SKILL.md` 是宿主发现入口；OpenClaw / Hermes / WorkBuddy 是兼容宿主名（协议本身 host-neutral）。

更细的拆解：[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)。

![推荐界面](screenshots/02-recommendation.png)

*上游公开截图 `docs/images/screenshot-recommend.png`。*

## Agent Bridge：最短接入路径

> 假设 OpenBiliClaw 已克隆并装好依赖。**官方部署指南**：[docs/openclaw-quickstart.md](https://github.com/whiteguo233/OpenBiliClaw/blob/main/docs/openclaw-quickstart.md)。

### 1) 把 launcher 放进上游 `scripts/`

```sh
cp scripts/obc-bridge scripts/obc-status <OpenBiliClaw>/scripts/
chmod +x <OpenBiliClaw>/scripts/obc-bridge <OpenBiliClaw>/scripts/obc-status
```

这个 launcher 不需要 `uv`：按 `OBC_PYTHON` → `.venv/bin/python-signed` → `.venv/bin/python` → `$PYTHON` → `python3` 的顺序找解释器，然后 `cd` 到仓库后执行上游 CLI：

```text
python -m openbiliclaw.integrations.openclaw.cli <command>
```

### 2) 能力协商

```sh
./scripts/obc-bridge capabilities | python3 -m json.tool | head
./scripts/obc-status
```

实测（本地快照 0.3.237）返回：`protocol_version: agent-bridge/v2`；`host_names: openclaw, hermes, workbuddy`；`skill_names` 26 个；`doctor` → `skill_pack_exists: true`。

### 3) 初始化（只有你能做）

需要两样：**LLM Provider + API Key** 和 **B 站登录态**。交互式：

```sh
cd <OpenBiliClaw>
.venv/bin/openbiliclaw init
```

或按上游 quickstart 用 `scripts/agent_bootstrap.py`（脚本化）。
**不要把 Key / Cookie 发到聊天、不要提交进仓库**。`config.toml` 可能有凭据，保持 600。

### 4) 日常调用顺序

1. `capabilities` — 启动时协商并缓存 `skill_names`（别缓存旧的子集）；
2. `get-profile` — 读五层画像的摘要；
3. `next-probe`（以及 `next-avoidance-probe`）— 让用户确认兴趣 / 避雷；
4. `recommend --limit 3` — 取推荐（**默认走快路径**，不要默认加 `--refresh-if-needed`）；
5. `submit-feedback --request-id …` — 把真实反馈写回（request id 必须稳定复用）；
6. `doctor` 只用于排障，不当日常命令。

> 本地快照的实际状态：`capabilities` / `doctor` 通过，**尚未投 LLM Key 与 B 站 Cookie，所以 `get-profile` 报 `LLM instance 'deepseek' could not be constructed` 是预期**。这不是 API 坏了。

![对话界面](screenshots/03-chat.png)

*上游公开截图 `docs/images/screenshot-chat.png`。*

## 本地部署的三件「不显然的事」

1. **Python 解释器的硬化**：本机 DSH 自带 Python 对 `pydantic_core` 的原生扩展加载会失败（Team ID 校验）；系统 Python 3.9 也不行。最后用了独立 Python 3.12 venv，并保留了一个重签名的 `.venv/bin/python-signed`。**重建 venv 后要重做**——见 [docs/LOCAL_SETUP.md](docs/LOCAL_SETUP.md)。
2. **没有 uv**：上游文档大量用 `uv run …`。本套件用 `obc-bridge` 直接 `python -m`，不依赖 uv。
3. **未初始化时 CLI 会给 traceback**：`get-profile` 在没配 LLM 时会抛 `LLM instance ... could not be constructed`。这是预期的「未初始化」，不是 bug；优化项里建议把它变成结构化 `ok:false` 错误。

## 12 项优化（摘要）

完整清单（证据 / 改法 / 验收）见 [docs/OPTIMIZATIONS.md](docs/OPTIMIZATIONS.md)。主要有：

| # | 优先级 | 项目 |
|---|---|---|
| O1 | P0 | **同步上游**：本地 0.3.237（11-12）；上游已 0.3.242（12-20），本地没有 `.git`，无法 diff |
| O2 | P0 | **画像并发写**：上游确认 TD-001，多路径可 last-write-wins |
| O3 | P0 | **Soul 重建上下文无预算**：上游确认 TD-002，全量 awareness/insight 会越用越长 |
| O4 | P0 | **跨平台事件未统一进入 Soul**：上游确认 TD-003 |
| O5 | P0 | **本机部署成本**：Python 3.11+、venv 约 400MB、硬编码解释器、DSH Python 签名 |
| O6 | P0 | **未初始化错误不是 JSON**：`get-profile` 输出 traceback，宿主无法优雅处理 |
| O7 | P1 | 上游 TD-004–008：Profile 单入口、B 站同步、任务登记、精确字符串合并、固定窗口 |
| O8 | P1 | **文档过载**：README 92KB、docs 975 文件；新读者缺「10 分钟路线」 |
| O9 | P1 | **默认绑定 0.0.0.0 + 本地免认证**；明文 `config.toml`、明文 `.obcbackup` |
| O10 | P1 | 多平台验收仍标注「待验」（至少 2 份 acceptance docs） |
| O11 | P2 | Agent Bridge 的宿主登记：本地没有 OpenClaw 等宿主；只有 skill 包和 CLI，没做宿主发现 |
| O12 | P2 | 可观测性/成本：LLM provider chain、预算已有，但缺「一次接入的端到端验收清单」 |

## 下载

- [openbiliclaw-bridge-kit-1.0.0.zip](dist/openbiliclaw-bridge-kit-1.0.0.zip)
- [Release v1.0.0](https://github.com/dsfhsidhf/openbiliclaw-bridge-kit/releases/tag/v1.0.0)

> 再次提醒：本体请到上游 <https://github.com/whiteguo233/OpenBiliClaw> 下载 / star；这里只发布拆解 + 接入小工具。

## 来源与许可

- **本仓库内容**（拆解文档、说明、wrapper scripts）：MIT，© 2026 dsfhsidhf，见 [LICENSE](LICENSE)。
- **OpenBiliClaw 本体、架构与截图**：MIT，© 2026 OpenBiliClaw Contributors，见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- 本仓库是 **unofficial**；与上游作者无隶属关系。拆解内容基于本地 `0.3.237` 快照及其公开文档，可能落后于上游 `main`。
- 没有收集或上传 `config.toml`、`data/`、`runtime/`、`.venv` 或任何本地凭据。

## 上游参考

- 仓库：<https://github.com/whiteguo233/OpenBiliClaw>
- 架构总览：<https://github.com/whiteguo233/OpenBiliClaw/blob/main/docs/architecture-overview.md>
- Agent Bridge quickstart：<https://github.com/whiteguo233/OpenBiliClaw/blob/main/docs/openclaw-quickstart.md>
- Agent Bridge 说明：<https://github.com/whiteguo233/OpenBiliClaw/blob/main/docs/agent-integration.md>
- 技术债：<https://github.com/whiteguo233/OpenBiliClaw/blob/main/docs/technical-debt.md>
- DSH 客户端插件：<https://github.com/whiteguo233/dsh-openbiliclaw>
- 移动端：<https://github.com/whiteguo233/OpenBiliClaw-mobile>
