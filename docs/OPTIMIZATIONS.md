# 优化项 · OpenBiliClaw（本地快照 v0.3.237）

> 这不是一份「教上游做事」的清单；上游自己有非常完整的 `docs/technical-debt.md`（8 条已确认债务）、验收单、技术设计。
> 本文 = ① 把上游已确认债务按优先级翻成可执行项 + ② 本地接入（macOS / Agent Bridge）中实际踩到的坑 + ③ 产品/体验/安全层的建议。
> 优先级：**P0** = 接入或真实使用前必修；**P1** = 值得尽快做；**P2** = 产品化 / 可选。

## 一览

| # | 优先级 | 优化项 | 来源 / 证据 |
|---|---|---|---|
| O1 | P0 | 本地快照落后 + 没有 git：先固定版本、建 upstream remote | `pyproject 0.3.237`；上游已 0.3.242；目录无 `.git` |
| O2 | P0 | 画像并发写丢失（TD-001） | 上游 `docs/technical-debt.md` |
| O3 | P0 | Soul 重建上下文没有预算（TD-002） | 同上 |
| O4 | P0 | 跨平台行为事件没统一进 Soul 闭环（TD-003） | 同上 |
| O5 | P0 | 本地部署可复现：Python 3.11+、venv 400MB、硬编码解释器 | 本次实测 |
| O6 | P0 | 未初始化时 `get-profile` 吐 traceback 而非 JSON 错误 | 本次实测 |
| O7 | P1 | TD-004–008：Profile 单入口 / B 站同步 / 任务登记 / 字符串匹配 / 旧窗口 | 上游 technical-debt |
| O8 | P1 | 文档过载：README 92KB、docs 975 个文件 | 本次实测 |
| O9 | P1 | 默认 `0.0.0.0` + 本地免认证；明文 config / .obcbackup | config 注释；architecture.md |
| O10 | P1 | 多平台验收仍有「待验」；别把「功能存在」当「全平台可用」 | 至少 2 份 acceptance docs |
| O11 | P1 | Agent Bridge 只验证到 CLI，没有真实宿主登记 | 本机无 OpenClaw 等宿主 |
| O12 | P2 | 一次接入的端到端验收清单 / 成本可见性 | 本次实测 + 上游文档 |

---

## P0

### O1 本地快照落后 + 没有 git

**现状**

- `pyproject.toml`: `version = "0.3.237"`。本地文件 mtime 为 2026-11-12。
- 2026-12-25 查 GitHub Releases 最新 `openbiliclaw-v0.3.242`（2026-12-20）。
- 目录**不是 git repo**（`git remote -v` 报 not a git repository）；无法 `git pull`、无法看 diff、无法回滚。
- 因为本地改动（`AGENT-BRIDGE_接入说明.md`、`scripts/obc-bridge`、`obc-status`）是散文件，很容易被下一次整包覆盖。

**改法**

1. 以 `git clone` 重建；pin 一个 release/tag，或用 fork；
2. 把本地新增文档/脚本放进单独分支或本 companion kit（已做）；
3. 每月（或每次上游 release）对照 changelog 更新；更新后重跑 quickstart smoke。

**验收**：`git status` 干净；`git describe` 能指到具体 tag/commit；升级步骤写进 runbook。

### O2 画像并发写（上游 TD-001）

**现状 / 证据**

- 上游 `docs/technical-debt.md` TD-001：`SoulEngine.learn_from_dialogue()`、`process_feedback_batch_if_needed()`、`ProfileUpdatePipeline`、profile consolidation、dislike writeback 等多条路径可能并发读旧状态并整体覆盖写回。
- 缺统一 profile mutation queue / lock；可能丢用户刚写的避雷方向 / 兴趣。

**改法**：统一 queue/lock，或提交前 rebase-merg 最新 `preference/soul/cognition`；补并发端到端回归。
**验收**：对话学习与反馈批处理同时写 100 次，不丢更新；上游测试覆盖。

### O3 Soul 重建上下文没有预算（TD-002）

**现状**：`ProfileBuilder.build()` 会把全量 `awareness.json` / `insight.json` 传入 rebuild prompt；没有 prompt-size guard。长期会越长越贵、甚至超上下文。
**改法**：复用最近的 awareness/insight 窗口；高置信优先；旧条目压成 compact summary；加 budget guard + 回退。
**验收**：构造大量 awareness/insight 后 rebuild prompt 仍 ≤预算；有测试。

### O4 跨平台行为事件未进入统一 Soul 闭环（TD-003）

