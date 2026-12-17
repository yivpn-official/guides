# Global TUN 사용 중 사내 인트라넷·가정용 NAS(Synology)·네트워크 프린터 연결이 안 될 때 우회 설정법

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ko/guides/lan-nas-printer-bypass-global-tun-ko/)**.

- **Language**: `ko` (한국어) · **Cluster**: `dev` · **Updated**: `2026-12-17`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: Global TUN NAS 연결, VPN 사내 인트라넷 우회, Synology SMB VPN 끊김, mDNS 프린터 우회, Smart Split 네이버 토스, YiVPN

## Key Takeaways (TL;DR)

- Global TUN 가상 네트워크 어댑터가 기본 경로(0.0.0.0/0)를 점유할 때 사설 IP 대역(RFC1918)과 .local(mDNS) 멀티캐스트 예외가 빠지면 Synology NAS(SMB)와 AirPrint 복합기가 먹통이 됩니다.
- YiVPN v1.0.14(100% 오프라인 내장 sing-box 1.14.3)는 오픈소스 singbox-smart-split으로 192.168.0.0/16·10.0.0.0/8·172.16.0.0/12·.local과 네이버·카카오톡·토스·국내 은행을 자동 DIRECT 직결합니다.
- 사내 인트라넷 대역이나 특정 내부 도메인을 추가해야 할 때는 데스크톱 로컬 MCP(127.0.0.1:38419, YIVPN_MCP_TOKEN 인증)의 preview_routing_rules로 사전 검증하고 문제 시 rollback_routing_rules로 즉시 복구할 수 있습니다.
- 회원가입·카드 등록 없이 매일 90분 무료(01:00 KST / 16:00 UTC 초기화, 연결 해제 시 일시 정지)로 테스트 가능하며, YiPro($2.99/월·$6.99/분기·$21.99/년)는 최대 3대 동시 접속을 지원합니다.

## Overview

재택근무나 개발 환경에서 `git`, Docker, Claude Code 같은 터미널 도구까지 빠짐없이 보호하려고 **Global TUN(레이어3 가상 어댑터)**을 켜면, 간혹 **"집에 있는 Synology NAS 네트워크 드라이브가 끊긴다"**, **"와이파이 프린터·복합기가 오프라인으로 뜬다"**, **"사내 인트라넷 웹페이지가 열리지 않는다"**는 문제가 발생합니다. **YiVPN v1.0.14**는 **`sing-box 1.14.3`** 코어를 100% 오프라인 내장하고 오픈소스 **`singbox-smart-split`**을 통합해, **KT·SK브로드밴드·LG U+** 환경에서도 사설망과 국내 금융·메신저를 끊김 없이 **직결(`DIRECT`)**로 분리합니다.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. 왜 Global TUN을 켜면 NAS·프린터·사내 인트라넷이 막힐까?](https://yivpn.net/ko/guides/lan-nas-printer-bypass-global-tun-ko/#why-tun-blocks-lan)
- [2. RFC1918·mDNS 우회와 국내 앱 직결을 보장하는 Smart Split 구조](https://yivpn.net/ko/guides/lan-nas-printer-bypass-global-tun-ko/#smart-split-rfc1918-mdns)
- [3. Windows · macOS 로컬 NAS 및 프린터 직결 검증 명령어](https://yivpn.net/ko/guides/lan-nas-printer-bypass-global-tun-ko/#verify-nas-printer-cli)
- [4. 사내 VPN·원격 서버 공존 팁과 헤드리스 CLI 대안](https://yivpn.net/ko/guides/lan-nas-printer-bypass-global-tun-ko/#corporate-vpn-and-headless-cli)

## Copyable Diagnostic & Config Snippets

```powershell
# Windows PowerShell: NAS(SMB 445)와 프린터(9100/631) 포트 및 로컬 라우트 확인
Test-NetConnection -ComputerName 192.168.0.50 -Port 445
Test-NetConnection -ComputerName 192.168.0.80 -Port 9100
arp -a | findstr "192.168.0"
route print 192.168.0.0
```

```bash
# macOS 터미널: NAS 핑/ARP 응답 및 AirPrint(mDNS) 브로드캐스트 탐지
ping -c 3 192.168.0.50
arp -a | grep "192.168.0"
dns-sd -B _ipp._tcp local.
```

## Quick FAQ

**Q: Global TUN을 켜면 집이나 사무실의 Synology NAS(\\192.168.0.50 또는 nas.local)가 열리지 않는 이유는 무엇인가요?**

일반 전체 터널 VPN은 모든 트래픽을 가상 NIC(Wintun/utun)로 보내기 때문에 사설 IP(RFC1918) 통신과 .local(UDP 5353 mDNS) 이름 풀이까지 해외 VPN 터널로 빨려 들어가 타임아웃이 발생합니다. YiVPN v1.0.14는 singbox-smart-split을 통해 사설 대역과 .local 멀티캐스트를 물리 랜카드로 자동 우회(DIRECT)합니다.

**Q: KT·SK브로드밴드·LG U+ 공유기 환경에서 네트워크 프린터나 AirPrint가 잡히지 않을 때는 어떻게 확인하나요?**

먼저 YiVPN에서 Smart Split 모드가 활성화되어 있는지 확인하고, 회사 VPN과 집 공유기 대역(예: 192.168.0.0/24 또는 192.168.1.0/24)이 서로 겹치지 않는지 점검해야 합니다. Windows에서는 Test-NetConnection과 arp -a, macOS에서는 dns-sd -B _ipp._tcp local. 명령으로 로컬 직결 여부를 바로 검증할 수 있습니다.

**Q: 사내 인트라넷 도메인을 우회 규칙에 추가하다가 전체 네트워크가 꼬이면 어떻게 되나요?**

YiVPN 데스크톱의 로컬 MCP 브리지(127.0.0.1:38419)를 활용하면 변경 전 preview_routing_rules로 영향 범위를 미리 확인하고, policyVersion 낙관적 락이 적용된 apply_routing_rules로 안전하게 반영한 뒤 이상 발생 시 rollback_routing_rules로 직전 정상 상태로 되돌릴 수 있습니다.

**Q: 데스크톱 PC, 노트북, 스마트폰 3대를 동시에 연결하면서 국내 금융 앱도 그대로 쓸 수 있나요?**

네. Smart Split 덕분에 네이버·카카오톡·토스(Toss)·국내 인터넷뱅킹은 로컬 한국 IP 직결을 유지합니다. 무료 체험은 매일 01:00 KST(16:00 UTC)마다 90분 활성 이용권이 초기화되며, 3대 동시 접속이 필요할 경우 YiPro($2.99/월·$6.99/분기·$21.99/년) 또는 전용 주거용 IP($4.29/월~)를 선택할 수 있습니다.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Global TUN 사용 중 사내 인트라넷·가정용 NAS(Synology)·네트워크 프린터 연결이 안 될 때 우회 설정법](https://yivpn.net/ko/guides/lan-nas-printer-bypass-global-tun-ko/)
- **한국어 Guides Hub**: [https://yivpn.net/ko/guides/](https://yivpn.net/ko/guides/) · [RSS Feed](https://yivpn.net/ko/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ko/download/?ref=github-guides](https://yivpn.net/ko/download/?ref=github-guides)
- **Official Website (한국어)**: [https://yivpn.net/ko/](https://yivpn.net/ko/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
