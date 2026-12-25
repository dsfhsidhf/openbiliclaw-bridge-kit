# Agent Bridge 接入指南（本地版 · v0.3.237）

> 这不是官方文档。官方：`docs/openclaw-quickstart.md` / `docs/agent-integration.md`（上游仓库）。
> 本文是「本地已经跑到什么程度」「host 怎么接」的实操记录，去掉了个人路径。

## 1. 它是什么

- 协议：**`agent-bridge/v2`**；**host-neutral**（兼容入口名：openclaw / hermes / workbuddy）。
- 入口：`python -m openbiliclaw.integrations.openclaw.cli <command>` → 输出稳定 JSON。
- 上游 workspace skill：`skills/openbiliclaw-adapter/SKILL.md`（宿主发现）。
- **26 个 skill** 是 capability manifest 的注册表（`skill.py` 单一注册），不是 26 个独立 HTTP API。宿主应先 `capabilities` 协商再调用。

## 2. 能力（实测 0.3.237）

```json
{
  "protocol_version": "agent-bridge/v2",
  "adapter_version": "0.3.237",
  "host_names": ["openclaw", "hermes", "workbuddy"],
  "skill_names": ["… 26 个 …"]
}
```

| 类别 | skill 名称（不含 openbiliclaw_ 前缀） |
|---|---|
| 能力 / 状态 | `get_capabilities`、`get_runtime_status`、`get_activity_feed`、`get_platform_availability` |
| 画像 / 探针 | `get_profile`、`get_profile_edit_state`、`edit_profile`、`next_probe`、`respond_interest_probe`、`next_avoidance_probe`、`respond_avoidance_probe` |
| 推荐 | `recommend`、`reshuffle`、`append_recommendations`、`restore_recommendations`、`present_recommendations` |
| 反馈 | `submit_feedback`、`get_delight`、`respond_delight` |
| 聊天 | `chat`、`get_chat_history` |
| 账号 / 保存 | `sync_account`、`save_local`、`remove_saved`、`list_saved`、`sync_saved` |

> `present_recommendations` 表示「宿主确实给用户看到哪些」；不是工具返回后自动确认。`sync_saved` 会写外部账号，需显式授权。

## 3. 装 launcher（本套件的脚本）

```sh
# 把两个脚本复制到上游仓库的 scripts/（通常就放在这里）
cp scripts/obc-bridge scripts/obc-status <OpenBiliClaw>/scripts/
chmod +x <OpenBiliClaw>/scripts/obc-bridge <OpenBiliClaw>/scripts/obc-status
```

`obc-bridge` 会依次找 Python：`OBC_PYTHON` → `<repo>/.venv/bin/python-signed` → `<repo>/.venv/bin/python` → `$PYTHON` → `python3`。随后切到 repo 根目录并 exec 上游 CLI。

也可以在别处运行：`OBC_ROOT=/path/to/OpenBiliClaw ./scripts/obc-bridge capabilities`。

## 4. 接入顺序（宿主侧）

```sh
./scripts/obc-bridge capabilities        # 1. 协商 + 缓存 skill_names
./scripts/obc-bridge get-profile         # 2. 读画像摘要
./scripts/obc-bridge next-probe          # 3. 看有没有待确认兴趣
./scripts/obc-bridge recommend --limit 3 # 4. 取推荐（快路径）
./scripts/obc-bridge submit-feedback --request-id "<stable-id>" ... # 5. 回写
./scripts/obc-bridge doctor              # 排障时才用
```

为什么是快路径？`recommend --refresh-if-needed` 可能触发发现/评估/LLM 花销；默认应是读取当下库存。具体 flag 名以当前版本 `--help` / 上游 skill 描述为准。

**宿主发现需要两件事**

1. 能看到 `skills/openbiliclaw-adapter/SKILL.md`（放在 workspace 可见即可）；
2. 能执行它要求的命令（`obc-bridge` 或 `uv run python -m …`）。

## 5. 首次初始化（只能由用户本人做）

1. **LLM Provider + API Key**（上游推荐 DeepSeek 官方；也支持其他 OpenAI-compatible、Gemini、Claude、Ollama 等）。
2. **B 站登录态**（推荐装上游的浏览器扩展自动同步；或在交互终端贴 Cookie）。
3. 可选：小红书 / 抖音 / YouTube 等来源（需同一浏览器扩展 + 登录）。

```sh
cd <OpenBiliClaw>
.venv/bin/openbiliclaw init
# 或脚本化（按上游 quickstart）：
# .venv/bin/python scripts/agent_bootstrap.py --provider deepseek --llm-api-key "…" --bilibili-cookie "…" --no-xhs --no-douyin --no-youtube
```

> **Key / Cookie 永远不要发聊天、不要提交仓库。** `config.toml` 可能含凭据，保持 600。

### 本地快照的真实状态

- `capabilities` ✅ → `agent-bridge/v2`、26 skills；
- `doctor` ✅ → `skill_pack_exists: true`；
- `get-profile` ❌ → `LLM instance 'deepseek' (provider_type='deepseek') could not be constructed.`
- 原因：**还没投 LLM Key / B 站 Cookie，未初始化**。这不是 Bridge 坏了；初始化后再验证。
- 本机未安装 OpenClaw 等宿主：只做了「skill 包 + CLI」侧，宿主登记是下一步。详见 OPTIMIZATIONS O11。

## 6. 排障

| 现象 | 含义 / 处理 |
|---|---|
| `LLM instance could not be constructed` | 还没 `init`，或 Key 无效；先完成初始化，不要去改 bridge |
| `skill_pack_exists: false` | 当前工作目录不对（不是 repo 根）；`obc-bridge` 会 `cd` 到 root，手动跑时注意 |
| `pydantic_core` 加载失败 / Team ID mismatch | 宿主 Python 硬化；见 `LOCAL_SETUP.md`，换独立 venv / 用 `OBC_PYTHON` 指对 |
| `No module named openbiliclaw` | `.venv` 没 `pip install -e .`，或用了错 Python；`OBC_PYTHON=.venv/bin/python` 试 |
| `get-profile` 在没 init 时直接 traceback | 已知的 UX 问题，见 OPTIMIZATIONS O6；宿主应把它当 `ok:false` 处理并提示先 `init` |

## 7. 安全

- 默认 `[api].host = "0.0.0.0"`，同时支持 IPv4 / IPv6（手机可扫码访问）；`[api.auth].enabled` 默认 false（仅可信本机免登录）。**如果开局域网 / 远程，先在设置页启用访问密码 / device pairing。**
- `config.toml` 含 LLM Key / B 站 Cookie 等：**不要上传、不要截图、不要发聊天**。
- `sync-saved --allow-state-changing` 会写入你的外部账号：**只有用户明确同意才跑**。
- 不在公共网络暴露 8420；短期调试用 127.0.0.1 + SSH 隧道。

## 8. 与上游权威文档的关系

- 上游 quickstart（部署 + 初始化的全部细节）：<https://github.com/whiteguo233/OpenBiliClaw/blob/main/docs/openclaw-quickstart.md>
- 上游 agent integration（协议/边界/测试）：<https://github.com/whiteguo233/OpenBiliClaw/blob/main/docs/agent-integration.md>
- 本文如果和上游不一致：以上游当前文档为准。
