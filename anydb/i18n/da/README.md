# AnyDB

AnyDB er en distribueret multi-protokol-database skrevet udelukkende i Rust, bygget oven på [TiKV](https://github.com/tikv/tikv) nøgle-værdi-lagring og per-core låsfri planlægning, med native kompatibilitet med fire protokoller: PostgreSQL (PG), MariaDB (MySQL), Oracle (IvorySQL) og Valkey (Redis).

Den konvergerer flere protokoller på ét fælles distribueret lager, multi-tenant- og målegrundlag, så undgår vedligeholdelse af separate klynger pr. motor. Samtidig understøttes glat horisontal skalering under ti millioners skala samt håndtering af millioner af inaktive forbindelser.

Ud over at køre som en selvstændig primærdatabase kan AnyDB også direkte monteres som sekundærdatabase til eksisterende primærdatabaser i PostgreSQL (PG), MariaDB (MySQL), Oracle og Valkey (Redis) til geografisk backup, afledning af read-only-analyse og gradvis migrering.

## Protokollunderstøttelse

Serveren aktiverer som standard alle protokoller og kan tilpasses efter behov via Cargo-feature flags. Hver protokol lytter på en dedikeret port og isolerer sit eget Keyspace via et konfigurerbart præfiks, så ét enkelt TiKV-kluster kan rumme flere gensidigt uforstyrrede AnyDB-instanser.

| Protokol | Standardport | Feature flag | Kompatibilitet og replikationsomfang |
| --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | PostgreSQL 19-protokol og tovejs logisk replikation via `pgoutput` |
| MariaDB (MySQL) | `3306` | `mariadb` | MariaDB 11.8-protokol og tovejs Binlog-replikation |
| Oracle (IvorySQL) | `1521` | `oracle` | Semantik baseret på [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS-protokol og logiske ændringsstrømme |
| Valkey (Redis) | `6379` | `valkey` | Valkey 9.2-protokol (standard er RESP2, understøtter opgradering til RESP3 via `HELLO 3`), Lua 5.1/Function (standard er RESP2, understøtter aktivering af RESP3 via `setresp(3)`) og `PSYNC2`/AOF-replikation |

End-to-end-regressionstest for hovedforløbets kompatibilitet med open source-applikationer og administrationværktøjer findes i [compat](https://atomgit.com/anydb/compat).

## Sekundærdatabase og geografisk backup

Ved forbinding via protokollernes native replikationsstrømme kan AnyDB synkronisere data som sekundærdatabase uden at ændre den eksisterende primærdatabase eller applikationskoden:

- Geografisk DR-backup: Abonner på ændringer i upstream-primærdatabasen over datacentre og persistér centraliseret i ét fælles TiKV-kluster.
- Afledning af read-only og rapporter: Håndterer read-only-forespørgsler, statistisk eksport og backup-hentning for at reducere belastningen på kilde-primærdatabasen.
- Tovejs beskyttelse mod replikationsløkker og gråskaleringsskift: Undgå replikationsløkker ved transaktionsopprindelsesidentifikation; understøt sammenligning med dobbeltskrivning og skiftøvelser under migrering.

## Multi-tenant og governance

- Isolation af tenants og databaser: Understøtter `u64`-baserede tenant- og database-identifikatorer; inaktive tenants optager kun ca. 1 KB metadata og får ikke tildelt separate tråde eller tomme Regions.
- Forbindelsesplanlægning og dehydrering: Baseret på [hio](https://crates.io/crates/hio) implementeres per-core binding og låsfri netværkshændelsessløjfe; inaktive forbindelsesstatuser kan dehydreres og parkeres for at kontrollere minimumshukommelsesforbrug.
- Fire-niveaus timeout-governance: For tenant, database, bruger og session tages den mindste ikke-nul-værdi som timeout-grænse, hvilket ensartet begrænser langsomme forespørgsler og langvarige transaktioner.
- Forbrugsfordeling: Registrerer læs-/skrive-, beregnings- og lagerforbrug i realtid pr. tenant, database og bruger, hvilket letter opbygning af et multi-tenant-baseret faktureringssystem.

## Massiv containerlagring og kinesisk ordsegmentering

- Containerlagring i hundredmillionsstørrelse: Hash, Set, ZSet, List, Stream og Bitmap i Valkey (Redis) opdeles i versionsbaserede subnøgler og lagres i TiKV. Sletning af store containers gennemføres via versionskift med asynkron baggrundsrydning, mens blokerende køer vækkes via ændringsstrømme og inter-core-meddelelser.
- Kinesisk ordsegmentering og fuldtekstsøgning: SQL-fuldtekstsøgning og Valkey-søgning deler [mcut](https://crates.io/crates/mcut) til kinesisk ordsegmentering samt [lexf](https://crates.io/crates/lexf) til lemmatisering og opbygning af inversindekser.

## Modulstruktur

| Katalog | Ansvar |
| --- | --- |
| `core/` | Protokoluafhængige typer, aritmetisk kodning, tupelsekventering og vektoriseret evaluering af udtryk |
| `codec/` | Binær kodning og kodegenereringsværktøjer |
| `kv/` | TiKV gRPC-transportlag, flowkontrol, Keyspace-håndtag og transaktionskoordinering |
| `engine/` | Katalogmetadata, AutoID, indekser, transaktionslagring, online DDL, partitionering og fuldtekstsøgning |
| `pg/` | PostgreSQL-lineprotokol, netværksadgang, SPI, logisk replikation og serverkomponenter |
| `sql/` | SQL-parsing, optimerer, generering af eksekveringsplaner, systemvisninger, proceduresprog og triggere |
| `plugin/` | Indbyggede udvidelsesplugins og PG C ABI-kompatibel adapter |
| `app/` | Indlejret runtime, service-dæmoner og kommandolinjeværktøjer |
| `tests/` | Kernekompatibilitetsvurderinger og end-to-end-valideringstest |

## Hurtig opstart af container

Klon det uafhængige [AnyDB-containerudrulningsarkiv](https://github.com/anydb-run/docker) for med ét klik at afprøve et demonstrationscluster eller et lokalt udviklingsmiljø med indbygget konsol:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimalt demonstrationscluster (data-persistens monteres i ./data/pd og ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Eller start et lokalt udviklingsmiljø med ét klik og et passwordfrit pgAdmin-konsol
cd dev && ./up.js
```

På kinesiske netværk kan du i stedet bruge AtomGit-adressen `https://atomgit.com/anydb/docker.git`; se [docker](https://atomgit.com/anydb/docker) for flere konfigurationer og parameterbeskrivelser.

## Bygning og kørsel

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfigurationsfilen bruger [NestedText](https://nestedtext.org/)-formatet (parses af [serde_nt](https://crates.io/crates/serde_nt)):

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

- `keyspace`: Navnet på API v2-Keyspace.
- `auto_create_keyspace`: Om Keyspace automatisk skal oprettes via PD, hvis det mangler.
- `worker_core_cnt`: Antal arbejdscores. Yderligere allokeres automatisk én infrastrukturcore til CDC og GC.
- `plain_listen`: Adressen for den clear-text serverlytning.
- `admin_listen`: Adressen for administrations- og overvågningsmetrik-lytning.
- `default_tenant_timeout`: Standardtimeout-skabelon for nye tenants (i millisekunder; `0` betyder ingen begrænsning).
- `tls_mode`: Transport-sikkerhedsmodus. Understøtter `disabled`, `allow` og `require`.
- `tikv.pd_endpoint_li`: En kommaadskilt liste over PD-nodernes adresser.

Ydeevnebelastningstest og sammenligningsresultater findes i [bench](https://atomgit.com/anydb/bench).
