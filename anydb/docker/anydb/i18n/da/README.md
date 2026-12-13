# Bygning og offentlig udgivelse af AnyDB-containerimages

Tilbyder definitioner af containerimages til flere arkitekturer for AnyDB, grundlæggende servicekonfiguration samt automatiserede værktøjer til kompilering og push.

Image'et er pakket omkring en minimal dynamisk runtime-basis, som reducerer størrelsen, men bevarer muligheden for dynamisk indlæsning af eksterne udvidelsesmoduler. Det er klar til brug med det samme til at tilslutte sig distribuerede key-value-lagringskluster og tilbyde kompatible protokoltjenester.

## Katalogbeskrivelse

- `.dockerignore`: Whitelist for build-konteksten, som kun tillader krydskompilerede produkter og standardkonfigurationsmapper
- `Dockerfile`: Letvægts runtime image-definition til tværarkitekturel artefakt-pakning
- `Dockerfile.source`: Uafhængig flertrins kildekodebuild-definition til miljøer uden kryds-kompilation
- `dist.js`: Skript baseret på Bun til krydsarkitekturel kompilering, push til offentlige repositorier og synkronisering af introduktionssiden
- `conf/anydb.nt`: Standardkonfigurationssabel til serveren, som pakkes ind i image'et

## Hurtig opstart af containerkluster

Den daglige testversion, demonstrationsorkestrering samt et lokalt udviklingsmiljø med administrativ konsol er opdelt i et separat underrepositorium. Klon direkte dette deploymentsrepositorium for at starte:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Start et letvægtsdemonstrationskluster (automatisk montering af ./data/pd og ./data/tikv)
mkdir -p data/pd data/tikv
docker compose up -d

# Eller brug et enkelt-klik-udviklings- og fejlfindingsskript til at starte et komplet lokalt miljø med indbygget kontrolpanel
cd dev && ./up.js
```

Hvis GitHub ikke kan nås, kan du i stedet klon ved hjælp af AtomGit-adressen: `https://atomgit.com/anydb/docker.git`. Se [containerdeploymentsrepositoriet](https://github.com/anydb-run/docker) for yderligere oplysninger om mapper og valgmuligheder.

## Imagevalg og build-strategi

- Runtime-basisversionen bruger den ikke-privilegerede variant [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), som kun bevarer de mindste dynamiske runtime-biblioteker og certifikater, fjerner kommandointerpretatoren og pakkehåndtereren, men stadig bevarer muligheden for dynamisk indlæsning af eksterne udvidelser
- Kompiletidsfasen aktiverer fulde linktidsoptimeringer, enkelt kompilationseenhed, direkte abort-fejlstrategi og symbol-trim; efter kryds-kompilation på værtmaskinen produceres dual-arkitektur eksekverbare filer, der direkte pakkes ind i basisimage
- På processeudkørselsniveau kræver desktop- og serverplatforme støtte for AVX2- og AES-instruktionsæt, mens indlejrede og højtydende serverplatforme kræver støtte for udvidede krypterings- og vektorinstruktionssæt

## Kompilér og udgiv til offentligt netværk

### Miljøkrav

- Den Bun-runtime, der kræves til at køre udgivelsesskriptet
- Værktøjskædeopsætning med angivet versions nightly Rust-kompilator og standardbibliotekskildetekstkomponenter
- Zig og wrapper-byggeværktøj til krydskompilering mellem arkitekturer
- Containermotor-miljø med allerede fuldført autologin til det målrettede offentlige billeddepot

### Én-knapp-udgivelsesflow

Efter at være gået ind i image-pakningsmappen kan du efter behov udføre en forhåndsvisning, en officiel offentlig push, kun opdatere introduktionssiden eller foretage en lokal validering for én arkitektur:

```bash
cd anydb/docker/anydb

# Forhåndvis den identificerede kontekst, depotnavn, versionsnummer og kommandorækkefølge til udførelse
./dist.js --dry-run

# Krydskompiler produkter til to arkitekturer, opret et image med et blandet manifest, push til det offentlige repositorium og synkroniser den engelske introduktionsside
./dist.js

# Synkroniser kun den engelske introduktionsside for repositoriet til Docker Hub uden at udløse kompilering eller push af image'et
./dist.js --readme-only

# Byg kun nuværende arkitekturs billede lokalt til verifikation, uden push til offentligt netværk
./dist.js --no-push --platforms linux/arm64
```

Gennemgang af almindelige skripteindstillinger:

- `--image`: Overstyr det målrettede billeddeponav; ved fravær læses miljøvariabel eller den indloggede brugers standarddepot
- `--tag`: Tilføj den specificerede udgivelsesbilledtag; ved fravær udgives samtidigt versions-tag, version-til-commit-hash-tag og standard-latest-tag
- `--platforms`: Overstyr målrettet byggeri-platformsliste; standard dækker almindelige PC- og cloud-hosts processorarkitekturer
- `--glibc`: Overstyr minimumskompatibilitetsversionssuffiks for det målrettede basisbibliotek
- `--context`: Angiv eksplicit containermotor-kontekstnavn; ved fravær udforskes levende noder automatisk én ad gangen
- `--builder`: Overstyr multi-arkitektur byggeinstansnavn
- `--skip-build`: Spring kompileringsbyggefasen over og genbrug de eksisterende udgivelsesprodukter i den lokale målmappe ved at ommes sig
- `--no-push`: Slå offentlig push-handling fra; ved single-platform byggeri indlæses direkte i det lokale billedbibliotek
- `--readme`: Angiv eksplicit stien til dokumentationen, der skal bruges til at opdatere introduktionssiden for Docker Hub-repositoriet (standardmæssigt prioriteres dokumentationen i rootmappen for deploymentsrepositoriet; ved overskridelse af grænsen falder den tilbage på den indbyggede, udelukkende engelske kilde)
- `--readme-only`: Synkroniser og opdater kun introduktionssiden for Docker Hub-repositoriet; spring kompilering og push af image'et over
- `--no-readme`: Spring synkronisering af introduktionssiden for Docker Hub-repositoriet over efter push af image'et
- `--dry-run`: Udskriv kun parseresultater og kommandoplan, uden at udløse reel kompilering eller billedepush

### Uafhængig kildetekst-multifase-byggeri

I et CI-miljø uden forudinstalleret krydskompilerer kan du køre en standardbeskrivelsesfil med flere faser i rootmappen for hovedkodearbejdsområdet for at gennemføre pakning og push:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
