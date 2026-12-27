<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/no/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/no/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/no/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/no/mobile.24.svg" width="100%" alt="Klikk for å prøve AnyDB, en distribuert database med flere protokoller" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB er en database med flere protokoller, skrevet utelukkende i Rust, og bygger på et enhetlig grensesnitt for nøkkel-verdi-lagring, en delt låsfri kjøreplattform på én kjerne og en lokal lagringsmotor med høy tetthet.

Den integrerer flere protokoller i én enhetlig lagringsmotor, med støtte for flere leietakere og forbruksmåling, slik at man slipper å vedlikeholde separate instanser for ulike motorer. Den støtter jevn skalerbarhet og suspenderer millioner av inaktive forbindelser.

Foruten å operere som en selvstendig hoveddatabase, kan AnyDB også kobles direkte som en replikk av en eksisterende PostgreSQL (PG) eller Valkey (Redis) hoveddatabase, for geografisk fordelt sikkerhetskopiering, avlasting av skrivebeskyttet analyse og inkrementell migrering. Tilsvarende funksjonalitet for MariaDB og Oracle finnes fortsatt på veikartet.

## Protokollstøtte

PostgreSQL og Valkey er aktivert som standard på serveren, men kan tilpasses etter behov med Cargo-funksjonsflagg. MariaDB og Oracle inngår ikke i standardfunksjonssettet og må aktiveres eksplisitt. Hver protokoll lytter på en egen port og isolerer sitt eget dataområde gjennom et nøkkelromprefiks, slik at én og samme instans kan huse flere arbeidsområder uten at de forstyrrer hverandre.

