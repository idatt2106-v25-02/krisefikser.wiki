# 🌱 Bærekraft i Systemutvikling

## Introduksjon

Bærekraftig utvikling defineres som:
> «Utvikling som tilfredsstiller dagens behov uten å ødelegge mulighetene for at kommende generasjoner skal få dekket sine behov.» – Brundtlandrapporten

I programvareutvikling betyr dette at vi må ta hensyn til mer enn bare funksjonalitet og ytelse – vi må også tenke på sosiale, individuelle, økonomiske, tekniske og miljømessige konsekvenser.

---

## 🌍 FNs Bærekraftsmål (SDGs) og digital teknologi

De 17 bærekraftsmålene fra FN representerer globale mål for å oppnå en bedre og mer bærekraftig fremtid. De spenner over fattigdom, helse, utdanning, likestilling, klima og mer.

Ved å utvikle digitale løsninger bevisst kan vi bidra til flere av disse målene.

## Teknologiens rolle i bærekraftig utvikling

Moderne teknologi og systemutvikling utgjør kraftfulle verktøy for å akselerere fremgangen mot bærekraftsmålene. Digitale løsninger kan bidra til å:

* **Effektivisere ressursbruk**: Smarte systemer kan optimalisere energiforbruk, transport og produksjonsprosesser, noe som reduserer klimautslipp (Mål 13).
* **Demokratisere tilgang**: Digitale plattformer kan gi tidligere marginaliserte grupper tilgang til utdanning, helsetjenester og finansielle tjenester (Mål 1, 3, 4, 10).
* **Fremme transparens**: Teknologi kan styrke institusjoner gjennom åpne data og sikre transaksjoner (Mål 16).
* **Muliggjøre datadrevet beslutningstaking**: Avansert analyse av store datamengder kan identifisere mønstre og løsninger på komplekse utfordringer.

## Bærekraftig systemutvikling

For å sikre at teknologiutvikling faktisk bidrar til bærekraftsmålene, bør systemutviklere integrere følgende prinsipper:

1. **Inkluderende design**: Sørge for at digitale løsninger er tilgjengelige for alle, inkludert personer med funksjonsnedsettelser og de med begrenset teknologisk kompetanse (Mål 10).
2. **Energieffektivitet**: Minimere energiforbruket i både utviklingsprosessen og sluttproduktets drift (Mål 7, 13).
3. **Sirkulærøkonomi**: Designe med tanke på produktets livssyklus, inkludert materialer, reparerbarhet og resirkulering (Mål 12).
4. **Etisk databruk**: Sikre personvern, rettferdig representasjon og transparens i algoritmer og kunstig intelligens (Mål 16).
5. **Lokal tilpasning**: Utvikle løsninger med forståelse for lokale kontekster, behov og begrensninger (Mål 17).

---

## ♻️ The Sustainability Awareness Framework (SusAF)

SusAF er et rammeverk som hjelper utviklingsteam med å forstå hvordan et system påvirker bærekraft langs fem dimensjoner:

1. **Individuell** – brukerens helse, læring, autonomi, sikkerhet og personvern
2. **Sosial** – fellesskap, inkludering, tillit og rettferdighet
3. **Økonomisk** – verdiskaping, innovasjon, kundehåndtering og leverandørkjeder
4. **Miljømessig** – ressursbruk, forurensning, energi, biologisk mangfold og transport
5. **Teknisk** – vedlikeholdbarhet, brukervennlighet, sikkerhet, skalerbarhet og fleksibilitet

## 🧭 SusAF-veiledningsspørsmål

Hver dimensjon har tilknyttede refleksjonsspørsmål. Nedenfor finner du svar på disse spørsmålene for Krisefikser.app:

### Sosial dimensjon

#### Fellesskapsfølelse
*Fellesskapsfølelse betyr følelsen av å tilhøre en organisasjon, et område eller en gruppe likesinnede mennesker.*

**Hvordan kan produktet eller tjenesten påvirke en persons følelse av tilhørighet til disse gruppene?**

Krisefikser.app styrker brukernes følelse av tilhørighet ved å la dem opprette og bli med i husholdninger og beredskapsgrupper. Delte beredskapsinventarer og sanntidskart over gruppemedlemmer skaper et fellesskap rundt personlig beredskap, både innenfor husholdninger og på tvers av nabolag.

#### Tillit
*Tillit betyr å ha en fast tro på påliteligheten, sannhetsgehalten eller evnen til noen eller noe.*

**Hvordan kan produktet eller tjenesten endre tilliten mellom brukerne og virksomheten som eier systemet?**

