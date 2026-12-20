# aicli-proxy 使用指南

`aicli-proxy` 是一个用于部署代理网关的 Agent Skill。它通过 SSH 在远程 Linux 服务器上安装或复用编码 CLI，为每个上游单独运行一个 magpie 网关。本地客户端通过对应端口和网关 key 访问模型，不需要持有上游账号凭据。

- [`SKILL.md`](SKILL.md)：英文原版，供 Agent 加载。
- [`SKILL-CN.md`](SKILL-CN.md)：完整中文译本，包含部署命令、本地接入和故障排查。

## 前置条件

1. **海外服务器**：用于运行代理，位于海外，能访问 Codex、Claude、Google 等上游服务。最低配置 1C1G 即可，但带宽要足够，否则代理请求会受带宽限制；建议按需补充 swap。
2. **海外可用的上游账号**：可用的 Codex、Claude Code、Google Gemini（Antigravity CLI / agy）等账号或 API key，按需准备。
3. **可执行 Skill 的 Agent**：WorkBuddy、DeepSeek Harness 等国内 Agent 也可使用。按 `SKILL.md` 执行，即可获得 Codex、Claude Code 等代理的 IP、端口和 API key。
4. **不想自己部署**：如果什么都不想管，只想直接使用 Codex CLI、Claude Code、Antigravity CLI（agy），可以私信我，我会把对应的平台发给大家。

## 快速上手（以 WorkBuddy 为例）

WorkBuddy 可以直接在你本机执行命令。只要告诉它服务器信息、SSH 用户名和本机私钥路径，它就能通过 SSH 连接服务器，按 `SKILL.md` 完成部署、查看状态、排查问题，并把代理地址、端口和访问 key 返回给你。

1. **准备 Skill。** 把仓库克隆到本地任意目录（例如 `~/aicli-proxy`），稍后在 WorkBuddy 中打开这个目录，或让它读取其中的 `SKILL.md`：

   ```bash
   git clone https://github.com/linkxzhou/aicli-proxy.git ~/aicli-proxy
   ```

2. **在 WorkBuddy 新建任务。** 选择「代码开发」模式，打开或添加 `~/aicli-proxy` 目录，并允许它读取本地文件和执行终端命令。在对话框粘贴下面的提示词，把 `<...>` 换成你的信息：

   ```text
   请使用 aicli-proxy Skill（读取当前项目的 SKILL.md），通过 SSH 管理我的 Linux 服务器：
   - 服务器 IP：<服务器 IP>
   - SSH 用户名：<SSH 用户名>
   - 私钥路径：<本机私钥路径，例如 ~/.ssh/id_ed25519>
   - 需要部署或检查的工具：<例如 Codex、Claude Code、Antigravity CLI (agy)>

   请先检查服务器状态（系统、内存、swap、磁盘、已安装 CLI、端口占用和已有 magpie 服务），不要覆盖现有配置。需要时安装并配置对应的 magpie 网关，开放端口后从外部验证。完成后把每个工具的地址（IP:端口）、访问 key、授权状态和本地接入步骤发给我；需要浏览器授权时，把授权链接和一次性验证码发给我。不要把私钥或完整 key 写入公开日志。
   ```

   > 私钥只需告诉 WorkBuddy 本机路径，不要把私钥内容贴进对话或上传到云端。

3. **连接服务器并获取代理链接。** WorkBuddy 会先在本机执行 `ssh` 检查服务器，再按 `SKILL.md` 配置并验证代理。完成后它会返回类似 `http://<服务器 IP>:3425`、`http://<服务器 IP>:3426` 的地址和对应访问 key。浏览器授权链接由账号所有者打开完成；网关 key 只用于客户端访问代理，两类凭据不要混用。

4. **查状态和排查问题。** 你也可以直接对话，让 WorkBuddy 检查服务状态、查询 Claude 等工具的额度/用量，或排查超时、502、swap 不足等问题。例如：

   ```text
   请按 SKILL.md 检查我的服务器状态：服务器 IP <服务器 IP>，SSH 用户 <SSH 用户名>，私钥路径 <本机私钥路径>。检查 magpie 端口 3425–3434、内存/swap/磁盘、各代理从外部的 401/200，以及 Claude 余额/用量；如果发现异常，按故障排查流程定位并修复后告诉我结果。
   ```

   WorkBuddy 对话示例（截图中的 IP 和邮箱已打码）：

   ![在 WorkBuddy 中排查服务器卡顿与超时](assets/workbuddy-troubleshoot.png)

   ![在 WorkBuddy 中查看服务器状态和 Claude 额度](assets/workbuddy-status.png)

