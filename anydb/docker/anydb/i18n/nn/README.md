# Bygging og publisering av AnyDB-containerbilete på offentlege register

Tilhandlar definisjonar for fleirarkitektur-containerbilete for AnyDB, grunnleggjande tenestekonfigurasjonar og automatiserte verktøy for kompilering og publisering.

Bileta er pakka rundt ein minimalistisk dynamisk køyretidsbase som reduserer storleiken, men framleis tek vare på evna til å laste eksterne utvidingsmodular dynamisk. Dei er klare til bruk for å kople seg til distribuerte nøkkel-verdi-lagringsklynger og tilby tenester med kompatible protokollar.

## Forklaring av mappestrukturen

- `.dockerignore`: Kvitteliste for byggjekonteksten som berre slepp gjennom produkt frå krysskompilering og standardkonfigurasjonskatalogar
- `Dockerfile`: Lettvakta køyringsbilete-definisjon for kryssarkitektur-pakking av artefakt
- `Dockerfile.source`: Sjølstendig fleirfases kjeldecode-bygjedefinisjon for miljø utan krysskompilering
- `dist.js`: Skript basert på Bun for kryssarkitekturkompilering, publisering til offentlege register og synkronisering av oversiktsida
- `conf/anydb.nt`: Standardmal for tenarsidiskonfigurasjon som blir pakka inn i biletet

## Snabbstart av containerklynge

Kvardagsleg bruk, demonstrasjonsopplegg og ein lokal ein-klikks utviklingsmiljø med administrasjonskonsoll er flytta til eit eige underlager. Klon berre dette distribusjonslageret for å starte:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Start ein lett demonstrasjonsklynge (monterer automatisk ./data/pd og ./data/tikv)
mkdir -p data/pd data/tikv
docker compose up -d

# Eller bruk skriptet for ein-klikks utvikling og feilsøking for å starte eit komplett lokalt miljø med innebygd kontrollkonsoll
cd dev && ./up.js
```

Når GitHub ikkje er tilgjengeleg, kan du i staden klona med AtomGit-adressa: `https://atomgit.com/anydb/docker.git`. Sjå [containerdistribusjonslageret](https://github.com/anydb-run/docker) for meir informasjon om katalogar og alternativ.

## Val av bilete og byggjestrategi

- Køyretidsbasen nyttar den ikkje-privilegerte varianten [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless). Han inneheld berre dei minste nødvendige dynamiske køyretidsbiblioteka og sertifikata, og fjernar kommandotolkar og pakkehanterarar, samstundes som evna til å lasta eksterne utvidingar dynamisk blir teken vare på
- Ved kompileringsfasen er full leink-optimalisering, enkel kompileringsenheit, direkte avbrot ved unormalhendingar og symbolklipping aktiver. Etter krysskompilering på vertsmaskinen til to-arkitektur-køyrbare filar, blir dei direkte innsatte i biletegrunnen.
- For prosessorinstruksjonsbaselinen krev desktop- og tjenerplattformer støtte for AVX2- og AES-instruksjonssett, medan innbyrda og høgdatatettleikstjenerplattformer krev støtte for utvida kryptering og vektorinstruksjonssett.

## Kompilere og publisera til publeg nettverk

### Miljøkrav

- Bun-køyringsmiljø som trengst for å køre publiseringsskriptet
- Verktøjkjede konfiguert med spesifisert versjon av nattleg Rust-kompilar og kjeldecodekomponentar for standardbiblioteket
- Zig og byggjar-omslaggjering for kryssarkitektur krysskompilering
- Containarmotor-miljø der autentisering og innlogging til målpubliske biletelager er fullført i forkant

### Publisering med eitt klikk

Når du har gått inn i katalogen for bildepakking, kan du etter behov køyra førehandsvising, publisering til offentlege register, berre oppdatering av oversiktsida eller lokal validering for éin arkitektur:

```bash
cd anydb/docker/anydb

# Forhåndsvising av identifisert kontekst, lagernavn, versjonsnummer og kommandoserieset som skal kjørist
./dist.js --dry-run

# Krysskompiler produkt for to arkitekturar, opprett eit bilete med blandingsliste, publiser det til offentlege register og synkroniser den engelske oversiktsida
./dist.js

# Synkroniser berre den engelske oversiktsida for lageret til Docker Hub, utan å utløysa kompilering eller publisering av biletet
./dist.js --readme-only

# Bygg berre bilete for gjeldande arkitektur lokalt for verifisering, utan push til publeg nettverk
./dist.js --no-push --platforms linux/arm64
```

Forklaring av vanlege skriptalternativ:

- `--image`: Overskriv målagaret for biletelageret. Når ikkje gjeve, les frå miljøvariabel eller standardlageret for gjeldande innlogga konto.
- `--tag`: Legg til spesifisert biletemerk for publiseringa. Standard er å samstundes gje versjonmerke, versjon med commit-sammandragmerke og standard «latest»-merke.
- `--platforms`: Overskriv mållista over byggplattformar. Standard dekkjer vanlege persondatamaskin- og skymaskin-prosessorarkitektur.
- `--glibc`: Overskriv minimum kompatibilitetsversjons-suffiks for grunnleggande biblioteket.
- `--context`: Spesifisér containarmotor kontekstnavn eksplisitt. Når ikkje gjeve, detekteres aktive nodar automatisk éin og éin.
- `--builder`: Overskriv fleirarkitektur-byggjarinstansens namn.
- `--skip-build`: Hopp over kompileringssteget og gjenbruk eksisterande utgjevingsartefaktar i lokal målmappe for å ny pakke.
- `--no-push`: Slå av push til publeg nettverk. Ved enkelt plattformer byggjast direkte inn i lokal biletebibliotek.
- `--readme`: Spesifiserer uttrykkeleg kva dokumentasjonssti som skal nyttast til å oppdatera oversiktssida for Docker Hub-lageret (standard er dokumentasjonen i rotkatalogen til distribusjonslageret; ved tidsavgrensing blir den innebygde reinengelske kjeldekildesida brukt)
- `--readme-only`: Synkroniserer og oppdaterer berre oversiktssida for Docker Hub-lageret, og hoppar over kompilering og publisering av biletet
- `--no-readme`: Hoppar over synkronisering av oversiktssida for Docker Hub-lageret etter at biletet er publisert
- `--dry-run`: Skriv ut berre analyse-resultat og kommandoplan, utan å utløyse reell kompilerings eller bilete-push.

### Sjølstendig fleirfases kjeldecode-bygging

I CI-miljø utan på førehand installerte krysskompilarar kan du køyra standardfilen for fleirstegsbygg i rotkatalogen til hovudkodearbeidsområdet for å fullføra pakking og publisering:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
