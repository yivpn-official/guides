# 年终开发者 yivpn-agent-cli v2.2.1 与桌面端本地 MCP (127.0.0.1:38419) 自动化实践指南

> **Canonical 完整原文**：本文为 GitHub 速查版（含核心结论、章节直达目录、命令片段与 FAQ），完整对比表格、图文步骤与最新更新请访问官网原文：**[https://yivpn.net/guides/year-end-agent-cli-mcp-automation-guide/](https://yivpn.net/guides/year-end-agent-cli-mcp-automation-guide/)**

- **Language**: `zh` (简体中文) · **Cluster**: `dev` · **Updated**: `2026-12-25`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: yivpn-agent-cli v2.2.1, 易VPN 本地MCP, 127.0.0.1:38419, 127.0.0.1:10808代理, AI Agent 分流规则, Smart Split 自动化

## 核心结论速览（TL;DR）

- 国内网络环境下切勿在断网或无代理时运行 npx github:...，应直接从第一方直连源 https://yivpn.net/vpn-api/yivpn-agent.mjs 拉取零依赖脚本并持久化保存至 ~/.yivpn-agent/yivpn-agent.mjs。
- 启动代理前务必先执行 status 自检 desktop_app、local_proxy 与 osSystemProxy，系统检测到 Karing、Clash 或 v2rayN 活跃时（externalConflict 为 true）会自动跳过覆盖系统代理。
- 个人电脑推荐 launch-desktop 使用每日 90 分钟免注册全机 Global TUN（每日 00:00 UTC+8 重置），或用 --auto-trial --system-proxy 配合 autoRestoreWatchdog 看门狗防断网残留；无头 Linux/Docker/SSH 则仅监听 127.0.0.1:10808。
- YiPro 开发者可通过桌面端本地 MCP（127.0.0.1:38419，配合 YIVPN_MCP_TOKEN）调用 preview_routing_rules、apply_routing_rules 与 rollback_routing_rules，实现微信、支付宝、12306、网银与 TUNA 镜像直连规则的安全热更新。

## 摘要

年底集中交付代码、做环境迁移或用 AI Coding Agent 自动拉取海外依赖时，开发者最头疼的往往不是「能不能连上」，而是**下载 CLI 脚本先卡在 GitHub、启动代理覆写了原有科学上网客户端的 WinINET 设置、或者在 SSH 远程容器里误改宿主机路由导致失联**。针对这些工程痛点，[易VPN (YiVPN)](/) 提供了客户端 `v1.0.14`（100% 离线内置 `sing-box 1.14.3`）与零依赖终端工具 **`yivpn-agent-cli v2.2.1`**，将个人桌面 `Global TUN`、无头沙箱 `127.0.0.1:10808` 代理与本地 MCP（`127.0.0.1:38419`）整合为一套可审计、可回滚的自动化工作流。无论你使用免费版（每日 90 分钟活跃时长、免注册免绑卡、每日 `00:00 UTC+8` 重置）还是 YiPro（`¥19.90/月`、`¥49.90/季`、`¥159.90/年`，支持最多 **3 台设备并发**），都能按本教程一步落地。

## 完整正文目录（直达官网对应章节）

- [一、国内直连获取 yivpn-agent.mjs 并完成持久化部署](https://yivpn.net/guides/year-end-agent-cli-mcp-automation-guide/#direct-fetch-persistent-cli)
- [二、启动前先跑 status：防第三方代理冲突与环境自检](https://yivpn.net/guides/year-end-agent-cli-mcp-automation-guide/#precheck-status-and-conflict-guard)
- [三、个人桌面端 TUN、无头 10808 沙箱与真实链路探测](https://yivpn.net/guides/year-end-agent-cli-mcp-automation-guide/#headless-sandbox-and-trace-probe)
- [四、桌面端本地 MCP (127.0.0.1:38419) 动态管理 Smart Split 规则](https://yivpn.net/guides/year-end-agent-cli-mcp-automation-guide/#desktop-local-mcp-routing)
- [五、个人免费版与 YiPro 多设备并发配置建议](https://yivpn.net/guides/year-end-agent-cli-mcp-automation-guide/#plans-and-3-device-allocation)

## 可直接复制的排查 / 配置命令

```bash
# 1. 无头 Linux / Docker / SSH 仅启动 127.0.0.1:10808（绝不改宿主机路由）
node ~/.yivpn-agent/yivpn-agent.mjs connect --auto-trial

# 2. 真实直连基线探测（必须显式传递 --noproxy "*"，防止 curl 读取残留代理变量）
curl -fsSL --noproxy "*" --max-time 8 https://cloudflare.com/cdn-cgi/trace

# 3. 经由 127.0.0.1:10808 加密隧道探测出口 IP 与所在区域
curl -fsSL -x http://127.0.0.1:10808 --max-time 10 https://cloudflare.com/cdn-cgi/trace

# 4. 仅让当前构建命令或 CLI 会话走代理，任务结束后立即释放
HTTPS_PROXY=http://127.0.0.1:10808 npm ci
node ~/.yivpn-agent/yivpn-agent.mjs disconnect
```

```json
{
  "mcpServers": {
    "yivpn-desktop-mcp": {
      "command": "node",
      "args": ["~/.yivpn-agent/yivpn-agent.mjs", "mcp"],
      "env": {
        "YIVPN_MCP_TOKEN": "yivpn_mcp_请替换为桌面端生成的本地令牌",
        "YIVPN_DESKTOP_MCP_URL": "http://127.0.0.1:38419"
      }
    }
  }
}
```

## 常见问题速答（FAQ）

**Q: 为什么国内开发者安装 yivpn-agent-cli v2.2.1 时不建议直接跑 npx github:...？**

在未建立稳定海外通道前直接执行 npx github:... 常会因为 GitHub TCP 握手超时或临时目录清理导致命令失败。改用第一方国内直连地址 https://yivpn.net/vpn-api/yivpn-agent.mjs 下载至持久化目录 ~/.yivpn-agent/yivpn-agent.mjs，可确保零第三方依赖离线调用 status 与 disconnect。

**Q: 我电脑里同时装了 Karing、Clash 或 v2rayN，运行 yivpn-agent-cli 会把原有系统代理弄乱吗？**

不会。运行 status 时 CLI 会检查 osSystemProxy 的 portListening、ownerProcess 与 externalConflict 字段。若检测到第三方代理端口处于活跃守护状态，connect --auto-trial --system-proxy 会自动跳过修改系统代理，仅启动 127.0.0.1:10808 本地端口供终端按需使用。

**Q: 桌面端本地 MCP (127.0.0.1:38419) 和无头模式下的 127.0.0.1:10808 有什么区别？**

127.0.0.1:10808 是基于 ed25519-v1 签名鉴权的本地 HTTP/SOCKS5 代理端口，适用于无头 Linux、Docker 或 WSL2 终端按环境变量按需走代理（提供 0 元 90 分钟 / 1 GiB 云端试用）；而 127.0.0.1:38419 是桌面客户端 YiVPN v1.0.14 暴露的本地 MCP 治理端口，供 YiPro 用户在 Cursor 或 Claude Code 中安全预览、应用并回滚 sing-box 1.14.3 分流规则。

**Q: 免费额度与 YiPro 方案分别支持多少台设备，价格如何？**

桌面端免费版免邮箱免绑卡即可享受每日 90 分钟活跃时长（断开即暂停计时，每日 00:00 UTC+8 重置）。升级 YiPro（¥19.90/月、¥49.90/季、¥159.90/年，支持支付宝）后支持最多 3 台设备并发全天候使用，并可选 ¥29.90/月起的独享住宅 IP 与桌面端本地 MCP 规则治理。

---

### 官方入口与延伸资源

- **完整原文**：[年终开发者 yivpn-agent-cli v2.2.1 与桌面端本地 MCP (127.0.0.1:38419) 自动化实践指南](https://yivpn.net/guides/year-end-agent-cli-mcp-automation-guide/)
- **中文教程中心**：[https://yivpn.net/guides/](https://yivpn.net/guides/) · [RSS 订阅](https://yivpn.net/guides/rss.xml)
- **下载客户端（每天免费 90 分钟，免注册）**：[https://yivpn.net/download/?ref=github-guides](https://yivpn.net/download/?ref=github-guides)
- **官方 Release 与 SHA-256 校验仓**：[yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **开源智能分流规则生成器**：[yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & 本地 MCP**：[yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
