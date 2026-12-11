# Linuxサーバー・Docker環境でSSHを切断せずに1コマンドでプロキシを通す方法（yivpn-agent-cli）

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ja/guides/linux-docker-ssh-proxy-yivpn-agent-cli/)**.

- **Language**: `ja` (日本語) · **Cluster**: `dev` · **Updated**: `2026-12-11`
- **Tested Environment**: Ubuntu 24.04 / Debian 12 / Windows 11 / macOS 15 · yivpn-agent-cli v2.2.1 · YiVPN v1.0.14
- **Keywords**: Linux SSH プロキシ, Docker プロキシ設定, yivpn-agent-cli, HuggingFace ダウンロード高速化, 127.0.0.1:10808, YiVPN

## Key Takeaways (TL;DR)

- リモートLinuxサーバーやVPS上でOS全体のTUNやシステムプロキシを有効にするとデフォルトルートが書き換わり、受信SSH（TCP 22）が即座に切断されます。127.0.0.1:10808のみに限定バインドするヘッドレスプロキシが不可欠です。
- yivpn-agent-cli v2.2.1（https://yivpn.net/vpn-api/yivpn-agent.mjs）はローカル生成のEd25519鍵（~/.yivpn-agent/key.json）で認証し、connect --auto-trialだけで登録不要の$0（90分 / 1 GiB）試用を開始でき、autoRestoreWatchdogにより異常終了時も環境を自動復旧します。
- Dockerビルドやコンテナpullでは~/.docker/config.json・/etc/docker/daemon.json・docker build --build-argを組み合わせ、NO_PROXYでクラウド内部メタデータや国内ミラーを除外すると安全に高速化できます。
- ローカル開発PCではYiVPN Desktop v1.0.14（127.0.0.1:38419のMCPブリッジ＋Smart SplitでPayPay・マイナポータル・国内ネット銀行を直結維持）と連携でき、毎日90分無料（01:00 JSTリセット）、YiProは$2.99/月から最大3台同時接続に対応します。

## Overview

VPSやクラウド上のLinuxサーバーでDockerイメージのビルド、GitHubからの大規模リポジトリ取得、あるいはHuggingFaceのモデル重み（weights）のダウンロードを行う際、地域やネットワーク制限によって通信がタイムアウトするケースは少なくありません。ところが、安易にOS全体のVPNやシステムプロキシを有効にすると、**現在作業しているSSHセッションそのものが即座に切断**されてしまいます。本記事では、オープンソースの **[yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli) `v2.2.1`** を用い、**`127.0.0.1:10808` のループバック限定プロキシによってSSHを一切切らずにDocker・GitHub・HuggingFaceを通す実践手順**を解説します。

## Full Guide Outline (Deep Links to yivpn.net)

