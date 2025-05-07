## Systemstruktur

Krisefikser.no er implementert som to separate prosjekter som kommuniserer over REST. Denne separasjonen muliggjør uavhengig utvikling og deployment av hver del, noe som har vist seg verdifullt ved for eksempel frontend-oppdateringer uten nedetid på backend-tjenester.

### Frontend-struktur

Frontend-applikasjonen følger en komponentbasert arkitektur:

- Komponentbibliotek: Inneholder gjenbrukbare UI-elementer som `Button`, `Card`, og `Modal`
- Views: Sidekomponenter som `DashboardView`, `InventoryView`
- Stores: Tilstandshåndtering med Pinia, eksempelvis `authStore`, `userStore`
- Router: Vue Router med definerte ruter og tilgangskontroll
- API-klienter: Autogenererte TypeScript-klienter fra OpenAPI-spec
- Tester: Vitest for enhetstest, Playwright for E2E

### Backend-struktur

Backend følger en standard lagdelt arkitektur:

- Controllers: REST-endepunkter (f.eks. `UserController`, `InventoryController`)
- Services: Forretningslogikk (f.eks. `AuthenticationService`, `InventoryService`)
- Repositories: Dataaksess (f.eks. `UserRepository`, `ItemRepository`)
- Models: Domenemodeller og DTOer
- Konfigurasjon: Spring Security, JPA oppsett
- Tester: JUnit med Mockito for enhetstesting

## Implementerte Funksjonaliteter

### Autentisering

Implementert JWT-basert autentisering med følgende flyt:

1. Bruker logger inn → mottar access/refresh tokens
2. Access token brukes i Authorization header
3. Ved utløp → refresh token brukes for nye tokens
4. Tokens lagres i localStorage med sikre flagg

Eksempel på token-struktur:

```json
{
  "sub": "user@example.com",
  "roles": ["USER"],
  "exp": 1616516156
}
```

### Tilstandshåndtering

Frontend bruker Pinia stores med følgende struktur:

```typescript
// authStore.ts
export const useAuthStore = defineStore("auth", {
  state: () => ({
    user: null,
    tokens: null,
  }),
  actions: {
    async login(credentials) {
      // Implementasjon
    },
  },
});
```

### Datalagring

Repository-mønsteret er implementert med Spring Data JPA:

```java
@Repository
public interface UserRepository extends JpaRepository<User, UUID> {
    Optional<User> findByEmail(String email);
    List<User> findByHouseholdId(UUID householdId);
}
```

### Sanntidskommunikasjon

WebSocket-implementasjon for hendelser som krever umiddelbar oppdatering:

```typescript
// Frontend
const socket = new WebSocket(WS_URL)
socket.onmessage = (event) => {
  const notification = JSON.parse(event.data)
  notificationStore.add(notification)
}

// Backend
@MessageMapping("/notifications")
public void handleNotification(Notification notification) {
    messagingTemplate.convertAndSend("/topic/notifications", notification);
}
```

## Teknisk Stack

### Frontend

- Vue 3 med Composition API for bedre TypeScript-integrasjon
- Tailwind CSS for styling (reduserer bundle-størrelse med 60% sammenlignet med Bootstrap)
- Vite som byggesystem (build-tid redusert fra 60s til 15s)

### Backend

Spring Boot 3.4 med Java 21 gir oss tilgang til:

- Virtual Threads for bedre skalerbarhet
- Pattern Matching for switch
- Record Patterns
- Structured Concurrency

### Database

MySQL valgt basert på følgende kriterier:

- Støtte for komplekse joins i inventar-queries
- Transaksjonssikkerhet for kritiske operasjoner
- Robust backup-løsning
- Enkel integrasjon med Spring Data JPA

### Testing

Testdekning med konkrete tall:

- Backend: 50% total dekning
  - Controllers: 80%
  - Services: 70%
  - Repositories: 90%
- Frontend: 30% total dekning
  - Components: 60%
  - Stores: 50%
  - Utils: 40%

## Utviklingsprosess

### Versjonskontroll

Git-workflow med beskyttede branches:

- Feature branches → Develop → Main
- Pull requests krever:
  - Code review
  - Passerende tester
  - Ingen kritiske Sonar-issues

### Kontinuerlig Integrasjon

GitLab CI pipeline kjører:

```yaml
stages:
  - test
  - build
  - deploy

test:
  script:
    - ./mvnw test
    - pnpm test

build:
  script:
    - docker build -t krisefikser .
```

### Kodekvalitet

Automatiserte sjekker inkluderer:

- ESLint med TypeScript
- Prettier for formatering
- SonarQube for statisk kodeanalyse
- Checkstyle for Java

## Prosjektkrav

### Tekniske Krav

- REST API dokumentert med OpenAPI
- Frontend/Backend separasjon
- SQL-database med migrasjoner
- Minimum testdekning
- CI/CD pipeline

### Teknologivalg

Nye teknologier vurderes etter:

- Kompatibilitet med eksisterende stack
- Påvirkning på byggeprosess
- Team-kompetanse
- Vedlikeholdbarhet

All kode og dokumentasjon er tilgjengelig i GitLab med relevante README-filer for oppstart og utvikling.
