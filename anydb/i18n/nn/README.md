<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/nn/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/nn/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/nn/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/nn/mobile.24.svg" width="100%" alt="Klikk for å prøve AnyDB, ei fleirprotokolldistribuert database" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB er ein distribuert flerprotokolldatabase heilt skrive i Rust. Han bygger på [TiKV](https://github.com/tikv/tikv) nøkkel

Han integrerer fleire protokollar i ei samla distribuert lagring, fleirleiar- og bruksmåling som felles grunnlag, utan behov for å vedlikehalde eigne cluster for kvar engine. Han støtter smidig horisontal skalering, kan skalast opp til tiarvis millionar og bære fleire millionar inaktive tilknytingar.

Ikkje berre som ein sjølvstendig hovudatabase, men òg direkte som replikk av eit eksisterande PostgreSQL (PG) eller Valkey (Redis) hovudatabase, kan AnyDB brukast for avstanden backup, avlasting av berre-les analyse og inkrementell migrering. Tilsvarande funksjonalitet for MariaDB og Oracle er framleis på vegkartet.

## Protokollstøtte

PostgreSQL og Valkey er standardaktiverde på tenaren og kan klippast til via Cargo-funksjonsflagg etter behov. MariaDB og Oracle høyrer ikkje til standardfunksjonssettet og må aktiverast eksplisitt. Kvar protokoll lyttar på ein eigen port og isolerer sitt eige nøkkelrom via konfigurerbare prefiks, slik at eitt TiKV-cluster kan huse fleire AnyDB-instansar utan at dei støyrr kvarandre.

