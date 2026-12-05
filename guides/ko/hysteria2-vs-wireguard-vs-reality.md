# Hysteria2 vs WireGuard vs VLESS+REALITY: 패킷 손실이 심한 해외망·모바일 5G에서 가장 빠른 프로토콜은?

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ko/guides/hysteria2-vs-wireguard-vs-reality/)**.

- **Language**: `ko` (한국어) · **Cluster**: `comparison` · **Updated**: `2026-12-05`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Hysteria2 WireGuard 비교, VLESS REALITY 속도, 5G CGNAT 패킷 손실, KT SKB LG U+ 해외망 지연, Smart Split 국내 직결, YiVPN

## Key Takeaways (TL;DR)

- 저녁 피크타임(20:00~24:00) KT·SK브로드밴드·LG U+ 국제망 혼잡이나 모바일 5G CGNAT 환경에서는 5%~15% 수준의 패킷 손실과 UDP QoS 스로틀링, PMTUD 블랙홀로 인해 일반 WireGuard 체감 속도가 급격히 떨어집니다.
- YiVPN v1.0.14의 Hysteria2는 QUIC 기반 혼잡 제어에 Let's Encrypt ISRG Root X2 단축 인증서 체인(RFC 9000 3× 증폭 제한 준수)과 disablePathMTUDiscovery: true(mode: auto)를 결합해 고손실 망에서도 안정적인 처리량을 유지합니다.
- 사내 방화벽, 공용 Wi-Fi 또는 특정 기지국이 UDP/443을 차단할 때는 표준 HTTPS 포트 기반 VLESS+REALITY(TCP/443 + Vision)로 전환해 TLS 1.3 세션을 끊김 없이 이어갈 수 있습니다.
- 오프라인 내장 sing-box 1.14.3과 Smart Split이 네이버·카카오톡·토스·국내 은행을 국내 직결(DIRECT)로 보호하며, 무가입 매일 90분 무료(01:00 KST / 16:00 UTC 초기화)와 YiPro $2.99/월(최대 3대 동시 접속)을 지원합니다.

## Overview

