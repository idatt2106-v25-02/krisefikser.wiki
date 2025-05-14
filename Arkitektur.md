## Systemstruktur

Krisefikser.no er implementert som to separate prosjekter som kommuniserer over REST. Denne separasjonen muliggjør uavhengig utvikling og deployment av hver del, noe som har vist seg verdifullt ved for eksempel frontend-oppdateringer uten nedetid på backend-tjenester.

### Frontend-struktur

Frontend-applikasjonen følger en komponentbasert arkitektur:

- Komponentbibliotek: Inneholder gjenbrukbare UI-elementer som `Button`, `Card`, og `Modal`
- Views: Sidekomponenter som `DashboardView`, `InventoryView`
- Stores: Tilstandshåndtering med Pinia, eksempelvis `useAuthStore`, `useNotificationStore`, `useAccessibilityStore` (implementert med Composition API)
- Router: Vue Router med definerte ruter og tilgangskontroll
- API-klienter: Autogenererte TypeScript-klienter fra OpenAPI-spec
- Tester: Vitest for enhetstest, Cypress for E2E

### Backend-struktur

Backend følger en standard lagdelt arkitektur:

- Controllers: REST-endepunkter (f.eks. `UserController`, `InventoryController`)
- Services: Forretningslogikk (f.eks. `AuthenticationService`, `InventoryService`, `NotificationWebSocketService`)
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
4. Tokens lagres i localStorage

Eksempel på token-struktur:

```json
{
  "sub": "user@example.com",
  "roles": ["USER"],
  "exp": 1616516156
}
```

### Tilstandshåndtering

Frontend bruker Pinia stores implementert med Composition API:

```typescript
// useAuthStore.ts
export const useAuthStore = defineStore('auth', () => {
  // State og actions implementert med ref/computed
  // ...
})
```

### Datalagring

Repository-mønsteret er implementert med Spring Data JPA:

```java
@Repository
public interface UserRepository extends JpaRepository<User, UUID> {
    Optional<User> findByEmail(String email);
    boolean existsByEmail(String email);
    List<User> findByRolesName(Role.RoleType rolesName);
}
```

### Sanntidskommunikasjon

Sanntidsoppdateringer håndteres med WebSocket og STOMP:

```typescript
// Frontend (NotificationService)
await webSocket.subscribe<NotificationResponse>(
  `/user/${userEmail}/queue/notifications`,
  (notification) => {
    notificationStore.addNotification(notification)
    // TTS hvis aktivert
  }
)
```

```java
// Backend (NotificationWebSocketService)
@Service
public class NotificationWebSocketService {
  private final SimpMessagingTemplate messagingTemplate;

  public void sendNotification(User user, NotificationResponse notificationResponse) {
    messagingTemplate.convertAndSendToUser(
        user.getEmail(),
        "/queue/notifications",
        notificationResponse);
  }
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

#### Backend

- JUnit (with Mockito) for unit, controller, and integration tests
- Run with: `./mvnw test -Dspring.profiles.active=test`
- **Test coverage:** 77% lines, 58% branches (see JaCoCo report for details)

#### Frontend

- Vitest for unit tests, Cypress for E2E
- Run unit tests with: `pnpm test:unit --coverage`
- **Test coverage:** 7.5% lines/statements (see `/frontend/coverage/index.html` for details)

## Utviklingsprosess

### Versjonskontroll

Git-workflow med beskyttede branches:

- Feature branches → Develop → Main
- Pull requests krever:
  - Code review
  - Passerende tester
  - Ingen kritiske Sonar-issues

### Kontinuerlig Integrasjon

CI is handled by GitHub Actions and runs on every push and pull request to `main` and `develop`:

- **Backend:**  
  - Cleans Maven cache and build artifacts
  - Formats Java code (auto-committed if needed)
  - Runs all tests and generates a JaCoCo coverage report (`mvn -Dspring.profiles.active=test clean verify jacoco:report`)
  - Uploads the coverage report as an artifact

- **Frontend:**  
  - Cleans node modules and build artifacts
  - Installs dependencies with pnpm
  - Builds the frontend
  - Runs ESLint for code quality
  - Runs all unit tests with Vitest

Artifacts (like the backend coverage report) are retained for 7 days.

### Kodekvalitet

Automatiserte sjekker inkluderer:

- ESLint med TypeScript
- Prettier for formatering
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