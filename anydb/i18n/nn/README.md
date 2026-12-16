# AnyDB

AnyDB er ein distribuert database med fleire protokollar, skriven heilt i Rust. Bygd på nøkkel-verdi-lagringa [TiKV](https://github.com/tikv/tikv) og låsfri, kjernespesifikk planlegging, leverer han i dag PostgreSQL (PG) og Valkey (Redis) som hovudlinje, medan han kontinuerleg styrkjer den delte grunnmuren for organisering, katalog, transaksjonar, indeksar og søppelsanking. MariaDB (MySQL) og Oracle (IvorySQL) beheld implementasjonane og testane sine, men er deaktiverte som standard og flytta til veikartet.

Han slår fleire protokollar saman på ein felles grunnmur for distribuert lagring, fleirbrukartilhøve og måling, og fjernar behovet for å halde separate klynger for ulike motorar. Han støttar òg jamn horisontal skalering opp til titals millionar, og kan halde millionar av inaktive samband.

I tillegg til å køyre som ein sjølvstendig primærdatabase kan AnyDB knytast direkte til som replika av ein eksisterande primærdatabase i PostgreSQL (PG) eller Valkey (Redis) for sikkerheitskopiering på annan stad, avlasting av berre-leseanalyse og inkrementell migrering. Dei same funksjonane for MariaDB og Oracle står framleis på veikartet.

## Protokollstøtte

PostgreSQL og Valkey er aktiverte på tenaren som standard og kan veljast bort med Cargo-funksjonsflagg. MariaDB og Oracle inngår ikkje i standardfunksjonssettet og krev ei uttrykkeleg aktivering. Kvar protokoll lyttar på ein eigen port og isolerer sitt eige Keyspace ved hjelp av ein konfigurerbar prefiks, slik at éi TiKV-klunge kan halde fleire AnyDB-instansar utan at dei forstyrrar kvarandre.

| Protokoll | Standardport | Funksjonsflagg | Standardstatus | Kompatibilitet og replikeringsomfang |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Aktivert | PostgreSQL 19-protokoll og tovegs logisk replikering via `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Aktivert | Valkey 9.2-protokoll (RESP2 som standard, med oppgradering til RESP3 via `HELLO 3`), Lua 5.1/funksjonar (RESP2 som standard, med RESP3 aktivert via `setresp(3)`) og `PSYNC2`/AOF-replikering |
| MariaDB(MySQL) | `3306` | `mariadb` | Deaktivert, veikart | MariaDB 11.8-protokoll og tovegs Binlog-replikering |
| Oracle(IvorySQL) | `1521` | `oracle` | Deaktivert, veikart | Semantikk basert på [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS-protokoll og logiske endringsstraumar |

End-til-end-regresjonstestar som dekkjer kompatibilitet i kjerneverdikjeda med open kjelde-programvare og administrasjonsverktøy finst i [compat](https://atomgit.com/anydb/compat).

## Replikaer og sikkerheitskopiering på annan stad

Ved å ta opp den native replikasjonsstrøymen til kvar protokoll kan AnyDB synkronisere data som ei replika utan å endre eksisterande primærdatabasar eller applikasjonskode:

- Avstandssikra katastrofegjenopprettingskopiering: abonner på endringar frå ein oppstrøms primærdatabase tvers over datasenter og lagre dei sentralt i same TiKV-kluster.
- Avlasting for berre-lesing og rapportering: handsame berre-lesande forretningsforespurnader, statistiske eksportar og sikkerhetskopieringar for å redusere belastninga på kildeprimærdatabasen.
- Forhindring av tovegsrepliseringslooper og fasevis overføring: bruk transaksjonsopphavsidentifikatorar for å hindre repliseringslooper, med støtte for samanlikning av dobbeltskrivingar og overføringsøvingar under migrering.

## Fleirbrukarar og styring

- Isolering av organisasjonar og databasar: støttar `u64`-identifikatorar for organisasjonar og `u64`-identifikatorar for databasar. Ein inaktiv organisasjon forbrukar berre om lag 1 KB metadata og får ikkje tildelte trådar eller tomme regionar.
- Planlegging og dehydrering av samband: implementerer kjernefastbinding og låsfrie nettverkshendingsløkker ved hjelp av [hio](https://crates.io/crates/hio). Inaktiv sambandsstatus kan dehydrerast og parkerast for å halde minnebruken under kontroll.
- Fjernivåstyring av tidsavbrot: den minste ikkje-null-verdien på organisasjons-, database-, bruker- og øktnivå blir brukt som tidsavbrotsgrense, noko som gir einsarta avgrensingar for trege førespurnader og langvarige transaksjonar.
- Bruksmåling og kostnadsfordeling: gir sanntidsstatistikk over lesing og skriving, databehandling og lagringsbruk per organisasjon, database og bruker, noko som gjer det enkelt å byggje eit faktureringssystem for fleirbrukarar.

## Behaldarar i massiv skala og kinesisk ordsegmentering

- Lagring av hundrevis av millionar behaldarar: Hash-, Set-, ZSet-, List-, Stream- og Bitmap-beholdarar i Valkey (Redis) blir delte opp i versjonerte undernøkklar og lagra i TiKV. Store behaldarar blir sletta ved versjonsskifte kombinert med asynkron bakgrunnsrydding, medan oppvakningar for blokkerande køar blir drivne av endringsstrøymar og meldingar mellom kjernar.
- Kinesisk ordsegmentering og fulltekstsøking: både SQL-fulltekstsøking og Valkey Search bruker [mcut](https://crates.io/crates/mcut) til kinesisk ordsegmentering og [lexf](https://crates.io/crates/lexf) til normalisering av ordformer for å byggje inverterte indeksar.

## Veikart: MariaDB og Oracle

Det brukarsynlege leveringsomfanget for denne fasen er PostgreSQL, Valkey og det delte grunnlaget. Protokoll-, dialekt-, systemvisings-, replikerings- og kompatibilitetspakka for MariaDB og Oracle verder i arkivet og i regressjonsporten, men dei er ikkje ein del av standarddistribusjonen:

- Standard-Cargo-funksjonane i `app/srv` og `app/embed` inneheld berre `pg`, `valkey`, `builtin_all` og `pg_abi`; for å byggje MariaDB eller Oracle må ein eksplisitt aktivere `mariadb`- eller `oracle`-funksjonen.
- Container- og lokalutviklingskonfigurasjonar har `mariadb.enabled` og `oracle.enabled` som standard til `false`; dedikerte integrasjonskonfigurasjonar kan slå dei på att.
- Oppgåvekorta deira ligg under `issue/next/`, grupperte etter kompatibilitetspakke, administrasjon, replikering, økosystemapplikasjonar og yting. Den noverande hovudlinja sender ikkje ut samtidige spor for desse.
- `./test.sh` og `./sh/clippy.sh` held fram med å bruke `--all-features`, slik at eksisterande testar for begge motorane framleis er ei regressjonsport og ikkje eit noverande godkjenningsmål.

Å slå dei på att krev at ein ryddar P0/P1-køen for PostgreSQL, Valkey og det delte grunnlaget, legg fram minst éin reproducerbar godkjenningsveg for ein verkeleg applikasjon, og stadfestar at dei ikkje igjen tek over delte køyrebanar eller protokollvegar.

## Modulstruktur

| Katalog | Ansvarsområde |
| --- | --- |
| `core/` | Protokolloberavhengige typar, aritmetisk kodering, tupelseerialisering og vektorisert uttrykksevaluering |
| `codec/` | Binærkodering og verktøy for kodegenerering |
| `kv/` | TiKV-gRPC-transportlag, flytkontroll, Keyspace-handterar og transaksjonskoordinering |
| `engine/` | Katalogmetadata, AutoID, indeksar, transaksjonslagring, online DDL, partisjonering og fulltekstsøking |
| `pg/` | PostgreSQL-wireprotokoll, nettverkstilgang, SPI, logisk replikering og tenar |
| `sql/` | SQL-parsing, optimerar, generering av utføringsplanar, systemvisingar, prosedyrespråk og utløysarar |
| `plugin/` | Innbygde utvidingspluginar og PG C ABI-kompatibilitetsadapterar |
| `app/` | Innbygd køyremiljø, tenestedemon og kommandolinjeverktøy |
| `tests/` | Kjernebaserte kompatibilitetsevalueringar og end-til-end-valideringstestar |

## Rask start med containerar

Klon det frittståande [AnyDB-containerdepotet for distribusjon](https://github.com/anydb-run/docker) for å setje opp ein demoklynge eller eit lokalt utviklingsmiljø med innebygd konsoll med eitt klikk:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal kjernekluster (datavarigheit montert ved ./data/pd og ./data/tikv)
./up.js

# Eller start lokal utviklingsmiljø med eitt klikk, med passordlaust pgAdmin 4 og phpMyAdmin-konsoll
./dev.js
```

Følgje nettverk på fastlandet i Kina kan du bruke AtomGit-URL-en `https://atomgit.com/anydb/docker.git` i staden; sjå [docker](https://atomgit.com/anydb/docker) for meir informasjon om konfigurasjonsalternativ og parametrar.

## Bygg og køyr

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfigurasjonsfilene nyttar [NestedText](https://nestedtext.org/)-formatet og blir tolka av [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace`: Namn på Keyspace i API v2.
- `auto_create_keyspace`: om Keyspace skal opprettast automatisk gjennom PD dersom han manglar.
- `worker_core_cnt`: Tal på arbeidskjernar. Éi ekstra infrastrukturkjerne blir automatisk tildelt til CDC og GC.
- `plain_listen`: Lytteadresse for tenester med klartekst.
- `admin_listen`: Lytteadresse for administrasjonsgrensesnittet og overvakingsmål.
- `default_org_timeout`: Standard timeoutmal for nyopretta organisasjonar, i millisekund (`0` tyder ingen avgrensing).
- `tls_mode`: Sikkerheitsmodus for transport; støttar `disabled`, `allow` og `require`.
- `tikv.pd_endpoint_li`: Kommaseparert liste over PD-nodeadresser.

Sjå [bench](https://atomgit.com/anydb/bench) for belastningstestar og samanliknande resultat.
