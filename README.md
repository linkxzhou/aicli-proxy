# aicli-proxy

把海外编码工具统一代理到本地使用的 Agent Skill。只要有一台海外 Linux 服务器，配合 WorkBuddy 等本地 Agent 按 [`SKILL.md`](SKILL.md) 执行，就能在服务器上自动部署独立的 magpie 网关，直接拿到可用的 `IP + 端口 + API key`。

- **GitHub 仓库**：<https://github.com/linkxzhou/aicli-proxy>
- [`SKILL.md`](SKILL.md)：Agent 加载的英文 Skill 入口。
- [`SKILL-CN.md`](SKILL-CN.md)：中文完整说明，包含部署命令、本地配置和故障排查。

## 前置条件

1. **海外服务器**：能访问 Codex、Claude、Google 等上游服务。最低 1C1G 即可，但带宽尽量充裕；小内存机器建议加一点 swap。
2. **上游账号**：准备自己要代理的工具账号或 API key（如 Codex、Claude Code、Antigravity CLI / agy）。
3. **本地 Agent**：WorkBuddy、DeepSeek Harness 等支持 Skill 的国内 Agent 均可。把 `SKILL.md` 交给它执行，就能跑通部署并拿到代理地址和访问 key。

> [!CAUTION]
> **<span style="color: #d93025;">如果什么都不想管，只想直接使用 Codex CLI、Claude Code、Antigravity CLI（agy），可以私信我，我会把对应的平台发给大家。</span>**

## 快速上手（以 WorkBuddy 为例）

WorkBuddy 可以直接在本机调终端。只要把服务器 IP、SSH 用户名和本机私钥路径告诉它，它就会自己连上服务器完成部署、查状态和排障，最后把每个工具的代理链接和访问 key 发回给你。

1. **克隆仓库**（或者直接用文末的一键链接拉起 WorkBuddy）：

   ```bash
   git clone https://github.com/linkxzhou/aicli-proxy.git ~/aicli-proxy
   ```

2. **在 WorkBuddy 中发起部署**

   打开 `~/aicli-proxy` 目录，选择「代码开发」模式，允许执行本地命令，直接发送下面的提示词：

   ```text
   使用 aicli-proxy Skill（读取当前目录的 SKILL.md），通过 SSH 管理我的服务器：
   - 服务器 IP：<服务器 IP>
   - SSH 用户名：<SSH 用户名>
   - 私钥路径：<本机私钥路径，例如 ~/.ssh/id_ed25519>
   - 要部署的工具：<例如 Codex、Claude Code、Antigravity CLI (agy)>

   先检查系统资源、端口占用和已有 magpie 服务，不要覆盖现有配置；需要时部署并开放独立端口，完成后从外部验证，把每个工具的代理地址、访问 key 和本地接入命令发给我。需要浏览器授权时把链接和验证码发过来。
   ```

   > 私钥只需提供本机路径，不要把私钥全文贴进对话。

3. **完成授权并获取代理地址**

   WorkBuddy 在需要登录时会把授权链接或设备码发给你，在自己浏览器点开授权后，它会重启对应网关并把 `http://<服务器 IP>:<端口>` 和访问 key 交给你。

4. **查状态与排查问题**

   平时遇到响应超时、服务卡顿，或者想看 Claude 剩余额度，直接在对话里把服务器信息发给 WorkBuddy 即可：

   ```text
   按 SKILL.md 检查我的服务器：IP <服务器 IP>，用户 <SSH 用户名>，私钥 <本机私钥路径>。看一下运行中的 magpie 实例、内存与 swap 负载、各代理从外部请求是否正常，以及 Claude 剩余额度和近期用量；有问题直接定位处理并告诉我结论。
   ```

   实际对话效果：

   ![在 WorkBuddy 中排查服务器卡顿与超时](assets/workbuddy-troubleshoot.png)

   ![在 WorkBuddy 中查看服务器状态和 Claude 额度](assets/workbuddy-status.png)

5. **本地接入**

   拿到地址和 key 后，按 WorkBuddy 返回的配置方案填入本地 CLI 或兼容 API 客户端，请求 `/v1/models` 返回 `200` 且能正常对话即接入完成。

## 架构

