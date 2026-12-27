<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/da/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/da/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/da/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/da/mobile.24.svg" width="100%" alt="Klik for at prøve AnyDB multiprotokol distribueret database" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB er en multiprotokoldatabase skrevet fuldstændigt i Rust, baseret på en unificeret nøgle-værdi-lagergrænseflade, en delt låsfri enkeltkerne-runtime og en lokal højdensitets lageringsmotor.

Den integrerer flere protokoller på et unificeret lageringsmotor-, multi-tenant- og forbrugsafregningsgrundlag, så det ikke er nødvendigt at vedligeholde uafhængige instanser for hver motor. Den understøtter jævn skalering samt dehydrering og suspension af millioner af inaktive forbindelser.

Ud over at køre som en selvstændig primærdatabase kan AnyDB også monteres direkte som replika for en eksisterende PostgreSQL (PG)- eller Valkey (Redis)-primærdatabase til georedundant backup, read-only-analyse-aflæsning og inkrementel migrering. Tilsvarende evner for MariaDB og Oracle er stadig på roadmapet.

## Protokollunderstøttelse

PostgreSQL og Valkey er standardaktiveret på serveren og kan tilskæres efter behov via Cargo-funktionsflags. MariaDB og Oracle indgår ikke i standardfunktionssættet og skal aktiveres eksplicit. Hver protokol lytter på en uafhængig port og isolerer sin dataområde via nøgle-namespace-præfiks, så samme instans kan værtflere arbejdsrum uden gensidig interferens.

