# Wartungszentrale Console — Produktiv-Container-Stack

Reproduzierbares Docker-Compose-Deployment für die eigenentwickelte **Wartungszentrale-Konsole** (`console/` — Next.js `16.4.6` + PostgreSQL 16 mit getrennten Rollen `wartung_owner` / `wartung_app`, Hash-Ledger-Anker-Volume und Traefik-HTTPS-Routing).

## Schnellstart (Linux-Host mit Traefik)

```bash
cd deploy/console-stack
cp .env.example .env
# Alle Passwörter & ADDRESS_TAG_KEY in .env mit Zufallswerten füllen (chmod 600 .env)

# 1. Images bauen
docker compose build

# 2. PostgreSQL + Härtung (db/harden.sql) + Migrationen + ersten Ledger-Anker initialisieren
docker compose up -d postgres
docker compose run --rm -v "$PWD/bootstrap-db.sh:/tmp/bootstrap-db.sh:ro" cli bash /tmp/bootstrap-db.sh

# 3. Initiales Eigentümer-Einrichtungswort erzeugen (15 Min gültig für /einrichtung)
docker compose run --rm cli npm run cli -- person bootstrap --name "Admin"

# 4. Web-Konsole starten
docker compose up -d console
```

## Zentrale Umgebungsvariablen (`.env.example`)

| Variable | Zweck |
| --- | --- |
| `CONSOLE_HOST` | Hostname der Browser-UI (`CONSOLE_ORIGIN=https://${CONSOLE_HOST}`) |
| `DEVICE_API_HOST` / `DEVICE_API_HOST_INTERN` | Separate Hostnamen für die Geräte-APIs (`kunden` bzw. `intern`) |
| `DEVICE_ZONES` | Zuordnung Hostname → Zone, z. B. `wartung-api.example.com=kunden,intern-api.example.com=intern` |
| `REQUIRE_HARDWARE_KEY` | `1` erzwingt Hardware-FIDO2-Keys; `0` nur für Erstsetup ohne Hardware-Token |
| `ALLOW_WEB_RECOVERY` | Standard `0` (`/wiederherstellung` liefert `404`); nur für Notfall-Recovery kurzzeitig `1` |
| `RUSTDESK_GATEWAY_URL` | Optionales `wss://`-Gateway für Live-Übertragung im WebXR-Steuerpult `/steuerpult` |
| `ADDRESS_TAG_KEY` | 64-Zeichen-Hex-Schlüssel zur Pseudonymisierung von Client-/Peer-IP-Tags |
| `POSTGRES_SUPERPASS`, `WARTUNG_OWNER_PASS`, `WARTUNG_APP_PASS` | Getrennte Zugangsdaten (`db/roles.sql`, `scram-sha-256`) |

Optionale `SSO_*`-Variablen für OIDC-Domain-SSO sind unter [Enterprise-Admin-und-SSO](Enterprise-Admin-und-SSO) dokumentiert.

## Verwaltungs-CLI im `cli`-Container

Alle Befehle laufen über `docker compose run --rm cli npm run cli -- <Befehl>` (Details: `console/src/cli/main.ts`):

- `device list` · `device assign <rustdeskId> <tenant> --by <name> [--uuid <prefix>]` · `device lock|unlock|unassign <rustdeskId> --by <name>`
- `tenant add <name> --kind customer|internal --by <name> [--status <text>]`
- `connection list [--device <rustdeskId>] [--limit <n>] [--page <n>]`
- `anchor create` (prüft die gesamte Kette und schreibt den Kettenstand nach `ANCHOR_FILE`)
- `person bootstrap --name <name>` · `person add <name> <role> --by <name>` · `person list` · `person lock|unlock|passkey-reset <name> --by <name>`

## Hinweise zur Sicherheit & Zwei-Zonen-Trennung

- Der Web-Container (`console`) erhält **nur** `APP_DATABASE_URL` (`wartung_app`) und liest das Anker-Volume `console-anchor` (`ANCHOR_FILE=/var/lib/wartung-anchor/ankers.jsonl`) **read-only**.
- `MIGRATION_DATABASE_URL` (`wartung_owner`) und PostgreSQL-Superuser-Zugangsdaten existieren ausschließlich im `cli`-Service (`profiles: ["ops"]`) bei Migrationen/Wartung.
- Browser-UI (`CONSOLE_HOST`) und Geräte-APIs (`DEVICE_API_HOST`, `DEVICE_API_HOST_INTERN`) sind in `console/src/proxy.ts` strikt getrennt.
- **Owner-Recovery standardmäßig geschlossen (`ALLOW_WEB_RECOVERY=0`):** `/anmeldung` zeigt keine öffentlichen Setup-/Recovery-Links. Im Notfall per SSH kurzzeitig `ALLOW_WEB_RECOVERY=1` setzen → `docker compose up -d console` → über `/wiederherstellung` Passkey erneuern → wieder auf `ALLOW_WEB_RECOVERY=0` zurückstellen und `docker compose up -d console`. Einladungen / Ersteinrichtung laufen direkt über `https://<CONSOLE_HOST>/einrichtung`.