국내 인터넷 속도는 500Mbps~1Gbps에 달하지만, 저녁 8시 이후 **KT·SK브로드밴드·LG U+** 가정용 회선이나 이동통신 **5G CGNAT** 환경에서 해외 AI API, GitHub, 해외 개발 문서를 열 때 갑자기 응답이 멈추는 경험은 흔합니다. 이는 국내 회선 문제가 아니라 **국제망 구간의 5%~15% 패킷 손실**, **통신사 UDP QoS 스로틀링**, 그리고 **Path MTU 불일치** 때문입니다. 본 가이드에서는 동일한 해외 노드와 네트워크 손실 시뮬레이터(`0%` / `5%` / `15%`)를 기준으로 **WireGuard**, **Hysteria2(QUIC)**, **VLESS+REALITY(TCP/443)** 세 가지 프로토콜의 실측 성능을 비교하고, 한국 로컬 서비스를 방해하지 않는 최적 구성을 정리합니다.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. 국내 해외망 혼잡과 모바일 5G CGNAT에서 패킷 손실이 치명적인 이유](https://yivpn.net/ko/guides/hysteria2-vs-wireguard-vs-reality/#korea-isp-5g-loss)
- [2. 0% / 5% / 15% 패킷 손실 벤치마크: Hysteria2 vs WireGuard vs VLESS+REALITY](https://yivpn.net/ko/guides/hysteria2-vs-wireguard-vs-reality/#protocol-loss-benchmark)
- [3. YiVPN 프로토콜 엔지니어링: ISRG Root X2 단축 체인과 TCP/443 REALITY](https://yivpn.net/ko/guides/hysteria2-vs-wireguard-vs-reality/#yivpn-protocol-tuning)
- [4. Smart Split과 CLI/MCP 연동: 네이버·카카오·토스 직결 및 터미널 자동화](https://yivpn.net/ko/guides/hysteria2-vs-wireguard-vs-reality/#smart-split-cli-mcp)
- [5. 무료 90분 및 YiPro 3대 동시 접속 플랜 안내](https://yivpn.net/ko/guides/hysteria2-vs-wireguard-vs-reality/#free-and-yipro-plans)

## Copyable Diagnostic & Config Snippets

```json
{
  "outbounds": [
    {
      "type": "hysteria2",
      "tag": "hy2-optimized",
      "server_port": 443,
      "quic": {
        "disablePathMTUDiscovery": true
      },
      "tls": {
        "enabled": true,
        "alpn": ["h3"]
      }
    },
    {
      "type": "vless",
      "tag": "reality-tcp443",
      "server_port": 443,
      "flow": "xtls-rprx-vision",
      "tls": {
        "enabled": true,
        "reality": { "enabled": true }
      }
    }
  ]
}
```

```bash
# yivpn-agent-cli v2.2.1 로컬 프록시(127.0.0.1:10808) 기반 터미널 연결 확인
export HTTPS_PROXY="http://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1,.kr,naver.com,kakao.com,toss.im"

curl -o /dev/null -s -w "HTTP:%{http_code} TTFB:%{time_starttransfer}s\n" https://api.anthropic.com
```

## Quick FAQ

**Q: 국내 인터넷 속도 측정(NIA·Fast.com 국내)은 수백 Mbps인데 해외 AI나 GitHub만 유독 느린 이유는 무엇인가요?**

국내 구간은 대칭형 광랜으로 여유가 있지만, 저녁 시간대에는 KT·SK브로드밴드·LG U+의 해외 관문국(해저 케이블 및 피어링 구간)에서 패킷 손실(5%~15%)과 지터(Jitter)가 급증합니다. 또한 모바일 5G CGNAT 환경에서는 MTU 불일치와 UDP 대역폭 제한이 겹쳐 일반 VPN 터널이 쉽게 병목에 빠집니다.

**Q: Hysteria2의 ISRG Root X2 단축 인증서와 disablePathMTUDiscovery: true 설정은 어떤 역할을 하나요?**

ISRG Root X2 단축 인증서 체인은 QUIC 초기 핸드셰이크 응답 패킷 크기를 줄여 RFC 9000의 3배(3×) 주소 검증 증폭 제한 안에서 한 번에 연결을 성사시킵니다. 여기에 disablePathMTUDiscovery: true(mode: auto)를 적용하면 5G CGNAT이나 공유기 환경에서 ICMP 패킷이 차단되어 발생하는 MTU 블랙홀 현상을 피할 수 있습니다.

**Q: 평소에는 Hysteria2와 VLESS+REALITY 중 어떤 프로토콜을 쓰는 것이 좋나요?**

가정용 광랜(KT·SKB·LG U+)이나 5G 핫스팟처럼 UDP가 열려 있고 패킷 손실이 발생하는 환경에서는 Hysteria2가 압도적으로 빠른 실효 속도를 보여줍니다. 반대로 회사 보안망·학교 Wi-Fi·일부 공항/카페 네트워크처럼 UDP 자체를 막아두는 곳에서는 VLESS+REALITY(TCP/443)로 전환하는 것이 가장 안정적입니다.

**Q: VPN을 켠 상태에서 네이버, 카카오톡, 토스, 국내 인터넷뱅킹도 문제없이 작동하나요?**

네. YiVPN v1.0.14는 sing-box 1.14.3 기반 Smart Split을 기본 제공하므로 네이버, 카카오톡, 토스(Toss), 국내 주요 은행 앱과 .kr 도메인은 해외 노드를 거치지 않고 국내 회선으로 직접(DIRECT) 연결됩니다.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Hysteria2 vs WireGuard vs VLESS+REALITY: 패킷 손실이 심한 해외망·모바일 5G에서 가장 빠른 프로토콜은?](https://yivpn.net/ko/guides/hysteria2-vs-wireguard-vs-reality/)
- **한국어 Guides Hub**: [https://yivpn.net/ko/guides/](https://yivpn.net/ko/guides/) · [RSS Feed](https://yivpn.net/ko/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ko/download/?ref=github-guides](https://yivpn.net/ko/download/?ref=github-guides)
- **Official Website (한국어)**: [https://yivpn.net/ko/](https://yivpn.net/ko/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
