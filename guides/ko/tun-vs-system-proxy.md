# Global TUN 가상 네트워크 카드 vs 시스템 프록시: 게임·디스코드 음성·Docker가 일반 VPN을 무시하는 이유

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ko/vs/tun-vs-system-proxy/)**.

- **Language**: `ko` (한국어) · **Cluster**: `comparison` · **Updated**: `2026-11-29`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Global TUN 시스템 프록시 차이, 디스코드 음성 VPN 안됨, Docker WSL2 VPN 우회, 스팀 게임 VPN 핑, Smart Split 국내 직결, YiVPN

## Key Takeaways (TL;DR)

- OS 기본 '시스템 프록시'는 브라우저 전용 안내 설정에 불과해 스팀 게임 클라이언트, 디스코드 WebRTC UDP 음성, Docker 데몬, WSL2 및 AI CLI 도구는 프록시를 건너뛰고 KT·SK브로드밴드·LG U+ 회선으로 직접 빠져나갑니다.
- YiVPN v1.0.14는 100% 오프라인 내장 sing-box 1.14.3 코어를 통해 L3 계층의 Global TUN(Windows Wintun / macOS utun / Android VpnService)을 구성하여, 별도 환경 변수 없이 모든 TCP·UDP·QUIC 패킷을 일괄 포착합니다.
- 해외망 저녁 피크 타임 패킷 손실에는 Hysteria2(ISRG Root X2 짧은 인증서 체인 + disablePathMTUDiscovery)가 유리하며, 사내·캠퍼스 방화벽이 UDP를 막는다면 VLESS+REALITY(TCP/443)로 전환해 안정적으로 연결할 수 있습니다.
- Global TUN과 Smart Split을 함께 쓰면 네이버·카카오톡·토스·국내 인터넷뱅킹과 사설 LAN은 초저지연 직결을 유지합니다. 회원가입 없이 매일 90분 무료 체험이 가능하며 YiPro($2.99/mo~)는 최대 3대 동시 접속을 지원합니다.

## Overview

