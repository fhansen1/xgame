# Teknisk intervju: spørsmål, tema og oppgaver

Oversikt over hva en software engineer typisk møter i tekniske intervjuer. Listen dekker formater, fagtema og konkrete oppgavetyper — ikke fasitsvar.

## Typisk løp

De fleste prosesser kombinerer flere runder. Rekkefølge og vekt varierer mellom selskaper.

1. **Screening** — kort samtale om CV, motivasjon og grunnleggende teknisk nivå
2. **Teknisk screening** — live coding, take-home eller spørsmål om tidligere arbeid
3. **Hovedrunde** — 2–5 økter: koding, systemdesign, kodegjennomgang, adferd
4. **Avslutning** — kultur, teamfit, spørsmål tilbake til intervjuere

---

## Intervjuformater

| Format | Hva som skjer | Hva som vurderes |
| --- | --- | --- |
| **Live coding** | Løse en oppgave i editor, whiteboard eller delt skjerm | Problemløsning, kommunikasjon, kodekvalitet |
| **Take-home** | Bygge en liten app eller API på egen tid | Struktur, testing, avveiinger, ferdigstillelse |
| **Pair programming** | Jobbe sammen med intervjueren i eksisterende kode | Samarbeid, lesing av ukjent kode, tempo |
| **Kodegjennomgang** | Finne feil, risiko og forbedringer i utdelt kode | Observasjonsevne, prioritering, feedback |
| **Systemdesign** | Designe en tjeneste på tavle eller Miro | Avgrensning, skalerbarhet, trade-offs |
| **Muntlig teknisk** | Forklare konsepter, tidligere prosjekter, «hvordan ville du…» | Dybde, ærlighet, evne til å forklare |
| **Debugging** | Få en broken app, logg eller testsuite og finne årsaken | Metode, hypoteser, verktøybruk |
| **Adferd / situasjon** | STAR-spørsmål om konflikt, feil, eierskap | Samarbeid, ansvar, læring |

---

## 1. Algoritmer og datastrukturer

Klassisk «LeetCode-runde». Vanligst hos større selskaper og konsulenthus.

### Tema
- Arrays og strenger
- Hash maps / dictionaries
- Linked lists
- Stacks og queues
- Trær (binære, BST, trie)
- Grafer (BFS, DFS, topological sort)
- Heap / priority queue
- Recursion og backtracking
- Sortering og søk
- Two pointers, sliding window
- Dynamisk programmering
- Bit-manipulasjon (sjeldnere)
- Kompleksitet: tid og minne (Big O)

### Typiske oppgaver
- Finn par som summerer til `k`
- Reverse / merge linked list
- Validér parenteser eller binærtre
- Korteste vei i rutenett eller graf
- LRU cache
- Finn anagrammer, duplikater eller manglende tall
- Schedulér intervaller eller møter
- Serialiser/deserialiser et tre

### Hva de ser etter
At du avklarer input/edge cases, starter med en enkel løsning, forbedrer den, og kan argumentere for kompleksitet.

---

## 2. Programmering og kodekvalitet

Mindre «puzzle», mer «skriv kode som noen andre kan eie».

### Tema
- Navngiving, funksjonsstørrelse, ansvar
- Feilhåndtering og validering
- Immutability vs mutasjon
- Null-sikkerhet
- API-design for en klasse eller modul
- Lesbarhet vs premature optimization
- Idiomatisk bruk av språket (Java, Python, TypeScript, Go, …)

### Typiske oppgaver
- Implementer en kalender, handlekurv, rate limiter eller URL-shortener i minnet
- Refaktorer en rotete funksjon uten å endre oppførsel
- Skriv en parser for et enkelt format (CSV, uttrykk, logglinjer)
- Bygg et lite CLI eller bibliotek med tydelig offentlig API

---

## 3. Objektorientert design og modellering

Ofte whiteboard eller samtale, ikke alltid med kjørbar kode.

### Tema
- Klasser, arv, komposisjon, interfaces
- Innkapsling og sammenheng (cohesion / coupling)
- SOLID
- Design patterns: factory, strategy, observer, decorator, adapter
- Domain modelling (aggregater, invariants)
- State machines

### Typiske oppgaver
- Modeller et bibliotek, parkeringsanlegg, heissystem eller sjakkspill
- Design et varslingssystem med flere kanaler
- Hvordan representere brukere, roller og tilganger
- «Tegn klassene for en nettbutikk / booking / spillmotor»

---

## 4. Systemdesign

Vanlig fra mid-level og opp. Junior får ofte en nedskalert variant.

