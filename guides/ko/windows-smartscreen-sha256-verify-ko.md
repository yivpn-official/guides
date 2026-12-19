# Windows MSI 설치 시 SmartScreen 파란 경고창 확인법 및 SHA-256 해시 무결성 검증 가이드

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ko/guides/windows-smartscreen-sha256-verify-ko/)**.

- **Language**: `ko` (한국어) · **Cluster**: `dev` · **Updated**: `2026-12-19`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: Windows SmartScreen 경고창, MSI SHA-256 해시 검증, YiVPN GitHub 다운로드, 무설치 portable.zip, sing-box 1.14.3 오프라인, 국내 금융 앱 Smart Split

## Key Takeaways (TL;DR)

- Windows 10/11에서 신규 버전 MSI를 실행할 때 나타나는 SmartScreen 파란 경고창은 파일 평판 누적 과정에서 흔히 발생하며, 반드시 SHA-256 검증 후 '추가 정보 -> 실행'으로 확인해야 합니다.
- 공식 다운로드 페이지와 GitHub Releases v1.0.14 이중 배포 채널을 통해 설치 파일을 받고, PowerShell Get-FileHash 또는 macOS shasum -a 256으로 64자리 해시 일치를 대조하세요.
- 관리자 설치 권한이 제한된 PC에서는 무설치 YIVPN_1.0.14_x64_portable.zip을 사용할 수 있으며, 전 플랫폼 패키지가 sing-box 1.14.3을 100% 오프라인 내장해 KT/SKB/LGU+ 환경에서도 즉시 연결됩니다.
- 회원가입·카드 없이 매일 90분 무료(01:00 KST / 16:00 UTC 초기화)로 검증 가능하며, YiPro($2.99/월·$6.99/분기·$21.99/연)는 최대 3대 동시 접속과 네이버·카카오톡·토스·국내 은행 DIRECT 직결을 제공합니다.

## Overview

Windows 10이나 Windows 11 PC에 새로운 `.msi` 설치 파일을 내려받아 실행할 때, **"Windows의 PC 보호"라는 파란색 SmartScreen 경고창**을 마주하면 누구나 한 번쯤 멈칫하게 됩니다. 보안 프로그램이나 개발자 도구를 PC에 들일 때 가장 안전하고 확실한 방법은 감으로 확인 버튼을 누르는 것이 아니라, **공식 홈페이지와 GitHub Releases 이중 배포 채널에서 내려받은 뒤 `SHA-256` 암호화 해시값을 직접 대조해 파일 무결성을 검증하는 것**입니다.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Windows SmartScreen 파란 경고창이 표시되는 이유](https://yivpn.net/ko/guides/windows-smartscreen-sha256-verify-ko/#why-smartscreen-warns)
- [2. 공식 홈페이지·GitHub v1.0.14 이중 배포 및 SHA-256 무결성 검증](https://yivpn.net/ko/guides/windows-smartscreen-sha256-verify-ko/#github-sha256-verification)
- [3. SmartScreen 안전 실행 절차와 무설치 portable.zip 대안](https://yivpn.net/ko/guides/windows-smartscreen-sha256-verify-ko/#smartscreen-safe-steps-and-portable)
- [4. 한국 데스크톱 최적화: Smart Split 직결 유지와 듀얼 프로토콜 전환](https://yivpn.net/ko/guides/windows-smartscreen-sha256-verify-ko/#korea-smart-split-and-cli)

## Copyable Diagnostic & Config Snippets

```powershell
# Windows PowerShell에서 .msi 및 포터블 .zip SHA-256 무결성 검사
Get-FileHash "$HOME\Downloads\YIVPN_1.0.14_x64.msi" -Algorithm SHA256
Get-FileHash "$HOME\Downloads\YIVPN_1.0.14_x64_portable.zip" -Algorithm SHA256

# macOS 터미널에서 .dmg SHA-256 확인 시
# shasum -a 256 ~/Downloads/YIVPN_1.0.14_universal.dmg
```

## Quick FAQ

**Q: Windows에서 YIVPN_1.0.14_x64.msi를 실행할 때 'Windows의 PC 보호' 파란 창이 뜨는 이유는 무엇인가요?**

Microsoft Defender SmartScreen은 바이러스 시그니처가 아니라 파일의 누적 다운로드 평판을 검사합니다. 새 버전이 막 배포된 초기에는 정상적인 보안 프로그램이라도 평판 데이터가 쌓일 때까지 파란 확인창이 표시될 수 있으므로, 공식 GitHub 해시값과 일치하는지 확인한 뒤 실행하면 안전합니다.

**Q: 회사나 학교 컴퓨터에서 관리자 권한이 없어 MSI 설치가 막혀 있을 때는 어떻게 하나요?**

별도 설치 과정이나 레지스트리 변경이 필요 없는 YIVPN_1.0.14_x64_portable.zip(13.18 MiB)을 내려받으시면 됩니다. SHA-256 해시를 확인한 뒤 사용자 폴더에 압축을 풀고 바로 실행할 수 있습니다.

**Q: PowerShell Get-FileHash 결과값이 공식 표와 한 글자라도 다르면 어떻게 해야 하나요?**

네트워크 전송 중 파일이 손상되었거나 비공식 경로에서 변조되었을 위험이 있으므로 절대 실행하지 말고 즉시 삭제해야 합니다. 공식 다운로드 페이지 또는 공식 GitHub Releases에서 다시 내려받아 해시가 100% 일치할 때만 설치하세요.

**Q: 무료 체험과 유료 YiPro 플랜의 동시 접속 대수 및 가격은 어떻게 되나요?**

매일 90분 무료 사용 시간은 가입이나 결제 수단 없이 바로 제공되며(연결 해제 시 타이머 일시 정지, 매일 01:00 KST / 16:00 UTC 초기화), 상시 사용 시 YiPro($2.99/월, $6.99/분기, $21.99/연)는 16자리 익명 활성화 코드 1개로 최대 3대 동시 접속을 지원하고 $4.29/월~ 전용 주거용 IP 옵션도 선택할 수 있습니다.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Windows MSI 설치 시 SmartScreen 파란 경고창 확인법 및 SHA-256 해시 무결성 검증 가이드](https://yivpn.net/ko/guides/windows-smartscreen-sha256-verify-ko/)
- **한국어 Guides Hub**: [https://yivpn.net/ko/guides/](https://yivpn.net/ko/guides/) · [RSS Feed](https://yivpn.net/ko/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ko/download/?ref=github-guides](https://yivpn.net/ko/download/?ref=github-guides)
- **Official Website (한국어)**: [https://yivpn.net/ko/](https://yivpn.net/ko/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