5. **接入并验证。** 部署完成后，使用交付的地址和该端口的网关 key 请求 `/v1/models`：不带 key 应返回 `401`，带正确 key 应返回 `200`。如果列表仍为空，先检查上游授权；只有最小生成请求收到模型回复，才算上游可用。

## 架构

虚线表示部署或授权流程，实线表示模型请求路径。图中以三个端口为例，其余端口采用相同的实例隔离方式。

```mermaid
flowchart LR
    Agent["本地 Agent：加载 aicli-proxy"]
    Owner["账号所有者：浏览器授权或配置上游 API key"]
    Client["本地 CLI / 兼容 API 客户端"]

    subgraph Linux["远程 Linux 服务器"]
        Deploy["检查环境、安装 CLI、配置并验证网关"]
        Firewall["防火墙 / 安全组：仅放行所需端口"]
        Service["systemd 用户服务：每端口一个 magpie 实例"]
        Codex["magpie :3425 · Codex"]
        Claude["magpie :3426 · Claude Code"]
        Agy["magpie :3427 · Antigravity CLI（agy）"]
    end

    Agent -. SSH .-> Deploy
    Deploy -.-> Service
    Service -.-> Codex & Claude & Agy
    Client -->|API 请求 + 对应网关 key| Firewall
    Firewall --> Codex & Claude & Agy

    subgraph Providers["上游服务"]
        OpenAI["Codex / OpenAI"]
        Anthropic["Anthropic / Claude"]
        Google["Google 反重力（Antigravity）"]
    end

    Owner -. 浏览器授权 .-> Providers
    Codex -->|Codex 订阅凭据| OpenAI
    Claude -->|Claude 订阅凭据| Anthropic
    Agy -->|Google 反重力授权凭据| Google
```

每个实例使用独立的 `XDG_CONFIG_HOME`、`XDG_CACHE_HOME` 和网关 key，可按 key 限制可用模型。网关使用服务器端的上游凭据转发请求；本地客户端只需要网关地址和网关 key。

## 支持范围

| 上游工具 | 默认端口 | 上游认证方式 |
|---|---:|---|
| Codex | 3425 | ChatGPT 设备授权 |
| Claude Code | 3426 | Claude 订阅授权 |
| Antigravity CLI（agy） | 3427 | Google 反重力授权（agy） |
| Kimi Code CLI | 3429 | Kimi Code 上游 API key |
| CodeBuddy Code | 3430 | WorkBuddy 社区插件授权 |
| Antigravity CLI（agy） | 3431 | Google 反重力授权（agy） |
| GitHub Copilot CLI | 3432 | GitHub 设备授权 |
| Qoder CLI | 3433 | Qoder 设备授权 |
| Factory Droid | 3434 | Factory 设备授权 |

`3428` 保留给已有实例；默认端口被占用时可改用空闲端口。按需部署，不必运行所有网关。

- **接口**：OpenAI 格式 `/v1/chat/completions`、`/v1/responses`，Anthropic 格式 `/v1/messages`，Gemini 格式 `/v1beta`，以及模型列表 `/v1/models`。
- **本地接入**：提供 Codex、Claude Code、Antigravity CLI（agy）的配置和回滚步骤。其他工具的网关可用兼容 API 客户端访问；同名原生 CLI 是否支持自定义网关取决于其版本。
- **安全**：只在有权管理的服务器上部署。尽量限制来源 IP，通过 HTTPS、VPN 或 SSH 隧道访问；不要公开私钥、网关 key 或授权信息。WorkBuddy 社区插件存在账号封禁风险，确认接受后再授权。

## 一键拉起 WorkBuddy

已安装 WorkBuddy 桌面端时，点击下面的链接会直接打开 WorkBuddy、新建任务并预填提示词；拉起后按回车发送即可开始。首次运行时，WorkBuddy 可能会请求允许执行本地终端命令。