虚线是部署和授权流程，实线是模型请求链路。图中以 Codex、Claude Code 和 Google 反重力 Agy 为例，其他工具采用相同的独立实例隔离方式。

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryTextColor': '#0f172a', 'lineColor': '#64748b', 'edgeLabelBackground': '#ffffff', 'fontSize': '14px'}, 'flowchart': {'curve': 'basis', 'nodeSpacing': 28, 'rankSpacing': 52, 'padding': 16}}}%%
flowchart TB
    subgraph Local["本地端"]
        direction LR
        Agent(["本地 Agent<br/>WorkBuddy 等"])
        Client(["本地 CLI /<br/>兼容 API 客户端"])
        Owner(["账号所有者<br/>浏览器完成授权"])
    end

    subgraph Linux["海外 Linux 服务器"]
        direction TB
        Deploy["环境检查与 CLI 安装"]
        Service["systemd 用户服务<br/>（一工具一独立实例）"]
        Firewall{{"防火墙 / 安全组<br/>按需放行独立端口"}}
        Codex["magpie · Codex"]
        Claude["magpie · Claude Code"]
        Agy["magpie · Antigravity CLI（agy）"]
    end

    subgraph Providers["上游服务"]
        direction LR
        OpenAI(["Codex / OpenAI"])
        Anthropic(["Anthropic / Claude"])
        Google(["Google 反重力<br/>Antigravity"])
    end

    Agent -. "SSH 部署" .-> Deploy
    Deploy -.-> Service
    Service -.-> Codex
    Service -.-> Claude
    Service -.-> Agy
    Owner -. "浏览器授权" .-> Providers

    Client -->|"API 请求 + 对应网关 key"| Firewall
    Firewall --> Codex
    Firewall --> Claude
    Firewall --> Agy

    Codex -->|"Codex 订阅凭据"| OpenAI
    Claude -->|"Claude 订阅凭据"| Anthropic
    Agy -->|"Google 反重力授权凭据"| Google

    classDef control fill:#eef2ff,stroke:#6366f1,stroke-width:1.8px,color:#1e1b4b
    classDef client fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0c4a6e
    classDef infra fill:#f1f5f9,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    classDef fw fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
    classDef gateway fill:#d1fae5,stroke:#059669,stroke-width:2px,color:#064e3b
    classDef openai fill:#f3e8ff,stroke:#7c3aed,stroke-width:2px,color:#3b0764
    classDef anthropic fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    classDef google fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a

    class Agent,Owner control
    class Client client
    class Deploy,Service infra
    class Firewall fw
    class Codex,Claude,Agy gateway
    class OpenAI openai
    class Anthropic anthropic
    class Google google

    style Local fill:#f5f7ff,stroke:#818cf8,stroke-width:1.5px,color:#1e1b4b
    style Linux fill:#f0fdf4,stroke:#34d399,stroke-width:1.5px,color:#064e3b
    style Providers fill:#faf5ff,stroke:#a855f7,stroke-width:1.5px,color:#3b0764

    linkStyle 0,1,2,3,4,5 stroke:#6366f1,stroke-width:1.6px
    linkStyle 6,7,8,9 stroke:#0284c7,stroke-width:2.2px
    linkStyle 10,11,12 stroke:#059669,stroke-width:2.2px
