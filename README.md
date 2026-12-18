# aicli-proxy

一个可复用的 Agent Skill：在海外代理服务器上安装 Codex、Claude Code、Antigravity CLI 和 [magpie](https://github.com/yetone/magpie)，把各工具的订阅分别通过不同端口的 magpie 网关代理出来，并提供可调用的 IP、端口和访问 key。配置完成后，skill 会从外部联通测试代理 API，并给出把本地 Codex、Claude Code 或 Antigravity CLI 配置到该代理的方案，或者询问用户是否授权由 Agent 完成本地配置。这样其他机器或客户端就可以通过这个 skill 直接代理到远程的 Codex、Claude Code 和 Antigravity。

> 语言说明：`SKILL.md` 为英文版本，本 `README.md` 为中文版本。

## 使用前的风险提醒

使用前请先阅读并确认以下风险：

- **公网暴露**：网关监听在公网 IP 上。任何能访问端口并持有有效 key 的人都可以发送请求。请保持 gateway key 认证开启，只开放需要的端口，条件允许时在防火墙或安全组中限制来源 IP。
- **订阅额度被消耗**：使用 key 发出的每个请求都由服务器上已登录的订阅提供服务。拿到 key 的人可以耗尽该订阅的额度或触发限流。建议为每个客户端单独创建 key，把 key 限制为只能使用对应工具的模型，必要时设置用量限制，key 可能泄露时及时轮换。
- **密钥和凭据泄露**：SSH 私钥、订阅登录凭据、gateway key 和授权码不能泄露，不要写入仓库、公开文档或他人可见的日志。通过 `http://` 明文传输的内容不会被加密；内容敏感时，建议使用 VPN、SSH 隧道或在网关前加 HTTPS。
- **服务商条款和账号限制**：只使用账号本人的订阅，并遵守各服务商的条款。magpie 文档提醒，Google 可能会暂停被其他 agent 调用的 Antigravity 账号，建议使用即使被封也能接受的账号。
- **授权须由账号所有者完成**：登录授权必须由账号所有者本人在浏览器中完成，不要向任何人提供账号密码。
- **只使用有权管理的服务器**：只在你拥有或已获授权管理的服务器上操作。
- **资源有限**：内存约 1 GB 的服务器同时运行多个网关和 CLI 时可能比较紧张。
- **本地配置可能被覆盖**：把本地 Codex、Claude Code 或 Antigravity CLI 指向代理会修改本地配置文件或环境变量，可能覆盖原有的本地设置或登录。修改前请先备份，并且只在你授权后才由 Agent 修改本地配置。

## 前置资源

**海外代理服务器 + Claude Code 或者 Codex，Antigravity 的号。**

- **海外代理服务器**：一台位于海外、你拥有或已获授权管理的 Linux 服务器，能访问 OpenAI、Anthropic、Google 的服务，并提供 SSH 登录方式（例如 SSH 私钥）。
- **Claude Code 或者 Codex 的号**：至少一个 Claude（claude.ai 订阅）或 ChatGPT（Codex）账号。只提供其中一个时，只部署对应的工具。
- **Antigravity 的号**：一个用于登录 Antigravity CLI（`agy`）的 Google 账号。不需要 Antigravity 时可以跳过。
- 账号所有者本人需要在浏览器中完成登录授权。

## 功能

- 通过 SSH 登录服务器，检查系统、资源、已安装的工具和登录状态。
- 使用官方安装脚本安装 Codex、Claude Code、Antigravity CLI 和 magpie（终端版）。
- 在 tmux 中启动无桌面登录流程，生成授权链接和一次性代码，并把用户发回的授权码填入等待中的登录进程。
- 为每个工具运行一个独立的 magpie 实例，使用独立的配置目录和 systemd 用户服务，分别监听不同端口。
- 为每个端口创建访问 key，并把每个 key 限制为只能使用对应工具的模型。
- 从外部联通测试代理 API：不带 key 返回 401，带 key 访问 `/v1/models` 返回 200 并列出模型，登录后发送最小请求确认可用。
- 交付每个工具的 IP、端口、接口路径、访问 key 和授权状态。
- 给出本地 Codex、Claude Code、Antigravity CLI 接入代理的配置方案，包括配置示例、备份、验证和回滚方法；经用户授权后，也可以由 Agent 完成本地配置。

## 安装 Skill

把本仓库克隆到 Agent 的 skills 目录，目录名保持为 `aicli-proxy`：

```bash
git clone https://github.com/linkxzhou/aicli-proxy.git ~/.claude/skills/aicli-proxy
```

其他 Agent 请放到其对应的 skills 目录。仓库根目录的 `SKILL.md` 就是 skill 本身。

## 使用方式

安装后，直接用自然语言让 Agent 执行，例如：

> 用 SSH 登录这台海外服务器，安装 Codex、Claude Code 和 Antigravity CLI，通过 magpie 分别用不同端口代理出来，并给出 IP+端口和授权链接。

需要提供服务器地址、SSH 私钥或登录方式，以及要部署的工具。执行前请先确认上面的风险提醒。

## 流程概览

1. **风险确认**：向用户展示使用前的风险提醒，并确认用户同意继续。
2. **登录服务器**：设置私钥权限为 `600`，确认可用的 SSH 用户名。
3. **检查环境**：查看系统版本、内存、磁盘，以及 `codex`、`claude`、`agy`、`magpie` 是否已安装和登录。
4. **安装 CLI**：
   - Codex：`curl -fsSL https://chatgpt.com/codex/install.sh | sh`
   - Claude Code：`curl -fsSL https://claude.ai/install.sh | bash`
   - Antigravity CLI：`curl -fsSL https://antigravity.google/cli/install.sh | bash`
5. **安装 magpie**：`curl -fsSL https://usemagpie.ai/install.sh | sh -s -- --tui`
6. **登录授权**：在 tmux 中运行登录命令，把授权链接交给账号所有者：
   - Codex：`codex login --device-auth`，在授权页面输入一次性代码（约 15 分钟有效），授权后自动完成。
   - Claude Code：`claude auth login --claudeai`，授权后把浏览器显示的授权码发回，由 Agent 填入。
   - Antigravity CLI：运行 `agy` 并选择 “Continue with Google”，授权后把浏览器显示的授权码发回，由 Agent 填入。
7. **配置网关**：每个工具一个 magpie 实例，用 `XDG_CONFIG_HOME`、`XDG_CACHE_HOME` 隔离，设置 `MAGPIE_ADDR=0.0.0.0:<端口>`，执行 `magpie lan on`、`magpie gateway-key add` 和 `magpie gateway-key models <key的ID> '<工具>/*'`，并用 systemd 用户服务和 linger 保持运行。
8. **开放端口**：放行服务器防火墙和云服务商安全组中的对应端口。
9. **联通代理 API**：全部配置完成后，从服务器外部测试每个代理 API：不带 key 返回 401，带 key 访问 `/v1/models` 返回 200 并列出模型，登录后最小生成请求能得到回复，用该 key 请求其他工具的模型会被拒绝。
10. **交付**：给出每个工具的地址、端口、接口路径、访问 key、授权状态和联通测试结果。
11. **配置到本地**：给出把本地 Codex、Claude Code 或 Antigravity CLI 配置到代理的方案，或者询问用户是否授权 Agent 修改本地配置。未经授权不会修改本地配置；修改前先备份，修改后验证，并说明如何回滚。

## 本地配置方案

以下示例中的 `<服务器IP>`、端口和 `<key>` 请替换为交付的实际值。

| 本地工具 | 配置方式 |
|---|---|
| Codex | 在 `~/.codex/aicli-proxy.config.toml`（配置 profile）中添加自定义 provider：`base_url = "http://<服务器IP>:3425/v1"`、`env_key = "AICLI_PROXY_CODEX_KEY"`、`wire_api = "responses"`，设置 `model_provider` 指向该 provider，然后用 `codex --profile aicli-proxy` 启动。key 放在环境变量 `AICLI_PROXY_CODEX_KEY` 中。 |
| Claude Code | 设置 `ANTHROPIC_BASE_URL=http://<服务器IP>:3426` 和 `ANTHROPIC_AUTH_TOKEN=<Claude Code 端口的 key>`，可以只在当前终端导出，也可以写入 `~/.claude/settings.json` 的 `env` 块。用 `/status` 查看 `Anthropic base URL` 确认生效。 |
| Antigravity CLI | 在 `~/.gemini/antigravity-cli/settings.json` 中设置 `"modelProvider": "gemini"`，并设置环境变量 `GEMINI_API_KEY=<Antigravity 端口的 key>` 和 `GOOGLE_GEMINI_BASE_URL=http://<服务器IP>:3427`，建议用 `agy --model <模型>` 指定模型。此时 `agy` 使用 key，而不使用本机的 Google 登录。 |

回滚：恢复备份的配置文件，或删除新增的配置项，并取消相应的环境变量。详细步骤见 `SKILL.md` 第 10 节。

## 默认端口

| 工具 | 端口 | 允许的模型 |
|---|---|---|
| Codex | 3425 | `codex/*` |
| Claude Code | 3426 | `claude/*` |
| Antigravity CLI | 3427 | `antigravity/*` |

接口路径：

- OpenAI 格式：`/v1/chat/completions`、`/v1/responses`
- Anthropic 格式：`/v1/messages`
- Gemini 格式：`/v1beta`（Antigravity CLI 使用）
- 模型列表：`/v1/models`
- 访问 key 放在 `Authorization: Bearer <key>` 或 `x-api-key` 请求头中。

## 安全说明

- 只在你拥有或已获授权管理的服务器上使用。
- 对外开放的端口必须保持访问认证，不要关闭 gateway key 校验。
- 不要把 SSH 私钥、订阅登录凭据、gateway key 或授权码提交到仓库或公开文档。
- magpie 文档提醒，Google 可能会暂停被其他 agent 调用的 Antigravity 账号，建议使用即使被封也能接受的账号。
- 请遵守各服务商的使用条款，只使用账号本人的订阅。
- 内存约 1 GB 的服务器同时运行多个网关和 CLI 时可能比较紧张。
- 修改本地 CLI 配置前先备份，未经授权不要让 Agent 修改本地配置。

## 相关项目

- magpie：https://github.com/yetone/magpie
