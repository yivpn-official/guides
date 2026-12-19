# Como verificar instaladores no Windows e Android com SHA-256 e baixar direto do GitHub Releases oficial

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/pt/guides/verificar-sha256-download-github-releases/)**.

- **Language**: `pt` (Português) · **Cluster**: `dev` · **Updated**: `2026-12-19`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: verificar SHA-256 Windows, Get-FileHash instalador VPN, GitHub Releases YiVPN, SmartScreen Windows instalador, verificar APK SHA-256 Android, sing-box 1.14.3 offline

## Key Takeaways (TL;DR)

- A verificação por hash SHA-256 garante bit a bit que o arquivo baixado (MSI, ZIP portátil, DMG ou APK) é idêntico ao binário compilado pelos mantenedores, evitando espelhos adulterados e downloads corrompidos.
- O YiVPN v1.0.14 oferece distribuição em canal duplo (site oficial e GitHub Releases v1.0.14) e embarca o núcleo sing-box 1.14.3 100% offline, sem baixar componentes externos após a instalação.
- No Windows 11/10, o comando nativo Get-FileHash valida o arquivo em segundos, enquanto o pacote portátil .zip permite executar sem alterar o registro; avisos iniciais do SmartScreen são comuns em builds novos.
- Após validar o instalador, o Smart Split mantém Pix, Gov.br, Nubank, Itaú e MB WAY no link direto da Claro, Vivo, Oi, MEO ou NOS, com 90 minutos grátis por dia (13:00 BRT / 16:00 Lisboa) ou 3 dispositivos por $2.99/mês.

## Overview

Sites de download de terceiros e anúncios clonados costumam distribuir instaladores empacotados com adware ou versões modificadas de clientes VPN. Para usuários técnicos e desenvolvedores no Brasil e em Portugal, a forma mais segura de evitar binários adulterados é baixar pelos canais oficiais e conferir a soma criptográfica **SHA-256** antes de executar o pacote. Neste guia prático, mostramos como validar os instaladores do **YiVPN v1.0.14** no Windows, macOS e Android comparando o arquivo local com o **GitHub Releases** oficial.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Distribuição em canal duplo e hashes SHA-256 oficiais do YiVPN v1.0.14](https://yivpn.net/pt/guides/verificar-sha256-download-github-releases/#official-sha256-table)
- [2. Como verificar no Windows com Get-FileHash, SmartScreen e versão portátil .zip](https://yivpn.net/pt/guides/verificar-sha256-download-github-releases/#verify-windows-powershell)
- [3. Verificação no macOS (shasum) e no Android / Linux (sha256sum)](https://yivpn.net/pt/guides/verificar-sha256-download-github-releases/#verify-macos-android-linux)
- [4. Núcleo offline sing-box 1.14.3 e Smart Split para Pix, Gov.br e MB WAY](https://yivpn.net/pt/guides/verificar-sha256-download-github-releases/#offline-core-and-smart-split)
- [5. Teste gratuito diário de 90 minutos e plano YiPro para 3 dispositivos](https://yivpn.net/pt/guides/verificar-sha256-download-github-releases/#free-tier-and-yipro)

## Copyable Diagnostic & Config Snippets

```powershell
# Verificar o instalador Windows (.msi) e comparar automaticamente com o hash oficial
$hash = (Get-FileHash "$env:USERPROFILE\Downloads\YIVPN_1.0.14_x64.msi" -Algorithm SHA256).Hash.ToLower()
$expected = "412b78aa4affea582e04dc0ce0cb88bff765e0496e5be47e7479edfce9bbbdd2"
Write-Output "Hash local : $hash"
Write-Output "Confere?   : $($hash -eq $expected)"

# Opcional: verificar o pacote portátil (.zip) sem instalação no sistema
(Get-FileHash "$env:USERPROFILE\Downloads\YIVPN_1.0.14_x64_portable.zip" -Algorithm SHA256).Hash.ToLower()
```

```bash
# macOS (Terminal) - verificar o pacote Universal DMG
shasum -a 256 ~/Downloads/YIVPN_1.0.14_universal.dmg

# Linux / Android (Termux) - verificar o APK ARM64
sha256sum ~/Downloads/YIVPN-Android-1.0.14-arm64-v8a.apk
```

## Quick FAQ

**Q: Por que conferir o SHA-256 se o download já foi feito por HTTPS?**

O HTTPS protege o arquivo durante o tráfego até o servidor de origem, mas não impede que você clique por engano em um anúncio patrocinado falso, use um espelho de terceiros modificado ou baixe um pacote corrompido por queda na rede. O hash SHA-256 comprova que cada byte do arquivo local bate exatamente com o lançamento oficial.

**Q: Por que o Windows SmartScreen pode exibir um alerta em instaladores recém-lançados?**

O Microsoft Defender SmartScreen avalia a reputação acumulada de downloads de cada novo binário ou certificado. Versões recém-publicadas podem disparar um aviso preventivo inicial; conferir o hash SHA-256 contra o GitHub Releases oficial confirma que o executável não foi adulterado.

**Q: O YiVPN v1.0.14 baixa o núcleo sing-box da internet depois da instalação?**

Não. O YiVPN v1.0.14 inclui o núcleo sing-box 1.14.3 100% offline dentro do próprio instalador ou pacote portátil, evitando downloads dinâmicos suspeitos em segundo plano e facilitando a auditoria do arquivo único.

**Q: Como validar o APK no Android antes de instalar na Claro, Vivo, Oi, MEO ou NOS?**

Você pode calcular o SHA-256 do arquivo YIVPN-Android-1.0.14-arm64-v8a.apk no computador com Get-FileHash ou sha256sum antes de transferir para o celular, ou diretamente no Android via Termux com o comando sha256sum, comparando os 64 caracteres hexadecimais com a tabela oficial.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Como verificar instaladores no Windows e Android com SHA-256 e baixar direto do GitHub Releases oficial](https://yivpn.net/pt/guides/verificar-sha256-download-github-releases/)
- **Português Guides Hub**: [https://yivpn.net/pt/guides/](https://yivpn.net/pt/guides/) · [RSS Feed](https://yivpn.net/pt/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/pt/download/?ref=github-guides](https://yivpn.net/pt/download/?ref=github-guides)
- **Official Website (Português)**: [https://yivpn.net/pt/](https://yivpn.net/pt/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
