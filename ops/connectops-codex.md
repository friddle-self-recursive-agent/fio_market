# connectops-codex

Codex CLI 工具调用域 ConnectorOps（定义与实现同仓 [connectops-codex](https://github.com/friddle-self-recursive-agent/connectops-codex)）。

- **package**: github.com/friddle-self-recursive-agent/connectops-codex
- **version**: 0.1.0
- **origin**: official
- **license**: Apache-2.0
- **digest**: sha256(README.md + examples/default-scheme.yaml) = `4ff757c14595bafb68727f720e52c368ec237cafb038ea33e937a8232f966864`

## 功能

双 face：`ConnectOps`（codex-exec / codex-prompt 运行面）+ `AuthOps`（授权编排面）。

- **AuthOps 登录编排（auth_hook 自动弹出授权）**：`secret:codex/auth` secretRef 探活失败（`~/.codex/auth.json` 缺席/失效）→ 自动拉起 tmux session `codex-auth` 跑 `codex login`，同 session 拉起 gotty（开源 web 终端）监听本地端口（缺省 8765，随机 token），终端子页 URL 作为 `input-auth-terminal` 干预的 payload 推给页面/对话面，前端弹终端弹窗。真实登录由用户人工完成。
- **SSO 授权一次语义**：auth Hook 在 secretRef 探活通过后向全部依赖本 connectOps 的 ops（codex-exec / codex-prompt / …）提供同一凭据面——授权一次，全部 codex 系 ops 共享。
- **授权文件反向回存**：watcher 轮询 2s，auth.json 出现/变更 → `POST /v1/secrets`（`{"name":"codex:auth","value":"<auth.json 全文>"}`）→ 同目录 `.synced-secrets` 标记（last hash）防重放。env 可配：`CODEX_AUTH_SECRET_NAME` / `CORED_SECRETS_URL` / `CORED_TOKEN`。

## 安装依赖（依赖树，安装器按树一次性安装并逐项回执）

```
codex（cli, must）      → npm install -g @openai/codex
├── gotty（cli, optional）→ sorenisanerd/gotty linux amd64 release（插件自动拉取）
│     └── tmux（cli, optional）→ apt-get install -y tmux
auth: codex-auth（secretRef: secret:codex/auth, must）
connectOps: connectops-codex（must——codex 运行的授权面）
```

页面终端授权流：codex ops 调用 → 探活失败 → `input-auth-terminal`（payload=gottyUrl）→ 用户在终端弹窗人工 `codex login` → watcher 回存 secretstore → SSO 共享凭据面。

## entry 声明

- scheme：仓内 `examples/default-scheme.yaml`（requires 依赖树 + authHook: trigger=secretRef 探活失败 / action=terminal-auth / payload=gottyUrl / sso=true）
- 实现：`codex/`（Go，零第三方契约依赖）；入口 `cmd/codex-ops`（auth-status / auth-login）、`cmd/codex-auth-watch`（--once 单拍验收 / 常驻轮询）
