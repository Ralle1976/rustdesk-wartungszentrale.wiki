# Installation & Start

## 1. Konsole lokal entwickeln & testen (`console/`)
Voraussetzungen: Node.js, npm, PostgreSQL (Tests nutzen `embedded-postgres`).

```bash
npm --prefix console ci
npm --prefix console run lint
npm --prefix console test       # Unit-Tests (mit Prisma Generate)
npm --prefix console run test:db # DB-Tests gegen wegwerfbares PostgreSQL
npm --prefix console run build  # Next.js 16 Production-Build
```

## 2. Server-Stack & Konsole per Docker Compose betreiben
- **RustDesk Server (`hbbs`/`hbbr` `1.1.16`):** siehe [`deploy/rustdesk-server/README.md`](https://github.com/Ralle1976/rustdesk-wartungszentrale/blob/main/deploy/rustdesk-server/README.md)
- **Konsole (`console/` + PostgreSQL):** siehe [`deploy/console-stack/README.md`](https://github.com/Ralle1976/rustdesk-wartungszentrale/blob/main/deploy/console-stack/README.md)

## 3. Native Windows 1-Klick-EXEs bauen (C++17 / CMake)
```powershell
# C++17 Stubs kompilieren und Kern-Tests ausführen
cmake -S deploy/one-click-windows -B build/one-click -A x64
cmake --build build/one-click --config Release
.\build\one-click\Release\test_oneclick_core.exe

# Kunden-EXEs + SHA256SUMS.txt erzeugen
node deploy/one-click-builder/build-oneclick.mjs `
  --server "wartung.example.com" `
  --key "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=" `
  --operator "Beispiel IT GmbH" `
  --embed-binary ".\downloads\rustdesk-1.5.3-x86_64.exe"
```

Details inkl. Code-Signing über `signtool.exe` stehen in [`docs/INSTALLATION_ONECLICK.md`](https://github.com/Ralle1976/rustdesk-wartungszentrale/blob/main/docs/INSTALLATION_ONECLICK.md).