### Tema
- Kravavklaring: funksjonelt vs ikke-funksjonelt
- API-kontrakter og dataflyt
- Datamodell og lagring
- Caching
- Lastbalansering og horisontal skalering
- Køer, asynkron prosessering, event-driven
- Konsistens vs tilgjengelighet (CAP, eventual consistency)
- Idempotens, retries, timeouts
- Observability: logger, metrics, traces
- Sikkerhet på tjenestenivå
- CDN, sharding, partitioning
- Rate limiting og backpressure

### Typiske oppgaver
- Design Twitter / Instagram feed
- Design URL-shortener
- Design chat eller notifikasjoner
- Design filopplasting / video streaming
- Design søk eller autocomplete
- Design et booking- eller betalingssystem
- «Tjenesten er treg i produksjon — hvordan diagnostiserer du?»

### Hva de ser etter
At du starter med brukere og krav, tegner en enkel versjon først, så skalerer der det faktisk trengs, og kan forklare trade-offs.

---

## 5. Databaser og datamodellering

### Tema
- Relasjonsmodell, nøkler, indekser
- Normalisering vs denormalisering
- JOIN, aggregasjoner, transaksjoner
- Isolasjonsnivåer og locking
- N+1-spørringer
- Migrasjoner
- Dokument-/nøkkelverdi-lagre når de passer
- Søkeindekser (Elasticsearch o.l.)

### Typiske oppgaver
- Tegn skjema for ordrer, brukere og produkter
- Skriv SQL som finner X med gitt constraint
- Forklar hvorfor en spørring er treig og hvordan du fikser den
- Når velger du Postgres vs Redis vs kø vs objektlagring?

---

## 6. API, HTTP og integrasjoner

### Tema
- REST: ressurser, statuskoder, idempotens
- Versjonering og bakoverkompatibilitet
- AuthN/AuthZ: sessions, JWT, OAuth, API-nøkler
- Paginering, filtrering, feilformat
- Webhooks vs polling
- GraphQL (hvis relevant for rollen)
- gRPC / intern RPC
- Kontrakter mellom team (OpenAPI, consumer-driven)

### Typiske oppgaver
- Design REST-API for en ressurs med relasjoner
- Hva skjer hvis webhook feiler to ganger?
- Hvordan ruller du ut en breaking change uten å knuse klienter?
- Debug en 401 / 429 / 500 med headers og logger

---

## 7. Testing

### Tema
- Enhetstest vs integrasjonstest vs e2e
- Test doubles: mock, stub, fake
- Testdata og hermetic tests
- Flaky tests
- Kontraktstester
- TDD som metode (noen steder)

### Typiske oppgaver
- Skriv tester for en funksjon med edge cases
- Hva ville du testet i denne PR-en, og hva ville du ikke testet?
- En test er grønn lokalt og rød i CI — hvordan går du frem?

---

## 8. Kodegjennomgang

Kandidaten får et utdrag (ofte med bevisste feil).

### Tema de ber deg kommentere
- Bugs og race conditions
- Sikkerhet (XSS, SQL-injection, hemmeligheter i kode)
- Feilhåndtering og stille catches
- Ytelse i løkker og I/O
- Uklare navn og skjult kompleksitet
- Manglende tester
- API- og datakontrakter

### Typiske oppgaver
- «Review denne PR-en som om den kom fra en kollega»
- Ranger funnene: blocker / should-fix / nit
- Foreslå en enklere struktur uten å omskrive alt

---

## 9. Debugging og produksjon

### Tema
- Reproduce, isolate, fix, verify
- Lesing av stack traces og logger
- CPU vs I/O vs lock contention
- Minnelekkasjer
- Off-by-one, timezone, encoding
- Feature flags og rollback

### Typiske oppgaver
- Appen krasjer bare for noen brukere
- En deploy økte latenstiden
- Data er inkonsistent mellom to tjenester
- «Her er en failing test — fiks den»

---

## 10. Språk, runtime og plattform

Spørsmålene følger stacken dere har sagt dere jobber med.

### Vanlige tverrgående tema
- Minne, GC, stack vs heap
- Concurrency: threads, async, locks, deadlocks
- Typesystem og generics
- Pakkehåndtering og build
- Feilmodeller (exceptions vs Result)

### Eksempler per stack
- **Java/Kotlin:** JVM, equals/hashCode, streams, Spring, concurrency
- **JavaScript/TypeScript:** event loop, closures, `this`, promises, DOM vs Node
- **Python:** GIL, iterators, typing, packaging
- **Go:** goroutines, interfaces, error handling
- **C#/.NET:** async/await, LINQ, DI
- **C/C++/Rust:** eierskap, undefined behavior, minnesikkerhet

---

## 11. Frontend (når rollen krever det)

### Tema
- Komponentmodell og state
- Rendering og re-renders
- Tilgjengelighet (a11y)
- Responsivt layout
- Nettverk i UI: loading, error, stale data
- Ytelse: bundle, lazy load, virtualisering
- Sikkerhet i nettleser
- Tesing av UI