- [1. なぜLinuxサーバーでは 127.0.0.1:10808 ループバック分離が必須なのか](https://yivpn.net/ja/guides/linux-docker-ssh-proxy-yivpn-agent-cli/#why-loopback-isolation)
- [2. yivpn-agent-cli v2.2.1 の導入と $0 自動トライアル起動](https://yivpn.net/ja/guides/linux-docker-ssh-proxy-yivpn-agent-cli/#install-yivpn-agent-cli)
- [3. Docker（daemon.json / --build-arg）と HuggingFace の設定例](https://yivpn.net/ja/guides/linux-docker-ssh-proxy-yivpn-agent-cli/#docker-daemon-and-build-arg)
- [4. デスクトップ版 v1.0.14 のローカル MCP と国内サービス直結（Smart Split）](https://yivpn.net/ja/guides/linux-docker-ssh-proxy-yivpn-agent-cli/#desktop-mcp-and-smart-split)

## Copyable Diagnostic & Config Snippets

```bash
# 1. 作業ディレクトリを作成し、yivpn-agent-cli v2.2.1 を取得
mkdir -p ~/.yivpn-agent
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o ~/.yivpn-agent/yivpn-agent.mjs

# 2. SHA-256 ハッシュを出力し、公式ドキュメントのチェックサムと照合
sha256sum ~/.yivpn-agent/yivpn-agent.mjs

# 3. 登録不要の $0 トライアル（90分 / 1 GiB）を 127.0.0.1:10808 限定で起動
node ~/.yivpn-agent/yivpn-agent.mjs connect --auto-trial --port 10808

# 4. プロキシ経由の疎通確認（ローカル確認時は --noproxy "*" を使用）
curl -fsSL -x http://127.0.0.1:10808 -I https://github.com
```

```bash
# 1. /etc/docker/daemon.json（Docker Engine 23+ のデーモン側プロキシ設定）
sudo tee /etc/docker/daemon.json >/dev/null <<'EOF'
{
  "proxies": {
    "http-proxy": "http://127.0.0.1:10808",
    "https-proxy": "http://127.0.0.1:10808",
    "no-proxy": "localhost,127.0.0.1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,169.254.169.254"
  }
}
EOF
sudo systemctl restart docker

# 2. docker build 内で GitHub や PyPI を取得する場合は --network=host と --build-arg を指定
docker build --network=host \
  --build-arg HTTP_PROXY=http://127.0.0.1:10808 \
  --build-arg HTTPS_PROXY=http://127.0.0.1:10808 \
  --build-arg NO_PROXY="localhost,127.0.0.1,169.254.169.254" \
  -t llm-worker:latest .

# 3. 現在のシェルだけで HuggingFace のモデル重みを取得する例
HTTPS_PROXY="http://127.0.0.1:10808" huggingface-cli download Qwen/Qwen2.5-7B-Instruct --local-dir ./models/qwen-7b
```

## Quick FAQ

**Q: なぜLinux VPSで通常のVPNクライアントを起動するとSSH接続が切れるのですか？**

一般的なフルTUN型VPNはOSのデフォルトルート（0.0.0.0/0）を仮想NICへ切り替えるため、手元のPCからVPSのパブリックIP（TCP 22）へ届いたSSHパケットの戻り通信までトンネル側へ送られ、非対称ルーティングで通信が遮断されます。yivpn-agent-cliは127.0.0.1:10808のみを待ち受け、ルーティングテーブルを一切変更しないためSSHが切断されません。

**Q: Linuxサーバーでconnectコマンドを実行する際、--system-proxyを付けてはいけませんか？**

はい、LinuxクラウドVMやSSH作業中のサーバーでは--system-proxyを絶対に付けないでください。OS全体の環境変数やシステムプロキシ設定が書き換わると、クラウド監視エージェントやapt/yum、内部ヘルスチェックが誤作動する原因になります。対象コマンドへ明示的にHTTPS_PROXYを渡す運用が安全です。

**Q: Dockerのdaemon.jsonとdocker build --build-argはどちらを設定すべきですか？**

両方を用途別に設定するのが確実です。docker pullでベースイメージを取得する処理はdockerdデーモンが行うためdaemon.json（またはsystemdのEnvironment）でのプロキシ指定が必要であり、Dockerfile内のRUN命令でGitHubやHuggingFaceを取得するにはdocker build時の--network=hostと--build-arg HTTPS_PROXYの指定が必要です。

**Q: 無料利用枠のリセット時刻と、複数台での同時利用上限を教えてください。**

デスクトップ版は登録・カード不要で毎日90分間無料（切断でタイマー停止）で利用でき、毎日日本時間 01:00 JST（00:00 UTC+8）にリセットされます。常時稼働のサーバーや開発PC・スマホを併用する場合は、YiProプラン（$2.99/月・$6.99/四半期・$21.99/年）で最大3台まで同時接続できます。

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Linuxサーバー・Docker環境でSSHを切断せずに1コマンドでプロキシを通す方法（yivpn-agent-cli）](https://yivpn.net/ja/guides/linux-docker-ssh-proxy-yivpn-agent-cli/)
- **日本語 Guides Hub**: [https://yivpn.net/ja/guides/](https://yivpn.net/ja/guides/) · [RSS Feed](https://yivpn.net/ja/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ja/download/?ref=github-guides](https://yivpn.net/ja/download/?ref=github-guides)
- **Official Website (日本語)**: [https://yivpn.net/ja/](https://yivpn.net/ja/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