```

每个工具对应独立的 `XDG_CONFIG_HOME`、`XDG_CACHE_HOME`、监听端口和访问 key，互不串号；上游凭据只留在服务器上，本地客户端只保留网关地址和 key。

## 支持范围

| 上游工具 | 上游认证方式 |
|---|---|
| Codex | ChatGPT 设备授权 |
| Claude Code | Claude 订阅授权 |
| Antigravity CLI（agy） | Google 反重力授权（agy） |
| Kimi Code CLI | Kimi Code 上游 API key |
| CodeBuddy Code | WorkBuddy 社区插件授权 |
| GitHub Copilot CLI | GitHub 设备授权 |
| Qoder CLI | Qoder 设备授权 |
| Factory Droid | Factory 设备授权 |

- **接口协议**：OpenAI（`/v1/chat/completions`、`/v1/responses`）、Anthropic（`/v1/messages`）、Gemini（`/v1beta`）和 `/v1/models`。
- **客户端接入**：文档内含 Codex、Claude Code、Antigravity CLI（agy）的本地配置与回滚步骤；其他工具可直接通过兼容 API 客户端调用。
- **使用提示**：建议在安全组限制访问来源 IP。CodeBuddy 所用的 WorkBuddy 社区插件有腾讯封号风险，介意请勿授权。

## 一键拉起 WorkBuddy

已安装 WorkBuddy 桌面端时，点击下面链接会直接打开新任务并预填提示词，按回车发送即可（GitHub 页面会屏蔽自定义协议，若无法点击可复制下方链接到浏览器地址栏）：

- [一键部署代理](workbuddy://task?action=start&prompt=%E4%BD%BF%E7%94%A8%20aicli-proxy%20Skill%EF%BC%9A%E5%A6%82%E6%9E%9C%E5%BD%93%E5%89%8D%E7%9B%AE%E5%BD%95%E6%B2%A1%E6%9C%89%20SKILL.md%EF%BC%8C%E5%85%88%E5%85%8B%E9%9A%86%20https%3A%2F%2Fgithub.com%2Flinkxzhou%2Faicli-proxy.git%20%E5%B9%B6%E8%AF%BB%E5%8F%96%E5%85%B6%E4%B8%AD%E7%9A%84%20SKILL.md%EF%BC%8C%E6%8C%89%E5%AE%83%E9%83%A8%E7%BD%B2%E4%BB%A3%E7%90%86%E3%80%82%E5%85%88%E5%90%91%E6%88%91%E7%A1%AE%E8%AE%A4%E6%9C%8D%E5%8A%A1%E5%99%A8%20IP%E3%80%81SSH%20%E7%94%A8%E6%88%B7%E5%90%8D%E3%80%81%E6%9C%AC%E6%9C%BA%E7%A7%81%E9%92%A5%E8%B7%AF%E5%BE%84%E5%92%8C%E8%A6%81%E9%83%A8%E7%BD%B2%E7%9A%84%E5%B7%A5%E5%85%B7%EF%BC%88%E5%A6%82%20Codex%E3%80%81Claude%20Code%E3%80%81Antigravity%20CLI%EF%BC%89%EF%BC%8C%E5%86%8D%E6%A3%80%E6%9F%A5%E7%8E%AF%E5%A2%83%E5%B9%B6%E9%85%8D%E7%BD%AE%E7%8B%AC%E7%AB%8B%E7%9A%84%20magpie%20%E7%BD%91%E5%85%B3%E3%80%82%E9%9C%80%E8%A6%81%E6%B5%8F%E8%A7%88%E5%99%A8%E6%8E%88%E6%9D%83%E6%97%B6%E6%8A%8A%E9%93%BE%E6%8E%A5%E5%8F%91%E7%BB%99%E6%88%91%E3%80%82)
- [一键检查状态与排障](workbuddy://task?action=start&prompt=%E4%BD%BF%E7%94%A8%20aicli-proxy%20Skill%EF%BC%9A%E5%A6%82%E6%9E%9C%E5%BD%93%E5%89%8D%E7%9B%AE%E5%BD%95%E6%B2%A1%E6%9C%89%20SKILL.md%EF%BC%8C%E5%85%88%E5%85%8B%E9%9A%86%20https%3A%2F%2Fgithub.com%2Flinkxzhou%2Faicli-proxy.git%20%E5%B9%B6%E8%AF%BB%E5%8F%96%E5%85%B6%E4%B8%AD%E7%9A%84%20SKILL.md%EF%BC%8C%E6%8C%89%E5%AE%83%E6%89%A7%E8%A1%8C%E6%8E%92%E6%9F%A5%E3%80%82%E5%85%88%E5%90%91%E6%88%91%E7%A1%AE%E8%AE%A4%E6%9C%8D%E5%8A%A1%E5%99%A8%20IP%E3%80%81SSH%20%E7%94%A8%E6%88%B7%E5%90%8D%E5%92%8C%E6%9C%AC%E6%9C%BA%E7%A7%81%E9%92%A5%E8%B7%AF%E5%BE%84%EF%BC%8C%E5%86%8D%E6%A3%80%E6%9F%A5%20magpie%20%E6%9C%8D%E5%8A%A1%E3%80%81%E5%86%85%E5%AD%98%2Fswap%E3%80%81%E5%90%84%E4%BB%A3%E7%90%86%E5%8F%AF%E7%94%A8%E6%80%A7%E4%BB%A5%E5%8F%8A%20Claude%E3%80%81Codex%E3%80%81Antigravity%20CLI%20%E7%9A%84%E9%A2%9D%E5%BA%A6%E5%92%8C%E7%94%A8%E9%87%8F%EF%BC%8C%E6%9C%89%E5%BC%82%E5%B8%B8%E7%9B%B4%E6%8E%A5%E5%AE%9A%E4%BD%8D%E5%A4%84%E7%90%86%E5%B9%B6%E6%B1%87%E6%8A%A5%E3%80%82)

```text
workbuddy://task?action=start&prompt=%E4%BD%BF%E7%94%A8%20aicli-proxy%20Skill%EF%BC%9A%E5%A6%82%E6%9E%9C%E5%BD%93%E5%89%8D%E7%9B%AE%E5%BD%95%E6%B2%A1%E6%9C%89%20SKILL.md%EF%BC%8C%E5%85%88%E5%85%8B%E9%9A%86%20https%3A%2F%2Fgithub.com%2Flinkxzhou%2Faicli-proxy.git%20%E5%B9%B6%E8%AF%BB%E5%8F%96%E5%85%B6%E4%B8%AD%E7%9A%84%20SKILL.md%EF%BC%8C%E6%8C%89%E5%AE%83%E9%83%A8%E7%BD%B2%E4%BB%A3%E7%90%86%E3%80%82%E5%85%88%E5%90%91%E6%88%91%E7%A1%AE%E8%AE%A4%E6%9C%8D%E5%8A%A1%E5%99%A8%20IP%E3%80%81SSH%20%E7%94%A8%E6%88%B7%E5%90%8D%E3%80%81%E6%9C%AC%E6%9C%BA%E7%A7%81%E9%92%A5%E8%B7%AF%E5%BE%84%E5%92%8C%E8%A6%81%E9%83%A8%E7%BD%B2%E7%9A%84%E5%B7%A5%E5%85%B7%EF%BC%88%E5%A6%82%20Codex%E3%80%81Claude%20Code%E3%80%81Antigravity%20CLI%EF%BC%89%EF%BC%8C%E5%86%8D%E6%A3%80%E6%9F%A5%E7%8E%AF%E5%A2%83%E5%B9%B6%E9%85%8D%E7%BD%AE%E7%8B%AC%E7%AB%8B%E7%9A%84%20magpie%20%E7%BD%91%E5%85%B3%E3%80%82%E9%9C%80%E8%A6%81%E6%B5%8F%E8%A7%88%E5%99%A8%E6%8E%88%E6%9D%83%E6%97%B6%E6%8A%8A%E9%93%BE%E6%8E%A5%E5%8F%91%E7%BB%99%E6%88%91%E3%80%82
workbuddy://task?action=start&prompt=%E4%BD%BF%E7%94%A8%20aicli-proxy%20Skill%EF%BC%9A%E5%A6%82%E6%9E%9C%E5%BD%93%E5%89%8D%E7%9B%AE%E5%BD%95%E6%B2%A1%E6%9C%89%20SKILL.md%EF%BC%8C%E5%85%88%E5%85%8B%E9%9A%86%20https%3A%2F%2Fgithub.com%2Flinkxzhou%2Faicli-proxy.git%20%E5%B9%B6%E8%AF%BB%E5%8F%96%E5%85%B6%E4%B8%AD%E7%9A%84%20SKILL.md%EF%BC%8C%E6%8C%89%E5%AE%83%E6%89%A7%E8%A1%8C%E6%8E%92%E6%9F%A5%E3%80%82%E5%85%88%E5%90%91%E6%88%91%E7%A1%AE%E8%AE%A4%E6%9C%8D%E5%8A%A1%E5%99%A8%20IP%E3%80%81SSH%20%E7%94%A8%E6%88%B7%E5%90%8D%E5%92%8C%E6%9C%AC%E6%9C%BA%E7%A7%81%E9%92%A5%E8%B7%AF%E5%BE%84%EF%BC%8C%E5%86%8D%E6%A3%80%E6%9F%A5%20magpie%20%E6%9C%8D%E5%8A%A1%E3%80%81%E5%86%85%E5%AD%98%2Fswap%E3%80%81%E5%90%84%E4%BB%A3%E7%90%86%E5%8F%AF%E7%94%A8%E6%80%A7%E4%BB%A5%E5%8F%8A%20Claude%E3%80%81Codex%E3%80%81Antigravity%20CLI%20%E7%9A%84%E9%A2%9D%E5%BA%A6%E5%92%8C%E7%94%A8%E9%87%8F%EF%BC%8C%E6%9C%89%E5%BC%82%E5%B8%B8%E7%9B%B4%E6%8E%A5%E5%AE%9A%E4%BD%8D%E5%A4%84%E7%90%86%E5%B9%B6%E6%B1%87%E6%8A%A5%E3%80%82
```
