<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/no/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/no/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/no/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/no/mobile.24.svg" width="100%" alt="Klikk for å prøve AnyDB – en distribuert database med flere protokoller" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB er en distribuert flerprotokolldatabase skrevet helt i Rust. Den er basert på [TiKV](https://github.com/tikv/tikv) nøkkel

Den samler flere protokoller på et felles grunnlag for distribuert lagring, multileiehold og bruksmåling, uten at ulike motorer krever separate klynger. Den støtter jevn horisontal skalering opp til titalls millioner instanser og kan håndtere flere millioners inaktive tilkoblinger.

Foruten å operere som en selvstendig hoveddatabase, kan AnyDB også kobles direkte som en replikk av en eksisterende PostgreSQL (PG) eller Valkey (Redis) hoveddatabase, for geografisk fordelt sikkerhetskopiering, avlasting av skrivebeskyttet analyse og inkrementell migrering. Tilsvarende funksjonalitet for MariaDB og Oracle finnes fortsatt på veikartet.

## Protokollstøtte

PostgreSQL og Valkey er standard aktivert på tjenersiden og kan tilpasses ved behov med Cargo-funksjonsflagg. MariaDB og Oracle inngår ikke i standardfunksjonssettet og må aktiveres eksplisitt. Hver protokoll lytter på en egen port og bruker konfigurerbare prefikser til å isolere sin egen nøkkelrom, slik at én TiKV-klynge kan hoste flere AnyDB-instanser uten å forstyrre hverandre.

