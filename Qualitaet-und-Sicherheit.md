# Qualität & Sicherheit

## Zentrale Sicherheitsgarantien
- **SHA-256 Pinning:** Eingebettete oder geladene RustDesk `1.5.3`-Binaries werden vor Start kryptografisch geprüft.
- **Minimale DB-Rechte (`wartung_app`):** Kein `UPDATE`/`DELETE` auf `ledger_entry`.
- **Re-Authentifizierung:** Kritische Geräte- und Rollenaktionen fordern eine frische Bestätigung (5-Minuten-Fenster).
- **Keine Klartext-Geheimnisse bei Kunden:** PE-Ressourcen (`RT_RCDATA`) kapseln Server und Public Key direkt in der EXE.

## Prüf-Kommandos
```powershell
node --test deploy/one-click-builder/tests/*.test.mjs
node --test deploy/customer-package/tests/*.mjs
npm --prefix deploy/client-setup test
node scripts/zero-leak-check.mjs --worktree --history
```
