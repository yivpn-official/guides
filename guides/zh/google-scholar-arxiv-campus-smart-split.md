# 高校科研党必备：Google Scholar、arXiv、Overleaf 与校园网/知网共存分流指南

> **Canonical 完整原文**：本文为 GitHub 速查版（含核心结论、章节直达目录、命令片段与 FAQ），完整对比表格、图文步骤与最新更新请访问官网原文：**[https://yivpn.net/guides/google-scholar-arxiv-campus-smart-split/](https://yivpn.net/guides/google-scholar-arxiv-campus-smart-split/)**

- **Language**: `zh` (简体中文) · **Cluster**: `crossborder` · **Updated**: `2026-12-13`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Google Scholar 分流, Overleaf 加速, arXiv 校园网共存, 知网校园网直连, Zotero 文献同步, 易VPN 智能分流

## 核心结论速览（TL;DR）

- 高校科研日常需要同时访问校园网认证页、知网（CNKI）、万方、维普与清华 TUNA/中科大镜像，以及 Google Scholar、arXiv、Overleaf、IEEE Xplore 等海外学术平台，开启全局代理往往导致校内图书馆权限失效。
- 易VPN v1.0.14（100% 离线内置 sing-box 1.14.3）通过 Global TUN + singbox-smart-split 自动将 .edu.cn、知网、万方、维普与国内开源镜像保持直连（DIRECT），海外学术文献与 LaTeX 云端编译毫秒级走加密通道。
- 针对教学楼严苛防火墙与宿舍晚高峰 UDP 限速，可在 Hysteria2（ISRG Root X2 短证书链 + disablePathMTUDiscovery: true）与 VLESS+REALITY（TCP/443 Vision）间一键切换。
- 免注册免绑卡即可每日使用 90 分钟免费活跃时长（断开即暂停计时，北京时间 00:00 重置）；YiPro 支持 ¥19.90/月（¥49.90/季、¥159.90/年，支付宝付款）解锁 3 台设备并发，覆盖实验室台式机、笔记本与平板。

## 摘要

写论文、做实验的高校同学几乎每天都在经历同一种网络割裂：**一边要用校园网认证登录、从知网（CNKI）或校内图书馆下载中文文献、用清华 TUNA / 中科大镜像安装 Python 依赖；另一边又要高频打开 Google Scholar 查引用、去 arXiv 看最新预印本、在 Overleaf 上实时编译 LaTeX，并用 Zotero 同步题录与 PDF。** 一旦开启传统全局 VPN，知网立刻失去机构 IP 权限、镜像下载降速甚至校园网掉线；关掉 VPN，Google Scholar 与 Overleaf 又直接转圈超时。本文提供一套开箱即用的校园科研共存分流方案。

## 完整正文目录（直达官网对应章节）

- [一、科研场景为什么最怕「全局代理」与「纯系统代理」](https://yivpn.net/guides/google-scholar-arxiv-campus-smart-split/#campus-network-conflicts)
- [二、零折腾部署：易VPN 智能分流与校园网 Captive Portal 放行](https://yivpn.net/guides/google-scholar-arxiv-campus-smart-split/#smart-split-and-captive-portal)
- [三、Overleaf 实时编译、Zotero 文献抓取与终端工具共存](https://yivpn.net/guides/google-scholar-arxiv-campus-smart-split/#overleaf-zotero-and-cli)
- [四、教学楼与宿舍晚高峰选路：Hysteria2 与 VLESS+REALITY](https://yivpn.net/guides/google-scholar-arxiv-campus-smart-split/#campus-protocol-selection)
- [五、每日 90 分钟免费额度与笔记本/实验室/平板 3 台并发](https://yivpn.net/guides/google-scholar-arxiv-campus-smart-split/#free-tier-and-three-devices)

## 可直接复制的排查 / 配置命令

```bash
# 实验室 Linux/macOS 终端验证：校园网与国内镜像直连，海外学术站走本地代理（127.0.0.1:10808）
export HTTP_PROXY="http://127.0.0.1:10808"
export HTTPS_PROXY="http://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.edu.cn,.cnki.net,.tuna.tsinghua.edu.cn,.ustc.edu.cn"

# 验证 1：清华镜像直连响应与本地延迟
curl -I --max-time 5 https://mirrors.tuna.tsinghua.edu.cn/pypi/web/simple/

# 验证 2：arXiv 与 Overleaf 连通性检测
curl -I --max-time 8 https://arxiv.org/abs/1706.03762
```

## 常见问题速答（FAQ）

**Q: 打开 VPN 后，为什么知网（CNKI）提示「您当前IP不在机构订购范围内」或校园网认证页打不开？**

因为传统全局代理把所有流量都送往海外出口 IP，导致校园网认证网关（Captive Portal）无法识别内网终端，也让知网、万方、维普失去了学校图书馆的校内 IP 授权。开启易VPN 内置的 Smart Split 智能分流后，.edu.cn、校内网关网段以及知网/万方/维普全部默认直连（DIRECT），校内机构下载权限不会受到任何影响。

**Q: 校园网需要网页弹窗认证（Dr.COM 或深澜等 Captive Portal），应该先认证还是先开 VPN？**

请务必先连上宿舍或教学楼 Wi-Fi，在浏览器中完成校园网 Captive Portal 弹窗认证并确认能正常访问校内网页后，再点击开启易VPN。这样不仅能顺畅下发校内路由，也能避免认证页面被虚拟网卡 DNS 接管而超时。

**Q: Overleaf 实时编译 PDF 总是转圈、Zotero 批量抓取文献元数据失败怎么解决？**

Overleaf 编辑器的代码同步与 PDF 预览依赖长连接 WebSocket，对跨境丢包非常敏感；Zotero 客户端与浏览器插件则常受系统代理不生效的影响。开启易VPN 的 Global TUN（三层虚拟网卡）并选择低延迟节点后，桌面端 Zotero、Overleaf WebSocket 与命令行 LaTeX 工具都会被透明接管。

**Q: 每日 90 分钟免费时长足够日常科研吗？多台设备（实验室主机+笔记本+平板）怎么用？**

易VPN 每日提供 90 分钟「活跃连接时长」，断开即暂停计时，每天北京时间 00:00（16:00 UTC）自动重置，非常适合每天集中检索 Google Scholar、下载 arXiv 预印本或同步文献。如果需要全天挂着 Overleaf 写论文或同时登录实验室台式机、随身笔记本与平板，可选择 ¥19.90/月（¥49.90/季、¥159.90/年）的 YiPro，支持 3 台设备并发。

---

### 官方入口与延伸资源

- **完整原文**：[高校科研党必备：Google Scholar、arXiv、Overleaf 与校园网/知网共存分流指南](https://yivpn.net/guides/google-scholar-arxiv-campus-smart-split/)
- **中文教程中心**：[https://yivpn.net/guides/](https://yivpn.net/guides/) · [RSS 订阅](https://yivpn.net/guides/rss.xml)
- **下载客户端（每天免费 90 分钟，免注册）**：[https://yivpn.net/download/?ref=github-guides](https://yivpn.net/download/?ref=github-guides)
- **官方 Release 与 SHA-256 校验仓**：[yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **开源智能分流规则生成器**：[yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & 本地 MCP**：[yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
