# 📡 Servertjenester i Krisefikser.no

## 🧭 Oversikt

Dette dokumentet beskriver servertjenestene som utgjør backend-løsningen i Krisefikser.no, utviklet som del av IDATT2106 – Systemutvikling med smidig prosjekt, vår 2025. Backend er bygget med Java og Spring Boot, og tilbyr et REST-API som muliggjør funksjonaliteten beskrevet i brukerhistoriene i prosjektets visjonsdokument.

## 🔧 Teknologi og arkitektur

- **Språk og rammeverk:** Java 21 + Spring Boot 3.x
- **Byggesystem:** Maven
- **Databaseløsning:** MySQL (hostet av NTNU)
- **Arkitektur:** Lagdelt arkitektur (Controller → Service → Repository)
- **API-stil:** REST
- **Persistens:** JPA/Hibernate
- **Sikkerhet:** Spring Security m/ JWT + HTTPOnly cookies
- **CI/CD:** GitLab CI med testkjøring og Jacoco-dekning
- **Logging:** Slf4j/Logback

## 🌐 REST-endepunkter

Backend tilbyr en rekke REST-endepunkter som dekker funksjonaliteten for både ikke-registrerte og registrerte brukere:

### Ikke-registrerte brukere

- `GET /api/shelters`: Finn tilfluktsrom i nærområdet
- `GET /api/crises`: Se kriseområder og status
- `GET /api/articles`: Les nyheter
- `POST /api/auth/register`: Opprett bruker
- `POST /api/auth/login`: Logg inn
- `POST /api/auth/verify`: Verifiser e-post
- `POST /api/auth/forgot-password`: Be om tilbakestilling
- `POST /api/auth/reset-password`: Nullstill passord

### Registrerte brukere

- `GET /api/inventory`: Hent husstandens beredskapslager
- `POST /api/inventory`: Legg til varer
- `DELETE /api/inventory/{id}`: Fjern varer
- `GET /api/readiness`: Se beredskapsgrad
- `GET /api/map/meetingpoint`: Se møteplasser
- `GET /api/map/home`: Se hjemmeadresse i kart
- `GET /api/group`: Se beredskapsgruppe
- `POST /api/group`: Opprett gruppe / inviter medlemmer
- `GET /api/user/position`: Se posisjon til andre i sanntid (med samtykke)
- `POST /api/reflection`: Lagre refleksjoner etter krise

### Admin-tjenester

- `POST /api/admin/map/marker`: Legg til posisjon i kart
- `POST /api/admin/crisis`: Opprett krisescenario
- `POST /api/admin/gamification`: Opprett gamification-aktivitet
- `POST /api/admin/invite`: Inviter ny admin
- Alle admin-endepunkter krever tofaktorautentisering (2FA)

## 📦 Database

Løsningen benytter MySQL og er strukturert med følgende kjerne-tabeller:

- `user` – Brukerinformasjon
- `household` – Husstandstilknytning
- `item` – Beredskapsvarer
- `inventory_item` – Brukers lager
- `group` – Beredskapsgrupper
- `group_item` – Varer delt i gruppe
- `crisis_event` – Aktive kriser
- `map_marker` – Kartmarkører (tilfluktsrom, møteplasser, osv.)
- `reflection` – Refleksjon etter krise

Alle entiteter er mappet med JPA og koblet med `@ManyToOne`/`@OneToMany` der relevant.

## 🛡️ Sikkerhet

- Alle passord er kryptert med **BCrypt**
- JWT tokens benyttes for autentisering, lagret i **HttpOnly cookies**
- Sensitive admin-funksjoner er sikret med:
  - To-trinns autentisering (2FA)
  - Rate-limiting og brute-force beskyttelse
- OWASP A03:2021 (Injection) er dekket via:
  - Inputvalidering
  - Prepared statements med JPA

## 🧪 Testing og kvalitet

- Enhetstester (JUnit + Mockito) for Services og Controllers
- Integrasjonstester for viktige API-er
- CI-pipeline kjører tester automatisk ved hver push
- Jacoco-rapport genereres med minst **50% testdekning**
- Eksempel på `gitlab-ci.yml` finnes i prosjektets repo

## 📦 Distribusjon og oppstart

Serverdelen pakkes som kjørbar `.jar`-fil via `mvn package`. Kan startes med:

```bash
java -jar target/krisefikser-backend.jar


[🔙 Tilbake til Dokumentasjonssiden](Home)
