<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/da/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/da/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/da/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/da/mobile.24.svg" width="100%" alt="Klik for at prøve AnyDB multiprotokol-distribueret database" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB er en distribueret database med flere protokoller, der er fuldstændigt skrevet i Rust. Den bygger på [TiKV](https://github.com/tikv/tikv) nøgle

Den integrerer flere protokoller på et fælles fundament af distribueret lager, flerlejers og forbrugsregistrering, uden at skulle opretholde separate klynger for forskellige motorer. Den understøtter problemfri horisontal skalering op til titusindvis af millioner og kan håndtere millioner af inaktive forbindelser.

Ud over at køre som en selvstændig primærdatabase kan AnyDB også monteres direkte som replika for en eksisterende PostgreSQL (PG)- eller Valkey (Redis)-primærdatabase til georedundant backup, read-only-analyse-aflæsning og inkrementel migrering. Tilsvarende evner for MariaDB og Oracle er stadig på roadmapet.

## Protokollunderstøttelse

PostgreSQL og Valkey er som standard aktiveret på serversiden og kan tilpasses efter behov via Cargo-funktionsflag. MariaDB og Oracle indgår ikke i standardfunktionssættet og skal aktiveres eksplicit. Hver protokol lytter på en separat port og isolerer sit eget key-space med et konfigurerbart præfiks, så et enkelt TiKV-kluster kan hoste flere AnyDB-instanser uden indbyrdes forstyrrelser.