| Protokoll | Standardport | Funksjonsflagg | Standardtilstand | Kompatibilitet og replikasjonsomfang |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Aktivert | PostgreSQL 19-protokoll og tovegd logisk replikasjon basert på `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Aktivert | Valkey 9.2-protokoll (standard RESP2, oppgraderast til RESP3 via `HELLO 3`), Lua 5.1/funksjonar (standard RESP2, RESP3 aktiverast via `setresp(3)`) og `PSYNC2`/AOF-replikasjon |
| MariaDB(MySQL) | `3306` | `mariadb` | Deaktivera, vegkart | MariaDB 13.2-protokoll og tovegd Binlog-replikasjon |
| Oracle(IvorySQL) | `1521` | `oracle` | Deaktivera, vegkart | Semantikk, TNS-protokoll og logisk endringsstrøm basert på [IvorySQL](https://github.com/IvorySQL/IvorySQL) |

End-to-end regresjonstesting for kompatibilitet med kjernearbeidsstraumane i open source-applikasjonar og administrasjonsverktøy; detaljar i [compat](https://atomgit.com/anydb/compat).

## Replikkar og avstanden backup

Ved å innta dei originale replikasjonsstraumane frå kvar protokoll kan AnyDB synkronisere data som replikk utan endringar av det eksisterande hovudatabase eller applikasjonskode:

- Avstanden disaster-recovery backup: Abonner på endringar i oppstrøms-hovudatabasear på tvers av datacenter, og persistera desse samla i same TiKV-cluster.
- Avlasting av berre-les og rapportlast: Handler berre-les-forretningsforespurningar, statistikk-eksport og henting av backup for å lette lasta på kjeldatahovudatabase.
- Tovegd loop-forebyggjing og gradvis kutt over: Bruk transaksjonskildemerk til å forebygge replikasjonsluper; støtter dobbelskrivingssamanlikning og kutt-øvingar under migrering.

## Fleirtenantskap og styring

- Isolasjon av organisasjonar og databasear: Støtte for `u64`-organisasjonsidentifikatorar og `u64`-databaseidentifikatorar. Inaktive organisasjonar forbrukar berre ca. 1 KB metadata og får ikkje tildelt eigne trådar eller tomme Region.
- Tilknytingsdiskret og tilstandshydrering: Via [hio](https://crates.io/crates/hio) oppnår ein kjernebundenheit og låsfrie nettverks-hendingsslarpar. Tilstanden for inaktive tilknytingar kan hydreres og suspenderes for å halde minnebasen innan fornuftige rammar.
- Fjortilskaus tidsfristedadministrasjon: Den minste ikkje-nulle-verdien på organisasjon-, database-, brukar- og økt-nivå blir tatt som tidsfristed-oversgrens, og legg ein samla begrensing på sakte spørringar og lange transaksjonar.
- Bruksmåling og kostnadsfordeling: Realtime-statistikk for les-/skrive, utrekning og lagring per organisasjon, database og brukar, som gjer det enklare å byggje fleirorganisasjons faktureringssystem.

## Ultra-store containarar og kinesisk orddeling

- Containerlagring på hundratals millionar: Hash-, Set-, ZSet-, List-, Stream- og Bitmap-containarar i Valkey (Redis) blir splitte i versjonerte undernøklar og lagre i TiKV. Store containarar slettast ved versjonsbytte i kombinasjon med asynkron bakgrunnstanning, medan vekking av blokkerande køar drivast av endringsstrømar og mellomkjernevarslar.
- Kinesisk orddeling og fulltekstssøk: SQL fulltekstssøk og Valkey Search bruker begge [mcut](https://crates.io/crates/mcut) for kinesisk orddeling og [lexf](https://crates.io/crates/lexf) for ordbogsnormering ved oppbygging av omvendte indeksar.

## Vegkart: MariaDB og Oracle

Brukarrettet leverbreidde i denne fasen omfatter PostgreSQL, Valkey og delte grunnleggjande komponentar. Protokollar, dialektar, systemvisingar, replikasjon og kompatibilitetssut for MariaDB og Oracle er framleis haldne i kodbasen og regresjonstesting-porten, men vil ikkje vere med i standardutgaven:

- Standard Cargo-funksjonane for `app/srv` og `app/embed` inneheld berre `pg`, `valkey`, `builtin_all` og `pg_abi`; for å byggje MariaDB eller Oracle må ein eksplisitt aktivere `mariadb` eller `oracle`-funksjonen.
- Container- og lokal utviklingskonfigurasjon set standard `mariadb.enabled` og `oracle.enabled` til `false`; spesialiserte integrasjonskonfigurasjonar kan aktivere dei på nytt.
- Tilhørande oppgåvekort finst i `issue/next/`-katalogen, grupperte etter kompatibilitetssut, administrasjon, replikasjon, ekosystem-applikasjonar og ytelse. Det gjeldande hovudsporet har enno ikkje tildelt parallelle utviklingskanalar for desse.
- `./test.sh` og `./sh/clippy.sh` brukar framleis `--all-features`, slik at eksisterande testar for begge motorane framleis fungerer som regresjonstesting-port, ikkje som gjeldande godkjenningsmål.

For å aktivere dei på nytt, må ein fyrst fullføre P0/P1-oppbygginga for PostgreSQL, Valkey og delte grunnleggjande komponentar, levere minst éin reproduserbar godkjenningssti for ein verkeleg applikasjon, og stadse at dei ikkje igjen opnar delte eksekutorar eller protokollstikk.

## Modulstruktur

| Katalog | Ansvar |
| --- | --- |
| `core/` | Protokolluavhengige typar, ramme-kode/dekode, aritmetisk koding, tupel-serialisering, fulltekstgrunnstrukturar og vektorisert uttrykksutrekning |
| `net/` | Delte nettverksprimitivar og lyttarutrusting over protokollane |
| `kv/` | TiKV gRPC-transportlager, coprocessor, trafikkontroll, Keyspace-håndtak og transaksjonskoordinering |
| `engine/` | Katalogmetadata, AutoID, indeksar, transaksjonslagring, online DDL, partisjonering, fulltekstssøk, organisasjonskatalog, bruksmåling og endringsfangst |
| `sql/` | SQL-dialektar, mellomrepresentasjon, planoptimalisering, køyrar, virtuell maskin og triggerar |
| `db/pg/` | PostgreSQL-protokoll, parsing, binding, nettverkstilgang, motor, systemvisingar og logisk replikering |
| `db/valkey/` | Valkey-protokoll, lagring, tenar, replikering, køar, Lua, JSON og søk |
| `db/mariadb/`, `db/oracle/` | MariaDB- og Oracle-protokollar og -implementasjonar i veikartet |
| `plugin/` | Innbygde utvidingsmodular og adaptere kompatible med PG C ABI |
| `app/` | Innbygd køyretid, tenestedemonar, administrasjonsgrensesnitt og kommandolinjeverktøy |
| `dev/` | Testdummar og køyretid for utviklingsstøtte |
| `tests/` | Kompatibilitetsvurderingar for kjernen og ende-til-ende-verifiseringstestar |

## Kom i gang raskt med containerar

Klon det sjølvstendige [AnyDB-containerdepotet](https://github.com/anydb-run/docker) for å starte ein demonstrasjonsklynge eller eit lokalt utviklingsmiljø med innbygd kontrollpanel med eitt kommando:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minste kjerneklynge (data blir lagra permanent i ./data/pd og ./data/tikv)
./up.js

# Eller start eit lokalt utviklingsmiljø med eitt kommando, som omfattar pgAdmin 4- og phpMyAdmin-kontrollpanel utan passord
./dev.js
```