### Typiske oppgaver
- Bygg en liste med søk, filter og paginering
- Fiks en layout-bug
- Forklar hvordan du unngår unødvendige re-renders
- Implementer et skjema med validering

---

## 12. Backend, infrastruktur og leveranse

### Tema
- CI/CD
- Containere og orkestrering (overordnet)
- Konfig og hemmeligheter
- Observability
- IaC på høyt nivå
- Slack vs batch-jobber
- Feature toggles og migreringsstrategier

### Typiske oppgaver
- «Hvordan deployer du uten nedetid?»
- Tegn pipelinen fra commit til produksjon
- Hva logger du, og hva logger du aldri?

---

## 13. Sikkerhet

Sjelden egen runde hos alle, men dukker opp i koding, review og design.

### Tema
- Auth vs authz
- Injection, XSS, CSRF, path traversal
- Hemmeligheter og PII
- Least privilege
- Avhengigheter og supply chain
- Kryptering i transit / at rest (begrepsnivå)

### Typiske oppgaver
- Finn sårbarheten i denne handleren
- Hvordan lagrer du passord?
- En intern API ble eksponert — hva gjør du først?

---

## 14. Adferd og samarbeid

Teknisk intervju stopper ikke ved kode. Disse kommer nesten alltid.

### Typiske spørsmål
- Fortell om en gang du tok feil i produksjon
- Uenighet med en kollega om design — hva gjorde du?
- Et estimat sprakk. Hva skjedde etterpå?
- Hvordan gir du code review-feedback?
- Når har du sagt nei til en feature?
- Hvordan lærer du et nytt domene eller kodebase?
- Hva er du mest stolt av i et tidligere prosjekt — og hva ville du gjort annerledes?

---

## Oppgavetyper etter «hva du faktisk skal levere»

| Type | Eksempel | Vanlig varighet |
| --- | --- | --- |
| **Puzzle-algoritme** | «Finn lengste substring uten gjentakelse» | 30–45 min |
| **Praktisk koding** | Implementer cache, parser eller liten tjeneste | 45–90 min |
| **Take-home app** | REST-API + enkel frontend + README | 3–8 timer (ideelt) |
| **Pair i eksisterende repo** | Fiks bug eller legg til feature | 60–90 min |
| **Design på tavle** | «Design et varslingssystem» | 45–60 min |
| **Kode-review** | Kommenter en PR | 30–45 min |
| **Debug-økt** | Broken build, failing test, rare bug | 30–60 min |
| **Domene-case** | «Kunden har X-problem, hvordan angriper du det?» | 45–60 min |

---

## Hva som vektlegges per nivå

**Junior**
- Grunnleggende koding og datastrukturer
- Kunne forklare egen kode
- Tester og feilhåndtering på funksjonsnivå
- Lærevilje og ærlighet om det du ikke kan

**Mid-level**
- API- og datamodell
- Testing-strategi, ikke bare happy path
- Debugging i ukjent kode
- Trade-offs: tid, kompleksitet, vedlikehold
- Kommunikasjon med produkt/design

**Senior / staff**
- Systemdesign og eierskap på tvers av tjenester
- Risiko, migrering, rollback
- Mentoring og review-kvalitet
- Ambiguity: avgrense problemet selv
- Organisatoriske konsekvenser av tekniske valg

---

## Rollefilter

Ikke alt over er relevant for alle stillinger. Prioriter etter rollen:

- **Backend:** API, data, concurrency, systemdesign, observability
- **Frontend:** UI-state, tilgjengelighet, ytelse i nettleser, komponentdesign
- **Fullstack:** tynnere dybde på begge sider + integrasjon
- **Mobil:** livssyklus, offline, plattform-API, ytelse på enhet
- **Data/ML eng:** pipelines, datakvalitet, late data, job-orkestrering
- **SRE/plattform:** incident, SLO, kapasitet, deploy
- **Spill/embedded:** loops, state, minne, determinisme, latency
- **Sikkerhet:** trusselmodell, auth, review av sårbar kode

---

## Signalene intervjuere vanligvis jakter

Uavhengig av oppgave:

- Avklarer du krav før du koder?
- Tenker du høyt uten å miste tråden?
- Håndterer du edge cases og feil?
- Kan du forenkle etter første utkast?
- Vet du når du er usikker — og spør du da?
- Behandler du intervjuern som en kollega, ikke en sensor?

---

## Kort huskeliste før en runde

1. Hvilket **format** er det? (koding / design / review / adferd)
2. Hvilken **stack** forventes?
3. Hvilket **nivå** er stillingen?
4. Hva er **suksess** for akkurat den økten — riktig svar, eller god prosess?
