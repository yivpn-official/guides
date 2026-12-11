# 雲端伺服器與 Docker 拉唔郁 GitHub／HuggingFace？一行指令唔斷 SSH 接入代理（yivpn-agent-cli）

> **Canonical 完整原文**：本頁為 GitHub 速查版（含核心重點、章節直達目錄、指令範例與 FAQ），完整對比表格與最新更新請瀏覽官網原文：**[https://yivpn.net/zh-tw/guides/linux-docker-github-proxy-agent-cli/](https://yivpn.net/zh-tw/guides/linux-docker-github-proxy-agent-cli/)**

- **Language**: `zh-tw` (繁體中文) · **Cluster**: `dev` · **Updated**: `2026-12-11`
- **Tested Environment**: Ubuntu 24.04 / Debian 12 / Windows 11 / macOS 15 · yivpn-agent-cli v2.2.1 · YiVPN v1.0.14
- **Keywords**: 雲端主機 GitHub 代理, Docker 拉取逾時, Linux 唔斷 SSH 代理, yivpn-agent-cli, HuggingFace 下載加速, YiVPN

## 核心结论速览（TL;DR）

- 在 AWS、GCP 雲端 VM 或經中華電信 HiNet／香港寬頻 HKBN 遠端連線的 Linux 主機上開啟全域 TUN 或系統代理，會改寫預設路由並直接令入站 SSH（TCP 22）斷線；必須改用僅綁定 127.0.0.1:10808 的無頭代理。
- yivpn-agent-cli v2.2.1（https://yivpn.net/vpn-api/yivpn-agent.mjs）以單一 ESM 執行檔運作，本機自動產生 Ed25519 金鑰（~/.yivpn-agent/key.json）並內建 autoRestoreWatchdog，執行 connect --auto-trial 即可免註冊啟用 $0（90 分鐘 / 1 GiB）試用。
- 透過 systemd 為 dockerd 設定代理並配合 docker build --network=host 與 --build-arg HTTPS_PROXY，同時以 NO_PROXY 保留雲端 Metadata 與本地鏡像站，即可流暢拉取 Docker Hub、GitHub 與 HuggingFace 模型。
- 本機桌面開發可用 YiVPN v1.0.14（127.0.0.1:38419 本地 MCP + Smart Split 保持 PayMe、轉數快 FPS、LINE Pay 與台港網銀直連），免費每日 90 分鐘（UTC+8 00:00 重置），YiPro $2.99/月起支援 3 台裝置並發。

## 摘要

無論你係從台灣 **中華電信 HiNet** 定係香港 **香港寬頻 HKBN** 連線到 **AWS**、**GCP** 等雲端 Linux 主機，部署容器或拉取開源權重時最常撞正 `git clone` 逾時、`docker pull` 卡死或者 `huggingface-cli` 中途斷線。好多開發者試過直接喺伺服器裝全域 VPN，點知一按連線，**SSH 終端機就即刻斷線失聯**。徹底解決方法非常明確：**唔好改動系統預設路由，改用 [yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli) `v2.2.1` 僅綁定本地迴環 `127.0.0.1:10808`，以零侵入方式為 Git、Docker 同 Python 工具鏈提供穩定加密通道。**

## 完整正文目录（直达官网对应章节）

- [一、點解 Linux 雲端主機唔可以開全域 TUN 或 --system-proxy？](https://yivpn.net/zh-tw/guides/linux-docker-github-proxy-agent-cli/#why-loopback-isolation-matters)
- [二、安裝 yivpn-agent-cli v2.2.1 並啟動 $0 無頭自動試用](https://yivpn.net/zh-tw/guides/linux-docker-github-proxy-agent-cli/#setup-yivpn-agent-cli)
- [三、為 Docker、GitHub 與 HuggingFace 精準注入代理與 NO_PROXY](https://yivpn.net/zh-tw/guides/linux-docker-github-proxy-agent-cli/#docker-and-huggingface-proxy)
- [四、配合桌面端 v1.0.14 本地 MCP 與港台 Smart Split 分流](https://yivpn.net/zh-tw/guides/linux-docker-github-proxy-agent-cli/#desktop-mcp-and-smart-split)

## 可直接复制的排查 / 配置命令

```bash
# 1. 建立目錄並下載 yivpn-agent-cli v2.2.1 單檔程式
mkdir -p ~/.yivpn-agent
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o ~/.yivpn-agent/yivpn-agent.mjs

# 2. 檢視檔案雜湊值（建議與官方 VPN API 文件公佈之 SHA-256 核對）
sha256sum ~/.yivpn-agent/yivpn-agent.mjs

# 3. 啟動 $0 免註冊自動試用（90 分鐘 / 1 GiB 額度），嚴格綁定 127.0.0.1:10808
node ~/.yivpn-agent/yivpn-agent.mjs connect --auto-trial --port 10808

# 4. 測試經本地代理存取 GitHub（本機內網檢查請附加 --noproxy "*"）
curl -fsSL -x http://127.0.0.1:10808 -I https://github.com
```

```bash
# --- 1. 終端機單次或工作階段加速 GitHub 與 HuggingFace ---
export HTTP_PROXY="http://127.0.0.1:10808"
export HTTPS_PROXY="http://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,169.254.169.254"

git clone https://github.com/open-webui/open-webui.git
huggingface-cli download meta-llama/Llama-3.2-1B-Instruct --local-dir ./llama-1b

# --- 2. 為 dockerd 守護行程設定代理（解決 docker pull 逾時） ---
sudo mkdir -p /etc/systemd/system/docker.service.d
cat <<'EOF' | sudo tee /etc/systemd/system/docker.service.d/http-proxy.conf
[Service]
Environment="HTTP_PROXY=http://127.0.0.1:10808"
Environment="HTTPS_PROXY=http://127.0.0.1:10808"
Environment="NO_PROXY=localhost,127.0.0.1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,169.254.169.254"
EOF
sudo systemctl daemon-reload && sudo systemctl restart docker

# --- 3. docker build 階段共享宿主機 127.0.0.1:10808 ---
docker build --network=host \
  --build-arg HTTP_PROXY=http://127.0.0.1:10808 \
  --build-arg HTTPS_PROXY=http://127.0.0.1:10808 \
  --build-arg NO_PROXY="localhost,127.0.0.1,169.254.169.254" \
  -t my-service:latest .
```

## 常见问题速答（FAQ）

**Q: 點解喺 AWS 或 GCP 雲端 Linux 主機開傳統 VPN，SSH 會即刻卡死斷線？**

傳統全域 VPN 會接管作業系統的預設路由（0.0.0.0/0），令由你本機（例如經 HiNet 或 HKBN）連入主機 TCP 22 的 SSH 回程封包被誤送入加密隧道，形成非對稱路由而即時失聯。yivpn-agent-cli 只監聽本機迴環位址 127.0.0.1:10808，完全唔改動核心路由表，SSH 連線 100% 唔會中斷。

**Q: 點解已經喺終端機 export HTTPS_PROXY，但 docker build 同 docker pull 依然逾時？**

因為實際負責拉取映像檔的係背景執行的 dockerd 守護行程，一般 Shell 環境變數唔會自動傳遞入去，亦唔會帶入容器建置網路。你需要在 /etc/systemd/system/docker.service.d/http-proxy.conf 為 dockerd 設定代理，並於執行 docker build 時加上 --network=host 及 --build-arg HTTPS_PROXY=http://127.0.0.1:10808。

**Q: yivpn-agent-cli 的身分驗證同異常退出的防護機制係點運作？**

yivpn-agent-cli v2.2.1 毋須電郵或密碼，首次執行會在本機自動生成 Ed25519 非對稱金鑰對（儲存於 ~/.yivpn-agent/key.json）完成裝置認證，並內建 autoRestoreWatchdog 守護程序：就算程式意外中止，都會自動清理殘留變數並還原連線狀態，唔會留低「死代理」整壞主機網路。

**Q: 每日免費額度幾時重置？YiPro 方案支援幾多部電腦同手機同時用？**

YiVPN 桌面版免註冊免綁卡即可享有每日 90 分鐘有效免費額度（斷線即暫停計時），並於每日台北／香港時間 00:00（UTC+8）重置。若要長期在雲端主機、筆電與手機跨裝置並發，可升級 YiPro（$2.99/月、$6.99/季、$21.99/年），一組啟動碼支援最多 3 台裝置同時在線。

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [雲端伺服器與 Docker 拉唔郁 GitHub／HuggingFace？一行指令唔斷 SSH 接入代理（yivpn-agent-cli）](https://yivpn.net/zh-tw/guides/linux-docker-github-proxy-agent-cli/)
- **繁體中文 Guides Hub**: [https://yivpn.net/zh-tw/guides/](https://yivpn.net/zh-tw/guides/) · [RSS Feed](https://yivpn.net/zh-tw/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/zh-tw/download/?ref=github-guides](https://yivpn.net/zh-tw/download/?ref=github-guides)
- **Official Website (繁體中文)**: [https://yivpn.net/zh-tw/](https://yivpn.net/zh-tw/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