- PostgreSQL (`pg`, aktivert som standard, standardport `5432`): PostgreSQL 19-protokollen og toveis logisk replikering basert på `pgoutput`.
- Valkey (`valkey`, aktivert som standard, standardport `6379`): Valkey 9.2-protokollen (som standard RESP2, oppgraderes til RESP3 med `HELLO 3`), Lua 5.1/funksjoner (som standard RESP2, aktiverer RESP3 med `setresp(3)`) samt `PSYNC2`/AOF-replikering.
- MariaDB (`mariadb`, deaktivert som standard, på veien, standardport `3306`): MariaDB 13.2-protokollen og toveis Binlog-replikering.
- Oracle (`oracle`, deaktivert som standard, på veien, standardport `1521`): Semantikk basert på [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS-protokollen og logiske endringsstrømmer.

Ende-til-ende regresjonstester som dekker kompatibilitet med kjernearbeidsflyter i open source-applikasjoner og administrasjonsverktøyer, se [compat](https://atomgit.com/anydb/compat) for detaljer.

## Replikker og geografisk fordelt sikkerhetskopiering

Ved å innta de enkelte protokollenes native replikasjonsstrømmer, kan AnyDB synkronisere data som en replikk uten å endre den eksisterende hoveddatabasen eller applikasjonskoden:

- Fjernlokalisert katastrofegjenoppretting og sikkerhetskopiering: Abonner på endringer fra en oppstrøms hoveddatabase på tvers av datasentre, og lagre dem permanent i det enhetlige nøkkel-verdi-lagringssystemet.
- Avlasting av skrivebeskyttede og rapportlast: Behandle skrivebeskyttede forretningsforespørsler, statistikk-eksport og henting av sikkerhetskopier for å redusere belastningen på kilde-hoveddatabasen.
- Toveis løyfeforebyggelse og gradvis overgang: Bruke transaksjonskildeforklaringer for å hindre replikasjonsløyfer, og støtte dobbeltskrivingssammenligning og overgangsøvelser under migrering.

## Flerbrukerisolering og styring

- Organisasjons- og databaseisolering: Støtter `u64`-organisasjonsidentifikatorer og `u64`-databaseidentifikatorer. Inaktive organisasjoner bruker bare rundt 1 KB metadata og får ikke tildelt egne tråder eller tomme områder.
- Tilkoblingsfordeling og tilstandsdehydrering: Kjernebinding og låsfri nettverkskrets ved hjelp av [hio](https://crates.io/crates/hio). Tilstandsdata for inaktive tilkoblinger kan dehydreres og settes i ventestilling for å holde minnegrunnlinjen under kontroll.
- Fire-trinns tidsavkjynningsstyring: Det minste ikke-null-verdien på organisasjons-, database-, bruker- og øktningsnivå benyttes som tidsavkjynningsgrense og gir en felles binding for sakte spørringer og lange transaksjoner.
- Bruksmåling og kostnadsfordeling: Måler lese-, skrive-, beregnings- og lagringsbruk i sanntid per organisasjon, database og bruker, noe som gjør det mulig å bygge et faktura- og kostnadsfordelingsystem for flere organisasjoner.

## Ekstrastore containere og kinesisk tekstdeling

- Lagring av hundrevis av millioner containere: Containere som Hash, Set, ZSet, List, Stream og Bitmap i Valkey (Redis) deles opp i versjonerte undernøkler og lagres i nøkkel-verdi-lagringssystemet. Store containere slettes ved hjelp av versjonsskift kombinert med asynkron bakgrunnsrydding, mens oppvåkning av blokkerende køer styres av endringsstrømmer og meldinger mellom kjerner.
- Kinesisk tekstdeling og fulltekstssøk: SQL-fulltekstssøk og Valkey Search bruker begge [mcut](https://crates.io/crates/mcut) for kinesisk tekstdeling, og [lexf](https://crates.io/crates/lexf) for lemmatisering ved oppbygging av inverterede indekser.

## Veikart: MariaDB og Oracle

Brukerleveransen i denne fasen omfatter PostgreSQL, Valkey og felles grunnleggende komponenter. Protokoller, dialekter, systemvisninger, replikering og kompatibilitetssuiter for MariaDB og Oracle er fortsatt i kodebasen og regresjonstestportene, men inngår ikke i standardutgaven:

- Standard-Cargo-funksjoner i `app/srv` og `app/embed` inneholder kun `pg`, `valkey`, `builtin_all` og `pg_abi`; bygging av MariaDB eller Oracle krever eksplisitt aktivering av `mariadb`- eller `oracle`-funksjonen.
- Container- og lokalutviklingskonfigurasjoner har standardverdiene `mariadb.enabled` og `oracle.enabled` satt til `false`; dedikerte integrasjonskonfigurasjoner kan aktivere dem på nytt.
- Relevante oppgavekort ligger i `issue/next/`-mappen, gruppert etter kategorier som kompatibilitetssuiter, administrasjon, replikering, økosystemapplikasjoner og ytelse. Hovedlinjen har foreløpig ikke tildelt parallelle utviklingskanaler for dem.
- `./test.sh` og `./sh/clippy.sh` bruker fortsatt `--all-features`, så eksisterende tester for begge motorene fungerer som regresjonstestport, ikke som det øyeblikkelige akseptkriterium.

For å aktivere dem på nytt, må først P0/P1-oppfyllingen for PostgreSQL, Valkey og felles grunnleggende komponenter gjennomføres, minst én reproduserbar verifiseringssti med reelle applikasjoner leveres, og det bekreftes at de ikke gjenopptar delte utførings- eller protokollbaner.

## Modulstruktur

- `core/`: Protokolluavhengige grunntyper, aritmetisk kodning, tupelsekvensering, grunnleggende strukturer for fulltekst og vektorisert evaluering av uttrykk.
- `net/`: Felles nettverksprimitiver og konfigurasjon av lyttere på tvers av protokoller.
- `kv/`: Enhetlig lagringsgrensesnitt (`spi`), kompakt format, lokal LSM-motor, MVCC-transaksjoner, sharding-ruting, RPC og asynkron komprimering.
- `engine/`: Katalogmetadata, AutoID, indekser, transaksjonslagring, online DDL, partisjonering, fulltekstsøk, organisasjonskatalog, forbruksmåling og endringsfangst.
- `sql/`: SQL-dialekter, mellomrepresentasjon, planoptimalisering, eksekutor, virtuell maskin og triggere.
- `db/pg/`: PostgreSQL-protokollen, parsing, binding, nettverkstilgang, motor, systemvisninger og logisk replikering.
- `db/valkey/`: Valkey-protokollen, lagring, server, replikering, køer, Lua, JSON og søk.
- `db/mariadb/`, `db/oracle/`: MariaDB- og Oracle-protokollene og implementasjonene som er planlagt.
- `plugin/`: Innebygde utvidelsesmoduler og adaptere som er kompatible med PG C ABI.
- `app/`: Innbygd kjøreplattform, tjenestedemoner, administrasjonsgrensesnitt og kommandolinjeverktøy.
- `dev/`: Testdummies og hjelpekjøringer for utvikling.
- `tests/`: Tester for vurdering av kjernekompatibilitet og end-til-end-validering.

## Kom raskt i gang med containere

Klon det uavhengige [AnyDB-containerdepotet for distribusjon](https://github.com/anydb-run/docker) for å starte med ett kommando et lokalt enkeltknutemiljø eller et utviklingsmiljø med innebygd kontrollpanel:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimalt enkeltknuteservice (data med permanent montering i ./data/anydb)
./up.js

# Eller start et lokalt utviklingsmiljø med ett kommando, som inkluderer passordfrie pgAdmin 4, phpMyAdmin og DbGate-konsoller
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
```

- `keyspace_prefix`: Nøkkelromprefikset som deles av alle motorene.
- `node_id`: Et globalt unikt nodenummer.
- `auto_create_keyspace`: Om nøkkelrommet skal opprettes automatisk hvis det ikke finnes.
- `worker_core_cnt`: Antall arbeidskjerner. Systemet tildeler automatisk én ekstra infrastrukturkjerne til CDC og GC.
- `admin_listen`: Lytteadresse for administrasjonsgrensesnittet og overvåkingsmålinger.
- `default_org_timeout`: Standard timeout-mal for nye organisasjoner, oppgitt i millisekunder (`0` betyr ubegrenset).
- `tls_mode`: Sikkerhetsmodus for overføring; støtter `disabled`, `allow` og `require`. De to sistnevnte krever at både `tls_cert` og `tls_key` konfigureres.
- `pg`, `mariadb`, `oracle`, `valkey`: Uavhengige konfigurasjonsseksjoner for hver motor. `enabled` styrer om lyttingen er aktivert, mens `plain_listen` konfigurerer adressen for ukryptert lytting.
- `valkey.inline_value_max_byte`: Øvre grense for verdier som lagres inline. Verdier som overstiger denne grensen, flyttes til en segmentert lagringssti.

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
