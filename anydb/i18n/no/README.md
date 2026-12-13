# AnyDB

AnyDB er en distribuert flerprotokoll-database skrevet utelukkende i Rust. Den er bygget på [TiKV](https://github.com/tikv/tikv)-nøkkelverdilager og låsfri skjeming per kjerne, og har innfødt kompatibilitet med fire protokoller: PostgreSQL (PG), MariaDB (MySQL), Oracle (IvorySQL) og Valkey (Redis).

Den konsoliderer flere protokoller på ett og samme grunnlag for distribuert lagring, flerbrukerisolering og måling, slik at man slipper å opprettholde separate klynger for ulike motorer. Samtidig støtter den jevn horisontal skalering i skala opp til ti millioner og forvaltning av inaktive forbindelser på millionnivå.

I tillegg til å kjøre som en selvstendig primærdatabase kan AnyDB også kobles direkte inn som sekundærdatabase til eksisterende primærdatabaser i PostgreSQL (PG), MariaDB (MySQL), Oracle og Valkey (Redis), for bruk i geografisk distribuert sikkerhetskopiering, avledning av bare-les-analyser og gradvis migrering.

## Protokollstøtte

Serveren aktiverer som standard alle protokollene, men de kan tilpasses etter behov med Cargo-funksjonsbrytere. Hver protokoll lytter på en egen port og isolerer sitt eget Keyspace med et konfigurerbart prefiks, slik at ett enkelt TiKV-kluster kan romme flere AnyDB-instanser uten innbyrdes forstyrrelse.

| Protokoll | Standardport | Funksjonsbryter | Kompatibilitet og replikeringsomfang |
| --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | PostgreSQL 19-protokollen og toveis logisk replikering med `pgoutput` |
| MariaDB (MySQL) | `3306` | `mariadb` | MariaDB 11.8-protokollen og toveis replikering med Binlog |
| Oracle (IvorySQL) | `1521` | `oracle` | Semantikk, TNS-protokoll og logiske endringsstrømmer, se [IvorySQL](https://github.com/IvorySQL/IvorySQL) |
| Valkey (Redis) | `6379` | `valkey` | Valkey 9.2-protokollen (standard RESP2, med oppgradering til RESP3 via `HELLO 3`), Lua 5.1/Function (standard RESP2, med aktivering av RESP3 via `setresp(3)`) samt `PSYNC2`/AOF-replikering |

End-to-end-regresjonstester for kompatibilitet i hovedflyten med åpen kildekode-applikasjoner og administrasjonsverktøy finnes i [compat](https://atomgit.com/anydb/compat).

## Sekundærdatabaser og geografisk distribuert sikkerhetskopiering

Ved å koble seg inn på protokollenes innfødte replikeringsstrømmer kan AnyDB synkronisere data som sekundærdatabase uten å endre den eksisterende primærdatabasen eller applikasjonskoden:

- Geografisk distribuert katastrofegjenoppretting og sikkerhetskopiering: Abonner på endringer fra en primærdatabase i et annet datasenter og lagre dem sentralt i ett og samme TiKV-kluster.
- Avledning av bare-les-forespørsler og rapporter: Ta imot bare-les-forespørsler fra virksomheten, statistisk eksport og henting av sikkerhetskopier, slik at belastningen på kildeprimærdatabasen reduseres.
- Toveis unngåelse av replikeringssløyfer og stegvis overgang: Unngå replikeringssløyfer ved hjelp av transaksjonskildemerking, og støtt sammenligning ved dobbeltskriving samt overgangsøvelser under migrering.

## Flerbrukerisolering og styring

- Isolering av brukere og databaser: Støtter brukere på `u64`-nivå og databaser på `u64`-nivå. Inaktive brukere opptar bare omtrent 1 KB metadata og får ikke tildelt egne tråder eller tomme Regioner.
- Forbindelsesskjeming og avlastning: Basert på [hio](https://crates.io/crates/hio) implementeres kjernetilordning og en låsfri nettverkshendelsessløyfe. Inaktive forbindelser kan avlastes og parkeres for å begrense minimum minneforbruk.
- Firenivå timeout-styring: For hvert av de fire nivåene – bruker, database, klient og økt – tas den minste ikke-null-verdien som øvre timeout-grense, slik at langsomme spørringer og langvarige transaksjoner begrenses enhetlig.
- Forbrugsfordeling: Registrer forbruk på lesing, skriving, beregning og lagring i sanntid per bruker, per database og per klient, noe som gjør det enkelt å etablere et flerbruker-baseringsystem.

## Store mengder beholdere og kinesisk tekstsegmentering

- Lagring av beholdere i hundredmillionsklassen: Hash, Set, ZSet, List, Stream og Bitmap i Valkey (Redis) deles opp i versjonerte undernøkler og lagres i TiKV. Sletting av store beholdere utføres ved versjonsskifte i kombinasjon med asynkron rydding i bakgrunnen. Blokkerende køer vekkes ved hjelp av endringsstrømmer og mellomkjernemeldinger.
- Kinesisk tekstsegmentering og fulltektsøk: Fulltektsøk i SQL og søk i Valkey deler [mcut](https://crates.io/crates/mcut) for kinesisk tekstsegmentering og [lexf](https://crates.io/crates/lexf) for lemmatisering for å bygge omvendte indekser.

## Modulstruktur

| Katalog | Ansvar |
| --- | --- |
| `core/` | Protokolloavhengige typer, aritmetisk kodning, tupelsekvensering og vektorisert utregning av uttrykk |
| `codec/` | Binær kodning og verktøy for kodegenerering |
| `kv/` | TiKV gRPC-transportlag, strømstyring, Keyspace-håndtak og transaksjonskoordinering |
| `engine/` | Katalogmetadata, AutoID, indekser, transaksjonslagring, online DDL, partisjonering og fulltektsøk |
| `pg/` | PostgreSQL-linjeprotokoll, nettverkstilgang, SPI, logisk replikering og serverdel |
| `sql/` | SQL-parsing, optimerer, generering av eksekveringsplaner, systemvisninger, prosedyrespråk og triggere |
| `plugin/` | Innbygde utvidelsesmoduler og tilpasning for PG C ABI-kompatibilitet |
| `app/` | Innebygd kjøretid, tjenestedemoner og kommandolinjeverktøy |
| `tests/` | Kjernebaserte kompatibilitetstester og end-to-end-valideringsfall |

## Rask oppstart av containere

Klon den uavhengige [AnyDB deploy-repo for containere](https://github.com/anydb-run/docker) for å med ett klikk teste et demokluster eller et lokalt utviklingsmiljø med innebygd konsoll:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimalkluster (data blir varig montert i ./data/pd og ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Eller start et lokalt ett-klikk-utviklingsmiljø med passordfritt pgAdmin-konsoll
cd dev && ./up.js
```

Ved kinesiske nettverk kan du i stedet bruke AtomGit-adressen `https://atomgit.com/anydb/docker.git`; for mer informasjon om konfigurasjon og parametre, se [docker](https://atomgit.com/anydb/docker).

## Bygging og kjøring

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfigurasjonsfilen bruker [NestedText](https://nestedtext.org/)-formatet (parses med [serde_nt](https://crates.io/crates/serde_nt)):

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

- `keyspace`: Navnet på Keyspace i API v2.
- `auto_create_keyspace`: Om Keyspace automatisk skal opprettes via PD når den mangler.
- `worker_core_cnt`: Antall arbeidskjerner. I tillegg tildeles automatisk én infrastrukturkjern til CDC og GC.
- `plain_listen`: Adresse for lytting til ubeskyttet (klar tekst) tjeneste.
- `admin_listen`: Adresse for lytting til administrasjonsgrensesnittet og overvåkingsmålinger.
- `default_tenant_timeout`: Standard timeout-mal for nye brukere (millisekunder; `0` betyr ingen begrensning).
- `tls_mode`: Transport sikkerhetsmodus. Støtter `disabled`, `allow` og `require`.
- `tikv.pd_endpoint_li`: Liste over PD-nodeadresser skilt med komma.

Resultater fra ytelsesbelastningstester og sammenligninger finnes i [bench](https://atomgit.com/anydb/bench).