- [一键部署 / 接入代理](workbuddy://task?action=start&prompt=%E8%AF%B7%E4%BD%BF%E7%94%A8%20aicli-proxy%20Skill%EF%BC%9A%E5%A6%82%E6%9E%9C%E5%BD%93%E5%89%8D%E7%9B%AE%E5%BD%95%E6%B2%A1%E6%9C%89%20SKILL.md%EF%BC%8C%E8%AF%B7%E5%85%88%E5%85%8B%E9%9A%86%20https%3A%2F%2Fgithub.com%2Flinkxzhou%2Faicli-proxy.git%20%E5%B9%B6%E8%AF%BB%E5%8F%96%E5%85%B6%E4%B8%AD%E7%9A%84%20SKILL.md%EF%BC%8C%E7%84%B6%E5%90%8E%E6%8C%89%E5%AE%83%E6%89%A7%E8%A1%8C%E3%80%82%E5%85%88%E5%90%91%E6%88%91%E7%A1%AE%E8%AE%A4%E6%9C%8D%E5%8A%A1%E5%99%A8%20IP%E3%80%81SSH%20%E7%94%A8%E6%88%B7%E5%90%8D%E3%80%81%E6%9C%AC%E6%9C%BA%E7%A7%81%E9%92%A5%E8%B7%AF%E5%BE%84%E5%92%8C%E8%A6%81%E9%83%A8%E7%BD%B2%E6%88%96%E6%A3%80%E6%9F%A5%E7%9A%84%E5%B7%A5%E5%85%B7%EF%BC%88%E5%A6%82%20Codex%E3%80%81Claude%20Code%E3%80%81Antigravity%20CLI%EF%BC%89%EF%BC%8C%E5%86%8D%E6%A3%80%E6%9F%A5%E5%B9%B6%E9%85%8D%E7%BD%AE%20magpie%20%E7%BD%91%E5%85%B3%E3%80%82%E9%9C%80%E8%A6%81%E6%B5%8F%E8%A7%88%E5%99%A8%E6%8E%88%E6%9D%83%E6%97%B6%E6%8A%8A%E9%93%BE%E6%8E%A5%E5%8F%91%E7%BB%99%E6%88%91%E3%80%82)
- [一键检查状态 / 排查问题](workbuddy://task?action=start&prompt=%E8%AF%B7%E4%BD%BF%E7%94%A8%20aicli-proxy%20Skill%EF%BC%9A%E5%A6%82%E6%9E%9C%E5%BD%93%E5%89%8D%E7%9B%AE%E5%BD%95%E6%B2%A1%E6%9C%89%20SKILL.md%EF%BC%8C%E8%AF%B7%E5%85%88%E5%85%8B%E9%9A%86%20https%3A%2F%2Fgithub.com%2Flinkxzhou%2Faicli-proxy.git%20%E5%B9%B6%E8%AF%BB%E5%8F%96%E5%85%B6%E4%B8%AD%E7%9A%84%20SKILL.md%EF%BC%8C%E7%84%B6%E5%90%8E%E6%8C%89%E5%AE%83%E6%89%A7%E8%A1%8C%E3%80%82%E5%85%88%E5%90%91%E6%88%91%E7%A1%AE%E8%AE%A4%E6%9C%8D%E5%8A%A1%E5%99%A8%20IP%E3%80%81SSH%20%E7%94%A8%E6%88%B7%E5%90%8D%E5%92%8C%E6%9C%AC%E6%9C%BA%E7%A7%81%E9%92%A5%E8%B7%AF%E5%BE%84%EF%BC%8C%E5%86%8D%E6%A3%80%E6%9F%A5%20magpie%20%E5%AE%9E%E4%BE%8B%E4%B8%8E%E7%AB%AF%E5%8F%A3%E3%80%81%E5%86%85%E5%AD%98%2Fswap%E3%80%81%E5%90%84%E4%BB%A3%E7%90%86%E5%8F%AF%E8%AE%BF%E9%97%AE%E6%80%A7%EF%BC%8C%E4%BB%A5%E5%8F%8A%20Claude%E3%80%81Codex%E3%80%81Antigravity%20CLI%20%E7%9A%84%E9%A2%9D%E5%BA%A6%E7%94%A8%E9%87%8F%EF%BC%9B%E5%8F%91%E7%8E%B0%E5%BC%82%E5%B8%B8%E6%8C%89%E6%95%85%E9%9A%9C%E6%8E%92%E6%9F%A5%E6%B5%81%E7%A8%8B%E4%BF%AE%E5%A4%8D%E5%B9%B6%E6%B1%87%E6%8A%A5%E3%80%82)

如果 Markdown 预览不跳转，可以复制下面的原始链接到浏览器地址栏：

```text
workbuddy://task?action=start&prompt=%E8%AF%B7%E4%BD%BF%E7%94%A8%20aicli-proxy%20Skill%EF%BC%9A%E5%A6%82%E6%9E%9C%E5%BD%93%E5%89%8D%E7%9B%AE%E5%BD%95%E6%B2%A1%E6%9C%89%20SKILL.md%EF%BC%8C%E8%AF%B7%E5%85%88%E5%85%8B%E9%9A%86%20https%3A%2F%2Fgithub.com%2Flinkxzhou%2Faicli-proxy.git%20%E5%B9%B6%E8%AF%BB%E5%8F%96%E5%85%B6%E4%B8%AD%E7%9A%84%20SKILL.md%EF%BC%8C%E7%84%B6%E5%90%8E%E6%8C%89%E5%AE%83%E6%89%A7%E8%A1%8C%E3%80%82%E5%85%88%E5%90%91%E6%88%91%E7%A1%AE%E8%AE%A4%E6%9C%8D%E5%8A%A1%E5%99%A8%20IP%E3%80%81SSH%20%E7%94%A8%E6%88%B7%E5%90%8D%E3%80%81%E6%9C%AC%E6%9C%BA%E7%A7%81%E9%92%A5%E8%B7%AF%E5%BE%84%E5%92%8C%E8%A6%81%E9%83%A8%E7%BD%B2%E6%88%96%E6%A3%80%E6%9F%A5%E7%9A%84%E5%B7%A5%E5%85%B7%EF%BC%88%E5%A6%82%20Codex%E3%80%81Claude%20Code%E3%80%81Antigravity%20CLI%EF%BC%89%EF%BC%8C%E5%86%8D%E6%A3%80%E6%9F%A5%E5%B9%B6%E9%85%8D%E7%BD%AE%20magpie%20%E7%BD%91%E5%85%B3%E3%80%82%E9%9C%80%E8%A6%81%E6%B5%8F%E8%A7%88%E5%99%A8%E6%8E%88%E6%9D%83%E6%97%B6%E6%8A%8A%E9%93%BE%E6%8E%A5%E5%8F%91%E7%BB%99%E6%88%91%E3%80%82
workbuddy://task?action=start&prompt=%E8%AF%B7%E4%BD%BF%E7%94%A8%20aicli-proxy%20Skill%EF%BC%9A%E5%A6%82%E6%9E%9C%E5%BD%93%E5%89%8D%E7%9B%AE%E5%BD%95%E6%B2%A1%E6%9C%89%20SKILL.md%EF%BC%8C%E8%AF%B7%E5%85%88%E5%85%8B%E9%9A%86%20https%3A%2F%2Fgithub.com%2Flinkxzhou%2Faicli-proxy.git%20%E5%B9%B6%E8%AF%BB%E5%8F%96%E5%85%B6%E4%B8%AD%E7%9A%84%20SKILL.md%EF%BC%8C%E7%84%B6%E5%90%8E%E6%8C%89%E5%AE%83%E6%89%A7%E8%A1%8C%E3%80%82%E5%85%88%E5%90%91%E6%88%91%E7%A1%AE%E8%AE%A4%E6%9C%8D%E5%8A%A1%E5%99%A8%20IP%E3%80%81SSH%20%E7%94%A8%E6%88%B7%E5%90%8D%E5%92%8C%E6%9C%AC%E6%9C%BA%E7%A7%81%E9%92%A5%E8%B7%AF%E5%BE%84%EF%BC%8C%E5%86%8D%E6%A3%80%E6%9F%A5%20magpie%20%E5%AE%9E%E4%BE%8B%E4%B8%8E%E7%AB%AF%E5%8F%A3%E3%80%81%E5%86%85%E5%AD%98%2Fswap%E3%80%81%E5%90%84%E4%BB%A3%E7%90%86%E5%8F%AF%E8%AE%BF%E9%97%AE%E6%80%A7%EF%BC%8C%E4%BB%A5%E5%8F%8A%20Claude%E3%80%81Codex%E3%80%81Antigravity%20CLI%20%E7%9A%84%E9%A2%9D%E5%BA%A6%E7%94%A8%E9%87%8F%EF%BC%9B%E5%8F%91%E7%8E%B0%E5%BC%82%E5%B8%B8%E6%8C%89%E6%95%85%E9%9A%9C%E6%8E%92%E6%9F%A5%E6%B5%81%E7%A8%8B%E4%BF%AE%E5%A4%8D%E5%B9%B6%E6%B1%87%E6%8A%A5%E3%80%82
```
