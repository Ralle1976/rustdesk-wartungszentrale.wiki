# RustDesk Wartungszentrale — Wiki

Selbstgehostete Open-Source-Verwaltungsschicht („eigene Pro-Alternative“ unter Apache-2.0) mit nativen Windows-1-Klick-Installern, BSI-Härtung, hash-verkettetem Audit-Ledger und Mobile-QR-Setup auf Basis der **unveränderten AGPL-3.0-Kerne** von [RustDesk](https://github.com/rustdesk/rustdesk) und [RustDesk Server](https://github.com/rustdesk/rustdesk-server).

## Verifizierter Stack & Stand

- **Admin-Konsole (`console/` v1.0.1):** Next.js `16.4.6`, React `19.3.1`, Prisma `7.10.1`, PostgreSQL `16`/`17`, Three.js `0.187.0` (WebXR `/steuerpult`), SimpleWebAuthn `14.x`, OIDC PKCE (`S256`)
- **Upstream-Kerne (unverändert):** RustDesk Client `1.5.3` (SHA-256 gepinnt) & `hbbs`/`hbbr` `1.1.16` (Commit-Pinning über `deploy/rustdesk-server/build/pins.txt`)
- **CI-Gates (`.github/workflows/ci.yml`):** `verify-console`, `verify-linux` (inkl. Zero-Leak-Gate), `verify-windows` (MSVC C++17 + Builder)

## Überblick der Komponenten

| Bereich | Funktion | Speicherort im Repo |
| --- | --- | --- |
| **Admin-Konsole (`console/`)** | Next.js 16 + PostgreSQL Konsole (`/geraete`, `/sitzungen`, `/audit`, `/benutzer`, `/server`, `/steuerpult`), Passkey/WebAuthn & OIDC-SSO | [`console/`](https://github.com/Ralle1976/rustdesk-wartungszentrale/tree/main/console) |
| **Konsole Docker-Stack** | Produktions-Compose-Stack mit getrennten DB-Rollen (`wartung_owner`/`wartung_app`), Ledger-Anker-Volume & Traefik | [`deploy/console-stack/`](https://github.com/Ralle1976/rustdesk-wartungszentrale/tree/main/deploy/console-stack) |
| **Gehärteter Server-Stack** | Baut `hbbs`/`hbbr` (`1.1.16`) aus dem Quellcode ohne Build-Time-Secret-Patches + Zwei-Zonen-Trennung (`kunden` / `intern`) | [`deploy/rustdesk-server/`](https://github.com/Ralle1976/rustdesk-wartungszentrale/tree/main/deploy/rustdesk-server) |
| **Windows 1-Klick-Installer** | Native C++17 GUIs (`Wartung-Spontan.exe`, `Wartung-Festzugang-Arbeitsplatz.exe`, `-Server.exe`) ohne PowerShell und ohne Klartext-Keys | [`deploy/one-click-windows/`](https://github.com/Ralle1976/rustdesk-wartungszentrale/tree/main/deploy/one-click-windows) |
| **Linux 1-Klick & Paket-Fallback** | `install-rustdesk-linux.sh` (Workstation/Server, SHA-256-Prüfung, Systemd-Härtung) + PowerShell-Referenz | [`deploy/customer-package/`](https://github.com/Ralle1976/rustdesk-wartungszentrale/tree/main/deploy/customer-package) |
| **Mobile QR-Setup** | Offline-QR-Generator (`make-setup-qr.mjs`, `config=<reversed URL-safe base64 JSON>`) mit `jsQR`-Rückprüfung | [`deploy/client-setup/`](https://github.com/Ralle1976/rustdesk-wartungszentrale/tree/main/deploy/client-setup) |
| **Paketmanager-Entwürfe** | WinGet- & Scoop-Manifeste (Entwürfe) für Variante 1 (`Wartung-Spontan.exe`) | [`packaging/`](https://github.com/Ralle1976/rustdesk-wartungszentrale/tree/main/packaging) |

## Wiki-Navigation

- [[Installation-und-Start|Installation & Start]] — Lokale Entwicklung, Tests & Build-Einstieg
- [[OneClick-Installer-Anleitung|Windows 1-Klick-EXEs]] — Native C++17-Installer (`Wartung-Spontan.exe`, `Wartung-Festzugang-*.exe`) & Signierung
- [[Server-Stack-Deployment|Server-Stack (hbbs/hbbr)]] — From-Source-Server-Betrieb, Backups & Relay-Alarme
- [[Konsole-Deployment|Konsole-Stack (Docker)]] — Container-Deployment mit Traefik & DB-Bootstrap
- [[Architektur-und-Module|Architektur-Überblick]] — Schichten, API-Endpunkte, DB-Schema & RBAC
- [[Architektur-Details|Architektur-Details]] — Datenfluss-Diagramm, Zwei-Host- & Zonen-Trennung, Hash-Ledger
- [[Enterprise-Admin-und-SSO|Enterprise-Admin & SSO]] — RBAC-Matrix & OIDC-Domain-SSO (Entra ID, ADFS, Keycloak)
- [[Support-und-Betriebshandbuch|Support- & Betriebshandbuch]] — Kundenpakete wählen, Support-Alltag & Troubleshooting
- [[Qualitaet-und-Sicherheit|Qualität & Tests]] — Sicherheitsgarantien, Test-Suiten & Zero-Leak-Gate
- [[Security-Policy|Security Policy]] — Unterstützte Komponenten & Schwachstellenmeldung
