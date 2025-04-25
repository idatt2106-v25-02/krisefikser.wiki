
---

## 🔐 Miljøvariabler

Legg til følgende `.env`-filer i rotmappen (ikke committed):

- `.env` for frontend
- `.env.local` eller `application.properties` for backend

Eksempler finnes i `*.env.example`.

---

## 🧪 Testing

- Frontend: Cypress for E2E, Vitest for unit
- Backend: JUnit 5 + Mockito
- CI kjører automatisk testene ved push via `.gitlab-ci.yml`

---

## 📦 CI/CD

Begge prosjektene har egne `.gitlab-ci.yml`-filer med:

- Bygg og test
- Jacoco-rapportering (backend)
- Avhengighetssjekk
- Mulighet for staging-deploy (valgfritt)

---

## 👥 Roller og konvensjoner

- Koden skal følge `camelCase` i JS/TS og `PascalCase` i Java-klasser
- DTO-er skilles fra entiteter
- Git-konvensjon: feature/branch, squash-merge med godkjent MR
- Alle commits må trigge pipeline og bestå tester

---

## 📚 Videre lesning

- `arkitektur.md` – Teknisk arkitektur og stack
- `README.md` – Lokal oppsett og kjøring
- `docs/` (hvis opprettet) – Designfiler, figurer, rapporter

---

> 📌 Oppdatert: april 2025 – Struktur kan utvides ved behov underveis i utviklingen.


[🔙 Tilbake til Dokumentasjonssiden](Home)
