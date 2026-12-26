<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sv/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sv/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sv/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sv/mobile.24.svg" width="100%" alt="Klicka för att prova AnyDB – distribuerad databas med flertal protokoll" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB är en distribuerad multiprotolldatabas helt skriven i Rust. Den bygger på [TiKV](https://github.com/tikv/tikv)-nyckel

Det integrerar flera protokoll i en enhetlig plattform för distribuerad lagring, multi-tenancy och resursavläsning, utan att separata kluster behöver underhållas för olika motorer. Slät horisontell skalning stödjs, med kapacitet för tiotals miljoner objekt, samt förmåga att bära flera miljoner inaktiva anslutningar.

Utöver att fungera som en fristående primärdatabas kan AnyDB även anslutas direkt som replik till en befintlig PostgreSQL (PG)- eller Valkey (Redis)-primär för geografiskt fördelad backup, offload av läsanalys och inkrementell migration. Motsvarande funktioner för MariaDB och Oracle finns kvar på vägkortet.

## Protokollstöd

PostgreSQL och Valkey är aktiverade som standard på serversidan och kan justeras via Cargo-feature-flaggor efter behov. MariaDB och Oracle ingår inte i standardfeaturesamlingen och måste aktiveras explicit. Varje protokoll lyssnar på en egen port och isoleras genom konfigurerbara prefixes i sitt nyckelrum, så att ett enskilt TiKV-kluster kan värda flera AnyDB-instanser utan att de påverkar varandra.