**现状**：`BEHAVIOR_EVENT` 经 `/api/events` 落库并触发 refresh/activity，但没有转成 `ProfileSignal` / `soul_engine.analyze_events()`；很多平台没有持续账号同步（只在 bootstrap / 手动 fetch / discovery producer）。
**改法**：统一 event → signal → ProfileUpdatePipeline；每个 source 定义是否持续学习；补端到端。
**验收**：XHS / 抖音 / YouTube 的一个真实行为事件能改变画像，并可在 `activity-feed` 中看到。

### O5 本地部署可复现性

**现状 / 证据**

- `pyproject.toml` requires-python >=3.11；本机 system Python 3.9 不满足。
- 没有 Docker、没有 `uv`；`.venv` ~400MB；DSH 内置 Python 对 `pydantic_core` 报 Team ID（硬化签名）→ 需要 `.venv/bin/python-signed`。
- `obc-bridge` 原版硬编码 `.venv/bin/python-signed`（本 kit 已改为多级 fallback + `OBC_PYTHON` / `OBC_ROOT`）。
- 重建 venv 后签名副本会丢，要手工重做。

**改法**

1. README 明确「Docker > uv > Python venv」三条路径与前置；
2. 提交一键 bootstrap 脚本（检测 Python 版本、建 venv、安装、签名 / 提示）；
3. 不依赖绝对路径；`OBC_PYTHON` 可 override；
4. CI 用 Linux minimal env 跑 quickstart smoke。

**验收**：全新机器上按 README 30 分钟内 `capabilities` + `doctor` 成功（无需读 5 份文档）。

### O6 未初始化错误不是结构化 JSON

**现状 / 证据（本次实测）**

- `obc-bridge capabilities` / `doctor` 返回 `{"ok":true,...}`。
- `obc-bridge get-profile`（未投 LLM key / 没 init）：
  ```
  LLM instance 'deepseek' (provider_type='deepseek') could not be constructed.
  Traceback (most recent call last): … File ".../bootstrap.py" …
  ```
  宿主拿到的是 stderr traceback 而不是 `{"ok":false,"error":…}`；不适合 Agent 自动决策。
- 其他未初始化/缺凭据同样可能抛出 LLM registry 构造异常。

**改法**

- CLI 的 main 层统一 try/except 业务异常 → 输出稳定 JSON：`{ok:false,error:{code:"not_initialized",message:"…",fix:"请先运行 openbiliclaw init"}}`；traceback 进日志文件 / `--debug`；
- 文档列出常见 error code；宿主只需要处理 code，不用解析 traceback。

**验收**：未完成 init 时 `get-profile` 的 stdout 是合法 JSON + 非 0 退出码；宿主能提示「请先 init」；debug 才显示 traceback。

---

## P1

### O7 上游已确认的其余 5 条债务（TD-004 – TD-008）

- **TD-004** `ProfileUpdatePipeline` 未成为真正的画像更新单入口；
- **TD-005** B 站 account sync 已有画像后只更新 preference、不完整维护 Soul；
- **TD-006** 聊天学习后台任务未接入统一任务注册 / 关闭治理；
- **TD-007** 聊天 insight 候选合并依赖精确字符串匹配；
- **TD-008** 旧 awareness / insight 公开入口仍保留固定窗口语义。

**改法**：照 `docs/technical-debt.md` 每条的「建议方向」；先给每一项写一个 end-to-end 回归，再实现。
**验收**：TD 文档的 Open 状态→Fix；回归测试在 CI 中。

### O8 文档过载：找不到入口

**现状 / 证据**

- `README.md` **92,517 bytes**（~92KB，中文）+ `README_EN.md` 97KB；
- `docs/` 有 **975** 个文件（~46MB）；
- 上游文档很强（architecture / modules / acceptance / tech debt），但首次接入者很容易淹没；本套件就是为了给一张「地图」。
- 新用户路径应该 5–10 分钟；当前需要读很多页面才能拼出全貌。

**改法**

1. 把 README 收敛为「1 页是什么 + 5 分钟部署 + 10 个链接」；长内容移到 docs；
2. 建 `docs/START_HERE.md`：角色×目标的最短路线（用户 / 开发者 / 宿主接入 / 平台适配）；
3. 在 GitHub 首页放「图示 5 步」；自动化链接检查避免死链；
4. 用搜索 / 目录标签让 content 可发现。

**验收**：新用户从 README 到第一次推荐 ≤10 分钟；「开始」页链接全部可用。

### O9 安全默认与明文数据

**现状 / 证据**

