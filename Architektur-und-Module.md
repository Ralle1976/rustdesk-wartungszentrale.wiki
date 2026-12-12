# Architektur & Module

Kompakter Überblick über Schichten, Schnittstellen und Datenmodell. Für das Komponenten-Diagramm und detaillierte Sicherheitsgrenzen siehe [Architektur-Details](Architektur-Details).

## 1. Unveränderte Upstream-Kerne + eigene Verwaltungsschicht
- **Kein Client-/Server-Fork:** Der offizielle RustDesk-Client (`v1.5.3`, SHA-256 geprüft) und `hbbs`/`hbbr` (`v1.1.16`, Commit-gepinnt via `deploy/rustdesk-server/build/pins.txt`) laufen unverändert (AGPL-3.0).
- **Eigene Konsole (`console/`, Apache-2.0):** Implementiert die Client-HTTP-Endpunkte und ergänzt Mandanten, Inventar, Sitzungsverlauf, Exporte und das WebXR-Steuerpult (`/steuerpult`).

## 2. Zwei-Host- & Zwei-Zonen-Trennung (`console/src/proxy.ts`)
- **`CONSOLE_HOST` (Browser-UI):** Nur Browser-Aufrufe mit passendem `Origin`, strenger Per-Request-Nonce-CSP, `__Host-*` Cookies (`SameSite=Strict`) und deaktiviertem `/_next/image` (`404`).
- **`DEVICE_API_HOST` (`DEVICE_ZONES`):** Nimmt ausschließlich Geräte-Telemetrie entgegen; Admin-/Login-Routen antworten dort gezielt mit `404`.
- **Zonen (`kunden` vs. `intern`):** Getrennte Server-Keys und Ports (`21115–21117` vs. `21125–21127`) verhindern, dass ein Vorfall auf Kundenseite interne Systeme betrifft.

## 3. API-Routen & Seiten der Konsole (`console/src/app/`)
- **Geräte-Endpunkte:** `/api/heartbeat`, `/api/sysinfo`, `/api/herkunft`, `/api/audit/conn`, `/api/audit/file`, `/api/audit/alarm`
- **Auth & SSO:** `/einrichtung/{options,verify}`, `/anmeldung/{options,verify}`, `/wiederherstellung/{options,verify}`, `/abmelden`, `/api/auth/confirm/{options,verify}`, `/api/auth/sso/{status,login,callback}`
- **Admin-API:** `/api/admin/devices` (+ `/export`), `/api/admin/sessions` (+ `/export`), `/api/admin/audit` (+ `/export`, `/verify`), `/api/admin/users`, `/api/admin/server`
- **Web-Seiten:** `/geraete` (inkl. `/geraete/[id]`), `/sitzungen`, `/audit`, `/benutzer`, `/server`, `/steuerpult`

## 4. Datenmodell, Hash-Ledger & RBAC
- **Prisma-Modelle (`console/prisma/schema.prisma`):** `tenant`, `device`, `person`, `sso_identity`, `passkey`, `console_session`, `invitation`, `recovery_code`.
- **Raw-SQL-Ledger (`public.ledger_entry`) & Sicht `verbindung`:** Jede Sitzung, Gerätezuordnung und jeder Export wird über `SHA-256(Vorgänger-Hash + Nutzlast)` verkettet und über das externe Anker-Volume (`ANCHOR_FILE`) prüfbar gemacht.
- **Rollenmodell (DB-Werte):** `owner`, `admin`, `technician`, `auditor` (*Auditor mit Export*), `observer` (*Auditor ohne Export*). Passkey/WebAuthn ist Standard; OIDC-Domain-SSO (PKCE `S256`) schaltet sich bei gesetzten `SSO_*`-Variablen additiv zu (siehe [Enterprise-Admin-und-SSO](Enterprise-Admin-und-SSO)).