Åpenhet i datahåndtering (personvernpolicy-side, e-postverifisering) og tett integrasjon med pålitelige offentlige kilder (DSB-kart, politilogg) bygger tillit mellom brukere og plattformen. ReCAPTCHA, tofaktorautentisering for administratorer og OWASP-kodekontroller sikrer også teknisk pålitelighet.

#### Inkludering og mangfold
*Inkludering og mangfold refererer til inkludering av mennesker som ellers kan bli ekskludert eller marginalisert.*

**Hvordan kan produktet eller tjenesten påvirke hvordan mennesker oppfatter andre?**

**Hvilke effekter kan det ha på brukere med forskjellig bakgrunn, aldersgrupper, utdanningsnivå eller andre forskjeller?**

Ved å tilby både anonyme informasjonsområder (uten innlogging) og skreddersydd funksjonalitet for ulike brukergrupper (f.eks. eldre, personer med funksjonshemninger), kan alle få tilgang til relevante beredskapsråd. Quizer og interaktive guider tilpasser seg ulike kompetansenivåer, og grensesnittet følger WCAG 2.1 for universell utforming.

#### Likhet
*Likhet betyr kvaliteten av å være rettferdig og upartisk.*

**Hvordan kan systemet få folk til å bli behandlet forskjellig fra hverandre? (tenk dataanalyse eller beslutningsstøtte)**

Automatiserte varsler for utløpsdatoer og påfyllingsbehov gir alle husholdningsmedlemmer lik innsikt uavhengig av teknisk ferdighet. Analytiske funksjoner som beredskapsnivågrafer behandler hver bruker upartisk basert på deres registrerte inventar.

#### Deltakelse og kommunikasjon
*Deltakelse og kommunikasjon refererer til å formidle eller utveksle tanker, meninger eller informasjon ved tale, skrift eller tegn.*

**Hvordan kan produktet eller tjenesten endre måten folk:**
- **skaper nettverk?**
  Invitere andre til din husholdning eller beredskapsgruppe, dele utvalgte gjenstander og markere posisjoner på kartet.
- **deltar i gruppearbeid?**
  Delte inventaroppdateringer og refleksjoner etter hendelser fremmer teamarbeid.
- **støtter, kritiserer eller argumenterer med andre?**
  Admingrensesnittet for publisering og oppdatering av krisescenarier muliggjør brukerinvolvering.

### Individuell dimensjon

#### Helse
*Helse betyr tilstanden til en persons mentale eller fysiske tilstand.*

**Hvordan kan produktet eller tjenesten forbedre eller forverre en persons fysiske, mentale og/eller emosjonelle helse?**
*(For eksempel, kan det få en person til å føle seg undervurdert, respektløst behandlet, avhengig eller tvunget?)*

- **Positivt:** Økt kunnskap og beredskap reduserer stress og angst om potensielle kriser. Varsler i rett tid kan forhindre fysisk skade (f.eks. utløpte førstehjelpsutstyr).
- **Negativt:** Hyppige varsler kan føles belastende eller øke angst hos mer sensitive brukere.

#### Livslang læring
*Livslang læring betyr bruk av læringsmuligheter gjennom menneskers liv for kontinuerlig utvikling.*

**Hvordan kan produktet eller tjenesten påvirke folks kompetanse?**

Interaktive quizer og scenariomoduler gir kontinuerlig utdanning om beredskap. Spillifiseringshistorikk motiverer brukere til å gjenbesøke læring over tid og utdype sin kompetanse.

#### Personvern
*Personvern betyr å være fri fra inntrengning eller forstyrrelse i ens privatliv.*

**Hvordan kan produktet eller tjenesten eksponere (eller hjelpe til med å skjule) en persons identitet, oppholdssted eller relasjoner?**

Alle sensitive data (lokasjon, husholdningsmedlemmer) kontrolleres av brukersamtykke. Lokasjonsdeling er valgfritt, deaktivert som standard, med krisetidsvarsler for rask aktivering om ønskelig.

#### Sikkerhet
*Sikkerhet betyr å være beskyttet mot fare, risiko eller skade.*

**Hvordan kan produktet eller tjenesten eksponere (eller beskytte) en person fra fysisk skade?**

**Hvordan kan det få en person til å føle seg mer (eller mindre) utsatt for skade?**

**Hva om det brukes på en utilsiktet måte?**

