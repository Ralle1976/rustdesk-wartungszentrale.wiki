# Support- & Betriebshandbuch

## Paketwahl je Kundenszenario

| Szenario | Empfohlenes Paket | Rechte beim Kunden | Besonderheit |
| --- | --- | --- | --- |
| **Einmalige Schnellhilfe** | `Wartung-Spontan.exe` | Keine Adminrechte | Keine Installation, kein PowerShell, aktive Sitzungsbestätigung nötig, räumt temporäre EXE beim Beenden auf |
| **Betreuter Arbeitsplatz** | `Wartung-Festzugang-Arbeitsplatz.exe` | 1× UAC | Systemdienst + BSI-OPS.1.2.5-Härtung (Direct-IP aus, LAN-Discovery aus, Server-Whitelist, Sitzungsbestätigung) |
| **Server / Headless** | `Wartung-Festzugang-Server.exe` | 1× UAC | Unbeaufsichtigt mit 20-stelligem `BCryptGenRandom`-Passwort + SDDL-geschützter `new-device.txt` |
| **Linux-Systeme** | `install-rustdesk-linux.sh` | `sudo` | `--type workstation` oder `server`, SHA-256-Prüfung + Readback |
| **Android / iOS** | Offline-QR (`make-setup-qr.mjs`) | Keine | 1-Scan übernimmt Server, Relay, Key und Geräte-API |

## Gerätefreigabe & Rücknahme in `/geraete`
1. Neue Clients melden sich alle 15–18 s und landen als `pending`.
2. Einzel- oder Sammel-Freigabe (bis 100 Geräte) weist sie einem Mandanten zu (`active`).
3. Alle Exporte (Geräteliste, Sitzungsverlauf, Audit-Log) als CSV/JSON werden selbst revisionssicher in der Protokollkette erfasst.

Vollständiger Leitfaden inkl. Notfall-Checkliste: [`docs/SUPPORT_HANDBUCH.md`](https://github.com/Ralle1976/rustdesk-wartungszentrale/blob/main/docs/SUPPORT_HANDBUCH.md).
