# Servertjenester i Krisefikser.no

## Oversikt

Dette dokumentet beskriver servertjenestene som utgjør backend-løsningen i Krisefikser.no, utviklet som del av IDATT2106 – Systemutvikling med smidig prosjekt, vår 2025. Backend er bygget med Java og Spring Boot, og tilbyr et REST-API som muliggjør funksjonaliteten beskrevet i brukerhistoriene i prosjektets visjonsdokument.

## Teknologi og arkitektur

- **Språk og rammeverk:** Java 21 + Spring Boot 3.x
- **Byggesystem:** Maven
- **Databaseløsning:** MySQL (hostet av NTNU)
- **Arkitektur:** Lagdelt arkitektur (Controller → Service → Repository)
- **API-stil:** REST
- **Persistens:** JPA/Hibernate
- **Sikkerhet:** Spring Security m/ JWT  
  - **Merk:** Per nå returneres JWT i response-body, ikke i HttpOnly-cookie. Dette bør vurderes endret for å følge beste praksis.
- **CI/CD:** GitLab CI med testkjøring og Jacoco-dekning
- **Logging:** Slf4j/Logback

## REST-endepunkter

Backend tilbyr en rekke REST-endepunkter som dekker funksjonaliteten for både ikke-registrerte og registrerte brukere:

### Ikke-registrerte brukere

- `GET /api/shelters`: Finn tilfluktsrom i nærområdet
- `GET /api/crises` *(eller `/api/scenarios` i kode)*: Se kriseområder og status
- `GET /api/articles`: Les nyheter
- `POST /api/auth/register`: Opprett bruker
- `POST /api/auth/login`: Logg inn
- `POST /api/auth/verify-email`: Verifiser e-post
- `POST /api/auth/request-password-reset`: Be om tilbakestilling
- `POST /api/auth/complete-password-reset`: Nullstill passord

### Registrerte brukere

- `GET /api/inventory` *(eller `/api/item/food` og `/api/item/checklist` i kode)*: Hent husstandens beredskapslager
- `POST /api/item/food`: Legg til varer
- `DELETE /api/item/food/{id}`: Fjern varer
- `GET /api/readiness` *(eller `/api/item/summary`)*: Se beredskapsgrad
- `GET /api/map/meetingpoint` *(eller `/api/map-points`)*: Se møteplasser
- `GET /api/map/home`: Se hjemmeadresse i kart
- `GET /api/group` *(eller `/api/household` og `/api/household/member`)*: Se beredskapsgruppe
- `POST /api/group` *(eller `/api/household/invite`)*: Opprett gruppe / inviter medlemmer
- `GET /api/user/position`: Se posisjon til andre i sanntid (med samtykke)
- `POST /api/reflection`: Lagre refleksjoner etter krise

### Admin-tjenester

- `POST /api/map-point`: Legg til posisjon i kart
- `POST /api/scenario`: Opprett krisescenario
- `POST /api/gamification` *(hvis implementert)*
- `POST /api/auth/invite/admin`: Inviter ny admin
- **Alle admin-endepunkter krever admin-rolle. 2FA er støttet, men må sjekkes at det håndheves på alle relevante endepunkter.**

## Database

Løsningen benytter MySQL og er strukturert med følgende kjerne-tabeller (JPA-entiteter):

- `user` – Brukerinformasjon
- `household` – Husstandstilknytning
- `item` – Beredskapsvarer (FoodItem, ChecklistItem)
- `inventory_item` – Brukers lager *(modellert via relasjoner)*
- `group` – Beredskapsgrupper *(modellert som household)*
- `group_item` – Varer delt i gruppe *(modellert via relasjoner)*
- `scenario` – Aktive kriser
- `map_point` – Kartmarkører (tilfluktsrom, møteplasser, osv.)
- `reflection` – Refleksjon etter krise

Alle entiteter er mappet med JPA og koblet med `@ManyToOne`/`@OneToMany` der relevant.

## Sikkerhet

- Alle passord er kryptert med **BCrypt**
- JWT tokens benyttes for autentisering  
  - **Merk:** Per nå returneres JWT i response-body, ikke i HttpOnly-cookie. Dette bør vurderes endret for å følge beste praksis og dokumentasjon.
- Sensitive admin-funksjoner er sikret med:
  - Rollebasert tilgangskontroll (`@PreAuthorize`)
  - To-trinns autentisering (2FA) er støttet, men må sjekkes at det håndheves på alle relevante endepunkter.
  - **Rate-limiting:** Dokumentert, men ikke eksplisitt implementert i kodebasen per nå.
- OWASP A03:2021 (Injection) er dekket via:
  - Inputvalidering
  - Prepared statements med JPA

## Testing og kvalitet

- Enhetstester (JUnit + Mockito) for Services og Controllers
- Integrasjonstester for viktige API-er
- CI-pipeline kjører tester automatisk ved hver push
- Jacoco-rapport genereres med minst **50% testdekning**
- Eksempel på `gitlab-ci.yml` finnes i prosjektets repo

## Distribusjon og oppstart

Serverdelen pakkes som kjørbar `.jar`-fil via `mvn package`. Kan startes med:

```bash
java -jar target/krisefikser-backend.jar
```

## Avvik og forbedringspunkter

- **JWT bør settes i HttpOnly-cookie** for å følge beste praksis og dokumentasjon.
- **2FA bør håndheves eksplisitt** på alle admin-endepunkter.
- **Rate limiting** bør vurderes implementert for sensitive endepunkter.
- **Endepunkt-navn:** Noen endepunkter har litt annen URL-struktur i kode enn i dokumentasjon. Vurder å harmonisere for konsistens.


[🔙 Tilbake til Dokumentasjonssiden](Home)