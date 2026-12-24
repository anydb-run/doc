# AnyDB containerimage bouwen en publiceren op het openbare internet

Biedt multi-architectuur containerimage-definities, basisdienstconfiguraties en geautomatiseerde tools voor het compileren en pushen van AnyDB.

De image is gebaseerd op een minimale dynamische runtimebasis. Hierdoor wordt de omvang verkleind, terwijl de mogelijkheid behouden blijft om externe uitbreidingsmodules dynamisch te laden. Direct na installatie kan de image worden gekoppeld aan een gedistribueerd sleutel-waardeopslagcluster en compatibele protocoldiensten aanbieden.

## Mapstructuurbeschrijving

- `.dockerignore`: whitelist voor de buildcontext; alleen producten van cross-compilatie en de standaardconfiguratiemappen worden toegestaan.
- `Dockerfile`: lichtgewicht runtime-imagedefinitie voor het verpakken van multi-architectuur output
- `Dockerfile.source`: onafhankelijke multi-stage bronnebuilddefinitie voor omgevingen zonder crosscompiler
- `dist.js`: script voor cross-architectuurcompilatie, pushen naar een openbaar repository en synchroniseren van de introductiepagina, gebaseerd op Bun.
- `conf/anydb.nt`: standaard sjabloon voor de serverconfiguratie dat in de image wordt verpakt.

## Snel een containercluster starten

Het implementatierepository is verantwoordelijk voor het bouwen en publiceren van PD- en TiKV-images. Het AnyDB-image bevat alleen de eigen server, client en standaardconfiguratie. Door het implementatierepository te klonen, kan de cluster worden gestart.

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Start de meest minimale demonstratiecluster (data wordt opgeslagen in ./data/pd en ./data/tikv)
./up.js

# Of start de lokale one-klik-ontwikkelomgeving met wachtwoordvrije pgAdmin- en phpMyAdmin-console (past zich automatisch aan de systeemtaal aan)
./dev.js
```

Als GitHub niet toegankelijk is, kunt u in plaats daarvan klonen via het AtomGit-adres: `https://atomgit.com/anydb/docker.git`. Zie [container-deployrepository](https://github.com/anydb-run/docker) voor meer informatie over mappen en opties.

## Imageselectie en buildstrategie

- De runtimebasis maakt gebruik van de niet-privilegevariant [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless). Alleen de minimale dynamische runtimebibliotheken en certificaten worden behouden; de commando-interpreter en pakketbeheerder zijn verwijderd, terwijl de mogelijkheid om externe uitbreidingsmodules dynamisch te laden behouden blijft.
- Tijdens de compilatie worden volledige link-time optimalisatie, single-unit compilatie, een directe-abort-uitschatter-strategie en symbolenstripping ingeschakeld. Na cross-compilatie van uitvoerbare bestanden voor twee architecturen op de hostmachine worden deze rechtstreeks in de basisimage verpakt
- Wat de processor-instructiebaseline betreft: desktop- en serverplatforms vereisen ondersteuning voor de AVX2- en AES-instructiesets, terwijl embedded- en high-density serverplatforms ondersteuning voor uitgebreide encryptie- en vectorinstructiesets vereisen

## Compileren en publiceren op het openbare internet

### Omgevingsvereisten

- De Bun-runtime die nodig is om het publicatiescript uit te voeren
- Een toolchain met een specifieke versie van de nightly Rust-compiler en de broncomponenten van de standaardbibliotheek
- Zig en een wrapper-buildtool voor cross-architectuur compilatie
- Een container-engineomgeving waarin de authenticatie voor het doel-repository op het openbare internet al is voltooid

### Eén-klik publicatieproces

Nadat u de map met de image-pakketten bent binnengegaan, kunt u naar behoefte een voorbeeld genereren, de image officieel naar het openbare repository pushen, alleen de introductiepagina bijwerken of een lokale verificatie voor één architectuur uitvoeren:

```bash
cd anydb/docker/anydb

# Bekijk de gedetecteerde context, repositorynaam, versienummer en de reeks commando's die worden uitgevoerd
./dist.js --dry-run

# Compileer producten voor twee architecturen, maak een image met een gemengd manifest, push deze naar het openbare repository en synchroniseer de Engelse introductiepagina
./dist.js

# Synchroniseer alleen de Engelse introductiepagina van het repository naar Docker Hub, zonder de image te compileren of te pushen
./dist.js --readme-only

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
- `--readme`: specificeert expliciet het pad naar het document dat wordt gebruikt om de introductiepagina van het Docker Hub-repository bij te werken (standaard wordt bij voorkeur het document in de root van het deployrepository gebruikt; bij een te grote bestandsgrootte wordt teruggevallen op het ingebouwde, volledig Engelse brondocument).
- `--readme-only`: synchroniseert en werkt alleen de introductiepagina van het Docker Hub-repository bij; het compileren en pushen van de image wordt overgeslagen.
- `--no-readme`: slaat na het pushen van de image de synchronisatie van de introductiepagina van het Docker Hub-repository over.
- `--dry-run`: geeft alleen de geanalyseerde resultaten en het commando-plan weer, zonder daadwerkelijke compilatie of image-push uit te voeren

### Onafhankelijke multi-stage bronnebuild

In een CI-omgeving zonder vooraf geïnstalleerde cross-compiler kan de standaard multi-stage Dockerfile in de root van de hoofdcode-werkruimte worden uitgevoerd om het pakket te bouwen en te pushen:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