- **Fysisk:** Varsler for evakueringsruter (tilfluktsrom, møtepunkter) beskytter mot skade.
- **Digital:** Sterk autentisering, OWASP-herding og kryptering beskytter mot databrudd.
- **Misbruk:** Feilaktige varsler eller utdaterte kartdata kan skape falsk sikkerhet.

#### Handlekraft
*Handlekraft betyr kapasiteten til et individ til å handle eller ta beslutninger av egen fri vilje.*

**Hvordan kan produktet eller tjenesten bemyndiggjøre (eller forhindre) en person fra å ta en handling/beslutning når det er nødvendig?**

**Kan de som påvirkes av produktet eller tjenesten forstå dets implikasjoner, uttrykke bekymringer eller bli representert av noen?**

Brukere kontrollerer registrering, husholdnings- og gruppevalg, lokasjonsdeling og gjenstandsdeling. Klare personverninnstillinger og muligheten til å registrere og dele refleksjoner gir brukerne mulighet til å forstå og uttrykke bekymringer.

### Miljømessig dimensjon

#### Materialer og ressurser
*Materialer og ressurser betyr utstyr og annet materiale som kreves for systemet, inkludert for brukere av systemet.*

**Hvordan påvirker systemet bruken av materialer og ressurser i det tekniske systemet og dets brukere?**

**Hvordan endrer systemet måten folk forbruker materiale på? For eksempel, oppmuntrer det folk til å kjøpe mer eller mindre?**

Appen oppmuntrer til planlagte kjøp fremfor panikkkjøp, noe som bidrar til å redusere avfall av mat, emballasje og andre materialer. Systemet selv produserer ingen direkte utslipp.

#### Jord-, atmosfærisk og vannforurensning
*Tenk igjen på utstyret og forsyningene som er en del av eller nødvendige for systemet.*

App-basert løsning har minimal direkte miljøpåvirkning.

#### Biologisk mangfold og arealbruk
*Biologisk mangfold og arealbruk betyr å påvirke villdyrs evne til å eksistere.*

**Hvordan kan systemet skape endringer i sammensetningen, størrelsen eller bruken av land?**

**Hvordan kan dette påvirke ville arter som er avhengige av land eller vann?**

Ingen direkte påvirkning—helt digital. Men ved å motvirke panikklager, kan det indirekte redusere press på landbruksland og økosystemer.

#### Energi
*Energi betyr kravene for å kjøre systemet, men også for brukere av systemet eller andre som påvirkes av systemet.*

**Hvordan påvirker systemet, dets brukere eller andre begunstigede produksjonen av fornybar energi?**

**Hvordan påvirker systemet, dets brukere eller andre begunstigede den totale energibruken?**

Ytterligere energibruk er minimal: kjører i nettleseren med lette prosesser. Enhver økt CPU-bruk på brukernes enheter er ubetydelig.

#### Logistikk og transport
*Logistikk og transport betyr kravene og betingelsene for å flytte varer og mennesker.*

**Hvordan kan systemet påvirke de totale behovene for transport?**

**Hvordan kan det påvirke måten mennesker eller varer beveger seg på?**

Ved å gi sanntidskart over lokale ressurser, kan brukere planlegge effektive turer til tilfluktsrom og forsyningspunkter. Dette reduserer unødvendig reise under panikkkjøp.

### Økonomisk dimensjon

#### Verdi
*Verdi betyr pengeverdi.*

**Hvordan kan systemet skape eller ødelegge pengeverdi? For hvem?**

Gir verdi til brukere ved å hjelpe dem med å unngå unødvendige utgifter og avfall. For klientorganisasjonen kan det vellykkede prosjektet være lisenserbart eller utvidbart, og generere fremtidige inntekter eller kostnadsbesparelser.

#### Kunderelasjonsforvaltning
*Kunderelasjonsforvaltning betyr relasjonene organisasjonen som er vert for systemet har med kunder, klienter eller pasienter.*

E-postverifisering, personlige varslingsfeed og nyhetseksjoner danner grunnlaget for målrettet kommunikasjon og pålitelig brukerstøtte.

#### Forsyningskjede
*Forsyningskjede betyr kjeden av selskaper eller parter involvert i å produsere produkter eller tjenester i selskapet/offentlig institusjon der systemet er implementert.*

**Hvordan kan systemet endre forsyningskjeden til organisasjonen som er vert for systemet?**

**Hvordan kan slike endringer i forsyningskjeder ha økonomiske effekter på vertsorganisasjonen for enkeltpersoner?**

Selv om det ikke er direkte integrert med fysisk distribusjon, påvirker systemet brukernes kjøpsmønstre mot planlagt anskaffelse i stedet for siste liten panikk-bestillinger. Bruk av offisielle data (DSB) sikrer stabilitet i forsyningskjedeinformasjon.

