# 리눅스 서버 및 Docker 컨테이너에서 SSH 끊김 없이 명령어 한 줄로 프록시 연결하기 (yivpn-agent-cli)

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ko/guides/linux-docker-ssh-proxy-agent-cli-ko/)**.

- **Language**: `ko` (한국어) · **Cluster**: `dev` · **Updated**: `2026-12-13`
- **Tested Environment**: Ubuntu 24.04 / Debian 12 / Windows 11 / macOS 15 · yivpn-agent-cli v2.2.1 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: 리눅스 SSH 끊김 없는 VPN, Docker 프록시 설정, yivpn-agent-cli, HuggingFace GitHub 다운로드, 127.0.0.1:10808 프록시, KT SKB LG U+ 서버

## Key Takeaways (TL;DR)

- KT·SK브로드밴드·LG U+ 망에서 원격 Linux 서버나 클라우드 VM에 SSH로 붙은 상태에서 전역 TUN VPN을 켜면 기본 인터페이스가 바뀌어 SSH(TCP 22)가 즉시 끊기므로, 127.0.0.1:10808 루프백 프록시 방식이 필수입니다.
- yivpn-agent-cli v2.2.1은 sing-box 1.14.3 바이너리의 SHA-256 무결성 검증, 기존 프록시 포트 충돌을 감지하는 externalConflict 체크, 비정상 종료 시 자동 정리하는 autoRestoreWatchdog를 기본 제공합니다.
- 이메일 가입이나 카드 등록 없이 로컬 Ed25519 키페어 기반 ed25519-v1 $0 트라이얼(90분 / 1 GiB)로 즉시 GitHub, Docker Hub, HuggingFace, npm, PyPI를 테스트할 수 있습니다.
- 로컬 개발 PC에서는 YiVPN v1.0.14 데스크톱 앱과 로컬 MCP(127.0.0.1:38419) 및 Smart Split으로 네이버·카카오톡·토스를 국내 직결 유지하며, YiPro($2.99/월)는 최대 3대 동시 접속을 지원합니다.

## Overview