| Protokoll | Standardport | Funksjonsflagg | Standardtilstand | Kompatibilitet og replikasjonsomfang |
| --- | --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | Aktivert | PostgreSQL 19-protokoll og toveis logisk replikering basert på `pgoutput` |
| Valkey (Redis) | `6379` | `valkey` | Aktivert | Valkey 9.2-protokoll (standard RESP2, oppgraderes til RESP3 via `HELLO 3`), Lua 5.1/funksjoner (standard RESP2, RESP3 aktiveres via `setresp(3)`) og `PSYNC2`/AOF-replikering |
| MariaDB (MySQL) | `3306` | `mariadb` | Deaktivert, veikart | MariaDB 13.2-protokoll og toveis Binlog-replikering |
| Oracle (IvorySQL) | `1521` | `oracle` | Deaktivert, veikart | Semantikk basert på [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS-protokoll og logisk endringsstrøm |

Ende-til-ende regresjonstester som dekker kompatibilitet med kjernearbeidsflyter i open source-applikasjoner og administrasjonsverktøyer, se [compat](https://atomgit.com/anydb/compat) for detaljer.

## Replikker og geografisk fordelt sikkerhetskopiering

Ved å innta de enkelte protokollenes native replikasjonsstrømmer, kan AnyDB synkronisere data som en replikk uten å endre den eksisterende hoveddatabasen eller applikasjonskoden:

- Geografisk fordelt katastrofegjenopprettelse: Abonnere på endringer fra oppstrøms-hoveddatabasen i et annet datacenter, og konsentrere dem permanent i samme TiKV-klynge.
- Avlasting av skrivebeskyttede og rapportlast: Behandle skrivebeskyttede forretningsforespørsler, statistikk-eksport og henting av sikkerhetskopier for å redusere belastningen på kilde-hoveddatabasen.
- Toveis løyfeforebyggelse og gradvis overgang: Bruke transaksjonskildeforklaringer for å hindre replikasjonsløyfer, og støtte dobbeltskrivingssammenligning og overgangsøvelser under migrering.

## Flerbrukerisolering og styring

- Organisasjons- og databaseisolasjon: Støtter `u64`-organisasjonsidentifikatorer og `u64`-databaseidentifikatorer. Inaktive organisasjoner bruker bare ca. 1 KB metadata og tildeler ingen dedikerte tråder eller tomme Region-objekter.
- Tilkoblingsfordeling og tilstandsdehydrering: Kjernebinding og låsfri nettverkskrets ved hjelp av [hio](https://crates.io/crates/hio). Tilstandsdata for inaktive tilkoblinger kan dehydreres og settes i ventestilling for å holde minnegrunnlinjen under kontroll.
- Fire-trinns tidsavkjynningsstyring: Det minste ikke-null-verdien på organisasjons-, database-, bruker- og øktningsnivå benyttes som tidsavkjynningsgrense og gir en felles binding for sakte spørringer og lange transaksjoner.
- Bruksmåling og kostnadsfordeling: Måler lese-, skrive-, beregnings- og lagringsbruk i sanntid per organisasjon, database og bruker, noe som gjør det mulig å bygge et faktura- og kostnadsfordelingsystem for flere organisasjoner.

## Ekstrastore containere og kinesisk tekstdeling

- Lagring av containere i milliardskala: Hash-, Set-, ZSet-, List-, Stream- og Bitmap-containere i Valkey (Redis) deles opp i versjonerte undernøkler og lagres i TiKV. Store containeres slettes ved versjonsskifte kombinert med asynkron bakgrunnsrydding, mens vekking av blokkerende køer drives av endringsstrøm og mellomkjernemeldinger.
- Kinesisk tekstdeling og fulltekstssøk: SQL-fulltekstssøk og Valkey Search bruker begge [mcut](https://crates.io/crates/mcut) for kinesisk tekstdeling, og [lexf](https://crates.io/crates/lexf) for lemmatisering ved oppbygging av inverterede indekser.

## Veikart: MariaDB og Oracle

Brukerleveransen i denne fasen omfatter PostgreSQL, Valkey og felles grunnleggende komponenter. Protokoller, dialekter, systemvisninger, replikering og kompatibilitetssuiter for MariaDB og Oracle er fortsatt i kodebasen og regresjonstestportene, men inngår ikke i standardutgaven:

- Standard-Cargo-funksjoner i `app/srv` og `app/embed` inneholder kun `pg`, `valkey`, `builtin_all` og `pg_abi`; bygging av MariaDB eller Oracle krever eksplisitt aktivering av `mariadb`- eller `oracle`-funksjonen.
- Container- og lokalutviklingskonfigurasjoner har standardverdiene `mariadb.enabled` og `oracle.enabled` satt til `false`; dedikerte integrasjonskonfigurasjoner kan aktivere dem på nytt.
- Relevante oppgavekort ligger i `issue/next/`-mappen, gruppert etter kategorier som kompatibilitetssuiter, administrasjon, replikering, økosystemapplikasjoner og ytelse. Hovedlinjen har foreløpig ikke tildelt parallelle utviklingskanaler for dem.
- `./test.sh` og `./sh/clippy.sh` bruker fortsatt `--all-features`, så eksisterende tester for begge motorene fungerer som regresjonstestport, ikke som det øyeblikkelige akseptkriterium.

For å aktivere dem på nytt, må først P0/P1-oppfyllingen for PostgreSQL, Valkey og felles grunnleggende komponenter gjennomføres, minst én reproduserbar verifiseringssti med reelle applikasjoner leveres, og det bekreftes at de ikke gjenopptar delte utførings- eller protokollbaner.

## Modulstruktur

| Katalog | Ansvar |
| --- | --- |
| `core/` | Protokolluavhengige typer, rammekoding/avkoding, aritmetisk koding, tuple-serialisering, fulltekstgrunnstruktur og vektorisert uttrykkevaluering |
| `net/` | Felles nettprimitiver og lytteroppstilling mellom protokoller |
| `kv/` | TiKV gRPC-transportsjikt, coprocessor, trafikkstyring, Keyspace-håndtak og transaksjonskoordinering |
| `engine/` | Katalogmetadata, AutoID, indekser, transaksjonslagring, online DDL, partisjonering, fulltekstssøk, organisasjonskatalog, bruksmåling og endringssporing |
| `sql/` | SQL-dialekter, mellomrepresentasjon, planoptimalisering, eksekutor, virtuell maskin og triggere |
| `db/pg/` | PostgreSQL-protokoll, parsing, binding, nettverkstilgang, motor, systemvisninger og logisk replikering |
| `db/valkey/` | Valkey-protokoll, lagring, server, replikering, køer, Lua, JSON og søk |
| `db/mariadb/`、`db/oracle/` | MariaDB- og Oracle-protokoller samt implementasjoner i veikartet |
| `plugin/` | Innebygde utvidelsesmoduler og PG C ABI-kompatible adaptere |
| `app/` | Innleiret kjøretid, tjenestedemoner, administrasjonsgrensesnitt og kommandolinjeverktøy |
| `dev/` | Testmocks og hjelpekjøretider for utvikling |
| `tests/` | Kjernebaserte kompatibilitetsvurderinger og end-til-end-valideringstester |

## Kom raskt i gang med containere

Klon det uavhengige [AnyDB-containerdepotet](https://github.com/anydb-run/docker) for å starte en demonstrasjonskluster eller et lokalt utviklingsmiljø med innebygd kontrollpanel med ett kommando:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal kjernekluster (data lagres vedvarende i ./data/pd og ./data/tikv)
./up.js

# Eller start et lokalt utviklingsmiljø med ett kommando, som inkluderer pgAdmin 4 og phpMyAdmin-kontrollpaneler uten passord
./dev.js
```

For nettverk i Kina kan AtomGit-adressen `https://atomgit.com/anydb/docker.git` brukes i stedet. For mer informasjon om konfigurasjonsalternativer og parametere, se [docker](https://atomgit.com/anydb/docker).

## Bygging og kjøring

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Kjør tester

Kjør `./test.sh` i rotmappen for depotet for å aktivere alle funksjoner, utføre vanlige tester og oppsummere feil. Under utvikling kan du bruke `-p` til å velge pakker og `--test` til å velge testgrupper for å unngå å kompilere unødvendige tester. Du kan også legge til en testcasesnutt på slutten.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkey-testene for tillatelser, kommandoer, nettverk, pipeline og lagring ligger henholdsvis under `access`, `command`, `network`, `pipeline` og `storage`. Legg nye tester i riktig katalog og registrer modulen i `main.rs`. Tester som krever en separat global allokerer, må kompileres separat.

Administrasjonsgrensesnittet har et eget arbeidsområde. Kjør `./app/admin/test.sh` for å kontrollere lokale tillatelser samt lesing og skriving av forbruksdata. Legg til `--all` for å verifisere faktisk databaseåpning, beregningsgrupper og måleprosesser samtidig. Da må `anydbd` bygges først.

### Konfigurasjon

Konfigurasjonsfilen bruker [NestedText](https://nestedtext.org/)-formatet og parsers med [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`: API v2-nøkkelromsprefikset som deles av alle motorene.
- `node_id`: Globalt unik identifikator for beregningsnoden.
- `auto_create_keyspace`: Om nøkkelrommet skal opprettes automatisk av PD hvis det ikke finnes.
- `worker_core_cnt`: Antall arbeidskjerner. Systemet tildeler automatisk én ekstra infrastrukturkjerne til CDC og GC.
- `admin_listen`: Lytteadresse for administrasjonsgrensesnittet og overvåkingsmålinger.
- `default_org_timeout`: Standard timeout-mal for nye organisasjoner, oppgitt i millisekunder (`0` betyr ubegrenset).
- `tls_mode`: Sikkerhetsmodus for overføring; støtter `disabled`, `allow` og `require`. De to sistnevnte krever at både `tls_cert` og `tls_key` konfigureres.
- `pg`, `mariadb`, `oracle`, `valkey`: Uavhengige konfigurasjonsseksjoner for hver motor. `enabled` styrer om lyttingen er aktivert, mens `plain_listen` konfigurerer adressen for ukryptert lytting.
- `valkey.inline_value_max_byte`: Øvre grense for verdier som lagres inline. Verdier som overstiger denne grensen, flyttes til en segmentert lagringssti.
- `tikv.pd_endpoint_li`: Kommaadskilt liste over PD-nodeadresser.

## Forhåndsutgitte utgaver og plattformoverskridende bygging

Ved hver push av en `pg-v*`-merke bygger arbeidsflyten parallelt utgivelsespakker for seks mål – Linux, macOS og Windows (MSVC) – i Linux-containere (`anydb.pg-<os>-<arch>.tar.zst` og `SHA256SUMS.txt`) og publiserer dem på GitHub Releases.

Lokal forhåndsbygging, validering og énklips-publisering:

```bash
# Lokal Docker-krysskompilering og validering av alle mål (standard bruker ci/env/local.env som bildekilde)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Forhåndsvis eller kjør énklips-publisering (oppdater VERSION, committ, merk og push til GitHub via SSH)
./dist.js --dry-run
./dist.js
```

Miljøvariabler på flere nivåer (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), planlagde bildeoppdateringer og arbeidsflytskript – se [Plattformoverskridende publisering og kontinuerlig integrasjon](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

For resultater fra ytelsesbelastningstester og sammenligninger, se [bench](https://atomgit.com/anydb/bench).
