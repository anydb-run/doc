# AnyDB – containeriserad deployment och bildpublicering

Tillhandahåller containerbilder för flera arkitekturer, lokala demoorkestreringscluster samt publika publiceringsverktyg för AnyDB.

Bilderna baseras på en minimal dynamisk runtimekapsling som balanserar kompakt storlek med extern utökningsförmåga, och är redo att direkt anslutas till TiKV-cluster för PostgreSQL-, MariaDB- och Valkey-protokolltjänster.

## Katalogbeskrivning

- `.dockerignore`: Byggsammanhangets vitelista, släpper endast igenom kompilerade artefakter och standardkonfigurationskataloger
- `.env`: Standardbildetiketter och värdmappade portmiljövariabler som används av demoorkestreringen
- `Dockerfile`: Lättviktig runtimebilddefinition för paketning av multiarkitekturartefakter
- `Dockerfile.source`: Fristående flerstegskällkodsbyggnadsdefinition för miljöer utan korskompilerare
- `dist.js`: Bun-baserat multiarkitekturkompilerings- och publikt repopush-skript
- `docker-compose.yml`: Ennodig democlusterorkestrering med explicit upphängning av permanenta datakataloger
- `conf/anydb.nt`: Konfigurationsmall för huvudtjänsten i containern, ansluter som standard till PD-noder inom samma nätverk
- `conf/pd.toml`: Konfiguration för PD-tjänst med en enda replik
- `conf/tikv.toml`: TiKV-lagringskonfiguration med andra generationsgränssnitt och TTL aktiverade

## Bildval och byggstrategi

- Exekveringsbassen använder [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) icke-privilegerad variant, som endast behåller minimala runtime dynamiska bibliotek och certifikat samt utesluter kommandotolk och paketmanager, och därmed minskar storleken samtidigt som den bevarar förmågan att dynamiskt ladda externa PostgreSQL-extensioner
- Vid kompiletiden aktiveras fullständig länketidsoptimering, en kompilerenhet, direktavbrytande undantagsstrategi och symbolbeskärning; efter korskompilening på värdmaskinen för att producera dual-arkitektur-exekverbart installeras det direkt i basbilden
- När det gäller processorinstruktionsbaslinjer kräver skrivbords- och serverplattformar stöd för AVX2- och AES-instruktionsuppsättningar, medan inbäddade och högdensitets serverplattformar kräver stöd för utökade krypterings- och vektorinstruktionsuppsättningar

## Starta democluster

Följande orkestrering startar samtidigt metadata-schemaläggarnod, distribuerad nyckel-värde-lagringsnod samt huvudtjänst, och mappar de permanenta datakatalogerna direkt till värdmaskinens arbetskataloger för att underlättas observation av diskskrivningar och bevara status efter omtillbyggnad av containrar.

1. Skapa permanenta upphängningskataloger på värdmaskinen och starta clustret i bakgrunden:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Mappningen mellan värdmaskinens och containerns datavolymer är som följande:

- `./data/pd` upphängs till schemaläggarnodens `/pd-data` för permanent lagring av clustertopologi och tidsstämpelallokeringstillstånd
- `./data/tikv` upphängs till lagringsnodens `/tikv-data` för permanent lagring av grundläggande nyckel-värde- och loggdata

3. Kontrollera clusterhälsan och de inbyggda diagnostikproberna:

```bash
# Visa containrars körsel- och hälsokontrollstatus
docker compose ps

# Kör inbyggda diagnostikverktyg för att validera anslutning till metadatanod, lagringsmotor och protokolllyssnare
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Åtkomst till admin-ärendets hälsoprober och livprober
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Anslut till respektive protokolllyssnars portar för läsläs- och skrivupplevelse:

```bash
# Anslut till PostgreSQL-protokollporten
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Anslut till MariaDB-protokollporten
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Anslut till Valkey-protokollporten
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Visa permanenta kataloger, stoppa och nollställ data:

```bash
# Inspektera permanenta datafiler under värdmaskinens upphängningskataloger
ls -lh data/tikv data/pd

# Stoppa och koppla ur containrar endast, bevarar data på värdmaskinens disk för återställning vid nästa körning
docker compose down

# Rensa lokala datakataloger vid behov av helt ny clusterinitialisering
rm -rf data/pd data/tikv
```

Om värdmaskinen har ett separat namngivet daemonprocesssammanhang, lägg till `--context`-parametern eller exportera motsvarande miljövariabel innan du kör orkestreringskommandot.

## Kompilering och publicering till publika nätverk

### Miljökrav

- Bun-runtime som krävs för att köra publiceringsskriptet
- Verktygskedjan är konfigurerad med angiven version av nattbygg Rust-kompilerare samt standardkällkodskomponenter
- Zig och wrap-byggare för multiarkitekturkorskompilening
- Containermotorsmiljö där autentisering mot måltjänstens publika bildrepo redan har genomförts

### Enklickspublikationsflöde

Efter att ha gått in i containerkatalogen kan du efter behov exekvera förhandsgranskning, formell publik push eller lokal enarkitekturvalidering:

```bash
cd anydb/docker/anydb

# Förhandsgranska identifierade sammanhang, reponamn, versionsnummer och kommandosekvens att exekvera
./dist.js --dry-run

# Korskompilera dual-arkitekturartefakter, skapa hybridmanifestbild och pusha till publikt repo
./dist.js

# Bygg endast lokal enarkitekturbild för validering, utan push till publika nätverk
./dist.js --no-push --platforms linux/arm64
```

Vanliga skriptalternativ förklaras nedan:

- `--image`: Åsidosätt målbildsrepot; läser annars först miljövariabeln eller inloggade kontots standardrepo
- `--tag`: Lägg till angiven publiceringsbildetikett; standard publicerar versions etikett, versions med commitsammanfattningetikett samt standard senaste etikett
- `--platforms`: Åsidosätt målbiggplattformslistan; standarden omfattar vanliga persondator- och cloudserverprocessorkretsarkitekturer
- `--glibc`: Åsidosätt minimalkompatibel glibc-versionssuffix för målet
- `--context`: Specificera explicit containermotorsammanhangsnamn; detekterar annars automatiskt levande noder
- `--builder`: Åsidosätt multiarkitekturbyggarns instansnamn
- `--skip-build`: Hoppa över kompilersteget och återanvänd befintliga distributionsartefakter i lokal målkatalog för omnypacketering
- `--no-push`: Avaktivera publik push; enplattforms byggnad installeras direkt i lokal bildbibliotek
- `--dry-run`: Visa endast tolkningsresultat och kommandoplan, utan att utlösa faktisk kompilering eller bildpush

### Fristående flerstegskällkodsbyggnad

I CI-miljöer utan förinstallerade korskompilerare kan standardflerstegsbeskrivningsfilen exekveras i källkodens arbetsområdesröttekatalog för att fullborda paketning och push:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