- PostgreSQL (`pg`, standardaktiveret, standardport `5432`): PostgreSQL 19-protokol samt tovejs logisk replikation baseret på `pgoutput`.
- Valkey (`valkey`, standardaktiveret, standardport `6379`): Valkey 9.2-protokol (standard RESP2, opgraderes til RESP3 via `HELLO 3`), Lua 5.1/funktioner (standard RESP2, RESP3 aktiveres via `setresp(3)`) samt `PSYNC2`/AOF-replikation.
- MariaDB (`mariadb`, standarddeaktiveret, vejkort, standardport `3306`): MariaDB 13.2-protokol samt tovejs Binlog-replikation.
- Oracle (`oracle`, standarddeaktiveret, vejkort, standardport `1521`): Semantik baseret på [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS-protokol samt logisk ændringsstrøm.

End-to-end-regressionstest, der dækker kompatibilitet med kernearbejdsgange i open source-applikationer og administrationsværktøjer; se [compat](https://atomgit.com/anydb/compat) for yderligere detaljer.

## Replikaer og georedundant backup

Ved at optage de oprindelige replikeringsstrømme fra hver protokol kan AnyDB synkronisere data som replika uden at ændre den eksisterende primærdatabase eller applikationskode:

- Udistancet DR-beskyttelse: Abonnement på ændringer i opstrøms primærdatabase over datacentre, der persisteres i det unificerede nøgle-værdi-lager.
- Aflæsning af read-only- og rapporteringsbelastninger: Håndter read-only-forretningsforespørgsler, eksport af statistikker og hentning af backups for at reducere belastningen på kildeprimærdatabasen.
- Forhindring af tovejsreplikationsløkker og gradvis overtagelse: Brug transaktionskildidentifikatorer til at forhindre replikeringsløkker, og understøt sammenligning af dobbeltskrivning samt overtagelsestræning under migrering.

## Multi-tenant og governance

- Organisations- og databaseisolation: Understøtter `u64`-organisationsidentifikatorer og `u64`-databaseidentifikatorer. Inaktive organisationer forbruger kun ca. 1 KB metadata og tildeler ingen dedikerede tråde eller tomme partitioner.
- Forbindelsesplanlægning og tilstandsdehydrering: Realiser binding pr. kerne og låsfri netværkshændelseløkke via [hio](https://crates.io/crates/hio). Tilstanden for inaktive forbindelser kan dehydreres og sættes på pause, så mindegrundlinjen holdes inden for et rimeligt niveau.
- Tidsgrænsestyring på fire niveauer: Brug den mindste ikke-nul-værdi blandt organisations-, database-, bruger- og sessionsniveauet som øvre tidsgrænse, og pålæg ensartede begrænsninger for langsomme forespørgsler og langvarige transaktioner.
- Forbrugsregistrering og omkostningsfordeling: Registrer forbrug af læsning, skrivning, beregning og lagerplads i realtid pr. organisation, database og bruger, så det er muligt at opbygge et faktureringssystem til flere organisationer.

## Beholdere i ekstrem skala og kinesisk ordsegmentering

- Containerlager på hundredemillionskala: Hash-, Set-, ZSet-, List-, Stream- og Bitmap-containere i Valkey (Redis) opdeles i versionsubkeys og gemmes i nøgle-værdi-lageret. Store containere slettes via versionskift kombineret med asynkron baggrundsrydning, mens blokéringskøers opvågning drives af ændringsstrømme og interkernedesignaler.
- Kinesisk ordsegmentering og fuldtekstsøgning: Både SQL-fuldtekstsøgning og Valkey Search bruger [mcut](https://crates.io/crates/mcut) til kinesisk ordsegmentering og [lexf](https://crates.io/crates/lexf) til leksikalsk normalisering for at opbygge et omvendt indeks.

## Roadmap: MariaDB og Oracle

Leveringsomfanget for brugerne i denne fase omfatter PostgreSQL, Valkey samt fælles grundkomponenter. Protokoller, dialekter, systemvisninger, replikation og kompatibilitetssæt for MariaDB og Oracle er stadig i kodebasen og regressionstestportene, men indgår ikke i standardudgivelsen:

- Standard-Cargo-funktionerne for `app/srv` og `app/embed` omfatter kun `pg`, `valkey`, `builtin_all` og `pg_abi`; til at bygge MariaDB eller Oracle skal funktionerne `mariadb` eller `oracle` aktiveres eksplicit.
- Beholder- og lokaludviklingskonfigurationer sætter som standard `mariadb.enabled` og `oracle.enabled` til `false`; dedikerede integrationskonfigurationer kan genaktivere dem.
- De relevante opgavekort findes i mappen `issue/next/` og er grupperet efter kategorier som kompatibilitetssæt, administration, replikation, økosystemapplikationer og ydeevne. Den aktuelle hovedlinje har endnu ikke afsat parallelle udviklingskanaler til dem.
- `./test.sh` og `./sh/clippy.sh` bruger fortsat `--all-features`, så de eksisterende tests for de to motorer fungerer stadig som regressionstestporte frem for aktuelle acceptkriterier.

Hvis de skal genaktiveres, skal P0/P1-opgaverne for PostgreSQL, Valkey og de fælles grundkomponenter først afsluttes, der skal fremlægges mindst én reproducerbar acceptvej fra en reel applikation, og det skal bekræftes, at de ikke igen optager fælles eksekutorer eller protokolstier.

## Modulstruktur

- `core/`: Protokoluhenselige grundtyper, aritmetisk kodning, tupleserialisering, fuldtekststruktur og vektoriseret udtryksevaluering.
- `net/`: Netværksprimitiver fælles tværs protokoller samt lytteropsætning.
- `kv/`: Unificeret lagergrænseflade (`spi`), kompakte formater, lokal LSM-motor, MVCC-transaktioner, shard-routing, RPC og asynkron kompression.
- `engine/`: Katalogmetadata, AutoID, indekser, transaktionslager, online DDL, partitionering, fuldtekstsøgning, organisationkatalog, forbrugsafregning og ændringsoptagelse.
- `sql/`: SQL-dialekter, mellemrepræsentation, planoptimering, eksekver, virtuel maskine og trigger.
- `db/pg/`: PostgreSQL-protokol, parsing, binding, netværksadgang, motor, systemvisninger og logisk replikation.
- `db/valkey/`: Valkey-protokol, lager, server, replikation, køer, Lua, JSON og søgning.
- `db/mariadb/`, `db/oracle/`: MariaDB- og Oracle-protokol samt implementeringer i vejkortet.
- `plugin/`: Indbyggede udvidelsesplugins og PG C ABI-kompatible adaptere.
- `app/`: Indlejret runtime, servicedaemon, administrativ grænseflade og kommandolinjenværktøjer.
- `dev/`: Test-stand-ins og udviklingsstøttende runtime.
- `tests/`: Kompatibilitetsvurdering og end-to-end-verifikationstestcases.

## Kom hurtigt i gang med containere

Klón det uafhængige [AnyDB container-deployment-repositorium](https://github.com/anydb-run/docker) for at starte en lokal enkelt-node- eller indbygget konsol-baseret udviklingsmiljø med ét klik:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal enkelt-node-service (data persisteres i ./data/anydb)
./up.js

# Eller start via et-kliks lokal udviklingsmiljø, der indeholder adgangskodefri pgAdmin 4, phpMyAdmin og DbGate-konsole
./dev.js
```

For netværk i Kina kan AtomGit-adressen `https://atomgit.com/anydb/docker.git` bruges som alternativ; se [docker](https://atomgit.com/anydb/docker) for yderligere information om konfigurationsmuligheder og parametre.

## Bygning og kørsel

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Kør test

Kør `./test.sh` i arkivets rodmappe for at aktivere alle funktioner, udføre standardtest og sammenfatte fejl. Under udvikling bruges `-p` til at vælge pakker og `--test` til at vælge testgrupper, så unødvendige test ikke kompileres. Et fragment af testcasens navn kan tilføjes til sidst.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkeys testcases for rettigheder, kommandoer, netværk, pipelines og lagring ligger henholdsvis under `access`, `command`, `network`, `pipeline` og `storage`. Føj nye testcases til den relevante mappe, og registrer modulen i `main.rs`. Test, der kræver en separat global allokerer, skal kompileres separat.

Administrationsgrænsefladen har et selvstændigt arbejdsmiljø. Kør `./app/admin/test.sh` for at kontrollere lokale rettigheder samt læsning og skrivning af forbrugsdata. Føj `--all` til for samtidig at validere faktisk databaseåbning, beregningsgrupper og måleprocesser; `anydbd` skal bygges først.

### Konfiguration

Konfigurationsfilen bruger [NestedText](https://nestedtext.org/)-formatet og parses af [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`: Nøgle-namespace-præfiks fælles for alle motorer.
- `node_id`: Globalt unik nodeidentifikator.
- `auto_create_keyspace`: Om nøgle-namespace skal oprettes automatisk, hvis det ikke eksisterer.
- `worker_core_cnt`: Antallet af arbejdscores. Systemet allokerer automatisk en ekstra infrastrukturcore til CDC og GC.
- `admin_listen`: Adressen, hvor administrationsgrænsefladen og overvågningsmålinger lytter.
- `default_org_timeout`: Standard-timeoutskabelonen for nye organisationer, angivet i millisekunder (`0` betyder ubegrænset).
- `tls_mode`: Transportbeskyttelsesmodus; understøtter `disabled`, `allow` og `require`. De to sidstnævnte kræver, at både `tls_cert` og `tls_key` konfigureres.
- `pg`, `mariadb`, `oracle`, `valkey`: Uafhængige konfigurationsafsnit for hver motor. `enabled` styrer lytteknap, og `plain_listen` konfigurerer adressen for ukrypteret lytning.
- `valkey.inline_value_max_byte`: Den maksimale størrelse for inline gemte værdier; værdier over denne grænse flyttes til den fragmenterede sti.

## Forudkompilerede udgivelser og tværplatforms-byggeprocesser

Ved hvert push af `pg-v*`-tagget bygger workflowen parallelt udgivelsespakker for seks mål på Linux, macOS og Windows (MSVC) i en Linux-container (`anydb.pg-<os>-<arch>.tar.zst` og `SHA256SUMS.txt`) og publicerer dem på GitHub Releases.

Lokal dry-run af byggeproces, validering og one-click-udgivelsesflow:

```bash
# Lokalt Docker-krydscompilering og validering af alle mål (bruger som standard ci/env/local.env som mirrorsource)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Preview eller udfør one-click-udgivelse (opdater VERSION, commit, tag og push via SSH til GitHub)
./dist.js --dry-run
./dist.js
```

Lagdelte miljøvariable (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), planlagte image-opdateringer og workflow-script-dokumentation kan ses i [Tværplatforms-udgivelse og kontinuerlig integration](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Se [bench](https://atomgit.com/anydb/bench) for resultater fra ydeevnebelastningstest og sammenligninger.
