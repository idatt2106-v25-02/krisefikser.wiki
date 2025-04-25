
# 🏗️ Arkitektur og Teknisk Dokumentasjon – Krisefikser.no

## 📌 Innholdsfortegnelse
1. Innledning
2. Produktoversikt og mål
3. Overordnet systemarkitektur
4. Teknisk løsningsarkitektur
5. Frontend-arkitektur
6. Backend-arkitektur
7. Databasemodell
8. Autentisering og sikkerhet
9. DevOps: Bygg, testing og CI/CD
10. Teknisk gjeld og forbedringspunkter
11. Videre arbeid

---

## 1. 📘 Innledning
Denne filen dokumenterer den tekniske arkitekturen og implementasjonen av Krisefikser.no, utviklet i emnet IDATT2106 ved NTNU våren 2025. Prosjektet bygger på smidig utvikling og utvikles i tett samarbeid med masterstudenter som fungerer som produkteiere.

---

## 2. 🎯 Produktoversikt og mål
**Krisefikser.no** er en webapplikasjon for å styrke egenberedskap blant Norges befolkning. Plattformen gir:
- Oversikt over beredskapslager
- Informasjon tilpasset faser: "Før, under, etter" krise
- Kartvisning av ressurser (tilfluktsrom, møteplasser, osv.)
- Mulighet for samarbeid i husstander og grupper
- Gamification for læring

---

## 3. 🧱 Overordnet systemarkitektur

 --- Kommentar  --- Legger inn bilde senere


## 4. 🏗️ Teknisk løsningsarkitektur
- **Frontend**: Vue 3 SPA med Vite bundler
- **Backend**: Spring Boot 3.4.4 med REST API
- **Persistens**: MySQL-database (på NTNU eller lokal)
- **Autentisering**: JWT med HttpOnly cookies
- **Kart og geodata**: Leaflet / OpenStreetMap API
- **CI**: GitLab CI for testing og bygging

---

## 5. 💻 Frontend-arkitektur
**Teknologier brukt:**
- Vue 3 (Composition API)
- Pinia (tilstandshåndtering)
- Vue Router
- VeeValidate + Yup
- Axios med `withCredentials: true`
- Cypress for E2E-testing

**Struktur:**
- `views/`: Registrering, Pålogging, Dashboard, Kriseoversikt
- `components/`: Gjenbrukbare elementer
- `stores/`: `UserStore`, `AuthStore`, `InventoryStore`
- `services/`: `api.ts` for Axios-instans

---

## 6. 🖥️ Backend-arkitektur
**Teknologier brukt:**
- Java 21 + Spring Boot 3.4.4
- Spring Web, Spring Security, Spring Data JPA
- SpringDoc OpenAPI for dokumentasjon
- MapStruct for DTO-konvertering
- H2 for lokal testing

**Arkitektur:**
- Lagdelt (Controller → Service → Repository)
- DTO-er brukt mellom frontend og backend
- Swagger (OpenAPI) genereres automatisk
- Egen autentiseringsflyt med JWT og refresh tokens

---



## 8. 🔐 Autentisering og sikkerhet
- JWT tokens i HttpOnly-cookies (Secure, SameSite=Lax)
- Refresh token-støtte og auto-login etter e-postverifisering
- ReCAPTCHA ved registrering
- To-faktor for admin
- Hashing av passord med BCrypt
- Tiltak mot brute-force (rate-limiting og lockout)
- Sjekk mot OWASP Top 10 (fokus på XSS og Injection)

---

## 9. ⚙️ DevOps – bygg, test og CI/CD
- `gitlab-ci.yml` for både frontend og backend
- Byggesystem: Maven (backend), Vite/npm (frontend)
- Testing:
  - 50%+ testdekning backend (JUnit + Mockito)
  - 30%+ frontend (unit + Cypress)
- Jacoco-rapport i GitLab Pages
- GitFlow med merge requests og code reviews

**Miljøvariabler:** håndtert med `.env` + `application.properties`