| Protokoll | Standardport | Feature-flagga | Standardstatus | Kompatibilitet och replikeringssköp |
| --- | --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | Aktiverad | PostgreSQL 19-protokoll och bidi logisk replikering via `pgoutput` |
| Valkey (Redis) | `6379` | `valkey` | Aktiverad | Valkey 9.2-protokoll (standard RESP2, uppgraderas till RESP3 via `HELLO 3`), Lua 5.1/functioner (standard RESP2, RESP3 aktiveras via `setresp(3)`) samt `PSYNC2`/AOF-replikering |
| MariaDB (MySQL) | `3306` | `mariadb` | Inaktiverad, vägkort | MariaDB 13.2-protokoll och bidi Binlog-replikering |
| Oracle (IvorySQL) | `1521` | `oracle` | Inaktiverad, vägkort | Semantik, TNS-protokoll och logisk ändringsström baserade på [IvorySQL](https://github.com/IvorySQL/IvorySQL) |

End-to-end regressionstester som täcker kompatibiliteten med kärnworkflöden i öppna källkodsappar och administrativa verktyg. Se [compat](https://atomgit.com/anydb/compat) för mer information.

## Repliker och geografiskt fördelad backup

Genom att konsumera de nativa replikeringsströmmarna för respektive protokoll kan AnyDB synkronisera data som replik utan att befintliga primärdatabaser eller applikationskod behöver ändras:

- Geografiskt fördelad DR-backup: Abonnera på ändringar i upstream-primärer över datacenters och lagra dem centraliserat i samma TiKV-kluster.
- Offload av läsläses- och rapportbelastning: Hantera read-only affärstallfrågningar, statistikexporter och backup-uppdrag för att minska belastningen på käll-primären.
- Cirkelskydd för bidi-replikering och stegvis cutover: Använd transaktionsursprungsidentifierare för att förhindra replikeringscykler, med stöd för dubbskrivningsjämförelser och cutover-övningar under migration.

## Multi-tenant och styrning

- Isolering av organisationer och databaser: Stödjer `u64`-organisationsidentifierare och `u64`-databasidentifierare. Inaktiva organisationer konsumerar cirka 1 KB metadata och allokera inte dedikerade trådar eller tomma Regioner.
- Anslutningsschemalagning och tillståndsdehydrering: Via [hio](https://crates.io/crates/hio) implementeras per-kärna-bindning och låsfria nätverkslooper. Tillstånd för inaktiva anslutningar kan dehydreras och pausas för att hålla minnesbasen inom skarpa gränser.
- Fyranivåig timeout-styrning: Det minsta icke-noll-värdet på organisations-, databas-, användar- och sessionsnivå används som timeout-övre gräns, vilket ger en enhetlig begränsning av långsamma förfrågningar och långa transaktioner.
- Resursavläsning och kostnadsfördelning: Realtidsstatistik för läs/skriv, beräkning och lagringsanvändning per organisation, databas och användare, för att underlätta byggandet av multi-organisationsfaktureringsystem.

## Storskaliga containrar och kinesisk tokenisering

- Lagring av containrar på hundratals miljoners skala: Hash, Set, ZSet, List, Stream och Bitmap-containrar i Valkey (Redis) delas upp i versionerade subnycklar och lagras i TiKV. Stora containrar raderas genom versionsväxling kombinerad med asynkron bakrengöring, medan uppväckning av blockerande köer drivs av ändringsströmmar och inter-kärnotmeddelanden.
- Kinesisk tokenisering och fulltextsökning: Både SQL fulltextsökning och Valkey Search använder [mcut](https://crates.io/crates/mcut) för kinesisk tokenisering samt [lexf](https://crates.io/crates/lexf) för lemmatisering vid konstruktion av det inversa indexet.

## Vägkort: MariaDB och Oracle

Leveransområdet för användare i denna fas omfattar PostgreSQL, Valkey samt gemensamma grundkomponenter. Protokoll, dialekt, systemvyer, replikering och kompatibilitetssviter för MariaDB och Oracle finns kvar i kodbasen och regressionstestgrindarna men ingår inte i standardutgåvan:

- Standard-Cargo-features för `app/srv` och `app/embed` inkluderar endast `pg`, `valkey`, `builtin_all` och `pg_abi`. För att bygga MariaDB eller Oracle måste `mariadb`- eller `oracle`-feature aktiveras explicit.
- Standardkonfigurationer för containrar och lokal utveckling sätter `mariadb.enabled` och `oracle.enabled` till `false`; dedikerade integrationskonfigurationer kan återaktivera dem.
- Relaterade uppgiftskort finns i `issue/next/`-mappen, grupperade efter kompatibilitetssviter, administration, replikering, ekosystemappar och prestanda. Huvudlinjen har ännu inte tilldelat parallella utvecklingskanaler för dem.
- `./test.sh` och `./sh/clippy.sh` använder fortfarande `--all-features`, därför fungerar befintliga tester för båda motorerna fortfarande som regressionstestgrind snarare än som aktuella mottagmål.

För att återaktivera dem krävs att P0/P1-balken för PostgreSQL, Valkey och gemensamma grundkomponenter är slutförd, att minst en reproducerbar verifieringsväg med en verklig applikation tillhandahålls, samt att det bekräftas att de inte återigen belastar den gemensamma exekveraren eller protokollsölen.

## Modulstruktur

| Katalog | Ansvar |
| --- | --- |
| `core/` | Protokollberoende typer, ramskodning/avkodning, aritmetisk kodning, tupelserialisering, fulltextbasstruktur och vektoriserad uttrycksevaluering |
| `net/` | Gemensamma nätverksprimitiver och listener-assembly över protokoll |
| `kv/` | TiKV gRPC-transportlager, coprocessors, flödeskontroll, Keyspace-handtag och transaktionskoordinering |
| `engine/` | Katalogmetadata, AutoID, index, transaktionslagring, online-DDL, partitionering, fulltextsökning, organisationskatalog, resursavläsning och ändringsfångst |
| `sql/` | SQL-dialekter, mellanrepresentation, planoptimering, exekutor, virtuell maskin och triggers |
| `db/pg/` | PostgreSQL-protokoll, parser, bindning, nätverksåtkomst, motor, systemvyer och logisk replikering |
| `db/valkey/` | Valkey-protokoll, lagring, server, replikering, köer, Lua, JSON och sökning |
| `db/mariadb/`, `db/oracle/` | MariaDB- och Oracle-protokoll samt implementeringar i färdplanen |
| `plugin/` | Inbyggda tillägg och anpassare som är kompatibla med PG C ABI |
| `app/` | Inbäddad körtid, tjänstedemoner, administrationsgränssnitt och kommandoradsverktyg |
| `dev/` | Testdummies och utvecklingsunderstödjande körtider |
| `tests/` | Kärntester för kompatibilitet och end-to-end-validering |

## Snabbstart med containrar

Klon det fristående [AnyDB-containerdepotet](https://github.com/anydb-run/docker) för att med ett enda kommando starta en demonstrationskluster eller en lokal utvecklingsmiljö med inbyggd konsol:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal kärnkluster (data persistentas via ./data/pd och ./data/tikv)
./up.js

# Eller starta en lokal utvecklingsmiljö med ett enda kommando, som inkluderar lösenordsfria konsoler för pgAdmin 4 och phpMyAdmin
./dev.js
```

För nätverk i Kina kan AtomGit-adressen `https://atomgit.com/anydb/docker.git` användas som alternativ. För mer information om konfigurationsalternativ och parametrar, se [docker](https://atomgit.com/anydb/docker).

## Byggning och körning

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Köra tester

Kör `./test.sh` i depotets rotkatalog för att aktivera alla funktioner, utföra vanliga tester och sammanfatta misslyckade resultat. Vid utveckling kan du använda `-p` för att välja paket och `--test` för att välja testgrupper, så att orelaterade tester inte kompileras. I slutet kan du lägga till en del av testfallets namn.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkeys testfall för behörighet, kommandon, nätverk, pipelines och lagring finns under `access`, `command`, `network`, `pipeline` respektive `storage`. Lägg nya testfall i motsvarande katalog och registrera modulen i `main.rs`. Tester som kräver en separat global allokerare ska kompileras separat.

Administrationsgränssnittet har ett eget arbetsområde. Kör `./app/admin/test.sh` för att kontrollera lokala behörigheter samt läs- och skrivåtkomst för användning. Lägg till `--all` för att samtidigt verifiera en verklig databasöppning, beräkningsgrupper och mätprocesser; då måste `anydbd` byggas först.

### Konfiguration

Konfigurationsfilen använder formatet [NestedText](https://nestedtext.org/) och parsas av [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: API v2-prefixet för nyckelutrymmet som delas av alla motorer.
- `node_id`: Globalt unikt nummer för beräkningsnoden.
- `auto_create_keyspace`: Om nyckelutrymmet inte finns, ska det automatiskt skapas av PD.
- `worker_core_cnt`: Antal arbetskärnor. Systemet allokerar automatiskt ytterligare en infrastrukturkärna för CDC och GC.
- `admin_listen`: Lyssningsadress för administrationsgränssnittet och övervakningsmätvärden.
- `default_org_timeout`: Standardöverskridningsmall för nyskapade organisationer, i millisekunder (`0` betyder ingen begränsning).
- `tls_mode`: Säkerhetsläge för transport; stöder `disabled`, `allow` och `require`. De två sistnämnda kräver att både `tls_cert` och `tls_key` konfigureras.
- `pg`, `mariadb`, `oracle`, `valkey`: Självständiga konfigurationsavsnitt för varje motor. `enabled` styr om lyssnandet är aktiverat, och `plain_listen` konfigurerar adressen för okrypterad lyssning.
- `valkey.inline_value_max_byte`: Maximal storlek för värden som sparas inline; värden som överskrider denna gräns flyttas till en filbaserad sökväg.
- `tikv.pd_endpoint_li`: En kommateckenseparerad lista över PD-nodadresser.

## Förkompilerade utgåvor och plattformsoberoende bygg

Varje gång en tagg `pg-v*` skickas pushas bygger arbetsflödet parallellt distributionspaket för sex mål (Linux, macOS och Windows med MSVC) i en Linux-container (`anydb.pg-<os>-<arch>.tar.zst` och `SHA256SUMS.txt`) och publicerar dem på GitHub Releases.

Flöde för lokal förhandskörning av bygg, verifiering och en-klickspublikering:

```bash
# Lokalt Docker-korskompile och verifiera alla byggmål (använder som standard imagespeglarna i ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Förhandsgranska eller utför en-klickspublikering (uppdatera VERSION, skicka commit, slå tagg och pusha till GitHub via SSH)
./dist.js --dry-run
./dist.js
```

Hierarkiska miljövariabler (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), schemalagda uppdateringar av imagespeglar samt dokumentation av arbetsflödsskript – se [Plattformsoberoende publicering och kontinuerlig integration](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

För resultat från prestanda- och belastningstester samt jämförelser, se [bench](https://atomgit.com/anydb/bench).
