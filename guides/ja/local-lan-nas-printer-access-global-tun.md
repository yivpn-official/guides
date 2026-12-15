# テレワークで Global TUN 有効時も社内 LAN・Synology NAS・プリンターへ直結する設定ガイド

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ja/guides/local-lan-nas-printer-access-global-tun/)**.

- **Language**: `ja` (日本語) · **Cluster**: `dev` · **Updated**: `2026-12-15`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Global TUN 社内 LAN 接続, VPN Synology NAS アクセス, AirPrint VPN 印刷できない, RFC1918 Smart Split, PayPay マイナポータル VPN 直結, YiVPN テレワーク

## Key Takeaways (TL;DR)

- Global TUN はブラウザ以外の全通信（Git・Docker・SMB・印刷デーモン）を確実に保護できる反面、プライベート IP（RFC1918）や .local（mDNS）の除外設計が不完全だと自宅 NAS やプリンターを見失います。
- YiVPN v1.0.14（sing-box 1.14.3 を 100% オフライン内蔵）は、singbox-smart-split により 192.168.0.0/16・10.0.0.0/8・172.16.0.0/12・.local と PayPay / マイナポータル / 国内ネット銀行を自動的に DIRECT へルーティングします。
- Windows の Test-NetConnection / route print や macOS の arp -a / dns-sd コマンドを使えば、TUN 有効状態のまま NAS（SMB 445）やネットワークプリンター（IPP 631 / 9100）への直結経路を数秒で検証できます。
- アカウント登録・クレカ不要で毎日 90 分の無料枠（切断時は一時停止、毎日 01:00 JST / 16:00 UTC リセット）を利用可能。YiPro（$2.99/月・$6.99/四半期・$21.99/年）では最大 3 台まで同時接続できます。

## Overview

在宅勤務（テレワーク）で開発環境や海外 SaaS へ安全に接続するために **Global TUN（レイヤー3仮想 NIC）** を有効にすると、ブラウザだけでなく `git`、Docker、SSH、IDE まで丸ごと保護できる一方で、**「自宅の Synology NAS に SMB 接続できない」「AirPrint や複合機で印刷キューが止まる」「社内の別セグメントが見えない」** といったトラブルが起きがちです。本記事では、TUN による保護を維持したままローカル機器と日本国内サービスを直結させる仕組みと、PowerShell / macOS での検証手順を解説します。

## Full Guide Outline (Deep Links to yivpn.net)

- [1. なぜ Global TUN で NAS・プリンター・社内 LAN が見えなくなるのか](https://yivpn.net/ja/guides/local-lan-nas-printer-access-global-tun/#why-tun-breaks-lan)
- [2. YiVPN v1.0.14（sing-box 1.14.3）の自動バイパス設計](https://yivpn.net/ja/guides/local-lan-nas-printer-access-global-tun/#yivpn-smart-split-lan-design)
- [3. Windows / macOS での直結検証コマンド（NAS・プリンター疎通チェック）](https://yivpn.net/ja/guides/local-lan-nas-printer-access-global-tun/#verify-lan-nas-printer-cli)
- [4. 会社側 VPN との共存・二重トンネル時の注意点](https://yivpn.net/ja/guides/local-lan-nas-printer-access-global-tun/#corporate-vpn-subnet-note)

## Copyable Diagnostic & Config Snippets

```powershell
# Windows PowerShell：NAS (SMB 445) とプリンター (IPP 631 / RAW 9100) への疎通・経路確認
Test-NetConnection -ComputerName 192.168.1.50 -Port 445
Test-NetConnection -ComputerName 192.168.1.80 -Port 9100

# ARP テーブルとローカルルートが物理インターフェースを指しているか確認
arp -a
route print 192.168.1.0
```

```bash
# macOS ターミナル：NAS への Ping、ARP 解決、および AirPrint (mDNS) 応答確認
ping -c 3 192.168.1.50
arp -a | grep "192.168.1"

# AirPrint (_ipp._tcp) プリンターの検出テスト（Ctrl+C で終了）
dns-sd -B _ipp._tcp local.
```

## Quick FAQ

**Q: Global TUN をオンにした瞬間、自宅の Synology NAS（\\192.168.1.50 や diskstation.local）が開けなくなるのはなぜですか？**

通常のフル TUN VPN ではデフォルトルート（0.0.0.0/0）が仮想アダプタへ向けられるため、RFC1918 プライベートサブネットや .local（mDNS/Bonjour）の名前解決まで暗号化トンネルへ吸い込まれてしまいます。YiVPN v1.0.14 では singbox-smart-split によりプライベート IP 帯域とマルチキャスト/.local をローカルインターフェースへ直接フォールバックするため、SMB マウントが途切れません。

**Q: macOS や iPhone から AirPrint / ネットワークプリンターが見つかりません。確認すべきポイントは？**

AirPrint は IPv4 サブネット内の UDP 5353（mDNS）マルチキャストでプリンターを探索します。YiVPN の Smart Split モードが有効になっていること、および職場の開発用 VPN など他の仮想 NIC とサブネット（例：両方 192.168.1.0/24）が重複していないかを確認してください。

**Q: テレワーク中に海外開発 SaaS へ繋ぎながら、PayPay やマイナポータル、日本のネット銀行も同時に使えますか？**

はい。Smart Split はローカル LAN だけでなく、PayPay、マイナポータル、日本の主要メガバンク・ネット銀行のドメインを DIRECT（直結）へ自動振り分けします。海外の GitHub・ドキュメント・AI ツールだけが暗号化トンネルを通るため、二要素認証や不正ログイン判定を誘発しにくくなります。

**Q: 自宅デスクトップ PC、会社用ノート PC、スマホの 3 台を同時につなぎたい場合はどうすればいいですか？**

毎日 90 分の無料枠（毎日 01:00 JST / 16:00 UTC リセット）で動作検証した後、終日接続が必要であれば YiPro（$2.99/月、$6.99/四半期、$21.99/年）へアップグレードすると、1 つの認証コードで最大 3 台まで同時接続できます。

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [テレワークで Global TUN 有効時も社内 LAN・Synology NAS・プリンターへ直結する設定ガイド](https://yivpn.net/ja/guides/local-lan-nas-printer-access-global-tun/)
- **日本語 Guides Hub**: [https://yivpn.net/ja/guides/](https://yivpn.net/ja/guides/) · [RSS Feed](https://yivpn.net/ja/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ja/download/?ref=github-guides](https://yivpn.net/ja/download/?ref=github-guides)
- **Official Website (日本語)**: [https://yivpn.net/ja/](https://yivpn.net/ja/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
