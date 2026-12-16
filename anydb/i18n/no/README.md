# AnyDB

AnyDB er en distribuert database med støtte for flere protokoller, skrevet helt i Rust. Den bygger på nøkkel-verdi-lagringssystemet [TiKV](https://github.com/tikv/tikv) og låsefri kjernespesifikk planlegging. Den tilbyr for tiden PostgreSQL (PG) og Valkey (Redis) som hovedprotokoller, samtidig som den kontinuerlig styrker den felles grunngrunnen for organisering, katalog, transaksjoner, indekser og søppelsanking. MariaDB (MySQL) og Oracle (IvorySQL) beholder implementeringer og tester, men er deaktivert som standard og flyttet til veikartet.

Den samler flere protokoller på én felles grunngrunn for distribuert lagring, flertenancy og måling, og eliminerer behovet for å opprettholde separate klynger for ulike motorer. Den støtter også jevn horisontal skalering opp til titalls millioner skala og kan ta imot millioner av inaktive tilkoblinger.

I tillegg til å kjøre som en selvstendig primærdatabase kan AnyDB kobles direkte til som en replika av en eksisterende primærdatabase med PostgreSQL (PG) eller Valkey (Redis) for sikkerhetskopiering på eksternt sted, avlastning av bare-lese-analyser og inkrementell migrering. Tilsvarende funksjonalitet for MariaDB og Oracle er fortsatt på veikartet.

## Protokollstøtte

PostgreSQL og Valkey er aktivert på serveren som standard og kan velges bort selektivt ved hjelp av Cargo-funksjonsflagg. MariaDB og Oracle er ikke en del av standardfunksjonssettet og krever eksplisitt aktivering. Hver protokoll lytter på en egen port og isolerer sitt eget Keyspace ved hjelp av et konfigurerbart prefiks, slik at én TiKV-klange kan huse flere AnyDB-instanser uten forstyrrelser.

| Protokoll | Standardport | Funksjonsflagg | Standardtilstand | Kompatibilitets- og replikeringsomfang |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Aktivert | PostgreSQL 19-protokoll og toveist logisk replikering via `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Aktivert | Valkey 9.2-protokoll (RESP2 som standard, med oppgradering til RESP3 via `HELLO 3`), Lua 5.1/Funksjon (RESP2 som standard, med RESP3 aktivert via `setresp(3)`) samt `PSYNC2`/AOF-replikering |
| MariaDB(MySQL) | `3306` | `mariadb` | Deaktivert, veikart | MariaDB 11.8-protokoll og toveist Binlog-replikering |
| Oracle(IvorySQL) | `1521` | `oracle` | Deaktivert, veikart | Semantikk basert på [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS-protokoll og logiske endringsstrømmer |

Ende-til-ende-regresjonstester som dekker kompatibilitet i kjerneflyten med åpen kildekode-applikasjoner og administrasjonsverktøy er tilgjengelig i [compat](https://atomgit.com/anydb/compat).

## Replikaer og sikkerhetskopiering på eksternt sted

Ved å ta opp hver protokolls native replikasjonsstrøm kan AnyDB synkronisere data som en replika uten å endre eksisterende primærdatabaser eller applikasjonskode:

- Avstandskopiering for katastrofegjenoppretting: abonner på endringer fra en oppstrøms primærdatabase over datasentre, og lagre dem sentralt i samme TiKV-kluster.
- Avlastning av lesebare forespørsler og rapportering: håndter lesebare forretningsforespørsler, statistiske eksporter og sikkerhetskopieringer for å redusere belastningen på kildeprimæren.
- Forhindring av toveisede sløyfer og fasevis overgang: bruk transaksjonsopphavskjennetegn for å forhindre replikasjonsløyfer, med støtte for sammenligning av dobbeltskriving og overgangsprøver under migrering.

## Flere leietakere og styring

- Isolering av organisasjoner og databaser: støtter `u64`-organisasjonsidentifikatorer og `u64`-databaseidentifikatorer. En inaktiv organisasjon bruker bare omtrent 1 KB metadata og får ikke tildelt dedikerte tråder eller tomme regioner.
- Planlegging og dehydrering av forbindelser: implementerer kjernefast binding og låsefrie nettverkshendelsesløkker ved hjelp av [hio](https://crates.io/crates/hio). Inaktiv tilkoblingstilstand kan dehydreres og parkeres for å holde minnebruken under kontroll.
- Fire nivåer av tidsavbruddsstyring: den minste ikke-null-verdien blant organisasjons-, database-, bruker- og øktnivået brukes som tidsavbruddsgrense, noe som gir ensartede begrensninger for langsomme forespørsler og langvarige transaksjoner.
- Bruksmåling og kostnadsfordeling: gir sanntidsstatistikk over lesing og skriving, beregning og lagringsbruk per organisasjon, database og bruker, noe som gjør det enkelt å bygge et faktureringssystem for flere organisasjoner.

## Beholdere i enorm skala og kinesisk ordsegmentering

- Lagring av hundrevis av millioner beholdere: Hash-, Set-, ZSet-, List-, Stream- og Bitmap-beholdere i Valkey (Redis) deles inn i versjonerte undernøkler og lagres i TiKV. Store beholdere slettes ved versjonsskifte kombinert med asynkron bakgrunnsrydding, mens oppvåkning for blokkerende køer styres av endringsstrømmer og mellomkjernemeldinger.
- Kinesisk ordsegmentering og fulltekstsøk: SQL-fulltekstsøk og Valkey Search bruker begge [mcut](https://crates.io/crates/mcut) for kinesisk ordsegmentering og [lexf](https://crates.io/crates/lexf) for normalisering av ordformer for å bygge inverterte indekser.

## Veikart: MariaDB og Oracle

Det brukervennlige leveringsomfanget for denne fasen er PostgreSQL, Valkey og det felles fundamentet. MariaDB- og Oracle-protokoll-, dialekt-, systemvisnings-, replikasjons- og kompatibilitetssuiter blir værende i repoet og regresjonsporten, men inngår ikke i standarddistribusjonen:

- Standard-Cargo-funksjonene for `app/srv` og `app/embed` inneholder bare `pg`, `valkey`, `builtin_all` og `pg_abi`; bygging av MariaDB eller Oracle krever en eksplisitt `mariadb`- eller `oracle`-funksjon.
- Container- og lokalutviklingskonfigurasjoner setter `mariadb.enabled` og `oracle.enabled` til `false` som standard; dedikerte integrasjonskonfigurasjoner kan slå dem på igjen.
- Oppgavekortene deres ligger under `issue/next/`, gruppert etter kompatibilitetssuite, administrasjon, replikasjon, økosystemapplikasjoner og ytelse. Den nåværende hovedlinjen disponerer ikke parallelle spor for dem.
- `./test.sh` og `./sh/clippy.sh` fortsetter å bruke `--all-features`, slik at eksisterende tester for begge motorene forblir en regresjonsport snarere enn et gjeldende godkjenningsmål.

Å slå dem på igjen krever at P0/P1-etterslepet for PostgreSQL, Valkey og det felles fundamentet tømmes, at det tilbys minst én reproduserbar godkjenningssti med en reell applikasjon, og at det bekreftes at de ikke igjen tar over delte eksekverings- eller protokollstier.

## Modulstruktur

| Katalog | Ansvarsområder |
| --- | --- |
| `core/` | Protokolluavhengige typer, aritmetisk koding, tuppelserialisering og vektorisert uttrykksevaluering |
| `codec/` | Binær koding og verktøy for kodegenerering |
| `kv/` | TiKV gRPC-transportlag, flytkontroll, Keyspace-håndtak og transaksjonskoordinering |
| `engine/` | Katalogmetadata, AutoID, indekser, transaksjonell lagring, online DDL, partisjonering og fulltekstsøk |
| `pg/` | PostgreSQL-wireprotokoll, nettverksinngang, SPI, logisk replikasjon og server |
| `sql/` | SQL-parsing, optimerer, generering av eksekveringsplaner, systemvisninger, prosedyrespråk og triggere |
| `plugin/` | Innebygde utvidelsespluginer og PG C ABI-kompatibilitetsadaptere |
| `app/` | Innebygd kjøretid, tjenestedemon og kommandolinjeverktøy |
| `tests/` | Kjernekompatibilitetsvurderinger og ende-til-ende-valideringstester |

## Rask start med containere

Klon det frittstående [distribusjonsrepoet for AnyDB-containere](https://github.com/anydb-run/docker) for å starte en demoklynge eller et lokalt utviklingsmiljø med innebygd konsoll med ett klikk:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal klynge (datavedvarende lagring montert på ./data/pd og ./data/tikv)
./up.js

# Eller start lokal utviklingsmiljø med ett klikk, med passordfri pgAdmin 4 og phpMyAdmin-konsoll
./dev.js
```

For nettverk på det kinesiske fastlandet kan du bruke AtomGit-URL-en `https://atomgit.com/anydb/docker.git` i stedet; se [docker](https://atomgit.com/anydb/docker) for mer informasjon om konfigurasjonsalternativer og parametere.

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

Konfigurasjonsfilene bruker [NestedText](https://nestedtext.org/)-formatet og analyseres av [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace`: Navn på Keyspace for API v2.
- `auto_create_keyspace`: Angir om Keyspace automatisk skal opprettes via PD hvis den mangler.
- `worker_core_cnt`: Antall arbeidskjerne. En ekstra infrastrukturkjerne allokeres automatisk for CDC og GC.
- `plain_listen`: Lytteadresse for tjenester med klartekst.
- `admin_listen`: Lytteadresse for administrasjonsgrensesnittet og overvåkingsmålinger.
- `default_org_timeout`: Standard timeout for nylagde organisasjoner, i millisekunder (`0` betyr ingen grense).
- `tls_mode`: Sikkerhetsmodus for transport; støtter `disabled`, `allow` og `require`.
- `tikv.pd_endpoint_li`: Kommaseparert liste over PD-nodadresser.

Se [bench](https://atomgit.com/anydb/bench) for ytelsesbelastningstester og sammenligningsresultater.
