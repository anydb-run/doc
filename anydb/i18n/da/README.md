# AnyDB

AnyDB er en distribueret, multi-protokol-database skrevet udelukkende i Rust. Bygget på nøgle-værdi-lagret [TiKV](https://github.com/tikv/tikv) og låsfri per-kernen-planlægning leverer den i øjeblikket PostgreSQL (PG) og Valkey (Redis) som hovedlinje, mens den løbende forstærker det fælles grundlag for organisation, katalog, transaktioner, indeks og affaldssamling. MariaDB (MySQL) og Oracle (IvorySQL) bevarer deres implementeringer og tests, men er deaktiveret som standard og flyttet til roadmapen.

Den konsoliderer flere protokoller på et enkelt distribueret lager- og målegrundlag med multi-tenancy, hvilket eliminerer behovet for at vedligeholde separate klynger til forskellige motorer. Den understøtter også gnidningsløs horisontal skalering op på titusindvis af millioners skala og kan håndtere millioner af inaktive forbindelser.

Ud over at køre som selvstændig primærdatabase kan AnyDB tilsluttes direkte som replika til en eksisterende primær PostgreSQL (PG)- eller Valkey (Redis)-database med henblik på offsite-sikkerhedskopi, read-only-analytisk aflastning og inkrementel migration. De samme muligheder for MariaDB og Oracle er fortsat på roadmapen.

## Protokollunderstøttelse

PostgreSQL og Valkey er aktiveret som standard på serveren og kan valgfrit udfases ved hjælp af Cargo-funktionsflag. MariaDB og Oracle indgår ikke i standardfunktionsmængden og kræver en eksplicit aktivering. Hver protokol lytter på en separat port og isolerer sit eget Keyspace ved hjælp af et konfigurerbart præfiks, så en enkelt TiKV-kluster kan hoste flere AnyDB-instanser uden indbyrdes forstyrrelser.

| Protokol | Standardport | Funktionsflag | Standardstatus | Kompatibilitet og replikationsomfang |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Aktiveret | PostgreSQL 19-protokol og tovejs logisk replikation via `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Aktiveret | Valkey 9.2-protokol (RESP2 som standard, med opgradering til RESP3 via `HELLO 3`), Lua 5.1/Function (RESP2 som standard, med RESP3 aktiveret via `setresp(3)`), samt `PSYNC2`/AOF-replikation |
| MariaDB(MySQL) | `3306` | `mariadb` | Deaktiveret, roadmap | MariaDB 11.8-protokol og tovejs Binlog-replikation |
| Oracle(IvorySQL) | `1521` | `oracle` | Deaktiveret, roadmap | Semantik baseret på [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS-protokol og logiske ændringsstrømme |

End-to-end regressionstest, der dækker kernekompatibilitet for workflow med open source-applikationer og administrationsværktøjer, er tilgængelige i [compat](https://atomgit.com/anydb/compat).

## Replikaer og offsite-sikkerhedskopi

Ved at indtage protokollernes native replikationsstrømme kan AnyDB synkronisere data som replik uden at ændre eksisterende primærdatabaser eller applikationskode:

- Offsite katastrofe-genopretning og backup: abonner på ændringer fra en opstrøms primær over datacentre og gem dem centralt i den samme TiKV-klynge.
- Offloading af læs-slet- og rapporteringsbelastning: håndter læs-slet forretningsforespørgsler, statistiske eksporteringer og backup-hentninger for at reducere belastningen på kildeprimæren.
- To-rettet loop-forebyggelse og faset overgang: brug transaktions oprindelsesidentifikatorer til at forebygge replikationsloops, med understøttelse af dobbeltskrivnings sammenligninger og overgangstræninger under migration.

## Multi-tenant og styring

- Organisation- og databaseisolation: understøtter `u64` organisationsidentifikatorer og `u64` databaseidentifikatorer. En inaktiv organisation forbruger kun ca. 1 KB metadata og tildeles ingen dedikerede tråde eller tomme Regions.
- Forbindelsesplanlægning og dehydrering: implementerer pr. kerne fastgøring og låsfrie netværksbegivenhedsloops ved hjælp af [hio](https://crates.io/crates/hio). Inaktive forbindelsestilstande kan dehydreres og parkeres for at holde mindegulvet under kontrol.
- Fireniveaers timeout-styring: den mindste ikke-nul-værdi på organisation-, database-, bruger- og sessionniveau bruges som timeout-grænse, hvilket giver uniforme begrænsninger for langsomme forespørgsler og langvarige transaktioner.
- Forbrugsafregning og kostfordeling: leverer realtidsstatistik over læs- og skriveoperationer, beregning og lagerforbrug pr. organisation, database og bruger, hvilket gør det nemt at opbygge et multi-organisation afregningssystem.

## Massivt skalerede containere og kinesisk orddeling

- Opbevaring af hundredvis af millioner containere: Hash-, Set-, ZSet-, List-, Stream- og Bitmap-containere i Valkey (Redis) opdeles i versionspecificerede undernøgler og gemmes i TiKV. Store containere slettes ved versionskift kombineret med asynkron baggrundsrydning, mens opvågning af blokerende køer drives af ændringsstrømme og meddelelser mellem kerner.
- Kinesisk ordsegmentering og fuldtekstsøgning: Både SQL-fuldtekstsøgning og Valkey Search bruger [mcut](https://crates.io/crates/mcut) til kinesisk ordsegmentering og [lexf](https://crates.io/crates/lexf) til normalisering af ordformer for at opbygge inverterede indekser.

## Vejkort: MariaDB og Oracle

Det brugervendte leveringsomfang i denne fase er PostgreSQL, Valkey og det fælles fundament. MariaDB- og Oracle-suiterne for protokol, dialekt, systemvisninger, replikation og kompatibilitet forbliver i repositoriet og regressionsgaten, men de indgår ikke i standarddistributionen:

- Standard-Cargo-funktionerne i `app/srv` og `app/embed` indeholder kun `pg`, `valkey`, `builtin_all` og `pg_abi`; build af MariaDB eller Oracle kræver en eksplicit `mariadb`- eller `oracle`-funktion.
- Container- og lokale udviklingskonfigurationer sætter som standard `mariadb.enabled` og `oracle.enabled` til `false`; dedikerede integrationskonfigurationer kan slå dem til igen.
- Deres opgavekort befinder sig under `issue/next/`, grupperet efter kompatibilitetssuite, administration, replikation, økosystemapplikationer og ydeevne. Den nuværende hovedlinje distribuerer ikke parallelle spor for dem.
- `./test.sh` og `./sh/clippy.sh` fortsætter med at bruge `--all-features`, så eksisterende tests for begge motorer forbliver en regressionsgate frem for et aktuelt acceptkriterium.

At genaktivere dem kræver, at P0/P1-backloggen for PostgreSQL, Valkey og det fælles fundament er afsluttet, at der stilles mindst én reproducerbar acceptvej med en reel applikation til rådighed, og at det bekræftes, at de ikke igen overtager fælles executor- eller protokolstier.

## Modulstruktur

| Katalog | Ansvarsområder |
| --- | --- |
| `core/` | Protokollouafhængige typer, aritmetisk kodning, tuple-serialisering og vektoriseret evaluering af udtryk |
| `codec/` | Binær kodning og kodegenereringsværktøjer |
| `kv/` | TiKV gRPC-transportlag, flowkontrol, Keyspace-håndtag og transaktionskoordinering |
| `engine/` | Katalogmetadata, AutoID, indekser, transaktionel lagring, online DDL, partitionering og fuldtekstsøgning |
| `pg/` | PostgreSQL-wireprotokol, netværksindgang, SPI, logisk replikation og server |
| `sql/` | SQL-parsing, optimerer, generering af eksekveringsplaner, systemvisninger, proceduremæssige sprog og triggere |
| `plugin/` | Indbyggede udvidelsesplugins og PG C ABI-kompatibilitetsadaptere |
| `app/` | Indlejret runtime, servicedaemon og kommandolinjeværktøjer |
| `tests/` | Kernedrevne kompatibilitetsevalueringer og end-to-end-valideringstesttilfælde |

## Hurtig start med containere

Klon det selvstændige [AnyDB container-deploymentsrepositorium](https://github.com/anydb-run/docker) for at starte et demoklynge eller et lokalt udviklingsmiljø med en indbygget konsol med ét klik:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal kernekluster (datapersistens monteret ved ./data/pd og ./data/tikv)
./up.js

# Eller start det lokale udviklingsmiljø med ét klik, med adgangsløs pgAdmin 4 og phpMyAdmin-konsol
./dev.js
```

For netværk i fastlands-Kina kan du i stedet bruge AtomGit-URL'en `https://atomgit.com/anydb/docker.git`; se [docker](https://atomgit.com/anydb/docker) for flere oplysninger om konfigurationsmuligheder og parametre.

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

Konfigurationsfiler bruger [NestedText](https://nestedtext.org/)-formatet og parses af [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: API v2 Keyspace-navn.
- `auto_create_keyspace`: om Keyspace automatisk skal oprettes via PD, hvis den mangler.
- `worker_core_cnt`: antal arbejdscore. Yderligere én infrastrukturcore allokeres automatisk til CDC og GC.
- `plain_listen`: lytteadresse for tjenester i klartekst.
- `admin_listen`: lytteadresse for administrationsgrænsefladen og overvågningsmålinger.
- `default_org_timeout`: standardtimeoutskabelon for nyoprettede organisationer, i millisekunder (`0` betyder ingen begrænsning).
- `tls_mode`: transportbeskyttelsesmodus; understøtter `disabled`, `allow` og `require`.
- `tikv.pd_endpoint_li`: kommaadskilt liste over PD-nodadresser.

Se [bench](https://atomgit.com/anydb/bench) for ydeevnebelastningstest og sammenlignende resultater.
