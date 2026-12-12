# RustDesk Wartungszentrale — Wiki

Selbstgehostete Open-Source-Verwaltungsschicht („eigene Pro-Alternative“ unter Apache-2.0) mit nativen Windows-1-Klick-Installern, BSI-Härtung, hash-verkettetem Audit-Ledger und Mobile-QR-Setup auf Basis der **unveränderten AGPL-3.0-Kerne** von [RustDesk](https://github.com/rustdesk/rustdesk) und [RustDesk Server](https://github.com/rustdesk/rustdesk-server).

## Überblick der Komponenten

| Bereich | Funktion | Speicherort im Repo |
| --- | --- | --- |
| **Admin-Konsole (`console/`)** | Next.js 16 + PostgreSQL 16 + Prisma 7 Konsole (`/geraete`, `/sitzungen`, `/audit`, `/benutzer`, `/server`, `/steuerpult`), Passkey/WebAuthn & OIDC-SSO | [`console/`](https://github.com/Ralle1976/rustdesk-wartungszentrale/tree/main/console) |
| **Gehärteter Server-Stack** | Baut `hbbs`/`hbbr` (`v1.1.16`) sauber aus dem Quellcode ohne Build-Time-Secret-Patches + Zwei-Zonen-Trennung (`kunden` / `intern`) | [`deploy/rustdesk-server/`](https://github.com/Ralle1976/rustdesk-wartungszentrale/tree/main/deploy/rustdesk-server) |
| **Windows 1-Klick-Installer** | Native C++17 GUIs (`Wartung-Spontan.exe`, `Wartung-Festzugang-Arbeitsplatz.exe`, `-Server.exe`) ohne PowerShell und ohne Klartext-Keys | [`deploy/one-click-windows/`](https://github.com/Ralle1976/rustdesk-wartungszentrale/tree/main/deploy/one-click-windows) |
| **Linux & Mobile QR-Setup** | `install-rustdesk-linux.sh` + Offline-QR-Generator (`make-setup-qr.mjs`, `config=<reversed URL-safe base64 JSON>`) | [`deploy/client-setup/`](https://github.com/Ralle1976/rustdesk-wartungszentrale/tree/main/deploy/client-setup) |

## Wiki-Navigation

- [[Installation-und-Start]] — Server/Konsole starten & native C++17 1-Klick-EXEs bauen
- [[Architektur-und-Module]] — Zwei-Host-Trennung, Zonen, Hash-Ledger & RBAC
- [[Support-und-Betriebshandbuch]] — Kundenpakete wählen, Geräte freigeben & Störungen lösen
- [[Qualitaet-und-Sicherheit]] — BSI OPS.1.2.5, SHA-256 Pinning, Test-Suiten & Zero-Leak-Gate