#### Innovasjon, forskning og utvikling (FoU)
*Innovasjon, forskning og utvikling (FoU) betyr aktiviteter som kan bidra til nye produkter eller tjenester.*

**Hvordan kan systemet påvirke områdene for, eller mengden av FoU-aktiviteter i organisasjonen?**

**Hvordan kan disse endringene i FoU ha økonomiske effekter på organisasjonen eller de som er avhengige av den?**

Løsningens bruk av domenedrevet design, testdrevet utvikling, CI/CD og integrasjon med offentlige API-er gir organisasjonen moderne utviklingskompetanse. Fortsatt iterasjon og tilbakemelding vil drive ytterligere FoU-fordeler.

### Teknisk dimensjon

#### Vedlikeholdbarhet
*Vedlikeholdbarhet betyr evne til å fikse feil og opprettholde operasjonell status over tid.*

**Hvordan kan systemdesignet påvirke behovene for og evnen til å fikse feil om ti år? Vurder effektene feil ville ha på brukere av systemet.**

**Hva vil kreves for å vedlikeholde systemet i den tiltenkte tilstanden i ti år? Vurder operativsystemet, kjøretidsmiljøet og maskinvarekravene til systemet, og hvordan feil i andre systemer kan påvirke ditt system.**

- Modulær arkitektur (Spring Boot, Hibernate) som følger domenedrevet design.
- Påkrevd testdekning: 50% serverside, 30% klientside.
- Swagger- og Javadoc-dokumentasjon for alle API-endepunkter.

#### Brukervennlighet
*Brukervennlighet betyr brukernes evne til produktivt å bruke systemet for det tiltenkte formålet.*

- WCAG 2.1-samsvar for tilgjengelighet.

#### Utvidbarhet og tilpasningsevne
*Utvidbarhet og tilpasningsevne betyr evnen til å modifisere systemet for å imøtekomme endrede behov.*

**Hvordan kan systemdesignet påvirke evnen til å legge til betydelige nye funksjoner? (For eksempel, har du valgt en native Android-app som brukergrensesnitt, eller har du valgt å designe systemet som en nettapplikasjon eller ved hjelp av et kryssplattform-utviklingsrammeverk?)**

- Web-basert SPA-rammeverk muliggjør rask utrulling av funksjoner uten native portering.
- Orval-genererte API-klienter oppdateres automatisk når back-end-kontrakter endres.

#### Sikkerhet
*Sikkerhet betyr integriteten, tilgjengeligheten og passende konfidensialiteten til eiendeler kontrollert av systemet.*

**Hvordan kan systemet påvirke integriteten til eiendeler under kontroll, slik at de ikke endres på upassende måte?**

**Hvordan kan systemet påvirke tilgjengeligheten til eiendeler under kontroll, slik at de ikke nektes legitime brukere?**

**Hvordan kan systemet påvirke konfidensialiteten til eiendeler under kontroll, slik at kun legitime brukere har tilgang?**

Robust sikkerhetsstrategi implementert på alle nivåer.

#### Skalerbarhet
*Skalerbarhet betyr evnen til å betjene høyere arbeidsmengder etter behov.*

**Hvordan kan systemet håndtere endringer i arbeidsmengder? For eksempel, vurder om 1000 eller 1 000 000 ganger flere forespørsler ble gjort hvert sekund til systemet ditt. Hvilke effekter ville det ha?**

- Dockerisert back-end på Railway muliggjør horisontal skalering.
- Spring RestClient støtter asynkrone eksterne API-kall.
- Cacingstrategier (f.eks. kartdata) reduserer belastningen under høy brukersamtidighet.

---

## 🔄 SusAD – Visualisering og Effektanalyse

SusAD er et diagram som kobler sammen effekter på tvers av dimensjoner.

Effekter kategoriseres i tre nivåer:

- **Umiddelbare:** Direkte effekter ved bruk, utvikling eller avhending
- **Muliggjørende:** Effekter som oppstår over tid ved bruk
- **Systemiske:** Dype, strukturelle endringer i samfunn eller praksis

---

## 💡 Eksempel: ConnectCampus

Et app-prosjekt utviklet ved NTNU for å forbedre kommunikasjon på tvers av campuser.

### Eksempel på brukerhistorier med bærekraftsfokus:

- *Som student ønsker jeg å kunne lage kunngjøringer digitalt, slik at vi reduserer papirbruk.*  
  🔁 **Miljø (umiddelbar effekt)**

