# Global TUN vs Proxy del sistema: por qué la terminal, Docker y los juegos ignoran tu VPN normal

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/es/vs/tun-vs-system-proxy/)**.

- **Language**: `es` (Español) · **Cluster**: `comparison` · **Updated**: `2026-12-01`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Global TUN vs Proxy del sistema, VPN para Docker WSL2 terminal, Discord UDP juegos VPN, Smart Split Bizum Cl@ve Mercado Pago, sing-box 1.14.3 Hysteria2, YiVPN v1.0.14

## Key Takeaways (TL;DR)

- El proxy del sistema (HTTP/SOCKS5) solo redirige navegadores y apps compatibles, por lo que la terminal, Docker, WSL2, los juegos y la voz UDP de Discord siguen saliendo por tu IP local.
- El modo Global TUN de Capa 3 en YiVPN v1.0.14 crea una interfaz virtual (Wintun, utun o VpnService) que encapsula el 100 % del tráfico TCP y UDP sin configuraciones por aplicación.
- Con Smart Split (sing-box 1.14.3), Bizum, Cl@ve, BBVA, Santander, Mercado Pago y Nequi van en conexión directa sobre Movistar, O2, Digi, Telmex, Izzi, Claro, Xfinity o AT&T.
- Incluye 90 minutos activos gratis al día sin registro ni tarjeta (reinicio a las 17:00 CET / 10:00 CDMX / 11:00 EST / 13:00 ART / 16:00 UTC) y plan YiPro desde $2.99/mes para 3 dispositivos.

## Overview

Es un escenario habitual tanto en España (`Movistar`, `O2`, `Digi`) como en Latinoamérica (`Telmex`, `Izzi`, `Claro`) o Estados Unidos (`Xfinity`, `AT&T`): activas una extensión o un cliente de VPN, el navegador muestra la nueva ubicación, pero **la terminal (`git`, `curl`, `npm`), `Docker`, `WSL2`, las partidas online y la voz de `Discord` siguen fallando o exponiendo tu IP real**. La razón técnica está en la diferencia entre un **proxy del sistema** y una interfaz **`Global TUN`** de Capa 3 como la de **`YiVPN v1.0.14`** (`sing-box 1.14.3`).

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Capa 3 (Global TUN) frente a Proxy del sistema: qué ocurre con cada paquete](https://yivpn.net/es/vs/tun-vs-system-proxy/#layer3-tun-vs-system-proxy)
- [2. Cómo comprobar en terminal y Docker que no hay fugas de ruta](https://yivpn.net/es/vs/tun-vs-system-proxy/#verify-cli-and-docker)
- [3. Smart Split para Bizum, Cl@ve, BBVA, Santander, Mercado Pago y Nequi](https://yivpn.net/es/vs/tun-vs-system-proxy/#smart-split-es-latam)
- [4. Prueba gratuita de 90 minutos diarios y plan YiPro para 3 dispositivos](https://yivpn.net/es/vs/tun-vs-system-proxy/#daily-free-and-pricing)

## Copyable Diagnostic & Config Snippets

```powershell
# Windows 11: comprobar el adaptador virtual Wintun y la IP de salida en PowerShell
Get-NetAdapter | Where-Object { $_.InterfaceDescription -like "*Wintun*" -or $_.Status -eq "Up" }
Invoke-RestMethod -Uri "https://ifconfig.me/ip"
```

```bash
# macOS 15 / Linux / WSL2: verificar salida desde shell y desde un contenedor Docker
curl -s https://ifconfig.me && echo ""
docker run --rm curlimages/curl:latest -s https://ifconfig.me && echo ""
```

## Quick FAQ

**Q: ¿Por qué curl, git, Docker o los juegos ignoran el proxy del sistema en Windows y macOS?**

Porque el proxy del sistema es solo una referencia en los ajustes del sistema operativo que muchos binarios nativos, motores de juegos, contenedores Docker y sesiones WSL2 no leen. Global TUN actúa en Capa 3 (IP) y captura cada paquete antes de salir a Internet.

**Q: ¿Cómo mejora Global TUN la voz UDP de Discord y el ping en Movistar, Digi, Telmex, Claro o Xfinity?**

Un proxy HTTP estándar no encapsula tráfico UDP WebRTC. Global TUN envía los paquetes UDP de Discord y de los juegos por el túnel mediante Hysteria2 (con cadena corta ISRG Root X2 y disablePathMTUDiscovery) o usa VLESS+REALITY en TCP/443 si la red restringe UDP.

**Q: ¿Dejarán de funcionar Bizum, Cl@ve, BBVA, Santander, Mercado Pago o Nequi con Global TUN activo?**

No. El motor singbox-smart-split integrado en YiVPN v1.0.14 mantiene Bizum, Cl@ve, BBVA, Santander, Mercado Pago, Nequi y los servicios bancarios locales fuera del túnel internacional para evitar alertas antifraude.

**Q: ¿Puedo probar Global TUN sin dar mi correo ni tarjeta bancaria, y cuántos dispositivos cubre YiPro?**

Sí. Tienes 90 minutos activos gratuitos cada día sin cuenta ni tarjeta; el contador se pausa al desconectar y se reinicia a las 16:00 UTC (17:00 CET Madrid, 10:00 CDMX, 11:00 EST, 13:00 ART). YiPro cuesta $2.99/mes ($6.99/trimestre o $21.99/año; IP residencial dedicada opcional a $4.29/mes) para 3 dispositivos simultáneos mediante el código anónimo YIVP-XXXX-XXXX-XXXX.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Global TUN vs Proxy del sistema: por qué la terminal, Docker y los juegos ignoran tu VPN normal](https://yivpn.net/es/vs/tun-vs-system-proxy/)
- **Español Guides Hub**: [https://yivpn.net/es/guides/](https://yivpn.net/es/guides/) · [RSS Feed](https://yivpn.net/es/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/es/download/?ref=github-guides](https://yivpn.net/es/download/?ref=github-guides)
- **Official Website (Español)**: [https://yivpn.net/es/](https://yivpn.net/es/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
