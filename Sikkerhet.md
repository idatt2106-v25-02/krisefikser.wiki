# 🔐 Sikkerhet

Dette dokumentet beskriver sikkerhetstiltak implementert i Krisefikser.app for å beskytte brukerdata og systemintegritet.

## OWASP-krav og implementering

Krisefikser.app følger OWASP (Open Web Application Security Project) sine beste praksiser for sikker webapplikasjonsutvikling. Vi har spesielt fokusert på:

1. **A01:2021 - Broken Access Control**: Implementert rollebasert tilgangskontroll og validering av brukerrettigheter for alle ressurser.
2. **A02:2021 - Cryptographic Failures**: Sikker håndtering av sensitive data gjennom korrekt kryptering av både data i transit og lagrede data.
3. **A03:2021 - Injection**: Beskyttelse mot injeksjonsangrep ved bruk av parameteriserte spørringer og input-validering.
4. **A07:2021 - Identification and Authentication Failures**: Robust autentiseringssystem med flere lag av sikkerhet.

## Autentiseringsmekanismer

### Passordbehandling
- **Sikker hashing**: Alle brukerpassord lagres aldri i klartekst, men hashet med bcrypt-algoritmen med dynamisk salt.
- **Passordkompleksitetskrav**: Minimum 8 tegn, må inneholde minst én stor bokstav, ett tall og ett spesialtegn.

### Flerlagsautentisering
- **Two-Factor Authentication (2FA)**: Implementert for admin-kontoer og tilgjengelig som opsjon for vanlige brukere.
- **E-postverifisering**: Alle nye brukerregistreringer krever verifisering via en engangslenke sendt til brukerens e-post.

### Token-basert autentisering
- **JWT (JSON Web Tokens)**: Brukes for autentisering autorisering av API-forespørsler.
- **Kort levetid access tokens**: JWT token som utløper etter 15 minutter. Brukes for å autorisere en bruker mellom frontend og backend.
- **Lang levetid refresh tokens**: JWT token som utløper etter 30 dager. Brukes for å fornye access tokens. Kan tilbakekalles om en tredjepart har fått tilgang til den.
- **Refresh token rotation**: Når en bruker fornyer sin access token med en refresh token, får de både en ny access og refresh token. Den gamle refresh token blir slettet. Dette medfører at en refresh token bare kan brukes en gang til å hente en access token.

## Beskyttelse mot vanlige angrep

### Menneskelig verifisering
- **Cloudflare Turnstile**: Implementert på registrerings- og innloggingsskjemaer for å forhindre automatiserte angrep.
- **Rate limiting**: Begrensning på antall innloggingsforsøk for å forhindre brute force-angrep.

### Injeksjonsbeskyttelse
- **Input-validering**: Grundig validering av alle brukerdefinerte inputs før prosessering.
- **Sanitering av output**: All brukerinput blir sanitert før visning for å forhindre XSS-angrep.

## Sikkerhetstesting og vedlikehold

- **Automatiserte sikkerhetstester**: Del av vår CI/CD-pipeline, kjører ved hver kodeendring.
- **Dependency scanning**: Regelmessig sjekk av tredjepartsbiblioteker for kjente sårbarheter.
- **Penetrasjonstesting**: Periodisk testing for å identifisere og utbedre potensielle sårbarheter.

## Håndtering av sikkerhetshendelser

- **Logging og monitorering**: Omfattende logging av sikkerhetsrelevante hendelser.
- **Responsprosedyrer**: Definerte prosedyrer for håndtering av potensielle sikkerhetshendelser.
- **Varslingsrutiner**: Etablerte rutiner for varsling av berørte brukere ved bekreftet sikkerhetsbrudd.

[🔙 Tilbake til Dokumentasjonssiden](Home)