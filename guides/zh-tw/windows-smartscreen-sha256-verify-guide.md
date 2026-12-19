# Windows 安裝 .msi 彈出 SmartScreen 藍框點算？官方 GitHub 雙通道與 SHA-256 校驗教學

> **Canonical 完整原文**：本頁為 GitHub 速查版（含核心重點、章節直達目錄、指令範例與 FAQ），完整對比表格與最新更新請瀏覽官網原文：**[https://yivpn.net/zh-tw/guides/windows-smartscreen-sha256-verify-guide/](https://yivpn.net/zh-tw/guides/windows-smartscreen-sha256-verify-guide/)**

- **Language**: `zh-tw` (繁體中文) · **Cluster**: `dev` · **Updated**: `2026-12-19`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: Windows SmartScreen 藍框, MSI SHA-256 校驗, YiVPN GitHub 下載, 免安裝 portable.zip, 香港台灣 VPN 分流, sing-box 1.14.3 離線版

## 核心结论速览（TL;DR）

- Windows 安裝新發布的 .msi 出現 SmartScreen 藍框屬於憑證下載信譽累積期常見現象，切勿盲目忽略，應先核對 SHA-256 再點擊「更多資訊 -> 仍要執行」。
- 透過 YiVPN 官網下載頁與官方 GitHub Releases v1.0.14 雙通道獲取安裝檔，並以 PowerShell Get-FileHash 或 macOS shasum -a 256 確認 64 位雜湊完全一致。
- 公司電腦若無 .msi 系統管理員安裝權限，可改用官方 YIVPN_1.0.14_x64_portable.zip 免安裝版；全版本 100% 離線內建 sing-box 1.14.3，在 HKBN 或中華電信 HiNet 首次啟動不會卡住。
- 免註冊免信用卡每日享 90 分鐘免費活躍時長（香港與台北時間 00:00 / 16:00 UTC 重置）；YiPro 僅 $2.99/月（$6.99/季、$21.99/年）支援 3 台裝置同時連線，Smart Split 保 PayMe、FPS、八達通與台灣網銀直連。

## 摘要

在 Windows 10 或 Windows 11 下載安全軟體或開發者工具的 `.msi` 安裝檔時，不少人一雙擊就遇上全螢幕藍色 **Microsoft Defender SmartScreen** 警告框（「Windows 已保護您的電腦」），心裡難免會想：「到底點解會彈藍框？究竟安唔安全？」比起單憑直覺決定是否繼續，**最可靠的工程級做法是透過「官方官網 + GitHub Releases」雙通道比對 `SHA-256` 密碼學雜湊值，確認位元組級別零篡改後，再執行兩步放行或改用免安裝 `.zip` 版本。**

## 完整正文目录（直达官网对应章节）

- [1. 為甚麼會彈出 SmartScreen 藍框？何時應該放行或停止](https://yivpn.net/zh-tw/guides/windows-smartscreen-sha256-verify-guide/#why-smartscreen-triggers)
- [2. 官方 GitHub 雙通道與 YiVPN v1.0.14 SHA-256 完整校驗表](https://yivpn.net/zh-tw/guides/windows-smartscreen-sha256-verify-guide/#github-dual-channel-sha256)
- [3. Windows SmartScreen 兩步放行與 portable.zip 免安裝替代方案](https://yivpn.net/zh-tw/guides/windows-smartscreen-sha256-verify-guide/#two-step-bypass-and-portable)
- [4. 港台連線實務：Smart Split 保金融直連，雙協議與 CLI 兼顧穩定](https://yivpn.net/zh-tw/guides/windows-smartscreen-sha256-verify-guide/#hktw-smart-split-and-cli)

## 可直接复制的排查 / 配置命令

```powershell
# 1. Windows PowerShell 計算 .msi 或 portable.zip 的 SHA-256
Get-FileHash "$HOME\Downloads\YIVPN_1.0.14_x64.msi" -Algorithm SHA256
Get-FileHash "$HOME\Downloads\YIVPN_1.0.14_x64_portable.zip" -Algorithm SHA256

# 2. macOS Terminal 計算 .dmg 雜湊值
# shasum -a 256 ~/Downloads/YIVPN_1.0.14_universal.dmg
```

## 常见问题速答（FAQ）

**Q: 為甚麼在 Windows 10 或 11 安裝 YIVPN_1.0.14_x64.msi 時會彈出藍色 SmartScreen 視窗？**

Microsoft Defender SmartScreen 會針對新發布版本評估下載次數與累積信譽，獨立安全工具在發版初期較常觸發「Windows 已保護您的電腦」提示。這並不代表檔案受損或中毒，只要確認檔案來自 YiVPN 官方雙通道且 SHA-256 雜湊值完全相符，即可放心放行。

**Q: 如果在公司或學校電腦沒有 Administrator 權限執行 .msi，有甚麼替代方案？**

可直接從官方載點或 GitHub Releases 下載免安裝便攜版 YIVPN_1.0.14_x64_portable.zip（13.18 MiB），在驗證 SHA-256 後解壓至個人資料夾即可執行，無需寫入系統安裝目錄，亦同樣 100% 離線內建 sing-box 1.14.3 核心。

**Q: 為甚麼強調 100% 離線內建 sing-box 1.14.3 對香港與台灣用戶很重要？**

部分輕量代理客戶端在首次啟動時才會從外部鏡像拉取核心程式或規則庫，在受限網路或特定電信路線下容易卡在初始化畫面。YiVPN v1.0.14 將 sing-box 1.14.3 與分流規則完整打包進安裝檔，無論在 HKBN 香港寬頻還是中華電信 HiNet 環境都能解壓即連。

**Q: 一個帳號可以在電腦和手機上共用嗎？免費時長何時重置？**

免註冊即可使用每日 90 分鐘免費活躍時長，斷線時自動暫停計時，並於香港與台北時間每日 00:00（16:00 UTC）重置。若需常駐連線，YiPro 訂閱為 $2.99/月（$6.99/季、$21.99/年），一組 16 位匿名啟用碼可同時在 3 台裝置上線，亦可選配 $4.29/月起的專屬住宅 IP。

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Windows 安裝 .msi 彈出 SmartScreen 藍框點算？官方 GitHub 雙通道與 SHA-256 校驗教學](https://yivpn.net/zh-tw/guides/windows-smartscreen-sha256-verify-guide/)
- **繁體中文 Guides Hub**: [https://yivpn.net/zh-tw/guides/](https://yivpn.net/zh-tw/guides/) · [RSS Feed](https://yivpn.net/zh-tw/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/zh-tw/download/?ref=github-guides](https://yivpn.net/zh-tw/download/?ref=github-guides)
- **Official Website (繁體中文)**: [https://yivpn.net/zh-tw/](https://yivpn.net/zh-tw/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
