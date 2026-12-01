# sing-box 1.14 智能分流规则实战：如何让国内网银与镜像直连、海外 AI 自动走代理

> **Canonical 完整原文**：本文为 GitHub 速查版（含核心结论、章节直达目录、命令片段与 FAQ），完整对比表格、图文步骤与最新更新请访问官网原文：**[https://yivpn.net/guides/singbox-smart-split-rules-tutorial/](https://yivpn.net/guides/singbox-smart-split-rules-tutorial/)**

- **Language**: `zh` (简体中文) · **Cluster**: `dev` · **Updated**: `2026-12-01`
- **Tested Environment**: Windows 11 / macOS 15 / Linux · 易VPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: sing-box 1.14 分流规则, singbox-smart-split, 国内网银镜像直连, AI工具自动走代理, sing-box DNS规则配置, 易VPN

## 核心结论速览（TL;DR）

- sing-box 1.14.3 已全面采用基于动作（action）的 route 与类型化 dns 服务器配置，抛弃了早期的 outbound 级联 DNS 旧语法，可彻底避免自建规则在升级后启动报错或引发 DNS 泄漏。
- 通过开源的 singbox-smart-split 规则集配合三层 Global TUN，可将工商银行、招商银行、支付宝、微信、内网 CIDR（192.168.0.0/16、10.0.0.0/8）与国内开源镜像（npmmirror.com、mirrors.tuna.tsinghua.edu.cn）锁定为 direct 直连。
- openai.com、claude.ai、generativelanguage.googleapis.com 与 github.com 等海外域名则在远端防污染解析后，自动经 Hysteria2 或 VLESS+REALITY（TCP/443）加密隧道转发。
- 易VPN v1.0.14 已将 sing-box 1.14.3 内核 100% 离线内置，零注册每日提供 90 分钟免费体验（北京时间 00:00 重置），YiPro ¥19.90/月起支持最多 3 台设备同时在线。

## 摘要

很多开发者在迁移到 **`sing-box 1.14.3`** 时，沿用了早年教程里的旧式 `dns` 出站或 `outbound` 级联分流模板，结果要么配置校验直接报错，要么出现**支付宝/网银被送进海外节点触发验证码**、**npm/pip 国内镜像拖慢十倍**，甚至 **Claude/OpenAI 遭遇本地 DNS 抢答**。核心解法是采用 **`sing-box 1.14` 现代 `route` + `dns` 架构**，结合开源项目 [singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split) 与三层 **Global TUN**，让国内金融、内网与镜像稳走 `direct`，海外 AI 与开发服务自动走加密代理。

## 完整正文目录（直达官网对应章节）

- [一、sing-box 1.14 现代分流架构与旧版写法的本质区别](https://yivpn.net/guides/singbox-smart-split-rules-tutorial/#singbox-114-modern-architecture)
- [二、国内直连 vs 海外代理：核心清单与路由策略对照](https://yivpn.net/guides/singbox-smart-split-rules-tutorial/#direct-vs-proxy-matrix)
- [三、sing-box 1.14.3 现代 route + dns 核心规则实战模板](https://yivpn.net/guides/singbox-smart-split-rules-tutorial/#modern-route-dns-config)
- [四、开箱即用方案：易VPN v1.0.14 离线内核与计费说明](https://yivpn.net/guides/singbox-smart-split-rules-tutorial/#yivpn-builtin-smart-split)

## 可直接复制的排查 / 配置命令

```json
{
  "dns": {
    "servers": [
      {
        "tag": "dns-local",
        "type": "local"
      },
      {
        "tag": "dns-remote",
        "type": "https",
        "server": "1.1.1.1",
        "detour": "proxy"
      }
    ],
    "rules": [
      {
        "domain_suffix": [
          "icbc.com.cn",
          "cmbchina.com",
          "alipay.com",
          "weixin.qq.com",
          "npmmirror.com",
          "mirrors.tuna.tsinghua.edu.cn",
          "mirrors.aliyun.com"
        ],
        "server": "dns-local"
      },
      {
        "rule_set": ["geosite-cn"],
        "server": "dns-local"
      },
      {
        "domain_suffix": [
          "openai.com",
          "claude.ai",
          "anthropic.com",
          "generativelanguage.googleapis.com",
          "github.com"
        ],
        "server": "dns-remote"
      }
    ],
    "final": "dns-remote",
    "strategy": "prefer_ipv4"
  },
  "route": {
    "default_domain_resolver": "dns-local",
    "auto_detect_interface": true,
    "rules": [
      { "action": "sniff" },
      { "protocol": "dns", "action": "hijack-dns" },
      { "ip_is_private": true, "outbound": "direct" },
      {
        "ip_cidr": ["192.168.0.0/16", "10.0.0.0/8"],
        "outbound": "direct"
      },
      {
        "domain_suffix": [
          "icbc.com.cn",
          "cmbchina.com",
          "alipay.com",
          "weixin.qq.com",
          "npmmirror.com",
          "mirrors.tuna.tsinghua.edu.cn",
          "mirrors.aliyun.com"
        ],
        "outbound": "direct"
      },
      {
        "rule_set": ["geosite-cn", "geoip-cn"],
        "outbound": "direct"
      },
      {
        "domain_suffix": [
          "openai.com",
          "claude.ai",
          "generativelanguage.googleapis.com",
          "github.com"
        ],
        "outbound": "proxy"
      }
    ],
    "final": "proxy"
  }
}
```

```bash
# 1. 验证国内镜像直连延迟与速度（应走本地宽带，不经过海外节点）
curl -o /dev/null -s -w "TUNA Mirror TTFB: %{time_starttransfer}s\n" https://mirrors.tuna.tsinghua.edu.cn/

# 2. 验证海外出口位置与 TLS 1.3 握手（Global TUN 下应返回代理地区 loc 而非 CN）
curl -s https://www.cloudflare.com/cdn-cgi/trace | grep -E "ip=|loc=|tls="
```

## 常见问题速答（FAQ）

**Q: 为什么旧版网上复制的 sing-box 分流配置到了 1.14.3 会报错或提示废弃字段？**

sing-box 从 1.11/1.12 起陆续废弃了旧式 outbound 类型 DNS、block/dns 出站以及字符串形式的 DNS server address，在 1.14.x 中统一使用 type 字段定义 DNS 服务器（如 local、https），并在 route.rules 中用 action: "sniff"、"hijack-dns" 与 route.default_domain_resolver 管理解析。

**Q: 开启分流后，工商银行、招商银行和支付宝真的不会经过海外节点吗？**

不会。只要命中了私有地址段、geoip-cn、geosite-cn 或明确的国内金融与镜像域名规则，数据包会在本地 L3 Global TUN 层面被路由至 direct 出站，直接走电信/联通/移动本地宽带，不产生海外绕行延迟也不会触发异地风控。

**Q: 清华源、阿里云镜像和 npmmirror 走直连时，GitHub 和 Claude Code 的命令行工具能正常走代理吗？**

可以。因为 Global TUN（Windows Wintun / macOS utun / Android VpnService）在操作系统网络层拦截全部进程流量，终端里的 npm install、pip、git clone 与 Claude Code 会先经过协议嗅探和域名匹配：npmmirror.com 走本地千兆直连，而 github.com 与 claude.ai 自动进入加密隧道。

**Q: 自己维护 sing-box 规则太麻烦，易VPN 客户端支持开箱即用吗？支持几台设备？**

支持。易VPN v1.0.14 已内置离线 sing-box 1.14.3 内核与开源 singbox-smart-split 规则引擎，安装后默认启用智能分流；零注册每日享 90 分钟免费时长（北京时间 00:00 重置），YiPro（¥19.90/月、¥49.90/季、¥159.90/年）支持 3 台设备同时在线，另有独享静态住宅 IP（¥29.90/月）。

---

### 官方入口与延伸资源

- **完整原文**：[sing-box 1.14 智能分流规则实战：如何让国内网银与镜像直连、海外 AI 自动走代理](https://yivpn.net/guides/singbox-smart-split-rules-tutorial/)
- **中文教程中心**：[https://yivpn.net/guides/](https://yivpn.net/guides/) · [RSS 订阅](https://yivpn.net/guides/rss.xml)
- **下载客户端（每天免费 90 分钟，免注册）**：[https://yivpn.net/download/?ref=github-guides](https://yivpn.net/download/?ref=github-guides)
- **官方 Release 与 SHA-256 校验仓**：[yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **开源智能分流规则生成器**：[yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & 本地 MCP**：[yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
