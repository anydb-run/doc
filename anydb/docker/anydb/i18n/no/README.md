# Bygging og publisering av AnyDB-containerbilder til offentlige registre

Tilbyr definisjoner for containerbilder med flere arkitekturer for AnyDB, konfigurasjon av grunnleggende tjenester samt automatiserte verktøy for kompilering og publisering.

Bildene er bygget på en minimalistisk dynamisk kjøretidsbase som reduserer størrelsen, men samtidig bevarer muligheten til å laste eksterne utvidelsesmoduler dynamisk. De er klare til bruk fra start for tilkobling til distribuerte nøkkel-verdi-lagringsklynger og tilbyr tjenester med kompatible protokoller.

## Katalogbeskrivelse

- `.dockerignore`: Whitelist for byggingskonteksten, lar kun produkter fra krysskompilering og standardkonfigurasjonskataloger gå gjennom
- `Dockerfile`: Lettvekts runtime-bilde-definisjon for pakking av cross-arkitektur-produkter
- `Dockerfile.source`: Uavhengig flerstegs kildekodebygger-definisjon for miljøer uten kryss-kompileringsmulighet
- `dist.js`: Skript basert på Bun for kryssarkitekturtkompilering, publisering til offentlige registre og synkronisering av oversiktssiden
- `conf/anydb.nt`: Standardmal for serverkonfigurasjon som pakkes inn i bildet

## Hurtigstart av containerklynge

Daglig bruk, demonstrasjonsoppsatser og et lokalt utviklingsmiljø med ett klikk som inkluderer administrasjonskonsoll er delt ut i et eget underarkiv. Klon dette distribusjonsarkivet direkte for å starte:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Start en lett demonstrasjonsklynge (monterer automatisk ./data/pd og ./data/tikv)
mkdir -p data/pd data/tikv
docker compose up -d

# Eller bruk skriptet for utvikling og feilsøking med ett klikk for å starte et komplett lokalt miljø med innebygd kontrollkonsoll
cd dev && ./up.js
```

Hvis GitHub ikke er tilgjengelig, kan du i stedet klon med AtomGit-adressen: `https://atomgit.com/anydb/docker.git`. Se [containerdistribusjonsarkivet](https://github.com/anydb-run/docker) for mer informasjon om kataloger og alternativer.

## Bildevalg og byggerstrategi

- Kjøretidsbasen bruker den ikke-privilegerte varianten [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), som bare beholder de minste nødvendige dynamiske bibliotekene og sertifikatene for kjøretiden, fjerner kommandotolker og pakkeadministratorer, men samtidig bevarer muligheten til å laste eksterne utvidelser dynamisk
- Under kompileringsfasen aktiveres full lenketidsopptimering, enkelt kompileringsenhet, direkte avbrutt unntakspolitikk og symbolskjær, der kryss-kompilede to-arkitektur-kjørbare filer produseres på vertsmaskinen og pakkes direkte inn i basisbildet
- For prosessorinstruksjonsbasen krever desktop- og serverplattformer støtte for AVX2- og AES-instruksjonssett, mens innebygd og tett serverplattformer krever støtte for utvidede kryptografi- og vektorinstruksjonssett

## Kompilere og publisere til det offentlige nettet

### Miljøkrav

- Bun-kjøringsmiljøet som kreves for å kjøre publiseringsskriptet
- Verktøykjede konfigurert med spesifisert versjon av nightly Rust-kompiler og kildekode-komponenter for standardbiblioteket
- Zig og wrapper-bygger for kryssoverbygging mellom arkitekturer
- Containermotor-miljø der autentisert pålogging til det offentlige målrepositoriet er fullført på forhånd

### Publisering med ett klikk

Når du har gått inn i katalogen for bildepakking, kan du etter behov utføre forhåndsvisning, offentlig publisering, bare oppdatere oversiktssiden eller lokal validering for én arkitektur:

```bash
cd anydb/docker/anydb

# Forhåndsvisning av identifisert kontekst, repositoriumsnavn, versjonsnummer og kommandosekvens som skal kjøres
./dist.js --dry-run

# Krysskompiler produkter for to arkitekturer, oppretter et bilde med blandet manifest, publiserer til et offentlig register og synkroniserer den engelske oversiktssiden
./dist.js

# Synkroniser bare den engelske oversiktssiden for arkivet til Docker Hub, uten å utløse kompilering eller publisering av bildet
./dist.js --readme-only

# Bygg kun lokalt bilde for gjeldende arkitektur for verifisering, uten push til offentlig repotorium
./dist.js --no-push --platforms linux/arm64
```

Beskrivelse av vanlige skriptvalg:

- `--image`: Overskriv måldepotets navn. Hvis ikke angitt, leses miljøvariabelen eller forvalgt depot for den innlogget kontoen.
- `--tag`: Legg til bildeetikett for den angitte utgivelsen. Som standard publiseres versjonsetikett, versjon med commitsammendrag og forvalgt «latest»-etikett samtidig.
- `--platforms`: Overskriv listen over målplattform for bygging. Dekker som standard vanlige personlige datamaskiner og prosessorarkitekturer for sky-vertsmaskiner.
- `--glibc`: Overskriv suffikset for laveste kompatible versjon av det målrettede basisbiblioteket.
- `--context`: Spesifiser eksplisitt navnet på containermotorens kontekst. Hvis ikke angitt, detekteres aktive noder automatisk én etter én.
- `--builder`: Overskriv navnet på multiarkitektur-byggerinstansen.
- `--skip-build`: Hopp over kompileringssteget; gjenbruk eksisterende utgivelsesprodukter i det lokale målmappa og repakke.
- `--no-push`: Deaktiver offentlig push. Ved bygging for én plattform lastes bildet direkte inn i det lokale bildepotet.
- `--readme`: Angir uttrykkelig stien til dokumentasjonen som skal brukes til å oppdatere Docker Hub-arkivets oversiktsside (standard er å prioritere dokumentasjonen i roten av distribusjonsarkivet, og ved tidsavbrudd gå tilbake til den innebygde, rent engelske kildedokumentasjonen)
- `--readme-only`: Synkroniserer og oppdaterer bare Docker Hub-arkivets oversiktsside, og hopper over kompilering og publisering av bildet
- `--no-readme`: Hopper over synkronisering av Docker Hub-arkivets oversiktsside etter publisering av bildet
- `--dry-run`: Skriv kun ut analyse resultater og kommandoplan, uten å utløse faktisk kompilering eller bildepush.

### Uavhengig flerstegs-build av kildekoden

I et integrasjonsmiljø uten forhåndsinstallerte krysskompilatorer kan du kjøre standardfilen for flertrinnspakking i roten av hovedkodes arbeidsområde for å fullføre pakking og publisering:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
