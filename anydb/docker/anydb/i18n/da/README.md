# AnyDB containeriseret udrulning og image-udgivelse

Tilgængelige multiarkitektur container images til AnyDB, lokal demonstrations-orchestrering-cluster samt offentlige udgivelsesværktøjer.

Images baserer sig på minimal dynamisk runtime-indekapsling, der balancerer kompakt størrelse med eksterne udvidelsesmuligheder, og kan med det samme kobles til et TiKV-cluster for at opleve PostgreSQL-, MariaDB- og Valkey-protokoltjenester.

## Katalogbeskrivelse

- `.dockerignore`: Buildkontekst-whitelist, tillader udelukkende compilede artefakter og standardkonfigurationskataloger
- `.env`: Standard image-tags og værtmaskin-mappede porte som miljøvariabler til demonstrations-orchestreringen
- `Dockerfile`: Letvægts runtime image-definition til tværarkitekturel artefakt-pakning
- `Dockerfile.source`: Uafhængig flertrins kildekodebuild-definition til miljøer uden kryds-kompilation
- `dist.js`: Bun-baseret tværarkitekturel kompilerings- og offentlig repo-push-script
- `docker-compose.yml`: Orkestreringsfil til enkelt-node demonstrationscluster med eksplicit montering af persistente datakataloger
- `conf/anydb.nt`: Konfigurationsskabelon for hovedtjenesten i containeren, koblet som standard til PD-noder i samme netværk
- `conf/pd.toml`: Konfiguration for enkeltkopie PD-tjeneste
- `conf/tikv.toml`: TiKV-opbevaringskonfiguration med anden generations interface og TTL aktiveret

## Imagevalg og build-strategi

- Kørselsplatformen bruger den ikke-privilegerede variant af [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), bevarer kun minimale runtime-dynamiske biblioteker og certifikater, fjerner kommandointerprator og pakkeforvalter, reducerer størrelsen samtidig med at bevare muligheden for dynamisk indlæsning af eksterne PostgreSQL-udvidelser
- Kompiletidsfasen aktiverer fulde linktidsoptimeringer, enkelt kompilationseenhed, direkte abort-fejlstrategi og symbol-trim; efter kryds-kompilation på værtmaskinen produceres dual-arkitektur eksekverbare filer, der direkte pakkes ind i basisimage
- På processeudkørselsniveau kræver desktop- og serverplatforme støtte for AVX2- og AES-instruktionsæt, mens indlejrede og højtydende serverplatforme kræver støtte for udvidede krypterings- og vektorinstruktionssæt

## Start demonstrationscluster

Nedenstående orkestrering starter samtidspunkt metadata-scheduling-noden, distribueret nøgle-værdi opbevaringsnoden og hovedtjenesten, og monterer persistente datakataloger direkte i værtmaskinens arbejdskatalog for let observation af disk-skrivninger og bevarelse af tilstand efter containergenopbygning.

1. Opret værtmaskinens persistente monteringskataloger og start cluster i baggrunden:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Værtmaskin- og container datavolumen-mapping er som følger:

- `./data/pd` monteres i scheduling-noden `/pd-data` til persistent opbevaring af clustertopologi og tidsstempeltilsagns tilstand
- `./data/tikv` monteres i opbevaringsnoden `/tikv-data` til persistent opbevaring af underliggende nøgle-værdi- og logdata

3. Kontroller cluster sundhedstilstand og indbyggede probes:

```bash
# Vis containerkørsel og sundhedskontrolstatus
docker compose ps

# Kør indbyggede diagnosticværktøj, verificér metadata-noder, opbevaringsmotor og protokollenlyttende-forbindelse
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Adgang til administrativ sundheds- og liveness-probe
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Forbind til respektive protokollenlytteporte for læse/skriv-oplevelse:

```bash
# Forbind til PostgreSQL protokolport
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Forbindelsesport for MariaDB-protokol
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Forbindelsesport for Valkey-protokol
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Vis persistensmappe, stop og nulstil data:

```bash
# Kontrollér persistensdatafiler under værtens monterede mappe
ls -lh data/tikv data/pd

# Stop og afmonter kun containeren, bevar harddiskdata på værtmaskinen til næste genopretning
docker compose down

# Ryd den lokale datamappe ved behov for at initialisere en helt ny cluster
rm -rf data/pd data/tikv
```

Hvis værtmaskinen har et separat navngivet daemon-kontekst aktiveret, skal du tilføje `--context`-parameteren eller eksportere den tilsvarende miljøvariabel, før du kører orkesteringskommandoen.

## Kompilér og udgiv til offentligt netværk

### Miljøkrav

- Den Bun-runtime, der kræves til at køre udgivelsesskriptet
- Værktøjskædeopsætning med angivet versions nightly Rust-kompilator og standardbibliotekskildetekstkomponenter
- Zig og wrapper-byggeværktøj til krydskompilering mellem arkitekturer
- Containermotor-miljø med allerede fuldført autologin til det målrettede offentlige billeddepot

### Én-knapp-udgivelsesflow

Efter at have befanget dig i containermappen kan du efter behov udføre forhåndsvisning, officiel offentlig push eller lokal single-arkitekturverifikation:

```bash
cd anydb/docker/anydb

# Forhåndvis den identificerede kontekst, depotnavn, versionsnummer og kommandorækkefølge til udførelse
./dist.js --dry-run

# Krydskompiler dual-arkitekturprodukter, opret blandet manifest-billede og push til offentligt depot
./dist.js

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
- `--dry-run`: Udskriv kun parseresultater og kommandoplan, uden at udløse reel kompilering eller billedepush

### Uafhængig kildetekst-multifase-byggeri

I et CI-miljø uden forudinstalleret krydskompilator kan du i koderområdets rodmappe køre standard multifase-beskrivelsesfil for at fuldføre pakning og push:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