- *Som administrator ønsker jeg at systemet kjører energieffektivt for å redusere karbonfotavtrykket.*  
  🔌 **Teknisk / Miljø (systemisk effekt)**

### Eksempel på bærekraftsoppgaver i Sprint Backlog:

| Prioritet | Bærekraftsområde | Oppgave | User Story |
|----------|------------------|---------|------------|
| Høy      | Tilgjengelighet (sosial) | Implementere høy-kontrast modus | Tilrettelegge for synshemmede |
| Høy      | Redusere papirbruk (miljø) | Designe digitalt skjema for arrangementer | Kunne opprette digitale kunngjøringer |

---

## 🧵 Agile og Bærekraft

Agile metoder kan støtte bærekraft gjennom:

- Iterasjon og tilpasning til nye bærekraftskrav
- Inkludering av bærekraft i brukerhistorier og sprint review
- Bærekraftsrapport


---

## 🛠️ Bruke SusAF i Prosjektarbeid

For å bruke SusAF aktivt i utviklingsprosessen, anbefales følgende arbeidsflyt:

### 1. **Identifiser relevante dimensjoner**
Knytt brukerhistorier og funksjonsønsker til én eller flere SusAF-dimensjoner:

| User Story | Dimensjon | Effekt |
|------------|-----------|--------|
| "Som student vil jeg få push-varsler om digitale arrangementer" | Sosial / Individuell | Økt inkludering og deltakelse |

### 2. **Still guidende spørsmål**
Gå gjennom SusAF-veiledningsspørsmålene (se vedlegg eller wiki-lenke) i teamet og drøft:
- Hvilke effekter kan dette ha på miljø, helse, rettferdighet, sikkerhet…?
- Kan løsningen føre til utilsiktede konsekvenser?

### 3. **Kategoriser effektene**
Bruk SusADs tre ordener:
- **Umiddelbar** – skjer med en gang ved bruk
- **Muliggjørende** – skjer over tid
- **Systemisk** – fører til varig endring

Eksempel:

| Effekt | Orden |
|--------|-------|
| Redusert papirforbruk | Umiddelbar |
| Økt digital deltagelse | Muliggjørende |
| Endret campuskultur (mer digitale kommunikasjonsvaner) | Systemisk |

---

## 🧩 Sprintstruktur med Bærekraft

Integrer bærekraft i vanlig Scrum-prosess:

### 🔄 Planlegging
- Hvert Sprint Backlog innlegg er koblet opp med en bærekraft dimensjon. Se eget dokument. 
- Reflekter over hvilken SDG hver oppgave bidrar til

### 📊 Review
Rapporter bærekraftsresultat i demoen:
- Hvor mange brukere testet tilgjengelighetsfunksjoner?
- Estimert CO₂ spart i sprinten?
- Endringer i energibruk før/etter forbedringer?

### 📌 Retrospektiv
- Hva gikk bra i forhold til bærekraft?
- Hva kunne vært forbedret?
- Hva skal prøves i neste sprint?

---

## 🌎 Eksempel: Dokumentere SDG-bidrag

I prosjektets wiki eller README kan dere bruke tabeller som:

| Feature | SDG | Effekt | Referanse til måltall |
|--------|-----|--------|------------------------|
| Digital kunngjøring | 12: Ansvarlig forbruk | Mindre papirbruk | 12.5: Reduksjon av avfall |
| Tilgjengelighetstiltak | 10: Mindre ulikhet | Flere kan bruke systemet | 10.2: Økt inkludering |
| Energieffektiv drift | 13: Stoppe klimaendringene | Mindre CO₂ | 13.3: Forbedret bevissthet og kapasitet |

---

## ✅ Sjekkliste: Bærekraft i Prosjektet

- [ ] Har vi vurdert **alle 5 SusAF-dimensjoner** i planlegging?
- [ ] Er **brukerhistorier** knyttet til bærekraftsmessige effekter?
- [ ] Har vi **kvantifisert** effekter der det er mulig (eks. energibruk)?
- [ ] Er **Sprint Review og Retrospektiv** brukt til å vurdere bærekraft?
- [ ] Har vi **dokumentert koblinger til relevante SDG-er**?

---

> 🎯 Ved å jobbe systematisk med SusAF og knytte prosjektarbeidet til FNs bærekraftsmål, kan teamet bidra både lokalt og globalt – og samtidig øke prosjektets verdi og relevans.


[🔙 Tilbake til Dokumentasjonssiden](Home)
