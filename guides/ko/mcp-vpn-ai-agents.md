# MCP VPN이란 무엇인가? AI 에이전트가 스스로 네트워크 라우팅을 제어하는 새로운 방식

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ko/guides/mcp-vpn-ai-agents/)**.

- **Language**: `ko` (한국어) · **Cluster**: `ai` · **Updated**: `2026-12-07`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: MCP VPN, Claude Code MCP 프록시, yivpn-agent-cli v2.2.1, Cursor 네트워크 제어, 127.0.0.1:38419 MCP, YiVPN

## Key Takeaways (TL;DR)

- MCP VPN은 VPN 연결, 회선 진단, 스마트 분할 라우팅 규칙 제어를 Model Context Protocol(MCP) 도구로 노출해 Claude Code, Cursor, Codex 등 AI 에이전트가 통신 장애를 스스로 진단하고 복구하도록 설계한 구조입니다.
- Mode A(yivpn-agent-cli v2.2.1)는 앱 설치 없이 원격 SSH를 끊지 않는 127.0.0.1:10808 전용 바인딩과 Ed25519 키(~/.yivpn-agent/key.json), autoRestoreWatchdog, $0(90분/1GiB) 즉시 체험 및 11종 MCP 도구를 제공합니다.
- Mode B(YiVPN Desktop v1.0.14)는 127.0.0.1:38419 로컬 MCP 브리지에서 YIVPN_MCP_TOKEN 인증과 preview_routing_rules, policyVersion 낙관적 락 기반 apply_routing_rules, rollback_routing_rules를 지원합니다.
- 판교·강남 개발 환경에서도 singbox-smart-split을 통해 네이버·카카오·토스·국내 은행은 KT/SKB/LGU+ 로컬 직결을 유지하며, 매일 90분 무료(01:00 KST 초기화) 및 YiPro $2.99/월(3대 동시 접속)로 운영할 수 있습니다.

## Overview

판교와 강남의 개발 현장에서 **Claude Code**, **Cursor**, **Codex** 같은 AI 코딩 에이전트를 실무에 투입하다 보면, 코드 품질이 아니라 **해외 API 타임아웃·사내망 UDP 차단·특정 리전 패키지 다운로드 실패** 때문에 에이전트 작업이 멈추는 일이 잦습니다. **MCP VPN**은 100% 오프라인 내장형 `sing-box 1.14.3` 코어의 진단과 노드 전환, 스플릿 터널 규칙 제어를 **Model Context Protocol(MCP)** 도구로 추상화하여, AI 에이전트가 안전한 가드레일 안에서 스스로 네트워크 경로를 점검·조정하게 만드는 새로운 아키텍처입니다.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. MCP VPN의 핵심 개념과 Mode A / Mode B 비교](https://yivpn.net/ko/guides/mcp-vpn-ai-agents/#mcp-vpn-architecture-modes)
- [2. Mode A: SSH를 유지하는 헤드리스 CLI/MCP (yivpn-agent-cli v2.2.1)](https://yivpn.net/ko/guides/mcp-vpn-ai-agents/#mode-a-headless-cli)
- [3. Mode B: 데스크톱 MCP 브리지 (127.0.0.1:38419)와 안전 롤백](https://yivpn.net/ko/guides/mcp-vpn-ai-agents/#mode-b-desktop-bridge)
- [4. 한국 회선·생활 서비스 직결 및 요금제 안내](https://yivpn.net/ko/guides/mcp-vpn-ai-agents/#korea-smart-split-and-pricing)

## Copyable Diagnostic & Config Snippets

```bash
# 1. yivpn-agent-cli v2.2.1 다운로드 및 $0 (90분 / 1 GiB) 자동 체험 연결
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o ~/.yivpn-agent/yivpn-agent.mjs
node ~/.yivpn-agent/yivpn-agent.mjs connect --auto-trial --port 10808

# 2. Claude Code 또는 Cursor용 MCP stdio 서버 실행
npx -y github:yivpn-official/yivpn-agent-cli mcp
```

```json
{
  "mcpServers": {
    "yivpn-desktop": {
      "url": "http://127.0.0.1:38419/mcp",
      "headers": {
        "Authorization": "Bearer ${YIVPN_MCP_TOKEN}"
      }
    }
  }
}
```

## Quick FAQ

**Q: 기존 VPN CLI를 셸 스크립트로 호출하는 것과 MCP VPN은 무엇이 다른가요?**

단순 CLI 호출은 AI 에이전트가 터미널 출력 텍스트를 추측해 파싱해야 하고, 잘못된 라우팅 명령을 실행해도 사전 검증이나 자동 롤백 장치가 없습니다. MCP VPN은 preview_routing_rules로 변경 영향을 미리 확인하고 policyVersion 낙관적 락과 실패 시 자동 롤백까지 표준 JSON 스키마로 보장합니다.

**Q: 클라우드 VM이나 SSH로 접속한 리눅스 개발 서버에서 Mode A를 켜면 SSH 연결이 끊어지지 않나요?**

끊어지지 않습니다. yivpn-agent-cli v2.2.1은 OS 기본 게이트웨이를 덮어쓰지 않고 로컬 루프백(127.0.0.1:10808)에만 HTTP/SOCKS5 프록시를 엽니다. 또한 충돌 회피형 OS 프록시 가드와 autoRestoreWatchdog를 내장해 기존 SSH 세션과 도커 네트워크를 안전하게 보존합니다.

**Q: AI 에이전트가 로컬 MCP(127.0.0.1:38419)로 내 소스코드나 환경 변수 키를 읽을 위험은 없나요?**

없습니다. Mode B 로컬 브리지는 오직 네트워크 라우팅 상태 조회, 서버 목록 확인, 스플릿 룰 미리보기/적용/롤백 도구만 제공하며 YIVPN_MCP_TOKEN Bearer 인증이 필수입니다. 로컬 저장소 파일이나 API 비밀키는 네트워크 계층으로 전달되지 않습니다.

**Q: 한국 KT·SKB·LGU+ 회선에서 개발 도중 네이버, 카카오톡, 토스 뱅킹 접속이 막히지는 않나요?**

오픈소스 singbox-smart-split 규칙이 내장되어 있어 네이버, 카카오톡, 토스, 국내 시중 은행 및 사설 LAN 대역(192.168.0.0/16)은 한국 로컬 회선으로 직결(direct) 처리됩니다. 해외 LLM API와 개발 패키지 요청만 Hysteria2 또는 VLESS+REALITY 터널을 통과합니다.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [MCP VPN이란 무엇인가? AI 에이전트가 스스로 네트워크 라우팅을 제어하는 새로운 방식](https://yivpn.net/ko/guides/mcp-vpn-ai-agents/)
- **한국어 Guides Hub**: [https://yivpn.net/ko/guides/](https://yivpn.net/ko/guides/) · [RSS Feed](https://yivpn.net/ko/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ko/download/?ref=github-guides](https://yivpn.net/ko/download/?ref=github-guides)
- **Official Website (한국어)**: [https://yivpn.net/ko/](https://yivpn.net/ko/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
