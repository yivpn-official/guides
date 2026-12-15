# Proxy para servidores Linux y contenedores Docker en un solo comando sin cortar SSH con yivpn-agent-cli

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/es/guides/proxy-linux-docker-sin-cortar-ssh-agent-cli/)**.

- **Language**: `es` (Español) · **Cluster**: `dev` · **Updated**: `2026-12-15`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: proxy Linux sin cortar SSH, yivpn-agent-cli Docker, 127.0.0.1:10808 SOCKS5, ed25519-v1 prueba gratis, MCP 127.0.0.1:38419 YiVPN, Smart Split Bizum Nequi

## Key Takeaways (TL;DR)

- yivpn-agent-cli v2.2.1 levanta un daemon local SOCKS5/HTTP en 127.0.0.1:10808 sin alterar la interfaz de red pública ni la tabla de rutas, evitando que tu sesión SSH se desconecte.
- Desde el mirror oficial https://yivpn.net/vpn-api/yivpn-agent.mjs puedes activar en un comando la API cloud sin cuenta ed25519-v1 con una prueba gratuita de $0 (90 minutos / 1 GiB).
- La comprobación externalConflict evita sobrescribir proxies existentes, mientras autoRestoreWatchdog restablece el entorno automáticamente ante cierres inesperados en Linux o Docker.
- En estaciones de trabajo, YiVPN v1.0.14 incluye el puente MCP local 127.0.0.1:38419 y Smart Split para mantener Bizum, Cl@ve, Mercado Pago y Nequi directos; incluye 90 min gratis/día (reinicio 17:00 CET Madrid / 11:00 EST Bogotá / 10:00 CDMX / 16:00 UTC) y YiPro por $2.99/mes en 3 dispositivos.

## Overview

Cuando administras un servidor Linux por SSH o compilas imágenes Docker desde redes de **Movistar**, **Digi**, **Telmex** o **Claro**, levantar una VPN clásica de túnel completo (`0.0.0.0/0`) dentro del servidor remoto suele congelar la terminal al instante. Para evitarlo, **[yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)** (`v2.2.1`) inicia un daemon SOCKS5/HTTP únicamente en **`127.0.0.1:10808`** sin tocar la interfaz pública, usando autenticación sin cuenta **`ed25519-v1`** y prueba gratuita de **90 minutos / 1 GiB** en un solo comando.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Por qué un túnel TUN clásico corta tu sesión SSH en servidores Linux](https://yivpn.net/es/guides/proxy-linux-docker-sin-cortar-ssh-agent-cli/#why-tun-breaks-ssh)
- [2. Arranque en un comando con yivpn-agent-cli v2.2.1 y prueba ed25519-v1](https://yivpn.net/es/guides/proxy-linux-docker-sin-cortar-ssh-agent-cli/#one-command-agent-cli)
- [3. Contenedores Docker, externalConflict y recuperación autoRestoreWatchdog](https://yivpn.net/es/guides/proxy-linux-docker-sin-cortar-ssh-agent-cli/#docker-and-watchdog)
- [4. Puente MCP en escritorio (127.0.0.1:38419) y Smart Split para Bizum, Cl@ve, Mercado Pago y Nequi](https://yivpn.net/es/guides/proxy-linux-docker-sin-cortar-ssh-agent-cli/#desktop-mcp-and-smart-split)
- [5. Cuota diaria de 90 minutos, reinicio por zona horaria y suscripción YiPro](https://yivpn.net/es/guides/proxy-linux-docker-sin-cortar-ssh-agent-cli/#quota-and-yipro)

## Copyable Diagnostic & Config Snippets

```bash
# Descarga desde el mirror oficial y arranque con prueba gratuita ed25519-v1 (90 min / 1 GiB)
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs
node yivpn-agent.mjs connect --auto-trial --port 10808
```

```bash
# Ejecutar un contenedor Docker usando el proxy local 127.0.0.1:10808 sin modo privilegiado
docker run --rm --network host \
  -e HTTP_PROXY=http://127.0.0.1:10808 \
  -e HTTPS_PROXY=http://127.0.0.1:10808 \
  -e ALL_PROXY=socks5h://127.0.0.1:10808 \
  curlimages/curl:latest -s https://api.ipify.org
```

## Quick FAQ

**Q: ¿Por qué una VPN tradicional corta mi sesión SSH en un VPS Linux?**

Los clientes TUN o WireGuard tradicionales reemplazan la ruta por defecto (0.0.0.0/0) del servidor. Al cambiar la puerta de enlace de la NIC pública, los paquetes de retorno de tu sesión SSH dejan de volver por la interfaz original y la terminal se congela de inmediato.

**Q: ¿Cómo uso yivpn-agent-cli dentro de Docker sin privilegios NET_ADMIN?**

Al ejecutarse en el host sobre 127.0.0.1:10808, los contenedores Docker pueden consumir el túnel mediante --network host o las variables HTTP_PROXY, HTTPS_PROXY y ALL_PROXY sin necesidad de levantar interfaces TUN privilegiadas dentro de cada contenedor.

**Q: ¿Qué hacen exactamente externalConflict y autoRestoreWatchdog?**

Antes de enlazar puertos o variables de entorno, externalConflict verifica si ya existe otro servicio proxy ocupando 127.0.0.1:10808 o el entorno del sistema para evitar colisiones. Si el proceso cae por un corte de red o señal inesperada, autoRestoreWatchdog restaura la configuración previa de forma limpia.

**Q: ¿Cuánto cuesta y cuántos dispositivos cubre YiPro tras agotar la prueba gratuita?**

La CLI ofrece prueba sin cuenta de $0 (90 min / 1 GiB) con firma ed25519-v1, y YiVPN v1.0.14 incluye 90 minutos activos gratis diarios (reinicio 17:00 CET Madrid / 11:00 EST Bogotá / 10:00 CDMX / 16:00 UTC). La suscripción YiPro cuesta $2.99/mes ($6.99/trimestre o $21.99/año) y cubre hasta 3 dispositivos simultáneos.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Proxy para servidores Linux y contenedores Docker en un solo comando sin cortar SSH con yivpn-agent-cli](https://yivpn.net/es/guides/proxy-linux-docker-sin-cortar-ssh-agent-cli/)
- **Español Guides Hub**: [https://yivpn.net/es/guides/](https://yivpn.net/es/guides/) · [RSS Feed](https://yivpn.net/es/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/es/download/?ref=github-guides](https://yivpn.net/es/download/?ref=github-guides)
- **Official Website (Español)**: [https://yivpn.net/es/](https://yivpn.net/es/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