| Protokol | Standardport | Funktionsflag | Standardstatus | Kompatibilitet og replikationsomfang |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Aktiveret | PostgreSQL 19-protokol samt tovejs logisk replikation baseret på `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Aktiveret | Valkey 9.2-protokol (standard RESP2, opgraderes til RESP3 via `HELLO 3`), Lua 5.1/funktioner (standard RESP2, RESP3 aktiveres via `setresp(3)`) samt `PSYNC2`/AOF-replikation |
| MariaDB(MySQL) | `3306` | `mariadb` | Deaktiveret, roadmap | MariaDB 13.2-protokol samt tovejs Binlog-replikation |
| Oracle(IvorySQL) | `1521` | `oracle` | Deaktiveret, roadmap | Semantik baseret på [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS-protokol samt logisk ændringsstrøm |

End-to-end-regressionstest, der dækker kompatibilitet med kernearbejdsgange i open source-applikationer og administrationsværktøjer; se [compat](https://atomgit.com/anydb/compat) for yderligere detaljer.

## Replikaer og georedundant backup

Ved at optage de oprindelige replikeringsstrømme fra hver protokol kan AnyDB synkronisere data som replika uden at ændre den eksisterende primærdatabase eller applikationskode:

- Georedundant katastrofegendannelse: Abonner på ændringer fra en primærdatabase i et andet datacenter og gem dem centraliseret og vedvarende i det samme TiKV-kluster.
- Aflæsning af read-only- og rapporteringsbelastninger: Håndter read-only-forretningsforespørgsler, eksport af statistikker og hentning af backups for at reducere belastningen på kildeprimærdatabasen.
- Forhindring af tovejsreplikationsløkker og gradvis overtagelse: Brug transaktionskildidentifikatorer til at forhindre replikeringsløkker, og understøt sammenligning af dobbeltskrivning samt overtagelsestræning under migrering.

## Multi-tenant og governance

- Organisation- og databaseisolering: Understøtter organisationsidentifikatorer af typen `u64` og databaseidentifikatorer af typen `u64`. Inaktive organisationer bruger kun ca. 1 KB metadata og får ikke tildelt dedikerede tråde eller tomme Region'er.
- Forbindelsesplanlægning og tilstandsdehydrering: Realiser binding pr. kerne og låsfri netværkshændelseløkke via [hio](https://crates.io/crates/hio). Tilstanden for inaktive forbindelser kan dehydreres og sættes på pause, så mindegrundlinjen holdes inden for et rimeligt niveau.
- Tidsgrænsestyring på fire niveauer: Brug den mindste ikke-nul-værdi blandt organisations-, database-, bruger- og sessionsniveauet som øvre tidsgrænse, og pålæg ensartede begrænsninger for langsomme forespørgsler og langvarige transaktioner.
- Forbrugsregistrering og omkostningsfordeling: Registrer forbrug af læsning, skrivning, beregning og lagerplads i realtid pr. organisation, database og bruger, så det er muligt at opbygge et faktureringssystem til flere organisationer.

## Beholdere i ekstrem skala og kinesisk ordsegmentering

- Lagerplads til hundredvis af millioner beholdere: Hash-, Set-, ZSet-, List-, Stream- og Bitmap-beholdere i Valkey (Redis) opdeles i versionerede subnøgler og gemmes i TiKV. Store beholdere slettes ved versionskift kombineret med asynkron baggrundsrydning, mens opvågning af blokerende køer styres af ændringsstrømme og kerneimellemnotifikationer.
- Kinesisk ordsegmentering og fuldtekstsøgning: Både SQL-fuldtekstsøgning og Valkey Search bruger [mcut](https://crates.io/crates/mcut) til kinesisk ordsegmentering og [lexf](https://crates.io/crates/lexf) til leksikalsk normalisering for at opbygge et omvendt indeks.

## Roadmap: MariaDB og Oracle

Leveringsomfanget for brugerne i denne fase omfatter PostgreSQL, Valkey samt fælles grundkomponenter. Protokoller, dialekter, systemvisninger, replikation og kompatibilitetssæt for MariaDB og Oracle er stadig i kodebasen og regressionstestportene, men indgår ikke i standardudgivelsen:

- Standard-Cargo-funktionerne for `app/srv` og `app/embed` omfatter kun `pg`, `valkey`, `builtin_all` og `pg_abi`; til at bygge MariaDB eller Oracle skal funktionerne `mariadb` eller `oracle` aktiveres eksplicit.
- Beholder- og lokaludviklingskonfigurationer sætter som standard `mariadb.enabled` og `oracle.enabled` til `false`; dedikerede integrationskonfigurationer kan genaktivere dem.
- De relevante opgavekort findes i mappen `issue/next/` og er grupperet efter kategorier som kompatibilitetssæt, administration, replikation, økosystemapplikationer og ydeevne. Den aktuelle hovedlinje har endnu ikke afsat parallelle udviklingskanaler til dem.
- `./test.sh` og `./sh/clippy.sh` bruger fortsat `--all-features`, så de eksisterende tests for de to motorer fungerer stadig som regressionstestporte frem for aktuelle acceptkriterier.

Hvis de skal genaktiveres, skal P0/P1-opgaverne for PostgreSQL, Valkey og de fælles grundkomponenter først afsluttes, der skal fremlægges mindst én reproducerbar acceptvej fra en reel applikation, og det skal bekræftes, at de ikke igen optager fælles eksekutorer eller protokolstier.

## Modulstruktur

| Katalog | Ansvar |
| --- | --- |
| `core/` | Protokoluafhængige typer, frame-kodning/-afkodning, aritmetisk kodning, tupleseriering, grundstrukturer til fuldtekstsøgning og vektoriseret udtryksudvurdering |
| `net/` | Fælles netværksprimitiver og listener-sammensætning på tværs af protokoller |
| `kv/` | TiKV gRPC-transportlag, coprocessorer, trafikstyring, Keyspace-håndtag og transaktionskoordinering |
| `engine/` | Katalogmetadata, AutoID, indekser, transaktionslager, online DDL, partitionering, fuldtekstsøgning, organisationskatalog, forbrugsregistrering og ændringsfangst |
| `sql/` | SQL-dialekter, mellemrepræsentation, planoptimering, eksekutor, virtuel maskine og triggere |
| `db/pg/` | PostgreSQL-protokol, parsing, binding, netværksadgang, motor, systemvisninger og logisk replikering |
| `db/valkey/` | Valkey-protokol, lagring, server, replikering, køer, Lua, JSON og søgning |
| `db/mariadb/`、`db/oracle/` | MariaDB- og Oracle-protokoller samt implementeringer i roadmapet |
| `plugin/` | Indbyggede udvidelsesplugins og adaptere med PG C ABI-kompatibilitet |
| `app/` | Indlejret runtime, service-dæmoner, administrationsgrænseflader og kommandolinjeværktøjer |
| `dev/` | Teststubs og udviklingsunderstøttende runtimes |
| `tests/` | Kernetest til kompatibilitetsvurdering og end-to-end-validering |

## Kom hurtigt i gang med containere

Klon det selvstændige [AnyDB-containerudplaceringsarkiv](https://github.com/anydb-run/docker) for med ét klik at starte et demonstrationskluster eller et lokalt udviklingsmiljø med indbygget konsol:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal kernekluster (data persistent gemt i ./data/pd og ./data/tikv)
./up.js

# Eller start et lokalt udviklingsmiljø med ét klik, som inkluderer pgAdmin 4- og phpMyAdmin-konsoller uden adgangskode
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
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: Det API v2-nøgleområdepræfiks, som alle motorer deler.
- `node_id`: Et globalt unikt nummer for beregningsnoden.
- `auto_create_keyspace`: Om et nøgleområde automatisk skal oprettes via PD, hvis det ikke findes.
- `worker_core_cnt`: Antallet af arbejdscores. Systemet allokerer automatisk en ekstra infrastrukturcore til CDC og GC.
- `admin_listen`: Adressen, hvor administrationsgrænsefladen og overvågningsmålinger lytter.
- `default_org_timeout`: Standard-timeoutskabelonen for nye organisationer, angivet i millisekunder (`0` betyder ubegrænset).
- `tls_mode`: Transportbeskyttelsesmodus; understøtter `disabled`, `allow` og `require`. De to sidstnævnte kræver, at både `tls_cert` og `tls_key` konfigureres.
- `pg`, `mariadb`, `oracle`, `valkey`: Uafhængige konfigurationsafsnit for hver motor. `enabled` styrer lytteknap, og `plain_listen` konfigurerer adressen for ukrypteret lytning.
- `valkey.inline_value_max_byte`: Den maksimale størrelse for inline gemte værdier; værdier over denne grænse flyttes til den fragmenterede sti.
- `tikv.pd_endpoint_li`: En kommaadskilt liste over PD-nodernes adresser.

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
