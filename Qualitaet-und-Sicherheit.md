# Qualität, Tests & Sicherheit

Übersicht über die kryptografischen, datenbankseitigen und betrieblichen Sicherheitsgarantien sowie die reproduzierbaren Test- und Hygiene-Gates der RustDesk Wartungszentrale. Siehe ergänzend [Security-Policy](Security-Policy) und [Architektur-Details](Architektur-Details).

---

## 1. Zentrale Sicherheitsgarantien

- **SHA-256-Pinning der Clients (`1.5.3`):** Eingebettete oder per WinHTTP/Installer bezogene RustDesk-Binaries werden vor Start kryptografisch gegen fest verankerte SHA-256-Prüfsummen geprüft (`523ba0efbf62a21739961b62c7daaffb44d3da86139c546b364fd4e1333ed249` für `rustdesk-1.5.3-x86_64.exe`).
- **Commit-Pinning für `hbbs`/`hbbr` (`1.1.16`):** `deploy/rustdesk-server/build/build.sh` baut das Server-Image aus unverändertem Upstream-Quellcode ohne Build-Time-Secret-Patches und prüft sowohl das Server-Tag als auch `hbb_common` gegen `deploy/rustdesk-server/build/pins.txt`.
- **Datenbank-Rollen & Härtung (`console/db/`):**
  - Strikt getrennte Rollen (`roles.sql`, `scram-sha-256`): `wartung_owner` ausschließlich für Migrationen (`npm run db:migrate`), `wartung_app` für den Web-Prozess (`SELECT`/`INSERT` auf `ledger_entry`, kein `UPDATE`/`DELETE`, kein DDL).
  - `harden.sql` entzieht `PUBLIC` `CONNECT`/`CREATE` und verhindert für `wartung_app` temporäre Tabellen (`TEMP`), sodass kein Shadowing von `ledger_entry` möglich ist.
- **Manipulationssicheres Hash-Ledger & externer Anker:** `public.ledger_entry` verkettet Einträge per `SHA-256(Vorgänger-Hash + Nutzlast)`. Der Web-Container liest das externe Anker-Volume (`ANCHOR_FILE`) ausschließlich read-only; `cli anchor create` prüft zuvor die vollständige Kette.
- **Zwei-Host-Trennung & Request-Härtung (`console/src/proxy.ts`):** Browser-UI (`CONSOLE_HOST`) und Geräte-APIs (`DEVICE_API_HOST`) sind strikt getrennt. UI-Routen liefern auf API-Hosts `404`; jede UI-Antwort erhält eine Per-Request-CSP-Nonce, `__Host-*`-Cookies (`SameSite=Strict`) und blockiert `/_next/image` (`404`).
- **Re-Authentifizierung (5-Minuten-Step-Up):** Kritische Admin-Aktionen (`/geraete`, `/benutzer`) fordern eine frische WebAuthn-Bestätigung (`verified_at` innerhalb der letzten 5 Minuten über `/api/auth/confirm/*`).
- **BSI OPS.1.2.5 & Native 1-Klick-Härtung:**
  - PE-Ressourcen (`RT_RCDATA`: `WARTUNG_CFG`, `RUSTDESK_BIN`) kapseln Server, Key und Profil ohne PowerShell-Skripte oder Klartextdateien.
  - Arbeitsplätze deaktivieren Direct-IP, LAN-Discovery und unbeaufsichtigtes Passwort (`approve-mode=click`) mit Readback-Prüfung der `RustDesk2.toml`.
  - Server-Profile erzeugen 20-stellige CSPRNG-Passwörter per Windows CNG `BCryptGenRandom` (Rejection Sampling ohne Modulo-Bias) und sichern `new-device.txt` per SDDL (`O:SYG:BAD:(A;;FA;;;SY)(A;;FA;;;BA)` — nur `SYSTEM` und `Administrators`).

---

## 2. Automatisierte Test-Suiten & CI-Gates

Die GitHub-Actions-Pipeline (`.github/workflows/ci.yml`) prüft jede Änderung auf `main` in drei getrennten Jobs:

### Job 1: `verify-console` (Linux, Node 22)
```bash
npm --prefix console ci
npm --prefix console run lint    # ESLint über console/
npm --prefix console test        # Vitest Unit-Suite (78 Testdateien, ohne DB)
npm --prefix console run test:db # Vitest DB-Integration (35 Testdateien gegen embedded-postgres Port 54329)
npm --prefix console run build   # Prisma Generate + Strict TypeScript + Next.js 16 Production-Build
```

Zusätzlich für End-to-End-Prüfungen gegen den Production-Build (inkl. Passkey-Flow, RBAC, SSO-Mock und WebXR-Steuerpult):
```bash
npm --prefix console run test:e2e # 16 Playwright-E2E-Specs unter console/e2e/
```

### Job 2: `verify-linux` (Zero-Leak, Kundenpaket, QR-Setup)
```bash
# Öffentliches Zero-Leak-Gate über Working Tree & komplette Git-Historie
node scripts/zero-leak-check.mjs --worktree --history

# Kundenpaket- & Linux-Installer-Tests
node --test deploy/customer-package/tests/*.test.mjs
node deploy/customer-package/tests/test-linux-installer.mjs
node deploy/customer-package/tests/test-combined-package.mjs

# Offline-QR-Code-Contract-Tests (inkl. jsQR-Rückleseprüfung)
npm --prefix deploy/client-setup ci
npm --prefix deploy/client-setup test
```

### Job 3: `verify-windows` (Native C++17 & Builder)
```powershell
cmake -S deploy/one-click-windows -B build/one-click -A x64
cmake --build build/one-click --config Release
.\build\one-click\Release\test_oneclick_core.exe

node --test deploy/one-click-builder/tests/*.test.mjs
```

### Server-Stack-Tests (`deploy/rustdesk-server/tests/`)
```bash
bash deploy/rustdesk-server/tests/rustdesk-alerts.test.sh
bash deploy/rustdesk-server/tests/backup-restore.test.sh
```

---

## 3. Public-Repo Zero-Leak-Gate (`scripts/zero-leak-check.mjs`)

`node scripts/zero-leak-check.mjs --worktree --history` scannt sowohl den aktuellen Working Tree als auch `git log --all -p` automatisiert auf:
- API-Keys, GitHub-PATs und Private-Key-Header
- Unzulässige `.env`-Dateien (erlaubt sind nur `.env.example`) und Binär-/Archivartefakte (`.exe`, `.zip`, `.pem`, `.key`, …)
- Private/reale IPv4-Adressen, interne Infrastrukturnamen und persönliche Host-/Benutzernamen
- Absolute lokale OS-Dateisystempfade
- KI-/Agenten-Konfigurationsdateien und unerwünschte Commit-Trailer-Metadaten