**KT·SK브로드밴드·LG U+** 회선에서 원격 Linux 서버나 클라우드 VM에 SSH로 접속해 개발하다 보면, `docker pull`, `git clone`, `huggingface-cli`, `npm install`, `pip install`이 해외 레지스트리 구간에서 멈추거나 타임아웃을 내는 경우가 잦습니다. 그렇다고 서버에 일반 VPN을 설치해 전역 터널을 올리면 **기본 네트워크 인터페이스가 하이재킹되면서 SSH 세션이 그 자리에서 끊겨버립니다.** 이 글에서는 [yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli) `v2.2.1`을 사용해 **SSH 끊김 없이 `127.0.0.1:10808` 로컬 프록시만 깔끔하게 띄우는 방법**을 정리합니다.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Linux VPS와 Docker 환경에서 전역 VPN이 SSH를 끊는 이유](https://yivpn.net/ko/guides/linux-docker-ssh-proxy-agent-cli-ko/#why-global-vpn-breaks-ssh)
- [2. yivpn-agent-cli v2.2.1 설치, SHA-256 검증 및 ed25519-v1 $0 트라이얼](https://yivpn.net/ko/guides/linux-docker-ssh-proxy-agent-cli-ko/#install-and-verify-agent-cli)
- [3. Docker Hub, GitHub, HuggingFace, npm/PyPI 프록시 및 NO_PROXY 구성](https://yivpn.net/ko/guides/linux-docker-ssh-proxy-agent-cli-ko/#docker-github-huggingface-proxy)
- [4. 데스크톱 로컬 MCP(127.0.0.1:38419)와 한국 서비스 Smart Split 연동](https://yivpn.net/ko/guides/linux-docker-ssh-proxy-agent-cli-ko/#desktop-mcp-and-smart-split)
- [5. 90분 무료 할당량(01:00 KST 리셋) 및 3대 동시 접속 요금제 안내](https://yivpn.net/ko/guides/linux-docker-ssh-proxy-agent-cli-ko/#free-quota-and-yipro-plans)

## Copyable Diagnostic & Config Snippets

```bash
# 1. yivpn-agent-cli v2.2.1 다운로드 및 파일 무결성 확인
mkdir -p ~/.yivpn-agent
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o ~/.yivpn-agent/yivpn-agent.mjs
sha256sum ~/.yivpn-agent/yivpn-agent.mjs

# 2. 충돌 점검(externalConflict 포함 상태 확인) 및 $0 ed25519-v1 트라이얼 연결 (127.0.0.1:10808)
node ~/.yivpn-agent/yivpn-agent.mjs status --json
node ~/.yivpn-agent/yivpn-agent.mjs connect --auto-trial --port 10808

# 3. SSH는 유지한 채 로컬 프록시로 GitHub 및 HuggingFace 응답 테스트
curl -fsSL -x http://127.0.0.1:10808 -I https://github.com
```

```bash
# 1. 현재 SSH 셸에서 GitHub, HuggingFace, npm, PyPI 작업에만 프록시 적용
export HTTP_PROXY="http://127.0.0.1:10808"
export HTTPS_PROXY="http://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,169.254.169.254,.kr"

git clone https://github.com/vllm-project/vllm.git
pip install --upgrade transformers
huggingface-cli download Qwen/Qwen2.5-1.5B-Instruct --local-dir ./qwen-1.5b

# 2. dockerd 데몬용 프록시 드롭인 설정 (docker pull 타임아웃 해결)
sudo mkdir -p /etc/systemd/system/docker.service.d
cat <<'EOF' | sudo tee /etc/systemd/system/docker.service.d/http-proxy.conf
[Service]
Environment="HTTP_PROXY=http://127.0.0.1:10808"
Environment="HTTPS_PROXY=http://127.0.0.1:10808"
Environment="NO_PROXY=localhost,127.0.0.1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,169.254.169.254,.kr"
EOF
sudo systemctl daemon-reload && sudo systemctl restart docker

# 3. docker build 시 호스트 127.0.0.1:10808 공유 (npm/pip 패키지 설치 포함)
docker build --network=host \
  --build-arg HTTP_PROXY=http://127.0.0.1:10808 \
  --build-arg HTTPS_PROXY=http://127.0.0.1:10808 \
  --build-arg NO_PROXY="$NO_PROXY" \
  -t my-ai-service:latest .
```

## Quick FAQ

**Q: 리눅스 서버에서 일반 VPN 클라이언트를 실행하면 왜 SSH 접속이 바로 끊어지나요?**

일반 데스크톱용 VPN은 운영체제의 기본 게이트웨이(0.0.0.0/0)를 가상 네트워크 인터페이스로 덮어씁니다. 그 결과 KT·SKB·LG U+ 로컬 PC에서 서버 TCP 22 포트로 들어온 SSH 응답 패킷이 원래 NIC가 아닌 VPN 터널로 빠져나가 비대칭 라우팅이 발생하며 즉시 연결이 끊깁니다. yivpn-agent-cli v2.2.1은 기본 라우팅 테이블을 전혀 건드리지 않고 127.0.0.1:10808 포트만 열어 SSH가 100% 유지됩니다.

**Q: yivpn-agent-cli의 ed25519-v1 무료 트라이얼은 가입이나 결제가 필요한가요?**

필요하지 않습니다. yivpn-agent-cli v2.2.1을 실행하면 로컬에 Ed25519 키페어(~/.yivpn-agent/key.json)를 생성하고 $0 무료 트라이얼(90분 / 1 GiB)을 즉시 발급받아 연결합니다. 서버의 sing-box 1.14.3 코어 다운로드 시에도 SHA-256 해시 검증을 수행합니다.

**Q: docker pull과 docker build가 터미널 HTTPS_PROXY 설정을 무시하고 타임아웃이 나는 이유는 무엇인가요?**

docker pull은 셸이 아니라 백그라운드에서 도는 dockerd 데몬이 처리하므로 /etc/systemd/system/docker.service.d/http-proxy.conf에 환경 변수를 등록해야 합니다. 또한 docker build 시에는 컨테이너 내부에서도 호스트의 127.0.0.1:10808에 접근할 수 있도록 --network=host와 --build-arg HTTPS_PROXY=http://127.0.0.1:10808을 함께 전달해야 합니다.

**Q: 데스크톱 무료 할당량 리셋 시간과 YiPro 동시 접속 기기 수는 어떻게 되나요?**

YiVPN 데스크톱 클라이언트는 가입·카드 없이 매일 90분의 활성 무료 시간(연결 해제 시 타이머 정지)을 제공하며, 매일 한국 시간 01:00 KST(16:00 UTC)에 자동 리셋됩니다. 리눅스 CLI와 개인 노트북·모바일을 함께 상시 운용하려면 YiPro($2.99/월, $6.99/분기, $21.99/년)에서 최대 3대 동시 접속을 사용할 수 있습니다.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [리눅스 서버 및 Docker 컨테이너에서 SSH 끊김 없이 명령어 한 줄로 프록시 연결하기 (yivpn-agent-cli)](https://yivpn.net/ko/guides/linux-docker-ssh-proxy-agent-cli-ko/)
- **한국어 Guides Hub**: [https://yivpn.net/ko/guides/](https://yivpn.net/ko/guides/) · [RSS Feed](https://yivpn.net/ko/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ko/download/?ref=github-guides](https://yivpn.net/ko/download/?ref=github-guides)
- **Official Website (한국어)**: [https://yivpn.net/ko/](https://yivpn.net/ko/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
