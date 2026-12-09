# Hysteria2 vs WireGuard vs VLESS+REALITY: qué protocolo rinde mejor con pérdida de paquetes y 5G inestable

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/es/guides/hysteria2-vs-wireguard-vs-reality/)**.

- **Language**: `es` (Español) · **Cluster**: `comparison` · **Updated**: `2026-12-09`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Hysteria2 vs WireGuard, VLESS REALITY TCP 443, VPN para 5G pérdida de paquetes, VPN Wi-Fi de hotel España LATAM, singbox-smart-split Bizum Mercado Pago, YiVPN sing-box 1.14.3

## Key Takeaways (TL;DR)

- WireGuard ofrece mínima latencia en fibra estable, pero su rendimiento cae de forma brusca con 5% a 15% de pérdida de paquetes en 5G y se bloquea en Wi-Fi de hotel que filtra UDP.
- Hysteria2 sobre QUIC/UDP con cadena corta ISRG Root X2, disablePathMTUDiscovery: true y mode: auto recupera el ancho de banda útil en redes Movistar/O2/Digi, Telmex/Izzi/Claro y AT&T/T-Mobile.
- Cuando el cortafuegos corporativo o de hotel cierra UDP, VLESS+REALITY sobre TCP/443 con flujo Vision y control BBR + fq mantiene la sesión sin desconexiones.
- YiVPN v1.0.14 (núcleo offline sing-box 1.14.3) combina Global TUN con singbox-smart-split para dejar directos Bizum, Cl@ve, BBVA, Santander, Mercado Pago, Nequi y Zelle.

## Overview

En redes reales de España (**Movistar**, **O2**, **Digi**), Latinoamérica (**Telmex**, **Izzi**, **Claro**) o EE. UU. (**Xfinity**, **AT&T**, **T-Mobile**), un protocolo VPN que vuela sobre fibra óptica doméstica puede quedarse bloqueado al cambiar a 5G en movimiento o al conectarse al Wi-Fi de un hotel. Según las mediciones de ingeniería en **YiVPN v1.0.14** (con núcleo **100% offline `sing-box 1.14.3`**), **Hysteria2** domina en enlaces móviles con pérdida de paquetes, **VLESS+REALITY** garantiza salida en redes que cierran UDP, y **WireGuard** queda limitado a conexiones estables sin filtros.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Rendimiento comparado con 0%, 5% y 15% de pérdida de paquetes](https://yivpn.net/es/guides/hysteria2-vs-wireguard-vs-reality/#protocol-benchmark-loss)
- [2. Por qué Hysteria2 recupera caudal en 5G frente a WireGuard](https://yivpn.net/es/guides/hysteria2-vs-wireguard-vs-reality/#hysteria2-quic-loss-recovery)
- [3. VLESS+REALITY (TCP/443 Vision + BBR/fq) para Wi-Fi restringido](https://yivpn.net/es/guides/hysteria2-vs-wireguard-vs-reality/#vless-reality-restricted-wifi)
- [4. Global TUN y singbox-smart-split para banca local sin cortes](https://yivpn.net/es/guides/hysteria2-vs-wireguard-vs-reality/#smart-split-es-latam-us)

## Copyable Diagnostic & Config Snippets

```json
{
  "route": {
    "rules": [
      {
        "domain_suffix": [
          ".es", ".gob.es", ".bbva.es", ".bancosantander.es",
          ".mercadopago.com", ".nequi.com.co", ".zellepay.com"
        ],
        "outbound": "direct"
      }
    ]
  }
}
```

## Quick FAQ

**Q: ¿Por qué WireGuard se congela en 5G con cobertura irregular o Wi-Fi saturado?**

WireGuard encapsula paquetes UDP tal cual y delega el control de congestión al tráfico TCP interno de las aplicaciones. Cuando hay un 5% o 15% de pérdida de paquetes en cambios de celda 5G (Movistar, Digi, Claro o T-Mobile), la ventana TCP colapsa y la navegación o videollamada se detiene.

**Q: ¿Qué aportan ISRG Root X2 y disablePathMTUDiscovery: true en Hysteria2?**

La cadena de certificados corta Let's Encrypt ISRG Root X2 mantiene el handshake QUIC dentro del límite de amplificación 3x de la RFC 9000, evitando bloqueos al iniciar la conexión. Desactivar Path MTU Discovery (disablePathMTUDiscovery: true) previene agujeros negros de MTU en operadores con CGNAT o encapsulación móvil.

**Q: ¿Cuándo conviene usar VLESS+REALITY en lugar de Hysteria2?**

En redes Wi-Fi de hoteles, aeropuertos, universidades u oficinas que bloquean todo el tráfico UDP saliente y solo dejan abierto el puerto TCP/443. En ese escenario, VLESS+REALITY con Vision (xtls-rprx-vision) y BBR + fq en el servidor atraviesa el filtro sin fallos de handshake.

**Q: ¿Cuál es el límite gratuito diario y qué precio tiene YiPro para múltiples dispositivos?**

El plan gratuito incluye 90 minutos activos al día sin correo ni tarjeta; el contador se pausa al desconectar y se reinicia a las 17:00 CET / 11:00 EST / 10:00 CST (16:00 UTC). La suscripción YiPro cuesta $2.99/mes, $6.99/trimestre o $21.99/año (IP residencial dedicada opcional desde $4.29/mes) y cubre hasta 3 dispositivos simultáneos.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Hysteria2 vs WireGuard vs VLESS+REALITY: qué protocolo rinde mejor con pérdida de paquetes y 5G inestable](https://yivpn.net/es/guides/hysteria2-vs-wireguard-vs-reality/)
- **Español Guides Hub**: [https://yivpn.net/es/guides/](https://yivpn.net/es/guides/) · [RSS Feed](https://yivpn.net/es/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/es/download/?ref=github-guides](https://yivpn.net/es/download/?ref=github-guides)
- **Official Website (Español)**: [https://yivpn.net/es/](https://yivpn.net/es/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
