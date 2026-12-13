# Containerisert tilsetjing og publisering av bilete for AnyDB

Tilrettlegg fleirarkitektur- containarbilete, lokale demo-klyngear og publiske publiseringverktøy for AnyDB.

Biletene byggjer på minimal dynamisk køyringsmiljø-pakking, og balanserer kompakkt volum med evne til ytre utviding. Dei er klare rett frå boksen til å koplast til TiKV-klyngear og gi tilgang til PostgreSQL-, MariaDB- og Valkey-protokolltjenester.

## Forklaring av mappestrukturen

- `.dockerignore`: Kvithitelist for byggjekonteksten, berre slepper gjennom kompilerde artefakt og standardkonfigurasjonsmapper
- `.env`: Standardbiletemerk og vertsmaskin-kartlagde portmiljøvariablar brukt i demo-orkestreringa
- `Dockerfile`: Lettvakta køyringsbilete-definisjon for kryssarkitektur-pakking av artefakt
- `Dockerfile.source`: Sjølstendig fleirfases kjeldecode-bygjedefinisjon for miljø utan krysskompilering
- `dist.js`: Kryssarkitektur-kompilering og push til publisk lager basert på Bun
- `docker-compose.yml`: Orkestreringsfil for enkelt-nodus demo-klynge, med eksplisitt montering av persistente datamappar
- `conf/anydb.nt`: Konfigurasjonsmal for hovudtjeneren i containaren, standardvis koplar til PD-noden i same nettverk
- `conf/pd.toml`: Konfigurasjon for enkeltkopi av PD-tjenesten
- `conf/tikv.toml`: TiKV-lagringskonfigurasjon med andre generasjon grensesnitt og TTL slått på

## Val av bilete og byggjestrategi

- Køyringsgrunnen bygger på den privilegjerlause varianten av [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), med berre minimale køyringsdynamske bibliotek og sertifikat. Kommandotolkar og pakkehandsamarar er fjerna, noko som reduserer storleiken medan evna til å dynamisk lasta ytre PostgreSQL-utvidingar blir bevart.
- Ved kompileringsfasen er full leink-optimalisering, enkel kompileringsenheit, direkte avbrot ved unormalhendingar og symbolklipping aktiver. Etter krysskompilering på vertsmaskinen til to-arkitektur-køyrbare filar, blir dei direkte innsatte i biletegrunnen.
- For prosessorinstruksjonsbaselinen krev desktop- og tjenerplattformer støtte for AVX2- og AES-instruksjonssett, medan innbyrda og høgdatatettleikstjenerplattformer krev støtte for utvida kryptering og vektorinstruksjonssett.

## Starte demo-klynga

Orkestreringa under startar samstundes metadataskeptingsnoden, distribuerde nøkkel-verdi-lagringssnoden og hovudtjeneren, og monterer persistente datamappar direkte til vertsmaskinens arbeidsmappe, noko som gjer det enklare å observera skrivehandlingar til disket og halda stand etter at containaren er bygd på nytt.

1. Opprett vertsmaskinens persistente monteringsmappe og start klynga i bakgrunnen:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Mappinga mellom vertsmaskin og containar datavolum er som følgjer:

- `./data/pd` er montert til skeptingsnoden `/pd-data`, for varig lagring av klyngetopologi og tidsstempel-tilsegningsstand
- `./data/tikv` er montert til lagringsnoden `/tikv-data`, for varig lagring av grunnleggande nøkkel-verdi- og loggdata

3. Kontroller helsen til klynga og dei innebygde sondene:

```bash
# Sjå køyrings- og helsekontrollstatus for containaren
docker compose ps

# Kjør innebygde diagnostikkverktøy, verifiser tilgjengelegheit for metadatnodar, lagringssmotorar og protokolllyttarar
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Tilgang til helse- og livssondar på administrasjonsenden
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Kopla til lytteportane for kvart protokoll og prøv lesing og skriving:

```bash
# Kopla til PostgreSQL-protokollporten
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Kopla til MariaDB-protokollporten
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Kopla til Valkey-protokollporten
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Sjå persistente mappar, stopp og nullstill data:

```bash
# Sjå persistente datfiler i vertsmaskinens monteringsmappe
ls -lh data/tikv data/pd

# Stopp og last av containaren berre, hal vertsmaskinens datadisk for neste gjenoppretting
docker compose down

# Rydda lokal datamappe når du treng å initialisere klynga på nytt
rm -rf data/pd data/tikv
```

Dersom vertsmaskinen har ein separat namngjeve demon-kontekst aktiv, legg til `--context`-parameteren eller eksport den tilsvarande miljøvariablen før du kjører orkestreringskommandoen.

## Kompilere og publisera til publeg nettverk

### Miljøkrav

- Bun-køyringsmiljø som trengst for å køre publiseringsskriptet
- Verktøjkjede konfiguert med spesifisert versjon av nattleg Rust-kompilar og kjeldecodekomponentar for standardbiblioteket
- Zig og byggjar-omslaggjering for kryssarkitektur krysskompilering
- Containarmotor-miljø der autentisering og innlogging til målpubliske biletelager er fullført i forkant

### Publisering med eitt klikk

Etter at du har gått inn i containarmappen, kan du utføre forhåndsvising, formell publeg push eller lokal enkel-arkitektur verifisering etter behov:

```bash
cd anydb/docker/anydb

# Forhåndsvising av identifisert kontekst, lagernavn, versjonsnummer og kommandoserieset som skal kjørist
./dist.js --dry-run

# Krysskompilere to-arkitektur-artefakt, lage kombinert manifest-bilete og pushe til publeg lager
./dist.js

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
- `--dry-run`: Skriv ut berre analyse-resultat og kommandoplan, utan å utløyse reell kompilerings eller bilete-push.

### Sjølstendig fleirfases kjeldecode-bygging

I kontinuerleg integrasjonsmiljø utan forinstallert krysskompilar, kan standard fleirfases skildringsfil køyrast frå rotmappen i kodelområdet for å fullføre pakking og push:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
