# AnyDB

AnyDB är en distribuerad databas med flera protokoll, helt skriven i Rust. Den bygger på nyckel-värde-lagret [TiKV](https://github.com/tikv/tikv) och låsfri schemaläggning per kärna. För närvarande levereras PostgreSQL (PG) och Valkey (Redis) som huvudprotokoll, samtidigt som den gemensamma grunden för organisation, katalog, transaktioner, index och skräpinsamling kontinuerligt förstärks. MariaDB (MySQL) och Oracle (IvorySQL) behåller sina implementationer och tester men är inaktiverade som standard och flyttade till framtidsplanen.

Den slår samman flera protokoll på en enda grund för distribuerad lagring, fleranvändarsystem och mätning, vilket eliminerar behovet av att underhålla separata kluster för olika motorer. Den stöder även smidig horisontell skalning upp till tiotals miljoner enheter och kan hantera miljontals inaktiva anslutningar.

Förutom att köras som en fristående primärdatabas kan AnyDB anslutas direkt som en replika av en befintlig primärdatabas i PostgreSQL (PG) eller Valkey (Redis) för säkerhetskopiering på annan plats, avlastning av skrivskyddad analys och inkrementell migrering. Samma funktioner för MariaDB och Oracle finns kvar i framtidsplanen.

## Protokollstöd

PostgreSQL och Valkey är aktiverade på servern som standard och kan väljas bort med Cargo-funktionsflaggor. MariaDB och Oracle ingår inte i standarduppsättningen av funktioner utan kräver en explicit aktivering. Varje protokoll lyssnar på en separat port och isolerar sitt eget Keyspace med en konfigurerbar prefix, vilket gör att ett enda TiKV-kluster kan värda flera AnyDB-instanser utan att de stör varandra.

| Protokoll | Standardport | Funktionsflagga | Standardstatus | Kompatibilitet och replikering |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Aktiverad | PostgreSQL 19-protokoll och dubbelriktad logisk replikering via `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Aktiverad | Valkey 9.2-protokoll (RESP2 som standard, med uppgradering till RESP3 via `HELLO 3`), Lua 5.1/Function (RESP2 som standard, med RESP3 aktiverat via `setresp(3)`) samt `PSYNC2`/AOF-replikering |
| MariaDB(MySQL) | `3306` | `mariadb` | Inaktiverad, framtidsplan | MariaDB 11.8-protokoll och dubbelriktad Binlog-replikering |
| Oracle(IvorySQL) | `1521` | `oracle` | Inaktiverad, framtidsplan | Semantik baserad på [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS-protokoll och logiska ändringsströmmar |

Slut-till-slut-regressionstester som täcker kompatibiliteten i kärnarbetsflöden med öppen källkod-applikationer och administrationsverktyg finns i [compat](https://atomgit.com/anydb/compat).

## Replikor och säkerhetskopiering på annan plats

Genom att konsumera varje protokolls inbyggda replikeringsström kan AnyDB synkronisera data som en replika utan att ändra befintliga primärdatabaser eller applikationskod:

- Distansbaserad katastrofåterställning: prenumerera på ändringar från en primär databas i ett annat datacenter och spara dem centralt i samma TiKV-kluster.
- Avlastning av skrivskyddade frågor och rapporter: hantera skrivskyddade affärsfrågor, statistiska exportfiler och säkerhetskopieringshämtningar för att minska belastningen på källprimären.
- Förhindrande av dubbelriktade loopar och faserad övergång: använd transaktionsursprungsidentifierare för att förhindra replikeringsloopar, med stöd för dubbelinskrivningsjämförelser och övergångsövningar under migrering.

## Fleranvändarhantering och styrning

- Isolering av organisationer och databaser: stöder `u64`-identifierare för organisationer och `u64`-identifierare för databaser. En inaktiv organisation förbrukar endast cirka 1 KB metadata och tilldelas inga dedikerade trådar eller tomma Regioner.
- Planering och avfuktning av anslutningar: implementerar kärnfast anslutning och låsfria nätverkshändelseloopar med hjälp av [hio](https://crates.io/crates/hio). Inaktivt anslutningstillstånd kan avfuktas och parkeras för att hålla minnesbotten under kontroll.
- Fyrstegs styrning av tidsgränser: det minsta nollskilda värdet på organisations-, databas-, användar- och sessionsnivå används som tidsgräns, vilket ger enhetliga begränsningar för långsamma frågor och långvariga transaktioner.
- Användningsmätning och kostnadsallokering: tillhandahåller realtidsstatistik över läsningar och skrivningar, beräkning och lagringsanvändning per organisation, databas och användare, vilket gör det enkelt att bygga ett faktureringssystem för flera organisationer.

## Behållare i massiv skala och kinesisk ordsegmentering

- Lagring för hundratals miljoner behållare: Hash-, Set-, ZSet-, List-, Stream- och Bitmap-behållare i Valkey (Redis) delas upp i versionsbaserade undernycklar och lagras i TiKV. Stora behållare raderas genom versionsbyte i kombination med asynkron bakgrundsrengöring, medan väckningar för blockerande köar drivs av ändringsströmmar och meddelanden mellan kärnor.
- Kinesisk ordsegmentering och fulltextsökning: både SQL fulltextsökning och Valkey Search använder [mcut](https://crates.io/crates/mcut) för kinesisk ordsegmentering och [lexf](https://crates.io/crates/lexf) för normalisering av ordformer för att bygga inverterade index.

## Färdplan: MariaDB och Oracle

Det användarvänliga leveransomfånget för denna fas omfattar PostgreSQL, Valkey och den delade grunden. MariaDB:s och Oracles protokoll, dialekt, systemvyer, replikering och kompatibilitetssviter finns kvar i arkivet och regressionsgrindarna, men de ingår inte i standarddistributionen:

- Standard-Cargo-funktionerna i `app/srv` och `app/embed` innehåller endast `pg`, `valkey`, `builtin_all` och `pg_abi`; för att bygga MariaDB eller Oracle krävs en explicit `mariadb`- eller `oracle`-funktion.
- Container- och lokal utvecklingskonfiguration sätter som standard `mariadb.enabled` och `oracle.enabled` till `false`; dedikerade integrationskonfigurationer kan aktivera dem igen.
- Deras uppgiftskort finns under `issue/next/`, grupperade efter kompatibilitetssvit, administration, replikering, ekosystemapplikationer och prestanda. Den nuvarande huvudlinjen skickar inte parallella arbetsflöden för dem.
- `./test.sh` och `./sh/clippy.sh` fortsätter att använda `--all-features`, så de befintliga testerna för båda motorerna förblir en regressionsgrind snarare än ett aktuellt acceptansmål.

För att aktivera dem igen måste P0/P1-bekrävta för PostgreSQL, Valkey och den delade grunden tömmas, åtminstone en reproducerbar acceptansväg med en verklig applikation tillhandahållas, och det ska bekräftas att de inte återigen tar över delade exekutor- eller protokollvägar.

## Modulstruktur

| Katalog | Ansvarsområden |
| --- | --- |
| `core/` | Protokolloberoende typer, aritmetisk kodning, tupelsekventiering och vektoriserad utvärdering av uttryck |
| `codec/` | Verktyg för binär kodning och kodgenerering |
| `kv/` | TiKVs gRPC-transportlager, flödeskontroll, Keyspace-hanterare och transaktionskoordinering |
| `engine/` | Katalogmetadata, AutoID, index, transaktionell lagring, online-DDL, partitionering och fulltextsökning |
| `pg/` | PostgreSQLs wireprotokoll, nätverksingång, SPI, logisk replikering och server |
| `sql/` | SQL-parsering, optimerare, generering av exekveringsplaner, systemvyer, procedurspråk och triggers |
| `plugin/` | Inbyggda tilläggsplugin och kompatibilitetsadapter för PG C ABI |
| `app/` | Inbäddad körtid, tjänstedemon och kommandoradsverktyg |
| `tests/` | Grundläggande kompatibilitetsutvärderingar och slut-till-slut-valideringstester |

## Snabbstart med containrar

Klona det fristående [AnyDB-containerdriftsättningsarkivet](https://github.com/anydb-run/docker) för att med ett klick starta ett demokluster eller en lokal utvecklingsmiljö med inbyggd konsol:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimalt kärnkluster (datapersistens monterad vid ./data/pd och ./data/tikv)
./up.js

# Eller starta den lokala utvecklingsmiljön med ett klick, med lösenordsfri pgAdmin 4 och phpMyAdmin-konsol
./dev.js
```

För nätverk i fastlandskina kan du istället använda AtomGit-URL:en `https://atomgit.com/anydb/docker.git`; se [docker](https://atomgit.com/anydb/docker) för mer information om konfigurationsalternativ och parametrar.

## Byggning och körning

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfigurationsfiler använder formatet [NestedText](https://nestedtext.org/) och parsas av [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: API v2 Keyspace-namn.
- `auto_create_keyspace`: huruvida Keyspace automatiskt ska skapas via PD om den saknas.
- `worker_core_cnt`: antal arbetskärnor. En ytterligare infrastrukturkärna allokeras automatiskt för CDC och GC.
- `plain_listen`: lyssningsadress för klartexttjänster.
- `admin_listen`: lyssningsadress för administrationsgränssnittet och övervakningsmätvärden.
- `default_org_timeout`: standardtimeoutmall för nyskapade organisationer, i millisekunder (`0` innebär ingen gräns).
- `tls_mode`: transportsäkerhetsläge; stöder `disabled`, `allow` och `require`.
- `tikv.pd_endpoint_li`: kommateckenseparerad lista över PD-nodadresser.

Se [bench](https://atomgit.com/anydb/bench) för prestandastresstester och jämförande resultat.
