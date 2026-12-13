# Containerisatie en imagerelease van AnyDB

Biedt multi-architectuur containerimages voor AnyDB, een lokaal demonstratie-orchestratiecluster en publicatie-tools voor het openbare internet.

De images zijn gebaseerd op een minimale dynamische runtime, wat een compact formaat combineert met externe uitbreidingsmogelijkheden. Direct na installatie kunnen ze gekoppeld worden aan een TiKV-cluster voor PostgreSQL-, MariaDB- en Valkey-protocoldiensten.

## Mapstructuurbeschrijving

- `.dockerignore`: whitelist voor de buildcontext; alleen gecompileerde output en standaardconfiguratiemappen worden toegelaten
- `.env`: omgevingsvariabelen voor de standaard imagetags en host-mappoorten die door de demonstratie-orchestratie worden gebruikt
- `Dockerfile`: lichtgewicht runtime-imagedefinitie voor het verpakken van multi-architectuur output
- `Dockerfile.source`: onafhankelijke multi-stage bronnebuilddefinitie voor omgevingen zonder crosscompiler
- `dist.js`: script voor cross-architectuur compilatie en push naar een openbaar repository, gebaseerd op Bun
- `docker-compose.yml`: orchestratiebestand voor een single-node demonstratiecluster, met expliciete mounting van een persistente datamap
- `conf/anydb.nt`: configuratiesjabloon voor de hoofddienst in de container, die standaard verbinding maakt met PD-nodes in hetzelfde netwerk
- `conf/pd.toml`: configuratie voor een PD-dienst met één replica
- `conf/tikv.toml`: TiKV-opslagconfiguratie met de tweede generatie-interface en TTL ingeschakeld

## Imageselectie en buildstrategie

- De runtimebasis maakt gebruik van de niet-privilege variant van [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), met alleen de minimale runtime-dynamische bibliotheken en certificaten. Commando-interpreters en pakketbeheerders zijn verwijderd, waardoor het formaat wordt verkleind terwijl de mogelijkheid om externe PostgreSQL-uitbreidingen dynamisch te laden behouden blijft
- Tijdens de compilatie worden volledige link-time optimalisatie, single-unit compilatie, een directe-abort-uitschatter-strategie en symbolenstripping ingeschakeld. Na cross-compilatie van uitvoerbare bestanden voor twee architecturen op de hostmachine worden deze rechtstreeks in de basisimage verpakt
- Wat de processor-instructiebaseline betreft: desktop- en serverplatforms vereisen ondersteuning voor de AVX2- en AES-instructiesets, terwijl embedded- en high-density serverplatforms ondersteuning voor uitgebreide encryptie- en vectorinstructiesets vereisen

## Start het demonstratiecluster

De volgende orchestratie start tegelijkertijd metadatasingelenodes, gedistribueerde key-value-opslagnodes en de hoofddienst. De persistente datamap wordt direct gemount in de werkmap van de hostmachine, zodat schijfschrijfacties gevolgd kunnen worden en de status behouden blijft na het opnieuw bouwen van de containers.

1. Maak de persistente mountmap op de hostmachine aan en start het cluster op de achtergrond:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. De mapping tussen de hostmachine en de datavolumes van de container is als volgt:

- `./data/pd` wordt gemount op `/pd-data` van de singelenode, voor het persistent opslaan van clustertopologie en tijdstempeltoewijzingsstatus
- `./data/tikv` wordt gemount op `/tikv-data` van de opslagnode, voor het persistent opslaan van onderliggende key-value- en loggegevens

3. Controleer de gezondheid van het cluster en de ingebouwde probes:

```bash
# Bekijk de status van de draaiende containers en de health checks
docker compose ps

# Voer de ingebouwde diagnostische tool uit om de connectiviteit van de metadatanaode, de storage engine en de protocol-lijsten te verifiëren
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Open de health- en liveness-probes van het beheerinterface
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Maak verbinding met de poorten van de verschillende protocollen om lezen en schrijven te testen:

```bash
# Verbind met de PostgreSQL-protocolpoort
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Verbind met de MariaDB-protocolpoort
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Verbind met de Valkey-protocolpoort
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Bekijk de persistente mappen, stop en reset de gegevens:

```bash
# Controleer de persistente gegevensbestanden in de gemounte map op de hostmachine
ls -lh data/tikv data/pd

# Stop en verwijder alleen de containers; de gegevens op de schijf van de hostmachine blijven behouden voor een volgende hersteloperatie
docker compose down

# Wis de lokale datamap wanneer een volledig nieuw cluster moet worden geïnitialiseerd
rm -rf data/pd data/tikv
```

Als de hostmachine een eigen daemoncontext met een specifieke naam gebruikt, voeg dan de parameter `--context` toe of exporteer de bijbehorende omgevingsvariabele voordat u het orchestratiecommando uitvoert.

## Compileren en publiceren op het openbare internet

### Omgevingsvereisten

- De Bun-runtime die nodig is om het publicatiescript uit te voeren
- Een toolchain met een specifieke versie van de nightly Rust-compiler en de broncomponenten van de standaardbibliotheek
- Zig en een wrapper-buildtool voor cross-architectuur compilatie
- Een container-engineomgeving waarin de authenticatie voor het doel-repository op het openbare internet al is voltooid

### Eén-klik publicatieproces

Nadat u de containermap bent binnengegaan, kunt u naar behoefte een preview uitvoeren, een officiële publicatie naar het openbare internet pushen of een lokale verificatie voor één architectuur uitvoeren:

```bash
cd anydb/docker/anydb

# Bekijk de gedetecteerde context, repositorynaam, versienummer en de reeks commando's die worden uitgevoerd
./dist.js --dry-run

# Cross-compileer de output voor twee architecturen, maak een image met een gemengd manifest en push dit naar het openbare repository
./dist.js

# Bouw alleen lokaal de image voor de huidige architectuur ter verificatie; er wordt niet naar het openbare internet gepusht
./dist.js --no-push --platforms linux/arm64
```

Uitleg van veelgebruikte scriptopties:

- `--image`: overschrijft de naam van het doel-repository; bij afwezigheid wordt bij voorkeur de omgevingsvariabele of het standaardrepository van het momenteel ingelogde account gelezen
- `--tag`: voegt de opgegeven imagetag toe voor de release; standaard worden tegelijkertijd de versietag, een tag met versie plus commit-samenvatting en de standaard 'latest'-tag gepubliceerd
- `--platforms`: overschrijft de lijst met doelplatforms voor de build; standaard worden de gangbare processorarchitecturen voor persoonlijke computers en cloudhosting omvat
- `--glibc`: overschrijft het minimale compatibiliteitsversiesuffix van de doelbasisbibliotheek
- `--context`: specificeert expliciet de naam van de container-enginecontext; bij afwezigheid worden automatisch alle actieve nodes gedetecteerd
- `--builder`: overschrijft de naam van de multi-architectuur build-instantie
- `--skip-build`: slaat de compilatiestap over en herverpakt direct de reeds aanwezige release-output in de lokale doelmap
- `--no-push`: schakelt het pushen naar het openbare internet uit; bij een build voor één platform wordt de image rechtstreeks in de lokale imagelibrary geïnstalleerd
- `--dry-run`: geeft alleen de geanalyseerde resultaten en het commando-plan weer, zonder daadwerkelijke compilatie of image-push uit te voeren

### Onafhankelijke multi-stage bronnebuild

In een CI-omgeving zonder vooraf geïnstalleerde crosscompiler kan het standaard multi-stage beschrijvingsbestand in de rootmap van de codewerkruimte worden uitgevoerd om de verpakking en push te voltooien:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
