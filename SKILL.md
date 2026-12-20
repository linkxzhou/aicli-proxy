---
name: aicli-proxy
description: Install or reuse coding CLIs on a remote Linux server and expose them through separate authenticated magpie gateways. Supports Codex, Claude Code, Antigravity CLI (agy), Kimi Code CLI, CodeBuddy Code via WorkBuddy, GitHub Copilot CLI, Qoder CLI, and Factory Droid. Use this skill to set up proxy ports and provider authorization, verify proxy APIs, check subscription quota or token usage, or plan local client configuration.
---

# aicli-proxy: proxy coding CLIs on a remote server through magpie

> [中文译本](SKILL-CN.md) · [快速上手与架构图](README.md)

## Goal
On a remote Linux server, install or reuse the requested coding CLIs and run one separate [yetone/magpie](https://github.com/yetone/magpie) gateway instance per tool, each on its own port and requiring an access key. Then verify each proxy API from outside the server and deliver each tool's `IP:port`, endpoint paths, access key, upstream authorization status, and a plan for configuring the user's local clients to use the proxy.

## Risk warning: read before use
Show this warning to the user and get their confirmation before installing anything or opening any port.

- **Public exposure.** The gateways listen on a public IP. Anyone who can reach the port and has a valid key can send requests. Keep gateway-key authentication enabled, open only the ports you need, and restrict source IPs in the firewall or security group when possible.
- **Quota consumption.** Every request made with a key is served by the logged-in subscription on the server. Anyone who obtains a key can use up that subscription's quota or trigger its rate limits. Give each client its own key, restrict each key to its tool's models, consider usage limits (`magpie gateway-key limit`), and rotate a key (`magpie gateway-key rotate <id>`) if it may have leaked.
- **Secrets.** SSH private keys, subscription login credentials (for example `~/.codex/auth.json`), gateway keys and authorization codes must not leak. Do not put them in repositories, public documents, chat logs or shell history that others can read. Traffic over plain `http://` is not encrypted; prefer a VPN, an SSH tunnel or HTTPS in front of the gateway when the content is sensitive.
- **Provider terms and account restrictions.** Use only the account owner's own subscriptions and follow each provider's terms. magpie's documentation warns that Google may suspend Antigravity accounts used from another agent. The community WorkBuddy plugin warns that Tencent may suspend accounts used outside WorkBuddy and reports past suspensions; get explicit acceptance before starting WorkBuddy authorization.
- **Authorization by the account owner.** Login authorization must be completed by the account owner in their own browser. Never ask for account passwords.
- **Authorized servers only.** Operate only on servers the user owns or is authorized to manage. Do not try to bypass SSH authentication.
- **Limited resources.** A server with about 1 GB of memory may run short when several gateways and CLIs run at the same time.
- **Local configuration changes.** Pointing a local CLI at the proxy changes local configuration files or environment variables and can override existing local settings or logins. Back up existing configuration first, and change local configuration only with the user's authorization.

## Prerequisites
1. **Remote proxy server**: a Linux server (Ubuntu/Debian recommended) that the user owns or is authorized to manage, can reach the selected providers, and has an SSH login method.
2. **Upstream credentials for the selected tools**: the appropriate account or subscription for browser/device authorization, or an upstream API key for Kimi Code. A gateway access key is not an upstream credential. See section 5 for the authorization paths.
3. A private way to communicate with the account owner for any one-time authorization details.

Before starting, confirm with the user: the server address, the SSH username (if known), the private key path, which tools to deploy, whether the ports need to change, and whether the cloud security group can be opened for those ports. If the server or accounts are missing, say what is missing; do not guess.

## 1. Log in to the server
1. Use the SSH private key provided by the user, and set its permissions first:
   ```bash
   chmod 600 <private-key-path>
   ssh-keygen -lf <private-key-path>      # show the fingerprint so the user can check the public key
   ```
2. Try the usernames given by the user in order; if none is given, try the user's usual account first, then `root`:
   ```bash
   ssh -i <private-key-path> -o IdentitiesOnly=yes -o BatchMode=yes -o ConnectTimeout=10 <user>@<server-ip> 'whoami; id'
   ```
3. Record which user can log in and whether that user has sudo. If the server rejects one user and tells you to use another, follow the hint.
4. If every user gets `Permission denied (publickey)`, stop and tell the user: this private key is not authorized on that server. The matching public key (`<private-key-path>.pub`) can be added to `~/.ssh/authorized_keys` of a user on the server, or another login method can be provided. Give the public key fingerprint only; never print the private key.
5. If port 22 is unreachable, check the address, the port and the security group.

## 2. Inspect the server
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
Also check login state for installed tools:
```bash
codex login status
claude auth status
ls -d ~/.gemini/antigravity-cli 2>/dev/null
```
- Reuse tools that are already installed and logged in; do not reinstall or log in again.
- Look for existing magpie configuration under the user's home (for example `~/.config/magpie` or separate instance directories) so existing keys and settings are not overwritten.
- On hosts with about 1 GB RAM, deploy only the requested instances and monitor available memory and swap. In the reference deployment, adding 2 GB of swap allowed ten instances to run; this is not a sizing guarantee.
- If the user approves adding swap, check disk space and existing swap first. On a filesystem that supports swap files, create a new file (never overwrite an existing file), set mode `600`, initialize it with `mkswap`, and enable it with `swapon`. Verify with `swapon --show` and `free -h` before configuring persistence. Swap can help avoid out-of-memory kills but does not replace RAM.

## 3. Install the CLIs
Install only the tools the user needs that are not installed yet, using the official install scripts:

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
### Additional CLIs

The versions below are from the reference deployment, not requirements. Reuse a working installation or follow the official instructions for the selected CLI; check Node.js requirements for npm installs.

| CLI | Installation | Command (reference version) |
|---|---|---|
| Kimi Code CLI | [Kimi Code installer](https://code.kimi.com/) | `kimi` (2.10.1) |
| CodeBuddy Code | [CodeBuddy Code installation guide](https://www.codebuddy.ai/) | `codebuddy` (2.191.3) |
| GitHub Copilot CLI | `npm install -g @github/copilot` | `copilot` (1.0.129) |
| Qoder CLI | [Qoder CLI installation guide](https://qoder.com/cli) | `qodercli` (1.2.1) |
| Factory Droid | `curl -fsSL https://app.factory.ai/cli \| sh` | `droid` (1.37.0) |

Check `command -v <cli>` and `<cli> --version`. If needed, add the actual bin directory to the shell, tmux session and any service that invokes the CLI. The reference deployment used `~/.kimi-code/bin` for `kimi` and `~/.npm-global/bin` for the other four; installer defaults may differ.

## 4. Install magpie
Install the terminal build as described by magpie (the server has no desktop):
```bash
curl -fsSL https://usemagpie.ai/install.sh | sh -s -- --tui
export PATH="$HOME/.local/bin:$PATH"
magpie --version
command -v tmux || sudo apt-get install -y tmux
```

## 5. Complete login authorization
On a headless server the login flows are interactive. Run them inside tmux so they keep waiting for authorization after SSH disconnects. Give the authorization links and codes to the account owner, who completes the authorization.

### 5.1 Codex (device code, completes automatically)
```bash
tmux new-session -d -s login-codex -x 200 -y 50 'codex login --device-auth'
sleep 5
tmux capture-pane -p -t login-codex
```
- The output shows the authorization page `https://auth.openai.com/codex/device` and a one-time code. Give both to the account owner, who opens the page, enters the code, logs in to ChatGPT and confirms.
- The code expires after about 15 minutes. Tell the user the approximate expiry time and its time zone.
- After authorization the login completes automatically; no code needs to be pasted back. Check:
  ```bash
  codex login status
  ```
- If the code expired or the process exited, generate a new one:
  ```bash
  tmux kill-session -t login-codex 2>/dev/null
  tmux new-session -d -s login-codex -x 200 -y 50 'codex login --device-auth'
  ```

### 5.2 Claude Code (authorization code sent back)
```bash
tmux new-session -d -s login-claude -x 250 -y 50 'claude auth login --claudeai'
sleep 5
tmux capture-pane -p -J -t login-claude
```
- Give the authorization link from the output to the account owner. After authorizing, the browser shows a code, which the owner sends back.
- Paste the code into the waiting process (`-l` sends it literally so special characters are not treated as key names):
  ```bash
  tmux send-keys -t login-claude -l '<authorization-code>'
  tmux send-keys -t login-claude Enter
  sleep 5
  tmux capture-pane -p -J -t login-claude
  claude auth status
  ```

### 5.3 Antigravity CLI (Google authorization code sent back)
```bash
tmux new-session -d -s login-agy -x 250 -y 60 'agy'
sleep 5
tmux capture-pane -p -J -t login-agy
```
- If a login method menu appears, choose "Continue with Google" (arrow keys and Enter, for example `tmux send-keys -t login-agy Enter` for the default item; look at the output first).
- Give the Google authorization link to the account owner. After authorizing, the browser shows an authorization code, which the owner sends back.
- Paste it into the `authorization code...` prompt:
  ```bash
  tmux send-keys -t login-agy -l '<authorization-code>'
  tmux send-keys -t login-agy Enter
  sleep 5
  tmux capture-pane -p -J -t login-agy
  ```
- After a successful login, `agy` can be exited (for example `tmux send-keys -t login-agy C-c`).

### 5.4 Additional providers and authentication

Use the selected instance's `XDG_CONFIG_HOME` and `XDG_CACHE_HOME` (see section 6) when configuring magpie providers or plugins. Installing a CLI or signing in to it does not by itself establish that magpie can use the credentials. For plugin setup, follow the instructions for the installed magpie version.

| CLI | Upstream authorization for magpie |
|---|---|
| Kimi Code CLI | magpie does not use Kimi Code subscription sign-in. Add a Kimi Code upstream API key with `magpie provider add kimi-code "$KIMI_CODE_API_KEY"`. Use `kimi-code-cn` for the China provider. Load the variable privately; do not put a literal key into the command history. |
| CodeBuddy Code | Use the community plugin `@magpie-community/opencode-workbuddy-auth`: `workbuddy-ai` for international or `workbuddy` for China. Use the WorkBuddy browser login, not the CodeBuddy CLI login. Start only after the account owner explicitly accepts the account suspension risk. |
| GitHub Copilot CLI | Start the GitHub device flow and have the account owner enter the one-time device code in their browser. |
| Qoder CLI | Have the account owner complete Qoder device authorization in their browser while the login process is waiting. |
| Factory Droid | Have the account owner complete Factory device authorization. Generate a new device code if it expires. |

### 5.5 Authorization notes
- Do not complete authorization on the user's behalf, and do not ask for account passwords. Share live authorization details privately, not in tracked files or shared logs.
- You can set up the gateways before upstream authorization or API key configuration. A successful authenticated request to `/v1/models` may return an empty list at this stage.
- After setting the upstream key or completing login, restart only the corresponding magpie service (`systemctl --user restart <service-name>`) and run the upstream checks in section 8.

## 6. Run a separate magpie port for each tool
Each tool gets its own magpie instance: separate `XDG_CONFIG_HOME` and `XDG_CACHE_HOME` isolate configuration, keys and cache, each instance serves a different port, and systemd user services keep them running.

| Tool | Port | Instance directory | systemd user service | Allowed models |
|---|---|---|---|---|
| Codex | 3425 | `~/magpie-codex` | `magpie-codex.service` | `codex/*` |
| Claude Code | 3426 | `~/magpie-claude` | `magpie-claude.service` | `claude/*` |
| Antigravity CLI (agy) | 3427 | `~/magpie-antigravity` | `magpie-antigravity.service` | `antigravity/*` |
| Reserved for an existing instance | 3428 | Keep existing | Keep existing | Keep existing |
| Kimi Code CLI | 3429 | `~/magpie-kimi` | `magpie-kimi.service` | `kimi-code/*` (`kimi-code-cn/*` for China) |
| CodeBuddy Code (WorkBuddy) | 3430 | `~/magpie-workbuddy` | `magpie-workbuddy.service` | `workbuddy-ai/*` (`workbuddy/*` for China) |
| Antigravity CLI (agy) | 3431 | `~/magpie-gemini` | `magpie-gemini.service` | Confirm from `/v1/models` |
| GitHub Copilot CLI | 3432 | `~/magpie-copilot` | `magpie-copilot.service` | Confirm from `/v1/models` |
| Qoder CLI | 3433 | `~/magpie-qoder` | `magpie-qoder.service` | Confirm from `/v1/models` |
| Factory Droid | 3434 | `~/magpie-droid` | `magpie-droid.service` | Confirm from `/v1/models` |

Keep existing instances on 3425–3428 unchanged when adding the six new gateways. Ports 3427 and 3431 both use the Antigravity CLI (agy) name; distinguish them by port and instance directory. If a port is taken, use a free port and report it. For providers without a listed pattern, confirm the model IDs after upstream authorization and restrict the client key to those models before handing it out.

### 6.1 Write the service files
Claude Code is the example; replace the name and port for the other tools:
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
Use the path printed by `command -v magpie` for `ExecStart`.

### 6.2 Enable sharing and create access keys
For each instance, run the configuration commands with that instance's `XDG_CONFIG_HOME`/`XDG_CACHE_HOME`:
```bash
export XDG_CONFIG_HOME="$HOME/magpie-claude/config"
export XDG_CACHE_HOME="$HOME/magpie-claude/cache"

magpie lan on                                   # other machines can reach it; remote requests must carry a gateway key
magpie gateway-key add "claude-remote-client"   # prints the new key; keep it safe
magpie gateway-key list                         # show key IDs
magpie gateway-key models <key-id> 'claude/*'   # restrict this key to this tool's models
magpie gateway-key models <key-id>              # confirm the restriction
```
- Use the matching model pattern from the port table. When the provider prefix is not known yet, keep the key private until you verify and apply its model restrictions.
- Save each key to a file with permission `600`, for example `~/magpie-claude/gateway-key` (`chmod 600`), so it can be read for delivery; do not print keys to public logs.
- Afterwards run `unset XDG_CONFIG_HOME XDG_CACHE_HOME` so later commands are not affected.

### 6.3 Start and keep running
```bash
systemctl --user daemon-reload
systemctl --user enable --now magpie-codex.service magpie-claude.service magpie-antigravity.service
sudo loginctl enable-linger "$USER"     # services keep running after logout and after reboot
loginctl show-user "$USER" -p Linger
systemctl --user status magpie-claude.service --no-pager
```
Enable only the services that are actually deployed. Restart with `systemctl --user restart <service-name>` after configuration changes.

## 7. Open the ports
- Server firewall (if ufw is enabled):
  ```bash
  sudo ufw status
  sudo ufw allow 3425/tcp
  sudo ufw allow 3426/tcp
  sudo ufw allow 3427/tcp
  ```
- Cloud security group: the corresponding TCP ports must be allowed in the cloud console. If you cannot do this, ask the user to allow them.

## 8. Test connectivity to the proxy APIs
After all configuration is complete, test every deployed proxy API from outside the server (from the machine running this skill, not from the server itself).

On the server, check the listeners:
```bash
ss -ltnp | grep -E ':(342[5-9]|343[0-4])[[:space:]]'
```
If exposing the gateway directly, confirm it listens on the configured address and port.

From outside, for each port:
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
- A 200 with an empty model list can mean the upstream API key or login is still pending. Check again after configuring the upstream credential and restarting the service. Do not report upstream generation as verified based on the status code alone.
- In the reference deployment, all six ports on 3429–3434 returned 401 without a gateway key and 200 with the matching key. Upstream credentials were still pending, so this verified gateway connectivity and authentication, not generation.
- Record the result of each check (status codes and model names) for the delivery.
- If the port listens on the server but is unreachable from outside, check the security group and firewall. For a 403, check both LAN sharing and the key's model restrictions.
- Do not test authentication only on the server with `127.0.0.1`: by default magpie does not require a key for requests from the local loopback address.

## 9. Deliver
Report to the user with this table, and state the authorization status of each tool:

Include one row per deployed port from section 6, using the actual results rather than assuming upstream access:

| Tool | Address | Gateway key (share privately) | Upstream status | Verification |
|---|---|---|---|---|
| `<tool>` | `http://<server-ip>:<port>` | `<key for this port>` | ready / pending browser authorization / pending upstream API key | `/v1/models` without and with key; model list and generation result if tested |

Also provide:
- OpenAI-format endpoints: `/v1/chat/completions`, `/v1/responses` (base URL `http://<server-ip>:<port>/v1`)
- Anthropic-format endpoint: `/v1/messages`
- Gemini-format endpoint: `/v1beta` (used by Antigravity CLI)
- Model list: `/v1/models`
- The key goes in the `Authorization: Bearer <key>` or `x-api-key` header
- Pending authorizations: the authorization link, the one-time code and its expiry; ask the user to reply with any authorization code that must be sent back
- Reminders from the risk warning: keys grant use of the subscription, and the Antigravity account may be suspended by Google

## 10. Configure the proxy on the user's local machine
After the proxy APIs are verified, give the user a local configuration plan for the CLIs they want to use with the proxy. Alternatively, ask whether the user authorizes you to configure the proxy into their local Codex, Claude Code or Antigravity CLI.

### 10.1 Ask before changing anything locally
Ask a clear question, for example:

> The proxy APIs are working. You can configure your local CLIs yourself using the plan below, or I can do it for you. Do you authorize me to change the local configuration of Codex, Claude Code or Antigravity CLI on this computer to use the proxy? If yes, tell me which CLIs.

- Do not modify any local configuration without the user's explicit authorization, and change only the CLIs the user named.
- If the local machine is not the one you can run commands on, provide the plan and let the user apply it.

### 10.2 Back up before changes
```bash
ts=$(date +%Y%m%d-%H%M%S)
mkdir -p ~/aicli-proxy-backup-$ts
for f in ~/.codex/config.toml ~/.claude/settings.json ~/.gemini/antigravity-cli/settings.json ~/.zshrc ~/.bashrc; do
  [ -e "$f" ] && cp -p "$f" ~/aicli-proxy-backup-$ts/ && echo "backed up $f"
done
chmod -R go-rwx ~/aicli-proxy-backup-$ts
```
Also note any existing `model_provider`, `ANTHROPIC_BASE_URL`, `ANTHROPIC_AUTH_TOKEN`, `GEMINI_API_KEY`, `GOOGLE_GEMINI_BASE_URL` or `modelProvider` settings, because the proxy settings override them.

Keep keys out of files that may be committed: prefer environment variables, set file permissions to `600`, and never put keys in a project's `.claude/settings.json`.

### 10.3 Local Codex
Codex reads custom providers from `~/.codex/config.toml` (or `$CODEX_HOME/config.toml`). Add a provider that points at the Codex proxy port. To avoid changing the default configuration, put it in a profile file `~/.codex/aicli-proxy.config.toml` and start Codex with `codex --profile aicli-proxy`:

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

To make the proxy the default, add the same settings to `~/.codex/config.toml` instead. magpie's own example for a Codex on another computer also sets `model_catalog_url = "http://<server-ip>:3425/v1/codex/models"` and `supports_websockets = false`; add them if Codex's model picker should list the proxy's models.

Verify: run `codex exec --profile aicli-proxy "Reply with OK"` and confirm a reply.
Roll back: delete `~/.codex/aicli-proxy.config.toml`, or restore `~/.codex/config.toml` from the backup, and `unset AICLI_PROXY_CODEX_KEY`.

### 10.4 Local Claude Code
Claude Code uses a gateway when `ANTHROPIC_BASE_URL` and a gateway credential are set. Use `ANTHROPIC_AUTH_TOKEN`, which is sent as `Authorization: Bearer`. The base URL is the root address without `/v1`.

For one terminal session:
```bash
export ANTHROPIC_BASE_URL='http://<server-ip>:3426'
export ANTHROPIC_AUTH_TOKEN='<key for the Claude Code port>'
claude
```

To persist it, add the variables to the `env` block of `~/.claude/settings.json` (merge with existing content, do not replace the file):
```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://<server-ip>:3426",
    "ANTHROPIC_AUTH_TOKEN": "<key for the Claude Code port>"
  }
}
```

While a gateway credential is active, Claude Code uses it instead of a saved claude.ai login on the local machine. Model names can be the `claude/...` IDs from the port's `/v1/models`, or the bare Claude model names that Claude Code sends by default.

Verify:
```bash
curl -sS -w '\n%{http_code}\n' -X POST "$ANTHROPIC_BASE_URL/v1/messages" \
  -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" -H "anthropic-version: 2023-06-01" -H "content-type: application/json" \
  -d '{"model":"<a claude/... model>","max_tokens":16,"messages":[{"role":"user","content":"Reply with OK"}]}'
```
Then start `claude`, send a message, and check that `/status` shows the proxy address on the `Anthropic base URL` line.

Roll back: `unset ANTHROPIC_BASE_URL ANTHROPIC_AUTH_TOKEN`, remove the two entries from the `env` block (or restore `~/.claude/settings.json` from the backup), and restart `claude`.

### 10.5 Local Antigravity CLI
Antigravity CLI can use a Gemini API key and a custom Gemini-compatible endpoint, according to its official documentation:
1. Set `"modelProvider": "gemini"` in `~/.gemini/antigravity-cli/settings.json` (keep other keys in the file).
2. Set the key and the endpoint in the environment. The Gemini base URL is the root address of the Antigravity port, without a path:
   ```bash
   export GEMINI_API_KEY='<key for the Antigravity port>'
   export GOOGLE_GEMINI_BASE_URL='http://<server-ip>:3427'
   agy --model '<an antigravity/... model from the port's model list>'
   ```
Notes:
- `GEMINI_API_KEY` alone has no effect without `modelProvider: "gemini"`; conversely, `agy` cannot start if `modelProvider` is `gemini` and `GEMINI_API_KEY` is not set.
- While `modelProvider` is `gemini`, `agy` uses the key instead of the local Google sign-in. magpie's documentation notes that `agy` may fail with an empty model name when a custom model is chosen in settings, and recommends passing `--model`.
- Prefer setting these only for a single run (as above) instead of writing them to the shell profile.

Verify: send a prompt in `agy` and confirm a reply.
Roll back: remove `modelProvider` from `~/.gemini/antigravity-cli/settings.json` (or restore the backup), `unset GEMINI_API_KEY GOOGLE_GEMINI_BASE_URL`, and restart `agy` to use the Google sign-in again.

### 10.6 Additional gateways and reporting
For the six additional gateways, start with a compatible API client and the selected port's gateway key. Query `/v1/models` and use a model ID returned by that instance. Check the local CLI's documentation before promising native support for a custom endpoint: installing that CLI on the server does not verify local CLI compatibility.

Tell the user which local files or variables were changed (or which ones to change), where the backups are, how each client was verified, and how to roll back.

## 11. Check subscription quota and usage
Run these on the server in the target instance's environment. They are read-only and need no gateway key:
```bash
export PATH="$HOME/.local/bin:$PATH"
export XDG_CONFIG_HOME="$HOME/magpie-claude/config" XDG_CACHE_HOME="$HOME/magpie-claude/cache"
claude auth status                      # login, plan tier, expiry (Claude Code)
magpie quota refresh claude --json      # live remaining quota per window and reset time
magpie usage today                      # tokens, calls and estimated cost per model, account and gateway key
magpie usage 7d
```
- Use the provider name from `magpie providers` (for example `claude`, `codex`). Each window reports `used` and `remaining` percent and `resetsAt`. A `holds` entry shows what the gateway itself served in that window.
- Subscriptions show windows, not a currency balance (for example 5 hours and 7 days for Claude Pro). A balance applies to API-key providers.
- Costs in `magpie usage` are estimates at list prices, not billing.
- The gateway's `/v1/magpie/quotas` endpoint returned `403` for a client gateway key restricted to one provider's models. Query quota over SSH instead of from outside.
- Report the email only to the account owner. Never print gateway keys; redact them from command output.

## Troubleshooting
| Symptom | What to do |
|---|---|
| SSH returns `Permission denied (publickey)` | Check that the key permission is 600 and the username is correct; if it still fails, the key is not authorized: ask the user to add the public key or provide another login method, and do not try to bypass authentication |
| `codex`, `claude`, `agy` or `magpie` not found | Check that `~/.local/bin` is on PATH; rerun the corresponding official install script |
| Codex one-time code expired | End the old tmux session and run `codex login --device-auth` again to get a new code |
| Claude / Antigravity authorization code rejected | Use `tmux capture-pane` to see whether the process is still waiting; if the link expired, restart the login flow and have the user authorize again |
| Port unreachable from outside | Check with `ss -ltnp` that it listens on `0.0.0.0`, and check the server firewall and cloud security group |
| External request returns 401 | Normal without a key; if it happens with a key, check that the key belongs to that port's instance and is not disabled |
| External request returns 403 | The instance is not shared, or the key is not allowed to use that model: run `magpie lan on` in that instance's directory and restart, or check `magpie gateway-key models <key-id>` |
| Model list is empty | The corresponding CLI is not logged in, or the magpie service was not restarted after login |
| Local CLI fails with 401 or 403 after configuration | Check the base URL and port for that tool, that the key matches the port, and that the model name is allowed for that key |
| Out of memory, processes killed | Check `free -h` and `journalctl --user -u <service-name>`; suggest adding swap or upgrading, or deploying only the needed tools |
| Services disappear after reboot or logout | Check that `systemctl --user enable` and `loginctl enable-linger` took effect |
