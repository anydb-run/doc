# AnyDB

AnyDB är en distribuerad multiprotokoll-databas skriven helt i Rust, byggd på [TiKVs](https://github.com/tikv/tikv) nyckel–värde-lagring och per-kärn-låslös schemaläggning. Den stöder inbyggt fyra protokoll: PostgreSQL (PG), MariaDB (MySQL), Oracle (IvorySQL) och Valkey (Redis).

Den konvergerar flera protokoll på en gemensam plattform för distribuerad lagring, multi-tenant och mätning, vilket undviker att underhålla separata kluster för olika motorer. Den stöder även smidig horisontell skalning under tiotusentals instanser samt hantering av hundratusentals inaktiva anslutningar.

Utöver att fungera som en fristående primärdatabas kan AnyDB också kopplas direkt in som replik till befintliga primärer för PostgreSQL (PG), MariaDB (MySQL), Oracle och Valkey (Redis), för geografisk backup, avlastning av läsläs-analys och gradvis migration.

## Protokollstöd

Servern aktiverar alla protokoll som standard; de kan klippas efter behov via Cargo-funktionsflaggor. Varje protokoll lyssnar på en egen port och isolerar sitt Keyspace med en konfigurerbar prefix, vilket innebär att ett enda TiKV-kluster kan värt flera icke-interfererande AnyDB-instanser.

| Protokoll | Standardport | Funktionsflagga | Kompatibilitet och replikationsomfattning |
| --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | PostgreSQL 19-protokoll och `pgoutput`-dubbelriktad logisk replikation |
| MariaDB (MySQL) | `3306` | `mariadb` | MariaDB 11.8-protokoll och Binlog-dubbelriktad replikation |
| Oracle (IvorySQL) | `1521` | `oracle` | Baserat på [IvorySQL](https://github.com/IvorySQL/IvorySQL)-semantik, TNS-protokoll och logiskt ändringsflöde |
| Valkey (Redis) | `6379` | `valkey` | Valkey 9.2-protokoll (standard RESP2, stöd för uppgradering till RESP3 via `HELLO 3`), Lua 5.1/Function (standard RESP2, stöd för aktivering av RESP3 via `setresp(3)`) samt `PSYNC2`/AOF-replikation |

End-to-end-regressionstester för huvudflödeskompatibilitet med open source-applikationer och administrativa verktyg finns i [compat](https://atomgit.com/anydb/compat).

## Replik och geografisk backup

Genom att ansluta via respektive protokolls inbyggda replikationsströmar kan AnyDB fungera som replik utan att ändra befintliga primärdatabaser eller applikationskoder:

- Geografisk katastrofåterställning: Abonnera på ändringar från uppströmsprimären över datacenters och centralisera beständig lagring i samma TiKV-kluster.
- Avlastning av läsläsfrågor och rapporter: Ta emot skrivskyddade affärsfrågor, statistiska export och backup-hämtning för att lätta pressen på källprimären.
- Dubbelriktad loopbackförebyggande och gradvis växling: Använd transaktionskällidentifierare för att undvika loopback-replikation. Stödjer dubbelriktad skrivjämförelse och växlingsövning under migration.

## Multi-tenant och styrning

- Tenant- och databaseisolation: Stödjer tenant- och database-identiteter på `u64`-nivå. Inaktiva tenanter upptar cirka 1 KB metadata utan att allokeras dedikerade trådar eller tomma Regioner.
- Anslutningsschemaläggning och avlastning: Baserat på [hio](https://crates.io/crates/hio) implementeras per-kärn-bindning och låslös nätverksändloop. Inaktiva anslutningstillstånd kan avlastas och parkeras för att kontrollera minneundergolvet.
- Fyrskiktad tidsbegränsningsstyrning: Den minsta icke-noll-värdet beräknas över fyra nivåer (tenant, database, användare, session) som tidsgräns, vilket enhetligt begränsar långsamma frågor och långa transaktioner.
- Användningsredovisning: Realtids statistik för läs/skriv, beräkning och lagring per tenant, per database och per användare, vilket underlättar multi-tenant-prissättning.

## Storskaliga containrar och kinesisk textdelning

- Lagerskalig containrarlagring: I Valkey (Redis) delas Hash, Set, ZSet, List, Stream och Bitmap i versionsatta undernycklar som lagras i TiKV. Radering av stora containrar genomförs genom versionsväxling kombinerad med asynkron bakgrundsröjning. Blokingsköer vakas av ändringsströmmar och interkärn-notifikationer.
- Kinesisk textdelning och fulltextsökning: SQL fulltextsökning och Valkey-sökning delar [mcut](https://crates.io/crates/mcut)-kinesisk textdelning och [lexf](https://crates.io/crates/lexf)-ordformskonsolidering för att bygga invers index.

## Modulstruktur

| Katalog | Ansvar |
| --- | --- |
| `core/` | Protokoll-oberoende typer, aritmetisk kodning, tupelserialisering och vektoriserad uttrycksevaluering |
| `codec/` | Binär kodning och kods genereringsverktyg |
| `kv/` | TiKV gRPC-transportlager, flödeskontroll, Keyspace-handtag och transaktionskoordinering |
| `engine/` | Katalogmetadata, AutoID, index, transaktionslagring, online DDL, partitionering och fulltextsökning |
| `pg/` | PostgreSQL-trådsprotokoll, nätverksanslutning, SPI, logisk replikation och server |
| `sql/` | SQL-parsning, optimerare, exekveringsplansgenerering, systemvyer, procedurspråk och utlösare |
| `plugin/` | Inbyggda extensionplugins och PG C ABI-kompatibilitetsadapter |
| `app/` | Inbäddad runtime, tjänstemonitorprocess och kommandoradsverktyg |
| `tests/` | Huvudkompatibilitetsbedömning och end-to-end-verifieringsfall |

## Snabbstart för containrar

Klona det fristående [AnyDB container-utförselrepository](https://github.com/anydb-run/docker) för att med ett klick prova ett demokluster eller en lokal utvecklingsmiljö med inbyggd konsol:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimale demokluster (persistenta datavolymer monterade i ./data/pd och ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# eller starta en lokal en-klicks utvecklingsmiljö med lösenordsfri pgAdmin-konsol
cd dev && ./up.js
```

Med kinesisk nätverksanslutning kan du istället använda AtomGit-adressen `https://atomgit.com/anydb/docker.git`; fler konfigurations- och parameterbeskrivningar finns i [docker](https://atomgit.com/anydb/docker).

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

Konfigurationsfilen använder [NestedText](https://nestedtext.org/)-format (parserat av [serde_nt](https://crates.io/crates/serde_nt)):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: API v2 Keyspace-namn.
- `auto_create_keyspace`: Om Keyspace saknas, ska den skapas automatiskt via PD.
- `worker_core_cnt`: Antal arbetskärnor. En infrastrukturkärn allokeras automatiskt för CDC och GC.
- `plain_listen`: Lyssningsadress för textbaserade tjänster.
- `admin_listen`: Lyssningsadress för administration och övervakningsmätare.
- `default_tenant_timeout`: Standard tidsbegränsningsmall för nya tenanter (ms, `0` innebär inget tak).
- `tls_mode`: Transportsäkerhetsläge, stödjer `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: Kommaseparerad lista med PD-nodadresser.

Prestandabemattning och jämförelseresultat finns i [bench](https://atomgit.com/anydb/bench).
