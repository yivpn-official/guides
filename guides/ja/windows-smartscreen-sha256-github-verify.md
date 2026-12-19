# Windows SmartScreenの青い警告画面が出たときの安全な確認手順：SHA-256ハッシュと公式GitHub検証

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ja/guides/windows-smartscreen-sha256-github-verify/)**.

- **Language**: `ja` (日本語) · **Cluster**: `dev` · **Updated**: `2026-12-19`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: Windows SmartScreen 警告, SHA-256 ハッシュ確認, YiVPN GitHub 検証, ポータブル版 zip, sing-box 1.14.3 オフライン, Smart Split 日本回線

## Key Takeaways (TL;DR)

- Windowsで新規公開のMSIインストーラを実行すると、Microsoft Defender SmartScreenの評判蓄積期間中に青い警告画面が表示されることがあります。
- 画面上の見た目だけで判断せず、公式ダウンロードページとGitHub Releases v1.0.14の双方から入手し、Get-FileHashやshasum -a 256でSHA-256ハッシュの完全一致を必ず確認してください。
- 管理者権限のないPCではポータブル版 YIVPN_1.0.14_x64_portable.zip を選択でき、全パッケージが sing-box 1.14.3 を100%オフライン内蔵しているため初回起動も安定しています。
- 登録不要で毎日90分間無料（01:00 JST / 16:00 UTC リセット）で利用でき、YiProは $2.99/月（$6.99/四半期・$21.99/年）で最大3台同時接続、Smart SplitによりPayPay・マイナポータル・国内ネット銀行も直結維持されます。

## Overview

Windows 10やWindows 11で新しいバージョンの `.msi` インストーラを実行した際、突然青い **Microsoft Defender SmartScreen** の画面（「WindowsによってPCが保護されました」）が表示され、操作を止めてしまった経験はないでしょうか。開発ツールやセキュリティソフトウェアを安全に導入するうえで重要なのは、警告画面を漠然と怖がることでも無条件に無視することでもなく、**「公式配布元とGitHub Releasesの二重確認」および「PowerShell等を用いたSHA-256ハッシュ値の完全照合」によってファイルの同一性を客観的に証明すること**です。

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Microsoft Defender SmartScreenが表示される仕組み](https://yivpn.net/ja/guides/windows-smartscreen-sha256-github-verify/#why-smartscreen-appears)
- [2. 公式ダウンロードとGitHub Releases v1.0.14のSHA-256照合手順](https://yivpn.net/ja/guides/windows-smartscreen-sha256-github-verify/#official-github-sha256-check)
- [3. 青い画面の安全な解除手順とポータブル版.zipの活用](https://yivpn.net/ja/guides/windows-smartscreen-sha256-github-verify/#safe-bypass-and-portable)
- [4. 日本環境での快適運用：Smart Splitによる国内サービス直結と通信制御](https://yivpn.net/ja/guides/windows-smartscreen-sha256-github-verify/#japan-smart-split-and-cli)

## Copyable Diagnostic & Config Snippets

```powershell
# Windows PowerShell で .msi およびポータブル版 .zip の SHA-256 を確認
Get-FileHash "$HOME\Downloads\YIVPN_1.0.14_x64.msi" -Algorithm SHA256
Get-FileHash "$HOME\Downloads\YIVPN_1.0.14_x64_portable.zip" -Algorithm SHA256

# macOS ターミナルで .dmg の SHA-256 を確認する場合
# shasum -a 256 ~/Downloads/YIVPN_1.0.14_universal.dmg
```

## Quick FAQ

**Q: YIVPN_1.0.14_x64.msi を開いたときに「WindowsによってPCが保護されました」と表示されるのはウイルスですか？**

いいえ、ウイルス検知ではありません。Microsoft Defender SmartScreenは新しいバージョンの実行ファイルに対してダウンロード実績の蓄積状況を確認するため、リリース直後は青い確認画面を表示することがあります。公式サイトまたはGitHub Releasesから取得し、SHA-256ハッシュ値が一致していれば「詳細情報 -> 実行」で安全に導入できます。

**Q: 会社のWindows端末でMSIのインストールが制限されている場合、どうすれば利用できますか？**

インストーラ不要の YIVPN_1.0.14_x64_portable.zip（13.18 MiB）をご利用ください。SHA-256ハッシュを照合したうえでユーザー権限内のフォルダに展開するだけで起動でき、sing-box 1.14.3 コアもオフラインで同梱されています。

**Q: SHA-256ハッシュ値が公式の一覧と1文字でも異なる場合はどうすべきですか？**

通信途中の破損または第三者による改ざんの可能性があるため、そのファイルは絶対に実行せず直ちに削除してください。再度公式ダウンロードページまたは公式GitHub Releasesから取得し直し、完全一致を確認したうえで実行してください。

**Q: 無料枠と有料プランの同時接続台数・料金体系を教えてください。**

無料枠はメールアドレスやクレジットカードの登録なしで毎日90分間（切断中は停止、毎日01:00 JST / 16:00 UTC リセット）利用できます。複数端末で常時利用する場合は、1つの16桁匿名アクティベーションコードで最大3台まで同時接続できる YiPro（$2.99/月・$6.99/四半期・$21.99/年）および専用住宅IP（$4.29/月〜）をご利用いただけます。

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Windows SmartScreenの青い警告画面が出たときの安全な確認手順：SHA-256ハッシュと公式GitHub検証](https://yivpn.net/ja/guides/windows-smartscreen-sha256-github-verify/)
- **日本語 Guides Hub**: [https://yivpn.net/ja/guides/](https://yivpn.net/ja/guides/) · [RSS Feed](https://yivpn.net/ja/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ja/download/?ref=github-guides](https://yivpn.net/ja/download/?ref=github-guides)
- **Official Website (日本語)**: [https://yivpn.net/ja/](https://yivpn.net/ja/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