For nettverk i Fastlands-Kina kan AtomGit-adressa `https://atomgit.com/anydb/docker.git` brukast i staden. For meir informasjon om konfigurasjonsalternativ og parametrar, sjå [docker](https://atomgit.com/anydb/docker).

## Bygging og køring

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Kjør testar

Kjør `./test.sh` i rotkatalogen for depotet for å aktivere alle funksjonar, køyre standardtestar og samanfatta feila. Under utvikling kan du bruke `-p` til å velje pakkar og `--test` til å velje testgrupper, slik at testar som ikkje har noko med kompileringa å gjere, blir skipa over. På slutten kan du leggje til ein del av testnamnet.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Testane for Valkey-tilgang, kommandoar, nettverk, pipeline og lagring ligg i høvesvis `access`, `command`, `network`, `pipeline` og `storage`. Legg nye testar i den rette katalogen og registrer modulen i `main.rs`. Testar som treng ein eigen global minneallokator, skal kompilerast separat.

Administrasjonsgrensesnittet har eit eige arbeidsområde. Kjør `./app/admin/test.sh` for å sjekke lokale rettar og lese-/skrivebruk. Legg til `--all` for å validere opning av verkelege databasar, berekningsgrupper og måleprosessar samstundes; først må `anydbd` byggjast.

### Konfigurasjon

Konfigurasjonsfila er i [NestedText](https://nestedtext.org/)-format og blir tolka av [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`: API v2-nøkkeltromsprefikset som alle motorar deler.
- `node_id`: Eit globalt unikt nummer for berekningsnoden.
- `auto_create_keyspace`: Om PD skal opprette nøkkeltrommet automatisk dersom det ikkje finst.
- `worker_core_cnt`: Talet på arbeidskjernar. Systemet reserverer automatisk éi ekstra infrastrukturkjerne til CDC og GC.
- `admin_listen`: Lytteadressa for administrasjonsgrensesnittet og overvakingsdata.
- `default_org_timeout`: Standardtimeout-malen for nyoppretta organisasjonar, oppgjeven i millisekund (`0` tyder ubegrensa).
- `tls_mode`: Tryggleiksmodus for overføring; støttar `disabled`, `allow` og `require`. Dei to siste krev at både `tls_cert` og `tls_key` blir konfigurerte.
- `pg`, `mariadb`, `oracle`, `valkey`: kvar motor har sin eigen konfigurasjonsseksjon; `enabled` styrer om lyttinga er aktivert, og `plain_listen` konfigurerer adressa for ukryptert lytting.
- `valkey.inline_value_max_byte`: Øvre grense for verdar som blir lagra inline; over denne grensa blir dei flytta til ein blokkbasert sti.
- `tikv.pd_endpoint_li`: Ei kommaseparert liste over adressar til PD-nodar.

## Førehandskompilert publisering og plattformoverskridande bygging

Kvar gong ein `pg-v*`-merking blir pusha, byggjer arbeidsflyten samstundes utgjevingspakkar for seks mål – Linux, macOS og Windows (MSVC) – i ein Linux-kontainer (`anydb.pg-<os>-<arch>.tar.zst` og `SHA256SUMS.txt`) og publiserer dei på GitHub Releases.

Lokal prøvbygging, validering og éinknapps publisering – prosess:

```bash
# Lokal krysskompilering med Docker og validering av alle mål (standard: bildekjelde frå ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Førehandsvis eller køyr éinknapps publisering (oppdater VERSION, send inn endringar, opprett ei merking og push til GitHub via SSH)
./dist.js --dry-run
./dist.js
```

For informasjon om miljøvariablar på ulike nivå (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), automatisk oppdatering av bilete og arbeidsflytskript, sjå [Plattformoverskridande publisering og kontinuerleg integrasjon](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

For resultat frå ytelsesbelastningstester og samanlikningar, sjå [bench](https://atomgit.com/anydb/bench).
