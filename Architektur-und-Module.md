# Architektur & Module

## 1. Unveränderte Upstream-Kerne + eigene Verwaltungsschicht
- **Kein Client-/Server-Fork:** Der offizielle RustDesk-Client (`v1.5.3`, SHA-256 geprüft) und `hbbs`/`hbbr` (`v1.1.16`) laufen unverändert.
- **Eigene Konsole (`console/`):** Implementiert die Client-HTTP-Endpunkte (`/api/heartbeat`, `/api/sysinfo`, `/api/audit/conn`, `/api/audit/file`, `/api/audit/alarm`, `/api/herkunft`) und ergänzt Mandanten, Inventar, Sitzungsverlauf, Exporte und WebXR-Steuerpult (`/steuerpult`).

## 2. Zwei-Host- & Zwei-Zonen-Trennung
- **`CONSOLE_HOST` (Browser-UI):** Nur Browser-Aufrufe mit passendem `Origin`, strenger CSP und `__Host-*` Cookies (`SameSite=Strict`).
- **`DEVICE_API_HOST` (`DEVICE_ZONES`):** Nimmt ausschließlich Geräte-Telemetrie entgegen; Admin-/Login-Routen antworten dort gezielt mit `404`.
- **Zonen (`kunden` vs. `intern`):** Getrennte Server-Keys und Ports verhindern, dass ein Vorfall auf Kundenseite interne Systeme betrifft.

## 3. Manipulationssicheres Audit-Ledger & RBAC
- **PostgreSQL Hash-Ledger (`ledger_entry`):** Jede Sitzung, Gerätezuordnung und jeder Export wird über `SHA-256(Vorgänger-Hash + Nutzlast)` verkettet und über ein externes Anker-Volume prüfbar gemacht.
- **Rollenmodell (DB-Werte):** `owner`, `admin`, `technician`, `auditor` (*Auditor mit Export*), `observer` (*Auditor ohne Export*). Passkey/WebAuthn ist Standard; OIDC-Domain-SSO (PKCE `S256`) schaltet sich bei gesetzten `SSO_*`-Variablen additiv zu.
