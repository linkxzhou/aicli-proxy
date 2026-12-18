# aicli-proxy

一个可复用的 Agent Skill：在海外代理服务器上安装 Codex、Claude Code、Antigravity CLI 和 [magpie](https://github.com/yetone/magpie)，把各工具的订阅分别通过不同端口的 magpie 网关代理出来，并提供可调用的 IP、端口和访问 key。这样其他机器或客户端就可以通过这个 skill 直接代理到远程的 Codex、Claude Code 和 Antigravity。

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
- 从外部验证端口：不带 key 返回 401，带 key 返回 200，登录后发送最小请求确认可用。
- 交付每个工具的 IP、端口、接口路径、访问 key 和授权状态。

## 安装 Skill

把本仓库克隆到 Agent 的 skills 目录，目录名保持为 `aicli-proxy`：

```bash
git clone https://github.com/linkxzhou/aicli-proxy.git ~/.claude/skills/aicli-proxy
```

其他 Agent 请放到其对应的 skills 目录。仓库根目录的 `SKILL.md` 就是 skill 本身。

## 使用方式

安装后，直接用自然语言让 Agent 执行，例如：

> 用 SSH 登录这台海外服务器，安装 Codex、Claude Code 和 Antigravity CLI，通过 magpie 分别用不同端口代理出来，并给出 IP+端口和授权链接。

需要提供服务器地址、SSH 私钥或登录方式，以及要部署的工具。

## 流程概览

1. **登录服务器**：设置私钥权限为 `600`，确认可用的 SSH 用户名。
2. **检查环境**：查看系统版本、内存、磁盘，以及 `codex`、`claude`、`agy`、`magpie` 是否已安装和登录。
3. **安装 CLI**：
   - Codex：`curl -fsSL https://chatgpt.com/codex/install.sh | sh`
   - Claude Code：`curl -fsSL https://claude.ai/install.sh | bash`
   - Antigravity CLI：`curl -fsSL https://antigravity.google/cli/install.sh | bash`
4. **安装 magpie**：`curl -fsSL https://usemagpie.ai/install.sh | sh -s -- --tui`
5. **登录授权**：在 tmux 中运行登录命令，把授权链接交给账号所有者：
   - Codex：`codex login --device-auth`，在授权页面输入一次性代码（约 15 分钟有效），授权后自动完成。
   - Claude Code：`claude auth login --claudeai`，授权后把浏览器显示的授权码发回，由 Agent 填入。
   - Antigravity CLI：运行 `agy` 并选择 “Continue with Google”，授权后把浏览器显示的授权码发回，由 Agent 填入。
6. **配置网关**：每个工具一个 magpie 实例，用 `XDG_CONFIG_HOME`、`XDG_CACHE_HOME` 隔离，设置 `MAGPIE_ADDR=0.0.0.0:<端口>`，执行 `magpie lan on`、`magpie gateway-key add` 和 `magpie gateway-key models <key的ID> '<工具>/*'`，并用 systemd 用户服务和 linger 保持运行。
7. **开放端口**：放行服务器防火墙和云服务商安全组中的对应端口。
8. **验证**：检查监听，从外部测试不带 key 和带 key 的请求，登录后发送最小请求。
9. **交付**：给出每个工具的地址、端口、接口路径、访问 key 和授权状态。

## 默认端口

| 工具 | 端口 | 允许的模型 |
|---|---|---|
| Codex | 3425 | `codex/*` |
| Claude Code | 3426 | `claude/*` |
| Antigravity CLI | 3427 | `antigravity/*` |

接口路径：

- OpenAI 格式：`/v1/chat/completions`、`/v1/responses`
- Anthropic 格式：`/v1/messages`
- 模型列表：`/v1/models`
- 访问 key 放在 `Authorization: Bearer <key>` 或 `x-api-key` 请求头中。

## 安全说明

- 只在你拥有或已获授权管理的服务器上使用。
- 对外开放的端口必须保持访问认证，不要关闭 gateway key 校验。
- 不要把 SSH 私钥、订阅登录凭据、gateway key 或授权码提交到仓库或公开文档。
- magpie 文档提醒，Google 可能会暂停被其他 agent 调用的 Antigravity 账号，建议使用即使被封也能接受的账号。
- 请遵守各服务商的使用条款，只使用账号本人的订阅。
- 内存约 1 GB 的服务器同时运行多个网关和 CLI 时可能比较紧张。

## 相关项目

- magpie：https://github.com/yetone/magpie
