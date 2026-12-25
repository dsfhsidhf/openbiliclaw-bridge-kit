# macOS 本地部署笔记（Python venv 路线）

> 环境：macOS / 没有 Docker / 没有 `uv`（2026-11-12，本地 `0.3.237` 快照）。
> 仅供复现参考；官方最推荐 **Docker** 或 **uv**，见上游 `docs/openclaw-quickstart.md`。

## 1. 最短路线

```sh
git clone https://github.com/whiteguo233/OpenBiliClaw.git
cd OpenBiliClaw
# 需要 Python 3.11+；本机用的是独立 Python 3.12
python3.12 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/pip install -e .
.venv/bin/openbiliclaw --help
```

然后把本套件的 `scripts/obc-bridge` / `scripts/obc-status` 放到 `<OpenBiliClaw>/scripts/`。

## 2. 本机遇到的两个坑

### 2.1 DSH 自带 Python 的硬化签名

本机自带的 DSH Python 对 pip 安装的 `pydantic_core` 原生扩展加载会报 **Team ID mismatch**；系统 Python（3.9）又被 Xcode 许可拦。当时采用的办法是：用一个可用的独立 Python 3.12 venv，并在 `.venv/bin/python-signed` 放了一个**重签名**的解释器副本（`com.apple.security.cs.disable-library-validation`）。

- 这是**本机 workaround**，不是通用要求；
- `obc-bridge` 自动先找 `.venv/bin/python-signed`，找不到会回退 `.venv/bin/python`；
- **重装 venv 后签名副本会丢，需要重做**；或者用 `OBC_PYTHON=.venv/bin/python ./scripts/obc-bridge capabilities`；
- 若你看到 `pydantic_core` / Team ID 报错，说明 `OBC_PYTHON` 指到了不合格的 Python。
- 更好的路线：上游的 `uv` / Docker / 官方安装包；不要在 DSH 的解释器里硬装。

### 2.2 没装 `uv`

上游文档用 `uv run python -m openbiliclaw.integrations.openclaw.cli …`。本机没有 uv，改用：

```sh
./scripts/obc-bridge <command>
# 等价于
.venv/bin/python -m openbiliclaw.integrations.openclaw.cli <command>
```

`obc-bridge` 会自己 `cd` 到 repo 根目录（上游 CLI 需要 cwd 为 repo 根来读 `config.toml`）。

## 3. 实测状态（0.3.237）

| 检查 | 结果 |
|---|---|
| venv + `pip install -e .` | ✅ 完成 |
| `python` | 3.12.x 独立环境（numpy 等依赖齐全） |
| `obc-bridge capabilities` | ✅ `agent-bridge/v2`，26 skills，hosts = openclaw / hermes / workbuddy |
| `obc-bridge doctor` | ✅ `skill_pack_exists: true`、`skill_count: 26` |
| `obc-bridge get-profile` | ❌ `LLM instance 'deepseek' … could not be constructed`（未投 Key / 未 init，属预期） |
| 浏览器扩展 / B 站 Cookie | 未配；待用户自备 |
| OpenClaw 等宿主 | 本机未安装；只做了 skill 包 + CLI 侧，未在宿主内登记 |

## 4. 初始化前的检查

- `config.toml` 是否来自 `config.example.toml`？不要提交；权限 600。
- 如果没有 `config.toml`，从 `config.example.toml` 复制一份再 `openbiliclaw init`。
- 确认 `api.port=8420` 没被占用；如需局域网 / 手机访问，先设 `api.auth`（默认绑 0.0.0.0 但本地免认证）。
- 生成前先开浏览器扩展并登录 B 站，否则 `init` 会让你贴 Cookie。

## 5. 更新 / 版本对照

- 本地：`0.3.237`（`pyproject.toml`，2026-11-12）；
- 上游（2026-12-25 查）：最新 release `openbiliclaw-v0.3.242`（2026-12-20），main 更活跃。
- 本地目录**没有 `.git`** → 无法看 diff / 无法 rebase。建议：

```sh
git clone https://github.com/whiteguo233/OpenBiliClaw.git
cd OpenBiliClaw
git checkout main   # 或 pin 你要的 tag / commit
```

更新后重装 `pip install -e .`。如果 `.venv` 需要重建，记得重新处理 Python 签名。

## 6. 安全提醒

- `config.toml`：可能含 API key / Cookie / 账号配置，**不要上传任何仓库**。
- `data/` / `runtime/`：本地历史、画像、库存、数据库；不要提交；`.obcbackup` 是**明文**。
- 默认监听 `0.0.0.0:8420` 且 `api.auth.enabled=false`（只对可信本机免登录）；**远程 / 局域网使用前先启用密码 / 设备配对**，或改 `127.0.0.1`。
- 仅用 `--allow-state-changing` 且你确认要写外部账号时才跑 `sync-saved`。
