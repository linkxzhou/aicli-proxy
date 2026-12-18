---
name: aicli-proxy
description: 在海外代理服务器上安装 Codex、Claude Code、Antigravity CLI 和 magpie，把各工具的订阅分别通过不同端口（默认 Codex 3425、Claude Code 3426、Antigravity 3427）的 magpie 网关代理出来，生成授权链接，并把带访问 key 的 IP 和端口交付给使用者，让其他机器或客户端可以直接调用这些 CLI 的订阅。当用户要求把远程服务器上的 Codex、Claude Code、Antigravity 等编程 CLI 代理出来、开放 IP+端口、生成授权链接，或想通过 skill 直接代理到其他 Codex、Claude Code 时使用。
---

# aicli-proxy：通过 magpie 代理远程服务器上的 Codex、Claude Code 和 Antigravity CLI

## 目标
在一台海外 Linux 服务器上安装或复用 Codex、Claude Code、Antigravity CLI，用 [yetone/magpie](https://github.com/yetone/magpie) 为每个工具启动一个独立的网关实例，各自监听不同端口并要求访问 key。最终交付每个工具的 `IP:端口`、接口路径、访问 key，以及仍需账号所有者完成的授权链接。

## 前置资源
海外代理服务器 + Claude Code 或者 Codex，Antigravity 的号。

具体来说需要：
1. **海外代理服务器**：一台位于海外、用户拥有或已获授权管理的 Linux 服务器（建议 Ubuntu/Debian），能访问 OpenAI、Anthropic、Google 的服务；提供公网 IP 和 SSH 登录方式（SSH 私钥或用户指定的账号）。
2. **Claude Code 或者 Codex 的号**：至少一个 Claude（claude.ai 订阅）或 ChatGPT（Codex）账号，用来登录对应 CLI。只提供其中一个时，只部署对应的工具和端口。
3. **Antigravity 的号**：一个 Google 账号，用来登录 Antigravity CLI（`agy`）。用户不需要 Antigravity 时可以跳过。
4. 能与账号所有者沟通：授权必须由账号所有者本人在浏览器中完成，授权码需要由所有者发回。

开始前向用户确认：服务器地址、SSH 用户名（如已知）、私钥路径、要部署哪些工具、端口是否需要调整、云服务商安全组是否可以放行端口。缺少服务器或账号时，先说明缺什么，不要猜测。

## 安全要求（全程遵守）
- 只在用户拥有或已获授权管理的服务器上操作。登录被拒绝时不要尝试绕过认证。
- 对外开放的端口必须保持访问认证：远程请求必须带 gateway key。不要为了方便关闭认证。
- 不要把 SSH 私钥、订阅登录凭据（如 `~/.codex/auth.json`）、gateway key 写入 skill、仓库、公开文档或提交记录。key 只通过用户指定的私密渠道交付。
- 不要把授权码、带 state/challenge 的 OAuth 链接记录到仓库或日志文件中长期保存。
- magpie 文档提醒：Google 可能会暂停被其他 agent 调用的 Antigravity 账号，建议使用即使被封也能接受的账号，并在交付时告知用户。
- 遵守各服务商的使用条款，只使用账号本人的订阅。

## 1. 登录服务器
1. 使用用户提供的 SSH 私钥，先设置权限：
   ```bash
   chmod 600 <私钥路径>
   ssh-keygen -lf <私钥路径>      # 查看指纹，便于用户核对公钥
   ```
2. 按顺序尝试用户给出的用户名；未给出时先试用户常用账号，再试 `root`：
   ```bash
   ssh -i <私钥路径> -o IdentitiesOnly=yes -o BatchMode=yes -o ConnectTimeout=10 <用户>@<服务器IP> 'whoami; id'
   ```
3. 记录哪个用户可以登录、是否有 sudo。服务器拒绝某个用户并提示改用另一个用户时，按提示换用户。
4. 所有用户都返回 `Permission denied (publickey)` 时，停止并告诉用户：这把私钥未被该服务器授权，可以把对应公钥（`<私钥路径>.pub`）加入服务器上某个用户的 `~/.ssh/authorized_keys`，或提供其他登录方式。给出公钥指纹即可，不要输出私钥内容。
5. 22 端口不通时，检查地址、端口和安全组。

## 2. 检查服务器环境
```bash
cat /etc/os-release | head -3
uname -m
nproc
free -h
df -h /
command -v tmux curl ss systemctl
export PATH="$HOME/.local/bin:$PATH"
for c in codex claude agy magpie; do printf '%s: ' "$c"; command -v "$c" || echo "未安装"; done
ss -ltnp | grep -E ':342[5-9]' || echo "3425-3429 无监听"
systemctl --user list-units 'magpie*' --all 2>/dev/null
```
同时检查登录状态（已安装的工具）：
```bash
codex login status
claude auth status
ls -d ~/.gemini/antigravity-cli 2>/dev/null
```
- 已安装且已登录的工具直接复用，不要重复安装或重新登录。
- 在用户主目录下查找已有的 magpie 配置（如 `~/.config/magpie` 或独立实例目录），避免覆盖已有 key 和设置。
- 内存约 1 GB 或更少时，提醒用户多个网关和 CLI 同时运行可能内存紧张；确认是否有 swap。

## 3. 安装 CLI
只安装用户需要且尚未安装的工具，使用官方安装脚本：

```bash
# Codex
curl -fsSL https://chatgpt.com/codex/install.sh | sh
# Claude Code
curl -fsSL https://claude.ai/install.sh | bash
# Antigravity CLI（Google 官方，命令为 agy）
curl -fsSL https://antigravity.google/cli/install.sh | bash

export PATH="$HOME/.local/bin:$PATH"
codex --version; claude --version; agy --version
```
安装后命令找不到时，检查 `~/.local/bin` 是否在 PATH 中，并把它写入 `~/.bashrc` 或服务文件的 `Environment=PATH=...`。如果安装脚本的用法有变化，以该工具的官方说明为准。

## 4. 安装 magpie
按 magpie 官方说明安装终端版（服务器没有桌面）：
```bash
curl -fsSL https://usemagpie.ai/install.sh | sh -s -- --tui
export PATH="$HOME/.local/bin:$PATH"
magpie --version
command -v tmux || sudo apt-get install -y tmux
```

## 5. 完成登录授权
无桌面服务器上的登录是交互式的，把登录进程放进 tmux，断开 SSH 后仍能等待授权。授权链接和代码交给账号所有者，由本人完成授权。

### 5.1 Codex（设备码方式，自动完成）
```bash
tmux new-session -d -s login-codex -x 200 -y 50 'codex login --device-auth'
sleep 5
tmux capture-pane -p -t login-codex
```
- 输出授权页面 `https://auth.openai.com/codex/device` 和一次性代码。把两者交给账号所有者，让其打开页面、输入代码、登录 ChatGPT 并确认授权。
- 代码约 15 分钟后过期。告知用户大致过期时间（注明时区）。
- 授权完成后登录自动完成，不需要回填代码。检查：
  ```bash
  codex login status
  ```
- 代码过期或进程已退出时，重新生成：
  ```bash
  tmux kill-session -t login-codex 2>/dev/null
  tmux new-session -d -s login-codex -x 200 -y 50 'codex login --device-auth'
  ```

### 5.2 Claude Code（授权后把代码发回）
```bash
tmux new-session -d -s login-claude -x 250 -y 50 'claude auth login --claudeai'
sleep 5
tmux capture-pane -p -J -t login-claude
```
- 把输出的授权链接交给账号所有者。授权后浏览器显示授权码，由所有者把授权码发回。
- 把授权码填入等待中的进程（`-l` 按字面发送，避免特殊字符被当成按键名）：
  ```bash
  tmux send-keys -t login-claude -l '<授权码>'
  tmux send-keys -t login-claude Enter
  sleep 5
  tmux capture-pane -p -J -t login-claude
  claude auth status
  ```

### 5.3 Antigravity CLI（Google 授权后把授权码发回）
```bash
tmux new-session -d -s login-agy -x 250 -y 60 'agy'
sleep 5
tmux capture-pane -p -J -t login-agy
```
- 如果出现登录方式选择，选择 “Continue with Google”（用方向键和 Enter，例如 `tmux send-keys -t login-agy Enter` 选择默认项，先看输出确认）。
- 把显示的 Google 授权链接交给账号所有者。授权后浏览器显示授权码，由所有者把授权码发回。
- 填回 `authorization code...` 输入处：
  ```bash
  tmux send-keys -t login-agy -l '<授权码>'
  tmux send-keys -t login-agy Enter
  sleep 5
  tmux capture-pane -p -J -t login-agy
  ```
- 登录成功后可以退出 `agy`（如 `tmux send-keys -t login-agy C-c`）。

### 5.4 授权注意事项
- 不要替用户完成授权，也不要索要账号密码。
- 用户尚未授权时，可以先完成第 6、7 步的网关配置和端口开放；此时模型列表为空是正常的。
- 用户告知已授权后，再检查登录状态，并按第 8 步验证调用。
- 登录完成后，重启对应的 magpie 服务，让网关重新读取登录状态：`systemctl --user restart <服务名>`。

## 6. 为每个工具启动独立的 magpie 端口
每个工具使用一个独立的 magpie 实例：用不同的 `XDG_CONFIG_HOME` 和 `XDG_CACHE_HOME` 隔离配置、key 和缓存，用不同端口对外提供服务，并用 systemd 用户服务常驻。

| 工具 | 端口 | 实例目录 | systemd 用户服务 | 允许的模型 |
|---|---|---|---|---|
| Codex | 3425 | `~/magpie-codex` | `magpie-codex.service` | `codex/*` |
| Claude Code | 3426 | `~/magpie-claude` | `magpie-claude.service` | `claude/*` |
| Antigravity CLI | 3427 | `~/magpie-antigravity` | `magpie-antigravity.service` | `antigravity/*` |

如果服务器上已有默认 magpie（`~/.config/magpie`，监听 3425），先确认它的用途，再决定复用还是改用独立目录，不要直接覆盖。端口被占用时换用空闲端口并在交付中说明。

### 6.1 写服务文件
以 Claude Code 为例，其他工具替换名称和端口：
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
`ExecStart` 中的 magpie 路径以 `command -v magpie` 的结果为准。

### 6.2 开启局域网共享并创建访问 key
对每个实例，在相同的 `XDG_CONFIG_HOME`/`XDG_CACHE_HOME` 下执行配置命令：
```bash
export XDG_CONFIG_HOME="$HOME/magpie-claude/config"
export XDG_CACHE_HOME="$HOME/magpie-claude/cache"

magpie lan on                                   # 允许其他机器访问，远程请求必须带 gateway key
magpie gateway-key add "claude-remote-client"   # 输出新 key，妥善保存
magpie gateway-key list                         # 查看 key 的 ID
magpie gateway-key models <key的ID> 'claude/*'  # 限制该 key 只能使用本工具的模型
magpie gateway-key models <key的ID>             # 确认限制已生效
```
- Codex 实例用 `'codex/*'`，Antigravity 实例用 `'antigravity/*'`。
- 把 key 保存到权限为 `600` 的文件，例如 `~/magpie-claude/gateway-key`（`chmod 600`），便于交付时读取；不要打印到公开日志。
- 配置完成后 `unset XDG_CONFIG_HOME XDG_CACHE_HOME`，避免影响后续命令。

### 6.3 启动并保持运行
```bash
systemctl --user daemon-reload
systemctl --user enable --now magpie-codex.service magpie-claude.service magpie-antigravity.service
sudo loginctl enable-linger "$USER"     # 用户退出登录或重启后服务仍运行
loginctl show-user "$USER" -p Linger
systemctl --user status magpie-claude.service --no-pager
```
只启用实际部署的服务。修改配置后用 `systemctl --user restart <服务名>` 重启。

## 7. 开放端口
- 服务器本机防火墙（如启用了 ufw）：
  ```bash
  sudo ufw status
  sudo ufw allow 3425/tcp
  sudo ufw allow 3426/tcp
  sudo ufw allow 3427/tcp
  ```
- 云服务商安全组：需要在云控制台放行对应 TCP 端口。无法操作时，请用户放行。

## 8. 验证
服务器上检查监听：
```bash
ss -ltnp | grep -E ':342[5-9]'
```
应看到每个端口监听在 `0.0.0.0`。

从服务器外部（执行 skill 的本机）检查每个端口：
```bash
# 不带 key：应返回 401
curl -s -o /dev/null -w '%{http_code}\n' http://<服务器IP>:<端口>/v1/models
# 带对应 key：应返回 200
curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer <该端口的key>" http://<服务器IP>:<端口>/v1/models
# 查看模型列表
curl -s -H "Authorization: Bearer <该端口的key>" http://<服务器IP>:<端口>/v1/models
```
- 工具尚未登录时，带 key 返回 200 但模型列表为空是正常的；登录并重启服务后再检查。
- 登录完成后，发送最小请求确认能得到回复：
  ```bash
  curl -s http://<服务器IP>:<端口>/v1/chat/completions \
    -H "Authorization: Bearer <该端口的key>" -H "Content-Type: application/json" \
    -d '{"model":"<模型列表中的一个模型>","messages":[{"role":"user","content":"Reply with OK"}]}'
  ```
  再用该端口的 key 请求其他工具的模型（如在 Claude 端口请求 `codex/...`），确认被拒绝，说明 key 的模型限制生效。
- 外部连不上但服务器上已监听时，检查安全组和防火墙；从外部看到 403 时，检查是否执行了 `magpie lan on`。
- 不要只在服务器本机用 `127.0.0.1` 测试认证：magpie 对来自本机回环地址的请求默认不强制要求 key。

## 9. 交付
用下表向用户报告，并说明每个工具的授权状态：

| 工具 | 地址 | 访问 key | 登录状态 |
|---|---|---|---|
| Codex | `http://<服务器IP>:3425` | `<Codex 端口的 key>` | 已登录 / 等待授权 |
| Claude Code | `http://<服务器IP>:3426` | `<Claude 端口的 key>` | 已登录 / 等待授权 |
| Antigravity CLI | `http://<服务器IP>:3427` | `<Antigravity 端口的 key>` | 已登录 / 等待授权 |

同时给出：
- OpenAI 格式接口：`/v1/chat/completions`、`/v1/responses`（基础地址 `http://<服务器IP>:<端口>/v1`）
- Anthropic 格式接口：`/v1/messages`
- 模型列表：`/v1/models`
- key 放在 `Authorization: Bearer <key>` 或 `x-api-key` 请求头中
- 尚未完成的授权：授权链接、一次性代码及过期时间；需要用户发回的授权码请其直接回复
- 风险提示：Antigravity 账号可能被 Google 暂停；内存较小的服务器在高并发时可能不足

## 故障排查
| 现象 | 处理 |
|---|---|
| SSH 返回 `Permission denied (publickey)` | 确认私钥权限为 600、用户名正确；仍失败则说明该私钥未被授权，请用户添加公钥或提供其他登录方式，不要尝试其他绕过方式 |
| 找不到 `codex`、`claude`、`agy`、`magpie` | 检查 `~/.local/bin` 是否在 PATH；重新运行对应官方安装脚本 |
| Codex 一次性代码过期 | 结束旧的 tmux 会话，重新运行 `codex login --device-auth` 生成新代码 |
| Claude / Antigravity 授权码无效 | 用 `tmux capture-pane` 查看是否仍在等待输入；链接过期时重新启动登录流程，让用户重新授权 |
| 外部无法访问端口 | 检查 `ss -ltnp` 是否监听 `0.0.0.0`、服务器防火墙和云安全组 |
| 外部请求返回 401 | 不带 key 时正常；带 key 仍 401 时检查 key 是否属于该端口的实例、是否被禁用 |
| 外部请求返回 403 | 该实例未开启共享，执行对应实例目录下的 `magpie lan on` 并重启服务 |
| 模型列表为空 | 对应 CLI 尚未登录，或登录后未重启 magpie 服务 |
| 内存不足、进程被杀 | 查看 `free -h` 和 `journalctl --user -u <服务名>`；建议增加 swap 或升级配置，或只部署需要的工具 |
| 重启或退出登录后服务消失 | 确认 `systemctl --user enable` 和 `loginctl enable-linger` 已生效 |
