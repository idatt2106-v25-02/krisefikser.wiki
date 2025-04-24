# 🧾 Krav

---

## ✅ Funksjonelle krav

### 👤 Brukerhåndtering
- Registrere konto med e-post og passord
- Verifisere konto via bekreftelseslenke sendt på e-post
- ReCAPTCHA ved registrering
- Påkrevd godkjenning av personvernerklæring
- Innlogging med e-post og passord
- Glemt passord-funksjon

### 🔎 Navigasjon og informasjonsinnhenting
- Søke etter annonser og innhold
- Se tilfluktsrom, krisehendelser og møteplasser på interaktivt kart
- Tilgang til generell informasjon (før, under og etter krise)
- Lese nyheter og se kontaktinfo (ikke-innlogget bruker)

### 📦 Beredskapslager og husstand
- Se og oppdatere beredskapslager (med utløpsdatoer, mengde osv.)
- Motta varsler for utløpsdatoer og behov for påfyll
- Opprette eller bli med i en husstand
- Invitere andre til husstand
- Se og administrere felles beredskapslager

### 🤝 Grupper og samarbeid
- Opprette beredskapsgrupper og dele ressurser
- Velge hvilke varer som deles i gruppen
- Se status på delt beredskapslager
- Se posisjoner til medlemmer med stedsdeling aktivert

### 🛠️ Admin-funksjonalitet
- Opprette og redigere posisjoner på kartet (tilfluktsrom, hjertestartere m.m.)
- Opprette og redigere krisehendelser og scenarioer
- Opprette gamification-aktiviteter
- Invitere og administrere admin-brukere
- 2-trinns autentisering og passordkrav for admin

---

## ⚙️ Ikke-funksjonelle krav

### 📱 Brukervennlighet og tilgjengelighet
- Systemet skal være responsivt (mobilvennlig og desktop)
- Brukergrensesnittet skal være i samsvar med WCAG 2.1 (begripelighet)
- Intuitivt og tilpasset målgruppen
- Sortering og presentasjon av informasjon skal være tydelig og brukervennlig

### 🚀 Ytelse og skalerbarhet
- Svartid for vanlige operasjoner skal være under 2 sekunder
- Systemet skal støtte moderne nettlesere (minst Chrome og Firefox)

### 🛡️ Sikkerhet
- Passord skal lagres kryptert (f.eks. med BCrypt)
- Løsningen skal implementere autentisering og autorisering
- Beskyttelse mot OWASP A03:2021 – Injection (inkl. XSS og SQL injection)
- Logging av feil og hendelser, skille mellom feil og debug-logg

### 🧪 Testing og CI
- Minst 50% testdekning på backend (unit/integrasjon/E2E)
- Minst 30% testdekning på frontend (fortrinnsvis enhetstester)
- GitLab CI skal kjøre tester og generere testrapporter automatisk
- Kode skal være strukturert og lett å forstå (god dokumentasjon og bruk av design patterns)

### 📂 Teknisk struktur
- Kode skal lagres i GitLab (`idatt2106_2025_teamnr`)
- REST-basert backend med Spring Boot
- Web-klient bygget som SPA (eks: Vue)
- Database skal være MySQL (på NTNU-server eller lokalt)

---

[🔙 Tilbake til Dokumentasjonssiden](Home)
