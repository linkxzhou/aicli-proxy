---
name: aicli-proxy
description: 在远程 Linux 服务器上安装或复用编码 CLI，通过独立且需要认证的 magpie 网关提供代理。支持 Codex、Claude Code、Antigravity CLI（agy）、Kimi Code CLI、通过 WorkBuddy 接入的 CodeBuddy Code、GitHub Copilot CLI、Qoder CLI 和 Factory Droid。适用于配置代理端口和上游授权、验证代理 API、查询订阅额度或 token 用量，或规划本地客户端接入。
---

# aicli-proxy：通过 magpie 代理远程服务器上的编码 CLI

> 本文是 [`SKILL.md`](SKILL.md) 的中文译本。快速上手和架构图见 [`README.md`](README.md)。Agent 加载的入口仍是 `SKILL.md`。

## 目标
在远程 Linux 服务器上安装或复用用户指定的编码 CLI。为每个工具运行一个独立的 [yetone/magpie](https://github.com/yetone/magpie) 网关实例，每个实例监听不同端口并要求访问 key。随后从服务器外部验证各个代理 API，交付每个工具的 `IP:port`、接口路径、访问 key、上游授权状态，以及本地客户端接入方案。

## 使用前的风险提醒
安装任何工具或开放任何端口之前，先向用户展示以下风险并取得确认。

- **公网暴露。** 如果网关监听在公网 IP 上，任何能访问端口且持有有效 key 的人都能发送请求。保持网关 key 认证开启，只开放需要的端口；条件允许时，用防火墙或安全组限制来源 IP。
- **额度消耗。** 使用 key 的请求会消耗服务器上已登录订阅的额度。获取 key 的人可能用完额度或触发限流。为每个客户端分配独立 key，将其限制在对应工具的模型范围内；可按需设置用量限制（`magpie gateway-key limit`），怀疑泄露时轮换 key（`magpie gateway-key rotate <id>`）。
- **凭据保密。** 不得泄露 SSH 私钥、订阅登录凭据（例如 `~/.codex/auth.json`）、网关 key 和授权码。不要把它们写进仓库、公开文档、聊天日志或他人可读的 shell 历史。明文 `http://` 流量未经加密，涉及敏感内容时优先使用 VPN、SSH 隧道或在网关前启用 HTTPS。
- **服务商条款和账号限制。** 只使用账号所有者本人的订阅，遵守各服务商条款。magpie 文档提醒，Google 可能会暂停被其他 Agent 调用的 Antigravity 账号。WorkBuddy 社区插件提醒，在 WorkBuddy 之外调用可能导致腾讯封禁账号，且已有封禁案例；开始 WorkBuddy 授权前必须明确接受此风险。
- **授权由账号所有者完成。** 必须由账号所有者在自己的浏览器中完成登录授权，不要索取账号密码。
- **仅操作获授权的服务器。** 只操作用户拥有或获准管理的服务器，不要尝试绕过 SSH 认证。
- **资源有限。** 约 1 GB 内存的服务器同时运行多个网关和 CLI 时，可能出现内存不足。
- **本地配置变更。** 将本地 CLI 指向代理会改动配置文件或环境变量，可能覆盖原有设置或登录。先备份，且只在用户授权后修改本地配置。

## 前置条件
1. **远程代理服务器**：用户拥有或获准管理的 Linux 服务器（推荐 Ubuntu/Debian）。服务器需要能访问所选服务商，并提供 SSH 登录方式。
2. **所选工具的上游凭据**：用于浏览器或设备授权的账号或订阅，或者 Kimi Code 的上游 API key。网关访问 key 不是上游凭据。具体授权方式见第 5 节。
3. 能通过私密渠道与账号所有者交换一次性授权信息。

开始前，向用户确认服务器地址、SSH 用户名（如已知）、私钥路径、要部署的工具、是否需要改用其他端口，以及能否在云安全组中放行这些端口。如果缺少服务器或账号信息，指出缺少什么，不要猜测。

## 1. 登录服务器
1. 使用用户提供的 SSH 私钥，先设置权限：
   ```bash
   chmod 600 <private-key-path>
   ssh-keygen -lf <private-key-path>      # show the fingerprint so the user can check the public key
   ```
2. 按用户给出的顺序尝试用户名；如未提供，先试用户常用账号，再试 `root`：
   ```bash
   ssh -i <private-key-path> -o IdentitiesOnly=yes -o BatchMode=yes -o ConnectTimeout=10 <user>@<server-ip> 'whoami; id'
   ```
3. 记录可登录的用户及其是否有 `sudo` 权限。如果服务器拒绝某个用户并提示换用另一用户，按提示操作。
4. 如果所有用户都返回 `Permission denied (publickey)`，停止并告知用户：这把私钥未获服务器授权。可以将对应公钥（`<private-key-path>.pub`）添加到服务器用户的 `~/.ssh/authorized_keys`，也可以改用其他登录方式。只提供公钥指纹，不要输出私钥。
5. 如果 22 端口不可达，检查地址、SSH 端口和安全组。

## 2. 检查服务器
```bash
cat /etc/os-release | head -3
uname -m
nproc
free -h
swapon --show
df -h /
command -v tmux curl ss systemctl
export PATH="$HOME/.local/bin:$HOME/.kimi-code/bin:$HOME/.npm-global/bin:$PATH"
for c in codex claude agy kimi codebuddy copilot qodercli droid magpie; do
  printf '%s: ' "$c"; command -v "$c" || echo "not installed"
done
ss -ltnp | grep -E ':(342[5-9]|343[0-4])[[:space:]]' || echo "nothing listening on 3425-3434"
systemctl --user list-units 'magpie*' --all 2>/dev/null
```
检查已安装工具的登录状态：
```bash
codex login status
claude auth status
ls -d ~/.gemini/antigravity-cli 2>/dev/null
```
- 已安装且登录的工具直接复用，不必重新安装或登录。
- 检查用户目录下已有的 magpie 配置（例如 `~/.config/magpie` 或独立实例目录），以免覆盖现有 key 或设置。
- 内存约 1 GB 的主机只部署所需实例，并监测可用内存和 swap。参考部署增加 2 GB swap 后运行了十个实例，但不能据此保证其他主机的容量。
- 用户同意增加 swap 后，先检查磁盘空间和已有 swap。在支持 swap 文件的文件系统中新建文件（不要覆盖已有文件），将权限设为 `600`，用 `mkswap` 初始化、`swapon` 启用。在设置开机启用前，先用 `swapon --show` 和 `free -h` 验证。Swap 有助于避免内存不足导致进程被杀，但不能替代物理内存。

## 3. 安装 CLI
仅用官方脚本安装用户需要且尚未安装的工具：

```bash
# Codex
curl -fsSL https://chatgpt.com/codex/install.sh | sh
# Claude Code
curl -fsSL https://claude.ai/install.sh | bash
# Antigravity CLI (Google, command: agy)
curl -fsSL https://antigravity.google/cli/install.sh | bash

export PATH="$HOME/.local/bin:$PATH"
codex --version; claude --version; agy --version
```
### 其他 CLI

以下是参考部署中的版本，不是必选版本。复用可用的安装，或遵循所选 CLI 的官方说明；使用 npm 安装前检查 Node.js 版本要求。

| CLI | 安装方式 | 命令（参考版本） |
|---|---|---|
| Kimi Code CLI | [Kimi Code 安装入口](https://code.kimi.com/) | `kimi`（2.10.1） |
| CodeBuddy Code | [CodeBuddy Code 安装指南](https://www.codebuddy.ai/) | `codebuddy`（2.191.3） |
| GitHub Copilot CLI | `npm install -g @github/copilot` | `copilot`（1.0.129） |
| Qoder CLI | [Qoder CLI 安装指南](https://qoder.com/cli) | `qodercli`（1.2.1） |
| Factory Droid | `curl -fsSL https://app.factory.ai/cli \| sh` | `droid`（1.37.0） |

用 `command -v <cli>` 和 `<cli> --version` 检查。必要时，将实际的 bin 目录添加到 shell、tmux 会话以及调用 CLI 的服务的 `PATH` 中。参考部署的 `kimi` 位于 `~/.kimi-code/bin`，其余四个位于 `~/.npm-global/bin`，安装器的默认路径可能不同。

## 4. 安装 magpie
服务器无桌面环境，按照 magpie 的说明安装终端版本：
```bash
curl -fsSL https://usemagpie.ai/install.sh | sh -s -- --tui
export PATH="$HOME/.local/bin:$PATH"
magpie --version
command -v tmux || sudo apt-get install -y tmux
```

## 5. 完成登录授权
无桌面服务器上的登录流程需要交互。在 tmux 中运行这些流程，SSH 断开后也能继续等待授权。将授权链接和验证码交给账号所有者，由本人完成授权。

### 5.1 Codex（设备码，授权后自动完成）
```bash
tmux new-session -d -s login-codex -x 200 -y 50 'codex login --device-auth'
sleep 5
tmux capture-pane -p -t login-codex
```
- 输出包含授权页面 `https://auth.openai.com/codex/device` 和一次性验证码。将两者交给账号所有者，由本人打开页面、输入验证码、登录 ChatGPT 并确认。
- 验证码约 15 分钟后过期。告知用户预计过期时间及其时区。
- 授权后登录自动完成，无需回填验证码。检查：
  ```bash
  codex login status
  ```
- 验证码过期或进程退出时，重新生成：
  ```bash
  tmux kill-session -t login-codex 2>/dev/null
  tmux new-session -d -s login-codex -x 200 -y 50 'codex login --device-auth'
  ```

### 5.2 Claude Code（需要回填授权码）
```bash
tmux new-session -d -s login-claude -x 250 -y 50 'claude auth login --claudeai'
sleep 5
tmux capture-pane -p -J -t login-claude
```
- 将输出中的授权链接发给账号所有者。授权后，浏览器会显示授权码，由账号所有者发回。
- 把授权码填入等待中的进程（`-l` 按原样发送，不会把特殊字符当成按键名）：
  ```bash
  tmux send-keys -t login-claude -l '<authorization-code>'
  tmux send-keys -t login-claude Enter
  sleep 5
  tmux capture-pane -p -J -t login-claude
  claude auth status
  ```

### 5.3 Antigravity CLI（需要回填 Google 授权码）
```bash
tmux new-session -d -s login-agy -x 250 -y 60 'agy'
sleep 5
tmux capture-pane -p -J -t login-agy
```
- 如果出现登录方式菜单，选择 “Continue with Google”。先看输出，再用方向键和回车选择；若它是默认项，可用 `tmux send-keys -t login-agy Enter`。
- 将 Google 授权链接交给账号所有者。授权后，浏览器会显示授权码，由本人发回。
- 在 `authorization code...` 提示处回填：
  ```bash
  tmux send-keys -t login-agy -l '<authorization-code>'
  tmux send-keys -t login-agy Enter
  sleep 5
  tmux capture-pane -p -J -t login-agy
  ```
- 登录成功后即可退出 `agy`（例如 `tmux send-keys -t login-agy C-c`）。

### 5.4 其他提供方及认证方式

配置 magpie 提供方或插件时，使用目标实例的 `XDG_CONFIG_HOME` 和 `XDG_CACHE_HOME`（见第 6 节）。安装或登录 CLI 不代表 magpie 能使用对应凭据。安装插件时，参照已安装 magpie 版本的说明。

| CLI | magpie 上游授权 |
|---|---|
| Kimi Code CLI | magpie 不复用 Kimi Code 订阅登录。用 `magpie provider add kimi-code "$KIMI_CODE_API_KEY"` 添加上游 API key，中国站用 `kimi-code-cn`。通过私密方式加载变量，不要把明文 key 写入命令历史。 |
| CodeBuddy Code | 使用社区插件 `@magpie-community/opencode-workbuddy-auth`，国际版为 `workbuddy-ai`，中国版为 `workbuddy`。在浏览器中登录 WorkBuddy，而非登录 CodeBuddy CLI。只有账号所有者明确接受封禁风险后才能开始授权。 |
| GitHub Copilot CLI | 发起 GitHub 设备授权，由账号所有者在浏览器中输入一次性设备码。 |
| Qoder CLI | 在登录进程仍在等待时，由账号所有者在浏览器中完成 Qoder 设备授权。 |
| Factory Droid | 由账号所有者完成 Factory 设备授权；设备码过期后重新生成。 |

### 5.5 授权注意事项
- 不要代替用户完成授权，也不要索取账号密码。有效的授权信息只能通过私密渠道分享，不能写入受版本控制的文件或共享日志。
- 可以先搭建网关，再完成上游授权或填写 API key。在这个阶段，带网关 key 访问 `/v1/models` 可能成功但返回空列表。
- 设置上游 key 或完成登录后，只重启对应的 magpie 服务（`systemctl --user restart <service-name>`），再按第 8 节验证上游。

## 6. 为每个工具运行独立的 magpie 端口
每个工具使用一个 magpie 实例。分别设置 `XDG_CONFIG_HOME` 和 `XDG_CACHE_HOME` 来隔离配置、key 和缓存。各实例监听不同端口，由 systemd 用户服务保持运行。

| 工具 | 端口 | 实例目录 | systemd 用户服务 | 允许的模型 |
|---|---|---|---|---|
| Codex | 3425 | `~/magpie-codex` | `magpie-codex.service` | `codex/*` |
| Claude Code | 3426 | `~/magpie-claude` | `magpie-claude.service` | `claude/*` |
| Antigravity CLI (agy) | 3427 | `~/magpie-antigravity` | `magpie-antigravity.service` | `antigravity/*` |
| 保留给已有实例 | 3428 | 保持现有目录 | 保持现有服务 | 保持现有规则 |
| Kimi Code CLI | 3429 | `~/magpie-kimi` | `magpie-kimi.service` | `kimi-code/*`（中国站用 `kimi-code-cn/*`） |
| CodeBuddy Code（WorkBuddy） | 3430 | `~/magpie-workbuddy` | `magpie-workbuddy.service` | `workbuddy-ai/*`（中国版用 `workbuddy/*`） |
| Antigravity CLI（agy） | 3431 | `~/magpie-gemini` | `magpie-gemini.service` | 以 `/v1/models` 为准 |
| GitHub Copilot CLI | 3432 | `~/magpie-copilot` | `magpie-copilot.service` | 以 `/v1/models` 为准 |
| Qoder CLI | 3433 | `~/magpie-qoder` | `magpie-qoder.service` | 以 `/v1/models` 为准 |
| Factory Droid | 3434 | `~/magpie-droid` | `magpie-droid.service` | 以 `/v1/models` 为准 |

添加六个新网关时，不改动 `3425–3428` 上的已有实例。`3427` 和 `3431` 均使用 Antigravity CLI（agy）名称，按端口和实例目录区分。如果默认端口被占用，改用空闲端口并在交付时说明。对于未列出模型规则的提供方，上游授权后先确认模型 ID，再限制客户端 key 的模型范围，最后交付 key。

### 6.1 编写服务文件
以 Claude Code 为例，配置其他工具时替换名称和端口：
```bash
mkdir -p ~/.config/systemd/user ~/magpie-claude/config ~/magpie-claude/cache
cat > ~/.config/systemd/user/magpie-claude.service <<EOF
[Unit]
Description=magpie gateway (claude) on port 3426
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
ExecStart=$HOME/.local/bin/magpie serve
Restart=on-failure
RestartSec=5
Environment="PATH=$HOME/.local/bin:/usr/local/bin:/usr/bin:/bin"
Environment="XDG_CONFIG_HOME=$HOME/magpie-claude/config"
Environment="XDG_CACHE_HOME=$HOME/magpie-claude/cache"
Environment="MAGPIE_ADDR=0.0.0.0:3426"

[Install]
WantedBy=default.target
EOF
```
将 `ExecStart` 中的程序路径设为 `command -v magpie` 返回的路径。

### 6.2 启用共享并创建访问 key
为每个实例配置时，使用该实例自己的 `XDG_CONFIG_HOME` 和 `XDG_CACHE_HOME`：
```bash
export XDG_CONFIG_HOME="$HOME/magpie-claude/config"
export XDG_CACHE_HOME="$HOME/magpie-claude/cache"

magpie lan on                                   # other machines can reach it; remote requests must carry a gateway key
magpie gateway-key add "claude-remote-client"   # prints the new key; keep it safe
magpie gateway-key list                         # show key IDs
magpie gateway-key models <key-id> 'claude/*'   # restrict this key to this tool's models
magpie gateway-key models <key-id>              # confirm the restriction
```
- 使用端口表中对应的模型规则。若提供方的模型前缀尚未确认，先不要交付 key，核对并应用模型限制后再交付。
- 将每个 key 保存到权限为 `600` 的文件中，例如 `~/magpie-claude/gateway-key`（用 `chmod 600` 设置），以便交付时读取。不要把 key 输出到公开日志。
- 配置完成后执行 `unset XDG_CONFIG_HOME XDG_CACHE_HOME`，避免影响后续命令。

### 6.3 启动并保持运行
```bash
systemctl --user daemon-reload
systemctl --user enable --now magpie-codex.service magpie-claude.service magpie-antigravity.service
sudo loginctl enable-linger "$USER"     # services keep running after logout and after reboot
loginctl show-user "$USER" -p Linger
systemctl --user status magpie-claude.service --no-pager
```
只启用已部署的服务。更改配置后，用 `systemctl --user restart <service-name>` 重启对应服务。

## 7. 开放端口
- 服务器防火墙（如果已启用 ufw）：
  ```bash
  sudo ufw status
  sudo ufw allow 3425/tcp
  sudo ufw allow 3426/tcp
  sudo ufw allow 3427/tcp
  ```
- 云安全组：在云控制台放行对应的 TCP 端口。如果无法操作，请让用户放行。

## 8. 测试代理 API 的联通性
配置完成后，从远程服务器外部（运行此 Skill 的机器，而非远程服务器本身）测试每个已部署的代理 API。

先在服务器上检查监听端口：
```bash
ss -ltnp | grep -E ':(342[5-9]|343[0-4])[[:space:]]'
```
如果直接对外开放网关，确认它监听在配置的地址和端口上。

从外部对每个端口执行以下检查：
```bash
# 1. Without a key: expect 401
curl -s -o /dev/null -w '%{http_code}\n' http://<server-ip>:<port>/v1/models

# 2. With the port's key: expect 200; after login the list shows that tool's models
curl -s -w '\n%{http_code}\n' -H "Authorization: Bearer <key-for-this-port>" http://<server-ip>:<port>/v1/models

# 3. After login: a minimal generation request should return a model reply
curl -s http://<server-ip>:<port>/v1/chat/completions \
  -H "Authorization: Bearer <key-for-this-port>" -H "Content-Type: application/json" \
  -d '{"model":"<a model from the model list>","messages":[{"role":"user","content":"Reply with OK"}]}'

# 4. With this port's key, request another tool's model (for example codex/... on the Claude port): expect 403
```
- 返回 `200` 但模型列表为空，可能是上游 API key 尚未配置，或账号尚未登录。配置上游凭据并重启服务后复测。不要只凭状态码认定上游生成已经验证。
- 参考部署中，`3429–3434` 的六个端口不带网关 key 均返回 `401`，带对应 key 均返回 `200`。当时上游凭据尚未配置完成，因此只验证了网关联通和认证，未验证实际生成。
- 记录各项检查结果（状态码和模型名称），用于交付。
- 端口已在服务器监听但外部不可达时，检查安全组和防火墙。返回 `403` 时，检查实例是否启用了 LAN 共享以及 key 的模型限制是否正确。
- 不要只在服务器本机通过 `127.0.0.1` 验证网关认证：magpie 默认不要求从本机回环地址发出的请求携带 key。

## 9. 交付
按第 6 节列出每个已部署的端口，一端口一行。填写实际结果并注明各工具的授权状态，不要假定上游可用：

| 工具 | 地址 | 网关 key（私下分享） | 上游状态 | 验证结果 |
|---|---|---|---|---|
| `<tool>` | `http://<server-ip>:<port>` | `<key for this port>` | 已就绪 / 等待浏览器授权 / 等待上游 API key | `/v1/models` 不带和携带 key 的结果；如已测试，记录模型列表和生成结果 |

一并提供：
- OpenAI 格式接口：`/v1/chat/completions`、`/v1/responses`（基础 URL 为 `http://<server-ip>:<port>/v1`）。
- Anthropic 格式接口：`/v1/messages`。
- Gemini 格式接口：`/v1beta`（Antigravity CLI 使用）。
- 模型列表：`/v1/models`。
- 在 `Authorization: Bearer <key>` 或 `x-api-key` 请求头中传递网关 key。
- 尚未完成的授权：私下提供授权链接、一次性验证码和过期时间；若需要回填授权码，请账号所有者发回。
- 再次提醒用户：网关 key 可消耗订阅额度，Google 可能暂停通过其他 Agent 调用的 Antigravity 账号。

## 10. 在用户的本机配置代理
验证代理 API 后，为用户需要的 CLI 提供本地接入方案。也可以询问用户，是否授权你在本机配置 Codex、Claude Code 或 Antigravity CLI 接入代理。

### 10.1 修改本地配置前先征求同意
例如，可以明确询问：

> 代理 API 已可用。你可以按下面的方案自行配置，也可以让我操作。是否授权我修改本机 Codex、Claude Code 或 Antigravity CLI 的配置来接入代理？如果同意，请告诉我需要修改哪些 CLI。

- 未经用户明确授权，不要修改本地配置；只修改用户点名的 CLI。
- 如果无法在用户的本机上运行命令，提供配置方案，由用户自行应用。

### 10.2 修改前备份
```bash
ts=$(date +%Y%m%d-%H%M%S)
mkdir -p ~/aicli-proxy-backup-$ts
for f in ~/.codex/config.toml ~/.claude/settings.json ~/.gemini/antigravity-cli/settings.json ~/.zshrc ~/.bashrc; do
  [ -e "$f" ] && cp -p "$f" ~/aicli-proxy-backup-$ts/ && echo "backed up $f"
done
chmod -R go-rwx ~/aicli-proxy-backup-$ts
```
记录已有的 `model_provider`、`ANTHROPIC_BASE_URL`、`ANTHROPIC_AUTH_TOKEN`、`GEMINI_API_KEY`、`GOOGLE_GEMINI_BASE_URL` 或 `modelProvider` 设置，因为代理配置会覆盖它们。

不要把 key 放进可能被提交的文件：优先使用环境变量；若必须保存到文件，将权限设为 `600`。不要把 key 放进项目内的 `.claude/settings.json`。

### 10.3 本地 Codex
Codex 从 `~/.codex/config.toml`（或 `$CODEX_HOME/config.toml`）读取自定义提供方。添加指向 Codex 代理端口的提供方。为避免覆盖默认设置，将其放入 `~/.codex/aicli-proxy.config.toml`，再用 `codex --profile aicli-proxy` 启动：

```toml
# ~/.codex/aicli-proxy.config.toml
model_provider = "aicli-proxy"
model = "<a codex/... model from the Codex port's /v1/models>"

[model_providers.aicli-proxy]
name = "aicli-proxy"
base_url = "http://<server-ip>:3425/v1"
env_key = "AICLI_PROXY_CODEX_KEY"
wire_api = "responses"
```

```bash
export AICLI_PROXY_CODEX_KEY='<key for the Codex port>'
codex --profile aicli-proxy
```

如果希望默认使用代理，将相同设置写入 `~/.codex/config.toml`。magpie 的跨机器 Codex 示例还设置了 `model_catalog_url = "http://<server-ip>:3425/v1/codex/models"` 和 `supports_websockets = false`；如果希望 Codex 的模型选择器列出代理模型，可添加这两项。

验证：运行 `codex exec --profile aicli-proxy "Reply with OK"` 并确认收到回复。  
回滚：删除 `~/.codex/aicli-proxy.config.toml` 或从备份恢复 `~/.codex/config.toml`，再执行 `unset AICLI_PROXY_CODEX_KEY`。

### 10.4 本地 Claude Code
设置 `ANTHROPIC_BASE_URL` 和网关凭据后，Claude Code 会走网关。使用 `ANTHROPIC_AUTH_TOKEN`，它会通过 `Authorization: Bearer` 发送。基础 URL 使用不带 `/v1` 的根地址。

仅用于当前终端会话：
```bash
export ANTHROPIC_BASE_URL='http://<server-ip>:3426'
export ANTHROPIC_AUTH_TOKEN='<key for the Claude Code port>'
claude
```

如需持久化，将变量合并到 `~/.claude/settings.json` 的 `env` 块中，不要覆盖整个文件：
```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://<server-ip>:3426",
    "ANTHROPIC_AUTH_TOKEN": "<key for the Claude Code port>"
  }
}
```

网关凭据生效时，Claude Code 会使用它，而非本机保存的 claude.ai 登录。模型名可以使用端口 `/v1/models` 返回的 `claude/...` ID，也可以用 Claude Code 默认发送的不带前缀的 Claude 模型名。

验证：
```bash
curl -sS -w '\n%{http_code}\n' -X POST "$ANTHROPIC_BASE_URL/v1/messages" \
  -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" -H "anthropic-version: 2023-06-01" -H "content-type: application/json" \
  -d '{"model":"<a claude/... model>","max_tokens":16,"messages":[{"role":"user","content":"Reply with OK"}]}'
```
然后启动 `claude` 并发送一条消息，通过 `/status` 检查 `Anthropic base URL` 是否显示代理地址。

回滚：执行 `unset ANTHROPIC_BASE_URL ANTHROPIC_AUTH_TOKEN`，删除 `env` 块中的两项配置或从备份恢复 `~/.claude/settings.json`，再重启 `claude`。

### 10.5 本地 Antigravity CLI
根据官方文档，Antigravity CLI 可以使用 Gemini API key 和自定义的 Gemini 兼容接口：
1. 在 `~/.gemini/antigravity-cli/settings.json` 中设置 `"modelProvider": "gemini"`，保留文件中的其他字段。
2. 通过环境变量设置 key 和接口地址。基础 URL 使用 Antigravity 端口的根地址，不加路径：
   ```bash
   export GEMINI_API_KEY='<key for the Antigravity port>'
   export GOOGLE_GEMINI_BASE_URL='http://<server-ip>:3427'
   agy --model '<an antigravity/... model from the port's model list>'
   ```
注意：
- 未设置 `modelProvider: "gemini"` 时，单设 `GEMINI_API_KEY` 不会生效。反过来，设置了 `modelProvider` 为 `gemini` 而没有 `GEMINI_API_KEY`，`agy` 也无法启动。
- `modelProvider` 为 `gemini` 时，`agy` 会使用 key，不使用本地 Google 登录。magpie 文档提醒，在设置中选择自定义模型可能导致 `agy` 因模型名为空而失败，建议使用 `--model` 指定。
- 优先临时设置这些变量，不要写入 shell 的启动配置。

验证：在 `agy` 中发送提示词，确认收到回复。  
回滚：删除 `~/.gemini/antigravity-cli/settings.json` 中的 `modelProvider`（或恢复备份），执行 `unset GEMINI_API_KEY GOOGLE_GEMINI_BASE_URL`，然后重启 `agy` 以恢复 Google 登录。

### 10.6 其他网关与配置报告
新增的六个网关可先用兼容的 API 客户端接入，使用所选端口的网关 key。查询 `/v1/models` 并使用该实例返回的模型 ID。在承诺原生 CLI 可使用自定义接口之前，先查看本地 CLI 的文档；服务器已安装该 CLI 不等于本地 CLI 的接入已验证。

告知用户改动了（或需要改动）哪些本地文件和环境变量、备份位置、各客户端的验证方法与回滚方式。

## 11. 查询订阅额度和用量
在服务器上、目标实例的环境中运行以下命令。它们只读，不需要网关 key：
```bash
export PATH="$HOME/.local/bin:$PATH"
export XDG_CONFIG_HOME="$HOME/magpie-claude/config" XDG_CACHE_HOME="$HOME/magpie-claude/cache"
claude auth status                      # login, plan tier, expiry (Claude Code)
magpie quota refresh claude --json      # live remaining quota per window and reset time
magpie usage today                      # tokens, calls and estimated cost per model, account and gateway key
magpie usage 7d
```
- 使用 `magpie providers` 中的提供方名称（例如 `claude`、`codex`）。每个窗口会报告 `used` 和 `remaining` 百分比及 `resetsAt`。`holds` 条目表示网关自身在该窗口内承担的用量。
- 订阅显示的是额度窗口，不是货币余额（例如 Claude Pro 的 5 小时和 7 天窗口）。余额适用于 API key 类提供方。
- `magpie usage` 中的费用按标价估算，不等于账单。
- 对于只限制某一提供方模型的客户端网关 key，网关的 `/v1/magpie/quotas` 接口返回了 `403`。请通过 SSH 查询额度，不要从外部查询。
- 邮箱只告知账号所有者。不要输出网关 key，命令输出中需遮盖。

## 故障排查
| 现象 | 处理方式 |
|---|---|
| SSH 返回 `Permission denied (publickey)` | 检查私钥权限是否为 `600`、用户名是否正确。仍失败说明该 key 未获授权，询问用户能否添加对应公钥或改用其他登录方式，不要尝试绕过认证。 |
| 找不到 `codex`、`claude`、`agy` 或 `magpie` | 检查 `~/.local/bin` 是否在 `PATH` 中；按需重新运行对应的官方安装脚本。 |
| Codex 一次性验证码过期 | 结束旧的 tmux 会话，重新运行 `codex login --device-auth` 获取新验证码。 |
| Claude / Antigravity 授权码被拒绝 | 用 `tmux capture-pane` 检查进程是否仍在等待；链接过期时重新发起登录，请用户再次授权。 |
| 外部无法访问端口 | 用 `ss -ltnp` 检查是否监听 `0.0.0.0`，并检查服务器防火墙及云安全组。 |
| 外部请求返回 `401` | 不带 key 时属正常；如果带了 key，检查 key 是否属于对应端口的实例，是否被禁用。 |
| 外部请求返回 `403` | 实例可能未启用共享，或 key 无权使用请求的模型。在对应实例配置下执行 `magpie lan on` 并重启，或用 `magpie gateway-key models <key-id>` 检查允许的模型。 |
| 模型列表为空 | 检查上游是否已登录或配置 API key，以及 magpie 服务是否已在配置后重启。 |
| 本地 CLI 配置后返回 `401` 或 `403` | 检查基础 URL 和端口是否正确、key 是否匹配端口、模型名是否在该 key 的允许范围内。 |
| 内存不足，进程被杀 | 用 `free -h` 和 `journalctl --user -u <service-name>` 检查；考虑增加 swap、升级内存或仅部署所需工具。 |
| 重启或退出登录后服务消失 | 检查 `systemctl --user enable` 和 `loginctl enable-linger` 是否生效。 |
