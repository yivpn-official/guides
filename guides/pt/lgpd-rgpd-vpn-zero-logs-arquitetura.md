# LGPD (Brasil) e RGPD (Portugal): como funciona na prática uma VPN Zero-Logs sem cadastro de e-mail

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/pt/guides/lgpd-rgpd-vpn-zero-logs-arquitetura/)**.

- **Language**: `pt` (Português) · **Cluster**: `crossborder` · **Updated**: `2026-12-15`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: LGPD VPN Zero-Logs, RGPD Portugal VPN, VPN sem cadastro de email, código anônimo YIVP, sing-box 1.14.3 offline, Pix Gov.br MB WAY Smart Split

## Key Takeaways (TL;DR)

- Sob a LGPD (Brasil) e o RGPD (Portugal/UE), minimização de dados significa não coletar e-mail, senha ou histórico de navegação: o YiVPN substitui contas tradicionais por um código anônimo de 16 caracteres (YIVP-XXXX-XXXX-XXXX).
- Um único código anônimo YiPro ($2.99/mês) autentica até 3 dispositivos simultâneos sem vincular identidade pessoal à sessão de túnel nem gravar logs de tráfego ou DNS em disco.
- O cliente YiVPN v1.0.14 utiliza o núcleo 100% offline sing-box 1.14.3 e regras abertas Smart Split para manter Pix, Gov.br, Nubank, Itaú e MB WAY na rota direta do provedor local.
- Para evitar abuso na cota gratuita de 90 minutos diários (reinício às 13:00 BRT / 16:00 WET em Lisboa / 16:00 UTC), usa-se apenas uma impressão digital anônima unidirecional por dispositivo — documentada com total transparência.

## Overview

Muitos serviços de VPN prometem "Zero-Logs" em grandes banners comerciais, mas começam exigindo seu e-mail pessoal, confirmação de telefone e perfis de telemetria vinculados à conta. Para usuários no Brasil sujeitos à **LGPD** e em Portugal abrangidos pelo **RGPD**, a privacidade real começa na **minimização de dados por arquitetura**: se o provedor não coleta sua identidade nem depende de nuvem para decidir rotas, não há perfil pessoal para correlacionar. Veja como essa engenharia opera no **YiVPN v1.0.14**.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. O que LGPD e RGPD exigem na prática de uma VPN Zero-Logs](https://yivpn.net/pt/guides/lgpd-rgpd-vpn-zero-logs-arquitetura/#lgpd-and-rgpd-requirements)
- [2. Código anônimo de 16 caracteres (YIVP-XXXX-XXXX-XXXX) para até 3 dispositivos](https://yivpn.net/pt/guides/lgpd-rgpd-vpn-zero-logs-arquitetura/#anonymous-16-char-code)
- [3. Núcleo 100% offline sing-box 1.14.3 e verificação de não registro](https://yivpn.net/pt/guides/lgpd-rgpd-vpn-zero-logs-arquitetura/#offline-core-verification)
- [4. Transparência: impressão digital anônima na cota gratuita e Smart Split local](https://yivpn.net/pt/guides/lgpd-rgpd-vpn-zero-logs-arquitetura/#quota-transparency-and-smart-split)
- [5. Cota diária de 90 minutos (13:00 BRT / 16:00 WET) e plano YiPro](https://yivpn.net/pt/guides/lgpd-rgpd-vpn-zero-logs-arquitetura/#free-quota-and-yipro)

## Copyable Diagnostic & Config Snippets

```powershell
# Verifica o IP de saída internacional pelo túnel criptografado
curl.exe -s https://api.ipify.org

# Confirma que o tráfego local de bancos e governo segue direto sem passar por proxy externo
curl.exe -o NUL -s -w "gov.br -> HTTP %{http_code}, time %{time_total}s\n" https://www.gov.br
```

## Quick FAQ

**Q: Por que exigir cadastro com e-mail enfraquece a promessa Zero-Logs sob a LGPD e o RGPD?**

Quando uma VPN exige e-mail, senha e perfil de cobrança vinculado ao dispositivo, ela cria dados pessoais diretos nos termos da LGPD e do RGPD. Mesmo sem gravar sites visitados, a relação entre conta, data de pagamento e endereço de IP de origem permanece exposta em caso de vazamento administrativo.

**Q: Como funciona o código anônimo de 16 caracteres YIVP-XXXX-XXXX-XXXX para 3 dispositivos?**

No modelo sem cadastro do YiVPN, o acesso pago YiPro gera apenas um código aleatório de 16 caracteres (YIVP-XXXX-XXXX-XXXX). Esse token libera até 3 dispositivos simultâneos sem associar nome, e-mail ou telefone do usuário no banco de autenticação.

**Q: Se não há conta na cota gratuita de 90 minutos, como o limite diário é controlado?**

Com total transparência técnica: o cliente envia um identificador derivado localmente (impressão digital anônima unidirecional) apenas para contabilizar o saldo restante de 90 minutos ativos por dia. Esse token não contém dados civis, histórico de navegação nem consultas DNS, e o contador reinicia diariamente às 13:00 BRT (16:00 WET / 16:00 UTC).

**Q: O Smart Split que mantém Pix, Gov.br, Nubank, Itaú e MB WAY em rota direta compromete a privacidade?**

Não. A decisão de rota direta ocorre localmente dentro do núcleo 100% offline sing-box 1.14.3 antes do envio dos pacotes. Bancos e serviços públicos locais mantêm o IP do seu provedor (Vivo, Claro, TIM, MEO, NOS ou Vodafone) para não disparar bloqueios antifraude, enquanto o restante do tráfego internacional segue criptografado.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [LGPD (Brasil) e RGPD (Portugal): como funciona na prática uma VPN Zero-Logs sem cadastro de e-mail](https://yivpn.net/pt/guides/lgpd-rgpd-vpn-zero-logs-arquitetura/)
- **Português Guides Hub**: [https://yivpn.net/pt/guides/](https://yivpn.net/pt/guides/) · [RSS Feed](https://yivpn.net/pt/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/pt/download/?ref=github-guides](https://yivpn.net/pt/download/?ref=github-guides)
- **Official Website (Português)**: [https://yivpn.net/pt/](https://yivpn.net/pt/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
