# Linux server və Docker konteynerlərində SSH kəsilmədən tək əmrlə proksi qoşulması

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/az/guides/linux-docker-ssh-kesilmeden-proksi-agent-cli/)**.

- **Language**: `az` (Azərbaycan) · **Cluster**: `dev` · **Updated**: `2026-12-15`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: yivpn-agent-cli, Linux SSH proksi, Docker konteyner proksi, 127.0.0.1:10808 SOCKS5, ed25519-v1 bulud sınağı, Aztelekom CityNet Smart Split

## Key Takeaways (TL;DR)

- yivpn-agent-cli v2.2.1 ictimai şəbəkə interfeysini (NIC) və standart marşrut cədvəlini dəyişmədən yalnız 127.0.0.1:10808 üzərində lokal SOCKS5/HTTP daemon açır, buna görə aktiv SSH sessiyası heç vaxt kəsilmir.
- Birinci tərəf güzgüsü https://yivpn.net/vpn-api/yivpn-agent.mjs vasitəsilə Node.js mühitində e-poçt və kart olmadan ed25519-v1 hesabsız bulud sınağı (90 dəq / 1 GiB) tək əmrlə işə düşür.
- externalConflict yoxlaması sistemdəki mövcud proksi ayarlarını əzməkdən qoruyur, autoRestoreWatchdog isə proses gözlənilmədən dayandıqda konfiqurasiyanı əvvəlki vəziyyətə qaytarır.
- İş stansiyasında YiVPN v1.0.14 (sing-box 1.14.3) Aztelekom və CityNet şəbəkələrində ABB, Birbank, m10 və myGov trafikini birbaşa saxlayır; gündə 90 pulsuz dəqiqə (yenilənmə 20:00 AZT / 16:00 UTC) və 3 cihazlıq YiPro ($2.99/ay) təqdim edilir.

## Overview

Bakıda **Aztelekom** və ya **CityNet** üzərindən uzaq Linux VPS-ə və ya bulud Docker mühitinə SSH ilə qoşulub paket yükləyərkən klassik VPN klientini işə salmaq çox vaxt əlaqəni dərhal kəsir. Çünki ənənəvi tunel ictimai şəbəkə interfeysinin (NIC) standart marşrutunu dəyişir. **`yivpn-agent-cli v2.2.1`** isə ictimai NIC-ə toxunmadan yalnız **`127.0.0.1:10808`** ünvanında lokal SOCKS5/HTTP daemon işə salır və hesabsız **`ed25519-v1`** kriptoqrafik açarı ilə **90 dəqiqəlik / 1 GiB** bulud sınağını tək əmrlə aktivləşdirir.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Niyə ənənəvi TUN VPN Linux serverdə SSH bağlantısını dərhal kəsir?](https://yivpn.net/az/guides/linux-docker-ssh-kesilmeden-proksi-agent-cli/#why-tun-breaks-ssh)
- [2. yivpn-agent-cli v2.2.1 arxitekturası: 127.0.0.1:10808 və ed25519-v1 sınağı](https://yivpn.net/az/guides/linux-docker-ssh-kesilmeden-proksi-agent-cli/#agent-cli-architecture)
- [3. Docker konteynerlərində proksi, externalConflict və autoRestoreWatchdog](https://yivpn.net/az/guides/linux-docker-ssh-kesilmeden-proksi-agent-cli/#docker-and-watchdog)
- [4. Aztelekom və CityNet şəbəkəsində ABB, Birbank, m10 və myGov üçün Smart Split](https://yivpn.net/az/guides/linux-docker-ssh-kesilmeden-proksi-agent-cli/#az-smart-split)
- [5. Pulsuz sınaq, 20:00 AZT yenilənmə və 3 cihazlıq YiPro lisenziyası](https://yivpn.net/az/guides/linux-docker-ssh-kesilmeden-proksi-agent-cli/#trial-and-pricing)

## Copyable Diagnostic & Config Snippets

```bash
# 1. Birinci tərəf güzgüsündən yivpn-agent-cli v2.2.1 modulunu yükləyin
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs

# 2. SSH-ı kəsmədən 127.0.0.1:10808 üzərində $0 bulud sınağını (90 dəq / 1 GiB) başladın
node yivpn-agent.mjs connect --auto-trial --port 10808
```

```bash
# Host şəbəkəsi ilə Docker konteynerində lokal 127.0.0.1:10808 istifadəsi
docker run --rm --network host \
  -e HTTP_PROXY=http://127.0.0.1:10808 \
  -e HTTPS_PROXY=http://127.0.0.1:10808 \
  -e ALL_PROXY=socks5h://127.0.0.1:10808 \
  curlimages/curl:latest -s https://api.ipify.org
```

## Quick FAQ

**Q: Adi VPN quraşdıranda uzaqdan SSH bağlantım niyə dərhal donur?**

Klassik TUN və ya WireGuard klientləri sistemin əsas şlüzünü (0.0.0.0/0) virtual interfeysə yönləndirir. Nəticədə SSH paketlərinizin cavab yolu asimmetrik olur və ya ictimai NIC-in marşrutu dəyişdiyindən sessiya dərhal kəsilir.

**Q: yivpn-agent-cli Docker konteynerlərinə necə təhlükəsiz şəkildə tətbiq olunur?**

Host maşında 127.0.0.1:10808 portunda çalışan lokal daemon konteynerlərə --network host və ya HTTP_PROXY / ALL_PROXY dəyişənləri ilə ötürülür. Beləliklə, yalnız hədəf Docker konteynerinin xarici sorğuları tuneldən keçir, serverin SSH və sistem xidmətləri toxunulmaz qalır.

**Q: externalConflict və autoRestoreWatchdog mexanizmləri nə iş görür?**

externalConflict yoxlaması işə salmadan öncə portda və ya sistem mühitində başqa proksi xidmətinin olub-olmadığını aşkarlayır. autoRestoreWatchdog isə daemon qəfil bağlandıqda (məsələn, SIGKILL və ya SSH qopması zamanı) əvvəlki şəbəkə və proksi vəziyyətini avtomatik bərpa edir.

**Q: Pulsuz sınaq müddəti bitdikdən sonra qiymətlər və cihaz limiti necədir?**

yivpn-agent-cli ed25519-v1 ilə $0-lıq 90 dəq / 1 GiB bulud sınağı verir. YiVPN Desktop v1.0.14-də isə hər gün 20:00 AZT (16:00 UTC) vaxtında sıfırlanan 90 aktiv pulsuz dəqiqə mövcuddur. YiPro planı $2.99/ay ($6.99/rüb və ya $21.99/il) qiymətinə eyni anda 3 cihazı dəstəkləyir.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Linux server və Docker konteynerlərində SSH kəsilmədən tək əmrlə proksi qoşulması](https://yivpn.net/az/guides/linux-docker-ssh-kesilmeden-proksi-agent-cli/)
- **Azərbaycan Guides Hub**: [https://yivpn.net/az/guides/](https://yivpn.net/az/guides/) · [RSS Feed](https://yivpn.net/az/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/az/download/?ref=github-guides](https://yivpn.net/az/download/?ref=github-guides)
- **Official Website (Azərbaycan)**: [https://yivpn.net/az/](https://yivpn.net/az/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
