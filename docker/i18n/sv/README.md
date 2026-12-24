# AnyDB containerorkestrering och lokal utvecklingsmiljö

Containerorkestreringskonfigurationer för att snabbt starta upp ett AnyDB-demokluster och en komplett lokal utvecklings- och felsökningsmiljö, med färdigkonfigurerade persistenta datavolymsmonteringar och inbyggd åtkomst till adminkonsolen.

## Kloning av deploymentsrepositoryn

Klonera deploymentskatalogen från det publika kodothållsrepositoryt för att komma igång omedelbart – inget behov av att ladda ner hela källrepositoryn:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
```

På nätverksanslutningar i Kina kan du också klonera från AtomGit-källan:

```bash
git clone --depth 1 https://atomgit.com/anydb/docker.git anydb-docker
cd anydb-docker
```

## Katalogöversikt

- `.env.example`: Exempel på miljövariabelfil för demoklustret, inklusive standardavbildningstaggar, loopback-mappade portar på värden och exempelautentiseringsuppgifter
- `docker-compose.yml`: Lättviktig orkestreringsfil för demokluster som startar metadata schemaläggaren, nyckel-värde-lagringsnoder och huvudtjänsten i ordning
- `conf/anydb.nt`: Konfigurationssmall för huvudtjänsten i containern, som som standard är konfigurerad för att ansluta till schemaläggaren inom samma nätverk och exponera kompatibilitetsprotokollportar
- `conf/pd.toml`: Konfiguration för metadata schemaläggare med en replik
- `conf/tikv.toml`: Distribuerad lagringskonfiguration med andragenerationsgränssnitt och TTL-baserad rensning aktiverade
- `conf/pgadmin/servers.json`: Förmkonfigurerad lista över lösenordsfria anslutningsparametrar; backendens inloggningslösenord injiceras automatiskt via miljövariabler
- `dev/docker-compose.yml`: Orkestreringsfil för lokal utveckling och felsökning som lägger till en inloggningsfri konsoltjänst ovanför demoklustret
- `dev/up.js`: Skript för att initialisera nycklar och systemspråk med ett klick, samt starta alla utvecklingstjänster
- `dev/down.js`: Skript för att stoppa utvecklingsklustret; lokala persistenta datakataloger bevaras som standard

## Lokal utvecklingsmiljö med ett klick

Perfekt för daglig lokal utveckling och integrationstestning; startar metadata noden, lagringsmotorn, huvudtjänsten och inbyggd adminkonsol samtidigt:

```bash
cd dev
./up.js
```

Startskriptet utför automatiskt följande inställning:

- Vid första körningen genereras en lokal konfigurationsfil för miljön som endast kan läsas av den nuvarande användaren, där slumpmässigt genererade anslutningslösenord för backend-databas och cache skrivs för att hålla autentiseringsuppgifter utanför kommandoradsargument eller repositoryhistorik
- Den upptäcker automatiskt värdoperativsystemets användargränsspråk och skriver in det i konsolinställningen, vilket eliminerar behovet av att manuellt byta språk eller ange konsolens inloggningsuppgifter
- En anslutningspost är förkonfigurerad i konsolen, så du kan direkt öppna gränssnittet för databas- och tabellhantering utan att manuellt ange värdadresser eller databaslösenord
- När uppstarten är klar startas en webbläsare automatiskt i skrivbordsmiljöer för att öppna konsolen, och alla anslutningskommandon för protokollen samt cachelagringens åtkomstlösenord skrivs ut

Beskrivning av vanliga parametrar:

- `--pull`: Hämtar den senaste avbilden från det offentliga registret innan start
- `--no-open`: Hoppa över automatisk start av webbläsarfönstret efter att uppstart och språkkonfiguration är klara
- `--context`: Anger explicit namnet på containermotorns sammanhang; om det utelämnas upptäcks tillgängliga demoner automatiskt
- `--lang`: Skriver över användargränsspråkkoden manuellt; om den utelämnas matchas den automatiskt med värdoperativsystemets språk

Stoppa utvecklingsklustret:

```bash
# Stoppa och ta bort endast containrar; beständig data och lokal lösenordskonfiguration behålls
./down.js

# Stoppa containrar och rensa även katalogen för beständig data
./down.js --clean
```

## Starta demoklustret

Följande orkestrering är lämplig för minimal verifiering eller provkörning på server, genom att explicit montera beständiga kataloger till värdens arbetskatalog:

1. Skapa den beständiga monteringskatalogen och starta i bakgrunden:

```bash
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Datavolymmappningar från värd till container är som följande:

- `./data/pd` monteras till schemaläggarens containerekatalog `/pd-data` och lagrar klustrets topologi och tidsstämpelstatus beständigt
- `./data/tikv` monteras till lagringscontainerns katalog `/tikv-data` och lagrar underliggande nyckel-värde-data och loggar beständigt

Demons orkestrering är som standard bunden endast till värdens loopback-adress och möjliggör lösenordsfri lokal snabbteståtkomst via miljövariabler; för att exponera den offentligt eller distribuera till produktion, se exempelmiljöfilen för att konfigurera åtkomstuppgifter separat och ta bort flaggan för lösenordsfri åtkomst.

3. Kontrollera klusterstatus och testa ändpunkter:

```bash
docker compose ps
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

4. Anslut till varje kompatibilitetsprotokolls port för en provkörning:

```bash
# Anslut till PostgreSQL-protokollporten
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# Anslut till MariaDB-protokollets port
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Anslut till Valkey-protokollets port
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Kontrollera skrivningar till disk, stoppa eller återställ data:

```bash
ls -lh data/tikv data/pd
docker compose down
rm -rf data/pd data/tikv
```

## Bildkällkod och offentliga versioner

Multiarkitektur-lätta körtidsavbilder paketeras baserat på en Debian-minimal, icke-privilegierad dynamisk körmiljö. Motsvarande byggsript och deskriptorfiler underhålls i underkatalogen för containerpaketering i huvudkällkodsarkivet: [GitHub](https://github.com/anydb-run/anydb/tree/main/docker/anydb) och [AtomGit](https://atomgit.com/anydb/anydb/tree/main/docker/anydb).
