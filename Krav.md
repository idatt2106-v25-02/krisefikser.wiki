
# 🧾 Krav

## Funksjonelle krav
- Bruker skal kunne registrere konto med e-post og passord, samt verifisere via lenke (med støtte for ReCAPTCHA)  
- Bruker skal kunne logge inn og få tilgang til personlig funksjonalitet  
- Bruker skal kunne søke etter annonser og innhold, inkludert tilfluktsrom og krisehendelser på interaktivt kart  
- Bruker skal kunne se og oppdatere beredskapslager for egen husstand  
- Bruker skal kunne få varslinger (f.eks. utløpsdatoer, nye kriser)  
- Bruker skal kunne opprette eller bli med i en husstand og se delt beredskapslager  
- Bruker skal kunne opprette og administrere beredskapsgrupper  
- Admin-brukere skal kunne opprette, redigere og slette kartinnhold og krisehendelser  
- Ikke-innloggede brukere skal ha tilgang til kunnskapsartikler og generell informasjon  

## Ikke-funksjonelle krav
- Systemet skal være responsivt og fungere godt på både mobil og desktop (støtte for moderne nettlesere inkl. Chrome og Firefox)  
- Systemet skal ha svartid under 2 sekunder for alle vanlige brukeroperasjoner  
- Systemet skal ha god tilgjengelighet og følge WCAG 2.1-prinsippene for begripelighet og brukervennlighet  
- Backend skal ha minst 50 % testdekning (unit/integrasjon/E2E), frontend minst 30 % (fortrinnsvis enhetstester)  
- Applikasjonen skal støtte bruk av Spring Boot og MySQL, med REST-baserte API-er  
- All kildekode skal versjonskontrolleres med Git og ligge i skolens GitLab  
- Løsningen skal inkludere CI-pipeline i GitLab som kjører tester og gir testrapporter  
- All kommunikasjon skal være sikker og beskytte mot OWASP A03:2021 (inkl. XSS og SQL-injection)  
- Passord skal lagres kryptert (f.eks. med BCrypt), og løsningen skal ha totrinns autentisering for admin  
- Løsningen skal tilby logging både for feil og debugging, med tydelig skille mellom dem  

[🔙 Tilbake til Dokumentasjonssiden](Home)
