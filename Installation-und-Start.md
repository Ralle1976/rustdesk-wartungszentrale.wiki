# Installation & Start

## 1. Konsole lokal entwickeln & testen (`console/`)
Voraussetzungen: Node.js (`>= 20`, in CI: `22`), npm, PostgreSQL (DB-Tests starten automatisch ein wegwerfbares `embedded-postgres` auf Port `54329`).

```bash
npm --prefix console ci
npm --prefix console run lint
npm --prefix console test        # Unit-Tests (78 Testdateien, inkl. Prisma Generate)
npm --prefix console run test:db # DB-Tests (35 Testdateien gegen embedded-postgres)
npm --prefix console run build   # Strict TypeScript & Next.js 16 Production-Build
```

## 2. Server-Stack & Konsole per Docker Compose betreiben
- **RustDesk Server (`hbbs`/`hbbr` `1.1.16`):** siehe [Server-Stack-Deployment](Server-Stack-Deployment) (`deploy/rustdesk-server/`)
- **Konsole (`console/` + PostgreSQL 16):** siehe [Konsole-Deployment](Konsole-Deployment) (`deploy/console-stack/`)

## 3. Native Windows 1-Klick-EXEs bauen (C++17 / CMake)
Voraussetzungen: MSVC C++17 Toolset (VS 2022 BuildTools) + Windows SDK, CMake `>= 3.20`, Node.js `>= 20`.

```powershell
# C++17 Stubs kompilieren und Kern-Tests ausführen
cmake -S deploy/one-click-windows -B build/one-click -A x64
cmake --build build/one-click --config Release
.\build\one-click\Release\test_oneclick_core.exe

# Kunden-EXEs + SHA256SUMS.txt erzeugen
node deploy/one-click-builder/build-oneclick.mjs `
  --server "wartung.example.com" `
  --api-server "https://wartung-api.example.com" `
  --key "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=" `
  --operator "Beispiel IT GmbH" `
  --embed-binary ".\downloads\rustdesk-1.5.3-x86_64.exe"
```

Details zu Profilen, Hardening, QR-Setup, Linux-1-Klick und Authenticode-Signatur über `signtool.exe` stehen unter [OneClick-Installer-Anleitung](OneClick-Installer-Anleitung). Alle Test- und Hygiene-Kommandos sind in [Qualitaet-und-Sicherheit](Qualitaet-und-Sicherheit) zusammengefasst.
