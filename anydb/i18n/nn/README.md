# AnyDB

AnyDB er ein distribuerd fleirprotokolldatabase skriven heilt i Rust, byggt på [TiKV](https://github.com/tikv/tikv) nøkkelt-verdilagring og låsfri planlegging per kjerne, med innbygd kompatibilitet for fire protokollar: PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) og Valkey(Redis).

Det samlar fleire protokollar til eitt same distribuert lager, fleirtenant- og målegrunnlag, slik at ein unngår å vedlikehalde separate kluster for ulike motorar; støttar samtidig jamn horisontal skalering opp til ti millionar i storleik og forvaltning av millionar av inaktive tilkoplingar.

Ut over å køyre som sjølvstendig hovudbase, kan AnyDB òg direkte knytast som sekundærbase for eksisterande PostgreSQL(PG), MariaDB(MySQL), Oracle og Valkey(Redis) hovudbasar, for bruk ved fjerntilslag, berre-lesande analyseavlastning og stegvis migrering.

## Protokollstøtte

Tjeneren har alle protokollar aktiverte som standard, og kan tilpasses via Cargo-funksjonsbrytarar; kvar protokoll lyttar på eiga port, og ein konfigurerbar prefiks isolerer kvar si Keyspace, slik at eitt TiKV-kluster kan bære fleire ikkje-forstyrande AnyDB-instansar.

| Protokoll | Standardport | Funksjonsbrytar | Kompatibilitet og replikasjonsområde |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | PostgreSQL 19-protokoll og `pgoutput` tovegs logisk replikasjon |
| MariaDB(MySQL) | `3306` | `mariadb` | MariaDB 11.8-protokoll og Binlog tovegs replikasjon |
| Oracle(IvorySQL) | `1521` | `oracle` | Refererar til [IvorySQL](https://github.com/IvorySQL/IvorySQL) semantikk, TNS-protokoll og logisk endringsstrøm |
| Valkey(Redis) | `6379` | `valkey` | Valkey 9.2-protokoll (standard RESP2, støttar `HELLO 3` oppgradering til RESP3), Lua 5.1/Function (standard RESP2, støttar `setresp(3)` for å aktivera RESP3) og `PSYNC2`/AOF-replikasjon |

Ende-til-ende regresjonstest for hovudprosesskompatibilitet, opne kjelde-appar og administratorverktøy finst i [compat](https://atomgit.com/anydb/compat).

## Sekundærbasar og fjerntilslag

Gjå inngylde replikasjonsstrømar for kvar protokoll kan AnyDB som sekundærbase synkronisere data utan å endre eksisterande forretningshovudbase eller applikasjonskode:

- Fjerntilslag for driftsberedskap: abonnement på endringar i oppstrøms-hovudbasar på tvers av datasenter, sentralisert permanent lagring i eitt same TiKV-kluster.
- Berre-lesande og rapportavlastning: tek imot berre-lesande forretningsspøyringar, statistikk-eksport og haling av sikkerheitskopiar, for å lätta presset på kjeldehovudbasen.
- Tovegs slynkverne og gradvis bytting: transaksjonskjeldeidentifisering for å unngå slynkreplisering, støttar dobbeltskriving og samanlikning under migrering samt bytjeøvingar.

## Fleirtenantskap og styring

- Tenant- og databasisolasjon: støttar `u64`-nivå tenant- og `u64`-nivå databasaidentifikatorar; inaktive tenantar tek berre om lag 1 KB metadata, utan å tildele eigne trådar eller tomme Regionar.
- Tilkopplingsplanlegging og uttørring: kjernebinding og låsfri nettverkshendelsesløyp basert på [hio](https://crates.io/crates/hio), inaktive tilkoplingsstatusar kan tørrast ut og parkerast for å kontrollere minnegrunngolvet.
- Fjirstegs tidsavbrottstyring: den minste ikkje-nul-verdien blant tenant, database, brukar og sesjon blir brukt som tidsavbrotsgrense, for eintleg styring av sakte spøyringar og lange transaksjonar.
- Bruksfordeling: sanntidsstatistikk over lese/skrive, berekning og lagringsbruk per tenant, per database og per brukar, for å lettje oppbygging av fleirtenant-betalingssystem.

## Store mengder konteinar og kinesisk orddeling

- Lagring av konteinarar på hundrarmillionar-nivå: Hash, Set, ZSet, List, Stream og Bitmap i Valkey(Redis) splittast inn i versjonerte delnøklar og lagrast i TiKV; sletting av store konteinarar gjennomførerast via versjonsbytte med bakgrunnsasynkron oprydding, blokkerande køar vekast ved endringsstrømar og kjerne-til-kjerne-varsling.
- Kinesisk orddeling og fulltekstssøk: SQL-fulltekstssøk og Valkey-søk deler [mcut](https://crates.io/crates/mcut) kinesisk orddeling og [lexf](https://crates.io/crates/lexf) ordstamming for å byggje omvendte indeksar.

## Modulstruktur

| Katalog | Ansvar |
| --- | --- |
| `core/` | Protokkoluavhengige typar, aritmetisk koding, tupelserialisering og vektorisert uttrykksevaluering |
| `codec/` | Binær koding og kodegenereringsverktøy |
| `kv/` | TiKV gRPC-transportlag, strømkontroll, Keyspace-handtering og transaksjonskoordinasjon |
| `engine/` | Katalogmetadata, AutoID, indeksar, transaksjonslager, online DDL, partisjonering og fulltekstssøk |
| `pg/` | PostgreSQL linje-protokoll, nettverkstilkopling, SPI, logisk replikasjon og tjener |
| `sql/` | SQL-parsing, optimerar, kørningsplansgenerering, systemvisingar, prosedyrspråk og triggerar |
| `plugin/` | Innbygde utvidingspluginar og PG C ABI-kompatibel tilpassing |
| `app/` | Inngjengd kørningsmiljø, tenestevaktar og kommandolinjeverktøy |
| `tests/` | Kjernes kompatibilitetsvurdering og ende-til-ende verifikasjonstilfelle |

## Rask oppstart av container

Klon det uavhengige [AnyDB-containerdepotet](https://github.com/anydb-run/docker) for å med eitt klikk prøve ut ei demonstrasjonsklynge eller eit lokalt utviklingsmiljø med innebygd konsoll:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minste demonstrasjonsklynge (data er persisterte og monterte på ./data/pd og ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Eller start eit lokalt utviklingsmiljø med eitt klikk, med passordslaus pgAdmin-konsoll
cd dev && ./up.js
```

Frå kinesisk nettverk kan du i staden bruke AtomGit-adressa `https://atomgit.com/anydb/docker.git`; for fleire konfigurasjonar og parameterforklaringar, sjå [docker](https://atomgit.com/anydb/docker).

## Bygging og køring

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfigurationsfila brukar [NestedText](https://nestedtext.org/) formatet (tolkast av [serde_nt](https://crates.io/crates/serde_nt)):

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
- `auto_create_keyspace`: om Keyspace skal opprettast automatisk via PD når han manglar.
- `worker_core_cnt`: talet på arbeidskjerne, i tillegg tildelest automatisk 1 infrastrukturkjerne som tek handtering om CDC og GC.
- `plain_listen`: lytjingsadresse for teneste utan kryptering.
- `admin_listen`: lytjingsadresse for administrasjon og overvakingsindikatorar.
- `default_tenant_timeout`: standard tidsavbrotssjmal for nye tenantar (millisekund, `0` betyr ingen grense).
- `tls_mode`: overføringsikkerhetsmodus, støttar `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: kommaseparert liste over PD-nodeadressar.

Ytelsesbelastningstest og samanlikningsresultat finst i [bench](https://atomgit.com/anydb/bench).
