# メールアドレス登録なしの16桁アクティベーションコード認証とは？個人情報漏洩リスクを最小化して3台で使う方法

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ja/guides/no-email-activation-code-privacy-5-devices/)**.

- **Language**: `ja` (日本語) · **Cluster**: `crossborder` · **Updated**: `2026-12-13`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: メール登録なし VPN, 16桁 アクティベーションコード VPN, 情報漏洩対策 VPN, 3台同時接続 VPN, PayPay マイナポータル Smart Split, YiVPN

## Key Takeaways (TL;DR)

- メールアドレスやパスワードを登録する一般的なVPNは、サービス側の認証データベースが流出した際に他サービスのアカウント乗っ取り（リスト型攻撃）や請求情報との紐付けリスクを抱えます。
- YiVPN v1.0.14はメールアドレス・電話番号・クレジットカードの事前登録を一切不要とし、インストール直後から毎日90分のアクティブ無料枠（毎日 01:00 JST / 16:00 UTC リセット、切断時タイマー停止）を利用できます。
- 有料プランYiPro（$2.99/月・$6.99/四半期・$21.99/年、専用住宅IPオプション $4.29/月〜）では、個人情報を紐付けない16桁アクティベーションコード（YIVP-XXXX-XXXX-XXXX）1つで最大3台まで同時接続できます。
- 100%オフライン内蔵の sing-box 1.14.3 と singbox-smart-split により、NTTフレッツ光・auひかり・NURO光などの環境でもPayPay・マイナポータル・国内ネット銀行・Radiko・TVerを自動直結（DIRECT）に保てます。

## Overview

VPNを導入する目的は「通信のプライバシーを守ること」であるにもかかわらず、多くのサービスでは利用開始前に**メールアドレス・パスワード・クレジットカード情報**の登録が求められます。もし運営側の会員データベースが侵害された場合、メールアドレスと利用履歴や決済情報が紐付き、他サービスへのパスワードリスト攻撃やフィッシング被害につながるおそれがあります。個人情報を一切預けずに安全性を高める有効な手段が、**登録不要の16桁アクティベーションコード認証**です。本記事では、情報漏洩リスクを最小化しながら最大3台で運用する方法を詳しく解説します。

## Full Guide Outline (Deep Links to yivpn.net)

- [1. なぜVPNにメールアドレスと決済情報を渡さない方が安全なのか](https://yivpn.net/ja/guides/no-email-activation-code-privacy-5-devices/#why-no-email-matters)
- [2. 16桁アクティベーションコードと毎日90分無料枠（01:00 JSTリセット）の仕組み](https://yivpn.net/ja/guides/no-email-activation-code-privacy-5-devices/#activation-code-and-free-tier)
- [3. 100%オフライン内蔵 sing-box 1.14.3 と SHA-256 によるローカル検証](https://yivpn.net/ja/guides/no-email-activation-code-privacy-5-devices/#offline-core-and-sha256)
- [4. 日本の生活インフラを止めない Smart Split（PayPay・マイナポータル・銀行直結）](https://yivpn.net/ja/guides/no-email-activation-code-privacy-5-devices/#japan-smart-split)
- [5. PC・サブ端末・スマホの「最大3台同時接続」運用ベストプラクティス](https://yivpn.net/ja/guides/no-email-activation-code-privacy-5-devices/#three-device-best-practices)

## Copyable Diagnostic & Config Snippets

```powershell
# Windows 11/10 PowerShell：公式インストーラのSHA-256チェックサム確認
Get-FileHash "$env:USERPROFILE\Downloads\YIVPN_1.0.14_x64.msi" -Algorithm SHA256
# 期待値: 412B78AA4AFFEA582E04DC0CE0CB88BFF765E0496E5BE47E7479EDFCE9BBBDD2
```

```bash
# macOS Terminal：Universal DMGのSHA-256検証と接続後の出口確認
shasum -a 256 ~/Downloads/YIVPN_1.0.14_universal.dmg
# 期待値: 71fdabf0ca5303e1f45a4d8ea7376ebcf65fe308c9ae3cc754f3bda67bcff2fe

curl -s https://www.cloudflare.com/cdn-cgi/trace | grep -E "ip=|loc=|tls="
```

## Quick FAQ

**Q: メールアドレスを登録しないと、16桁アクティベーションコードはどうやって管理・保護すればよいですか？**

YIVP-XXXX-XXXX-XXXX 形式の16桁コードは個人メールと紐付かないため、パスワードマネージャー（Bitwardenや1Passwordなど）または暗号化メモに控えを保管しておくことをおすすめします。再発行メールが届かない設計こそが、万一のデータベース侵害時にも身元を特定されない最大の防御になります。

**Q: 本当に登録なしで毎日90分無料で使えますか？リセット時刻とカウント仕様を教えてください。**

はい。YiVPN v1.0.14をインストールして起動すれば、アカウント作成やカード入力なしで毎日90分の無料接続枠を使えます。タイマーが進むのはVPNを実際に接続している間だけで、切断すると即座に一時停止します。残時間は毎日日本時間 01:00 JST（16:00 UTC）に90分へ自動リセットされます。

**Q: YiProの16桁コード1つで、最大何台のパソコンやスマホを同時に接続できますか？**

YiPro（$2.99/月、$6.99/四半期、$21.99/年）は、1つの16桁アクティベーションコードでWindows PC・Mac・Androidスマートフォンなど最大3台の同時接続に対応しています。端末を買い替えた場合は既存の接続スロットを切り替えて再利用できます。

**Q: VPNを接続したままPayPay、マイナポータル、日本のネット銀行、RadikoやTVerを使っても弾かれませんか？**

YiVPNはGlobal TUNと連動する singbox-smart-split を標準搭載しており、PayPay・マイナポータル・国内銀行アプリ・Radiko・TVerなどの日本国内向け通信は自動的にNTTフレッツ光やauひかり、NURO光などローカル回線へ直結（DIRECT）されます。海外サービスや公衆Wi-Fiの通信だけを安全に暗号化できます。

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [メールアドレス登録なしの16桁アクティベーションコード認証とは？個人情報漏洩リスクを最小化して3台で使う方法](https://yivpn.net/ja/guides/no-email-activation-code-privacy-5-devices/)
- **日本語 Guides Hub**: [https://yivpn.net/ja/guides/](https://yivpn.net/ja/guides/) · [RSS Feed](https://yivpn.net/ja/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ja/download/?ref=github-guides](https://yivpn.net/ja/download/?ref=github-guides)
- **Official Website (日本語)**: [https://yivpn.net/ja/](https://yivpn.net/ja/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