**KT·SK브로드밴드·LG U+** 회선에서 일반 VPN이나 프록시 프로그램을 켜두고 작업할 때, 많은 게이머와 컨테이너 개발자들이 **“브라우저는 해외 IP로 잘 뜨는데, 스팀 해외 서버 게임 핑이 그대로이거나 디스코드 음성이 `RTC 연결 중`에서 멈추고, Docker·WSL2·CLI 에이전트는 계속 타임아웃이 난다”**는 문제를 겪습니다. 이는 **OS 시스템 프록시(System Proxy)**와 **Layer-3 Global TUN 가상 네트워크 카드**의 작동 계층 차이 때문에 발생합니다.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. 한눈에 보는 비교: Layer-3 Global TUN vs OS 시스템 프록시](https://yivpn.net/ko/vs/tun-vs-system-proxy/#comparison-table)
- [2. 왜 일반 프록시를 켜도 게임·디스코드 음성·Docker는 원래 회선으로 빠져나갈까?](https://yivpn.net/ko/vs/tun-vs-system-proxy/#why-system-proxy-is-ignored)
- [3. Layer-3 Global TUN과 Hysteria2 / VLESS+REALITY의 동작 원리](https://yivpn.net/ko/vs/tun-vs-system-proxy/#how-layer3-tun-works)
- [4. Smart Split 스마트 분할: 네이버·카카오톡·토스·국내 인터넷뱅킹은 초저지연 직결](https://yivpn.net/ko/vs/tun-vs-system-proxy/#smart-split-korea-direct)
- [5. 환경별 선택 가이드 및 매일 90분 무료 체험 안내](https://yivpn.net/ko/vs/tun-vs-system-proxy/#selection-guide-and-pricing)

## Copyable Diagnostic & Config Snippets

```powershell
# YiVPN v1.0.14 Windows MSI SHA-256 무결성 검증 (macOS DMG: 71fdabf0ca5303e1f45a4d8ea7376ebcf65fe308c9ae3cc754f3bda67bcff2fe)
Get-FileHash "$env:USERPROFILE\Downloads\YIVPN_1.0.14_x64.msi" -Algorithm SHA256
# 예상 해시: 412b78aa4affea582e04dc0ce0cb88bff765e0496e5be47e7479edfce9bbbdd2

# Global TUN 활성화 상태에서 WSL2 및 Docker 레지스트리 응답 확인
wsl -e curl -I https://registry-1.docker.io/v2/
```

```bash
export HTTP_PROXY="http://127.0.0.1:10808"
export HTTPS_PROXY="http://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.kr,.local"
```

## Quick FAQ

**Q: 웹 브라우저에서는 해외 사이트가 잘 열리는데, 왜 디스코드 음성 채널이나 스팀 게임, Docker만 VPN이 적용되지 않나요?**

Windows의 WinINet 시스템 프록시나 macOS 시스템 프록시는 주로 크롬·엣지·사파리 같은 브라우저만 참조합니다. 반면 게임 클라이언트, 디스코드 WebRTC UDP 음성, Docker 컨테이너, WSL2 가상 네트워크, CLI 에이전트는 OS 라우팅 테이블을 직접 타기 때문에 Layer-3 Global TUN 모드를 켜야만 트래픽이 정상 포착됩니다.

**Q: Global TUN을 켜면 네이버, 카카오톡, 토스, 국내 인터넷뱅킹 속도가 느려지거나 보안 경고로 막히지 않나요?**

막히지 않습니다. Global TUN의 'Global'은 내 PC의 모든 앱 트래픽을 검사 대상에 올린다는 뜻이지, 모든 사이트를 해외로 우회시킨다는 의미가 아닙니다. YiVPN의 Smart Split 엔진은 네이버·카카오톡·토스·국내 은행 및 .kr 도메인을 KT·SKB·LG U+ 원래 회선으로 직결(DIRECT) 처리합니다.

**Q: 게임이나 디스코드 음성 채팅 시 일반 HTTP 프록시보다 Global TUN + Hysteria2가 좋은 이유는 무엇인가요?**

일반 HTTP 시스템 프록시는 실시간 게임과 음성 채팅이 사용하는 UDP 프로토콜을 기본적으로 전달하지 못합니다. YiVPN의 Global TUN은 OS 네트워크 계층에서 UDP/QUIC 패킷을 그대로 수신하고, Hysteria2(ISRG Root X2 짧은 체인 및 disablePathMTUDiscovery 적용)로 손실 복구와 지연 시간을 최적화합니다.

**Q: 회사 PC에 관리자 권한이 없어 가상 네트워크 어댑터를 못 깔면 어떻게 되나요? 무료 체험 리셋 시간도 궁금합니다.**

관리자 권한이 제한된 환경에서는 YiVPN이 자동으로 시스템 프록시 또는 로컬 포트(127.0.0.1:10808) 모드로 안전하게 폴백합니다. 매일 90분 무료 이용권은 이메일·카드 등록 없이 사용 가능하며(연결 해제 시 타이머 정지), 매일 한국 시간 01:00 KST(16:00 UTC)에 초기화됩니다. 유료 YiPro는 $2.99/mo($6.99/quarter, $21.99/yr)에 최대 3대 동시 접속을 제공합니다.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Global TUN 가상 네트워크 카드 vs 시스템 프록시: 게임·디스코드 음성·Docker가 일반 VPN을 무시하는 이유](https://yivpn.net/ko/vs/tun-vs-system-proxy/)
- **한국어 Guides Hub**: [https://yivpn.net/ko/guides/](https://yivpn.net/ko/guides/) · [RSS Feed](https://yivpn.net/ko/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ko/download/?ref=github-guides](https://yivpn.net/ko/download/?ref=github-guides)
- **Official Website (한국어)**: [https://yivpn.net/ko/](https://yivpn.net/ko/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
