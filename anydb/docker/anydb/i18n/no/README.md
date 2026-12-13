# Containerisert distribusjon og bildepublisering for AnyDB

Tilbyr multiarkitekturede containerbilder, lokalt demo-orkestreringscluster og publiseringsverktøy for offentlig tilgang for AnyDB.

Bildet baseres på en minimal dynamisk runtime-inkapsling som kombinerer kompakt størrelse med ekstern utvidbarhet. Det er klart til bruk umiddelbart for å koble til et TiKV-cluster og oppleve PostgreSQL-, MariaDB- og Valkey-protokolltjenester.

## Katalogbeskrivelse

- `.dockerignore`: Hvitelist for byggerksett, slipper gjennom kun kompilerede produkter og standard konfigurasjonskataloger
- `.env`: Miljøvariable for standard bildemerke og vertsmaskinens kartlagte porter for demo-orkestreringen
- `Dockerfile`: Lettvekts runtime-bilde-definisjon for pakking av cross-arkitektur-produkter
- `Dockerfile.source`: Uavhengig flerstegs kildekodebygger-definisjon for miljøer uten kryss-kompileringsmulighet
- `dist.js`: Cross-arkitektur-kompilering og pushing til offentlig registry basert på Bun
- `docker-compose.yml`: Orkestreringsfil for enkelt-node demo-cluster, med eksplisitt montering av varig datakatalog
- `conf/anydb.nt`: Konfigurasjonssmalry for hovedtjeneste i containeren, standard koblet til PD-noder i samme nettverk
- `conf/pd.toml`: Konfigurasjon for single-replika PD-tjeneste
- `conf/tikv.toml`: TiKV-lagringskonfigurasjon med grensesnitt av andre generasjon og TTL aktivert

## Bildevalg og byggerstrategi

- Runtime-grunnlaget bruker [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) ikke-privilegert variant, med kun minimale runtime-dynamiske biblioteker og sertifikater, uten kommandotolk og pakkeshandtering, samtidig som volumet reduseres og evnen til å laste eksterne PostgreSQL-utvidelser dynamisk bevares
- Under kompileringsfasen aktiveres full lenketidsopptimering, enkelt kompileringsenhet, direkte avbrutt unntakspolitikk og symbolskjær, der kryss-kompilede to-arkitektur-kjørbare filer produseres på vertsmaskinen og pakkes direkte inn i basisbildet
- For prosessorinstruksjonsbasen krever desktop- og serverplattformer støtte for AVX2- og AES-instruksjonssett, mens innebygd og tett serverplattformer krever støtte for utvidede kryptografi- og vektorinstruksjonssett

## Starte demo-cluster

Følgende orkestrering starter samtidig metadata-koordinatornode, distribuert nøkkel-verdi-lagreningsnode og hovedtjeneste, og monterer den varige datakatalogen direkte i vertsmaskinens arbeidskatalog, for å lette observasjon av diskinnskriver og bevare tilstand etter container-rekonstruksjon.

1. Oppretter vertsmaskinens varige monteringskatalog og starter cluster i bakgrunnen:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Kartleggingsrelasjonen mellom vertsmaskin og container datavolum er som følger:

- `./data/pd` monteres til koordinatornodens `/pd-data`, for varig lagring av clustertopologi og tidsstempelallokeringstilstand
- `./data/tikv` monteres til lagringsnodens `/tikv-data`, for varig lagring av underliggende nøkkel-verdi- og loggdata

3. Sjekk clusterens helsestatus og innebygde sonder:

```bash
# Vis containerkjøring og helsekontrollstatus
docker compose ps

# Kjør innebygd diagnostikkverktøy, validerer metadatnoder, lagringsmotor og protokklytternes tilkoblingsevne
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Tilgang til administrasjonens helse- og liveness-prober
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Koble til hver protokklytteport for les- og skriveerfaring:

```bash
# Koble til PostgreSQL-protokkporten
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Koble til MariaDB-protokollport
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Koble til Valkey-protokollport
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Vis vedvarende kataloger, stopp og nullstill data:

```bash
# Sjekk vedvarende datafiler i den monerte katalogen på vertsmaskinen
ls -lh data/tikv data/pd

# Stopp og fjern kun containeren, bevar data på vertsdisken for neste gjenopprettelse
docker compose down

# Rydd i lokal datakatalog ved ny initialisering av clusteret
rm -rf data/pd data/tikv
```

Hvis vertsmaskinen har en separat navngitt daemon-kontekst, tilføy `--context`-parameteren eller eksporter den tilsvarende miljøvariabelen før du kjører orkestreringskommandoen.

## Kompilere og publisere til det offentlige nettet

### Miljøkrav

- Bun-kjøringsmiljøet som kreves for å kjøre publiseringsskriptet
- Verktøykjede konfigurert med spesifisert versjon av nightly Rust-kompiler og kildekode-komponenter for standardbiblioteket
- Zig og wrapper-bygger for kryssoverbygging mellom arkitekturer
- Containermotor-miljø der autentisert pålogging til det offentlige målrepositoriet er fullført på forhånd

### Publisering med ett klikk

Etter at du har gått inn i container-katalogen, kan du etter behov utføre forhåndsvisning, offisiell offentlig push eller lokal verifisering for én arkitektur:

```bash
cd anydb/docker/anydb

# Forhåndsvisning av identifisert kontekst, repositoriumsnavn, versjonsnummer og kommandosekvens som skal kjøres
./dist.js --dry-run

# Kryssoverbygg produkter for to arkitekturer, lag multiarkitektur-manifest-bilde og push til det offentlige repositoriet
./dist.js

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
- `--dry-run`: Skriv kun ut analyse resultater og kommandoplan, uten å utløse faktisk kompilering eller bildepush.

### Uavhengig flerstegs-build av kildekoden

I et kontinuerlig integrasjonsmiljø uten forinstallerte kryssoverbyggere, kan den standard flerstegs-beskrivelsesfilen kjøres i rotmappen i kodedeworkspace for å fullføre pakking og push:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