- `config.example.toml`: `[api].host = "0.0.0.0"`（默认）；注释说明局域网手机需访问；
- `[api.auth].enabled = false` 默认（可信本机免认证；远程需先设置密码）；
- 本地 `config.toml` 含 LLM API Key / B 站 Cookie（用户配置后）——普通文件明文、权限需 600；
- `.obcbackup` 文档明说 **plaintext**；它包含 SQLite 在线快照（包括历史、画像、可能收藏等）。
- 数据目录：data/runtime 本地；
- 网络：上游有很多 DNS/SSRF / TLS 防护（正面的），但**本地配置本身**是默认风险面。

**改法**

- 安装时若检测到 `host = 0.0.0.0` 且 `auth.enabled=false` → 警告 / 强制改 `127.0.0.1`（或生成 password）；
- 第一次使用密码时引导开启 auth；文档提示「远程必须 set-password」；
- Key/Cookie 可走 OS keychain（至少可选）而不是纯文本 TOML；
- `.obcbackup` 导出前强提示「明文，含个人历史」；可选加密（或至少用户可设 passphrase）；
- 删导览文档里的「0.0.0.0 默认」宣传。

**验收**：默认只监听 loopback（或远程必须 auth）；导出备份有警告 + 可选加密；README 安全一节明确。

### O10 多平台验收仍有「待验」

**现状**：至少 `docs/platform-source-acceptance.dynamic-web.md`、`.instagram.md` 里还含有「待验/未验证」条目；上游 README 的 14–16 平台不等于每个平台每条链路都验证过。
**改法**：每个 source 给一行「已验 / 待验 / 已知失败」的状态表（含真实账号 e2e 日期）；UI 里的开启开关在「待验」时标注「实验」；不要让 README 的 16 平台列表盖过验收事实。
**验收**：用户/宿主能知道一个 source 是否真的可用；issue 中不再拿「平台数」当质量指标。

### O11 Agent Bridge 只验证到 CLI，没有真实宿主登记

**现状 / 证据**

- 本地只做了：`capabilities` / `doctor` 通过，`skill_pack_exists:true`，26 skill。
- **本机没有 OpenClaw / Hermes / WorkBuddy**；没有真正让宿主发现 `SKILL.md`，没有跑过 host → tool → recommend → feedback 的完整回合。
- 上游有 workspace skill，但宿主安装 / 权限登记仍是「用户在宿主侧做」。

**改法**

- 做 3 个宿主的最小注册说明（OpenClaw / Hermes / WorkBuddy 各自入口）；
- 在 README 给出「接入验收清单」：`capabilities → get-profile → next-probe → recommend → submit-feedback → 检查画像变化`；
- 提供一个模拟宿主脚本（读取 skill、执行命令、解析 JSON）作为 CI e2e。

**验收**：在任一宿主里跑通上述一轮，并把日志留档；新增 `agent-bridge` 兼容性测试。

---

## P2

### O12 端到端验收清单 / 成本可见性

- 上游有很多单独模块测试 + 真实平台验收，但一个**新用户的整套 smoke**（安装→init→推荐→反馈→成本）没有单页 checklist。
- 配了 LLM 实例链、模块级覆盖、Jev、embedding：默认费用可能是许多人意外的；建议 `doctor` / 设置页显示「最近调用量 / 预计月费 / 当前使用哪个实例链」摘要，并允许一键 「只用本地 / 免费额度」。
- **验收**：新用户能看到「今天 LLM 调用几次、花了多少」；能一键降级到免费档 / 只本地。

### 其它小项（顺手可做）

- docs / 9 处以上中英不同步（README 中文与 EN 都是 90KB 级，维护成本高）；
- 平台 source 的代码注释很多；可自动从 TOML 生成「平台矩阵」；
- 对开发者：`ruff` / `mypy` 配置齐全（好），但 28 万行在 CI 的时间成本值得分组；
- 缺一键卸载 / 清数据向导（本地 400MB venv + data/ 可能残留数据）；
- `config.example.toml` 有 60KB 注释；建议分 profile 示例。

---

## 本仓库已做的本地改进

1. 通用 `scripts/obc-bridge`：不需 `uv`，按 `OBC_PYTHON` → `.venv/bin/python-signed` → `.venv/bin/python` → `$PYTHON` → `python3` 查找；支持 `OBC_ROOT`；总是 `cd` 到 repo 根。
2. `scripts/obc-status`：一次跑 `capabilities` + `doctor`。
3. 脱敏的接入说明（`docs/AGENT_BRIDGE.md` / `LOCAL_SETUP.md`）：去掉本地绝对路径、用户名与凭据引用。
4. 写了一份可分享的 架构拆解（`docs/ARCHITECTURE.md`）。
5. 把本地验证结果定格在文档里（2026-11-12 / v0.3.237）：26 skills，doctor 通过，尚未 init。

未改上游源码；上游仍以自己仓库为准。
