# anydb_cli

`anydb` er det enhedlige kommandolinjeindgangspunkt for anydb: Det fungerer både som en interaktiv klient skrevet udelukkende i Rust til PostgreSQL v3 og som et alt-i-et driftsværktøj til organisationer, databaser, roller, replikering og fakturering. Binærfilen hedder `anydb`, crate'en hedder `anydb_cli`, og den undgår bevidst at afhænge af `app/embed`, så den kan bygges parallelt med den indlejrede motor.

Protokolaget genbruger direkte rammesætning og TLS-transport fra [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) samt opstartspakker, SCRAM-SHA-256, `RowDescription` og kodning/afkodning af `DataRow` fra [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Kommandoer til keyspaces og helbredskontrol tilgås via PD HTTP API v2 og kræver ikke, at TiKV-klientens runtime startes.

## Funktioner

- På en `hio`-runtime med én kerne håndteres forbindelser, TLS og PD HTTP-anmodninger alle på den aktuelle kerne, uden delt tilstand mellem tråde.
- `clap_args` håndterer fortolkning af kommandolinjen og understøtter automatisk `--version` / `--help`; hvert underkommando har sin egen dedikerede hjælpeside.
- `serde_nt` læser NestedText-konfigurationer; prioriteringsrækkefølgen er fast: kommandolinje > miljøvariabler > `.nt` > standardværdier.
- Godkendelse understøtter klartekst, MD5 og SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` og `--no-tls` styrer transportbeskyttelsen; `--no-tls` har højeste prioritet.
- Resultater udskrives konsekvent som justerede tabeller, CSV eller JSON; i JSON bevares heltal, flydende tal og booleske værdier som deres oprindelige typer, mens alle andre værdier udskrives som strenge.
- Når serveren returnerer `42501`, afsluttes processen med en ikke-nul-afgangskode og udskriver en handlingsorienteret HINT.

## Bygning og kørsel

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Du kan også køre den direkte:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globale valgmuligheder

| Valgmulighed | Beskrivelse |
| --- | --- |
| `--host <HOST>` | PostgreSQL-/anydbd-adresse, standard `127.0.0.1` |
| `--port <PORT>` | Port, standard `5432` |
| `--user <USER>` | Loginrolle, som kan skrives som `role@org` |
| `--password <PASSWORD>` | Adgangskode; hvis den ikke angives, læses `PGPASSWORD` |
| `--database <DATABASE>` | Måldatabase |
| `--org <ORG>` | Sessionsorganisation; har forrang frem for organisationen i `role@org` |
| `--keyspace-prefix <PREFIX>` | API v2-præfiks for keyspaces, standard `anydb` |
| `--pd <PD>` | PD HTTP-adresse, standard `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Tvinger klartekst og ignorerer `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; standard `table` |
| `--config <PATH>` | Læser en `.nt`-konfigurationsfil |

En eksplicit angivet `--keyspace-prefix` sendes til anydbd som startparameteren `keyspace` og bruges samtidig af underkommandoerne `keyspace` / `doctor` til at få adgang til PD API v2.

Login-routing er afstemt med `pg/server`:

1. `--org` videregives via startparameteren `org` og `options=-c org=...`.
2. `--user role@org` sender det sammensatte rolle-navn direkte til serveren til opløsning.
3. TLS SNI bruger `--host`; når et certifikat overskrider konventionen `<org>.domain`, opløser serveren org fra det venstreste label.

## Konfigurationsfiler

Eksempel på NestedText-konfiguration:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` fungerer som fallback for `statement_timeout`, kun når der ikke eksplicit er angivet timeout-parametre i `org create` / `org set-timeout`. CLI'en pålægger ingen global øvre grænse; den faktiske grænse er den mindste ikke-nulværdi på org-, database-, rolle- og sessionsniveau.

## Underkommandoer

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` kan gentages. I interaktiv tilstand afsluttes sætninger med `;`, og `\q`, `quit` eller `exit` afslutter sessionen. `RowDescription` og `DataRow` analyseres direkte af protokollaget; tabeltilstand samler rækker for at beregne kolonnebredder; CSV / JSON understøttes også.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` udfører som standard kun en indlæsning; hvis keyspace mangler, skal du tilføje `--auto-create` for at sende en `POST /pd/api/v2/keyspaces`-anmodning. `state` returnerer en ikke-nul-afslutningskode, når tilstanden ikke er `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` udfører `SET anydb.org` i den aktuelle session og bevares ikke, efter processen afsluttes; efterfølgende kommandoer skal eksplicit angive `--org acme`.

Timeoutparametre understøtter suffikserne `ms`, `s`, `m`, `h` og `d` og genererer `CREATE ORG ... WITH (...)` eller `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Når `SET` overskrider den aktuelle org-grænse eller sætter en intern org-grænse til `0`, returnerer serveren `42501`; CLI'en viser den som den er og foreslår at sænke værdien eller kontakte `OrgAdmin`. `RESET` får det underliggende lag til at genarve org-grænsen.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roller gemmes i `SYS_META_ROLE` (fysisk tabel 14) og er isoleret pr. org; en rolle med samme navn er usynlig i andre org'er. `--conn-limit` og timeoutgrænser begrænses tilsvarende af org'ens loft.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` udfører nøglemængdepaginering via `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) og beregner en 256-bit deterministisk XOF-hash (`ihash`) strømbaseret række for række med O(1)-mindebrug. Hver blok sammenligner antal rækker og hash; den første afvigelse udskriver antallet af verificerede rækker og returnerer en exitkode ulig nul. `--sslmode` / `--no-tls` anvendes på begge ender samtidigt.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Læsebeskyttede forespørgsler mod `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` og `pg_billing_usage_daily`. `export` falder automatisk tilbage til CSV, når det globale format er `table`; brug `--format json` for at eksportere som JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Undersøger sekventielt PD-version, API v2-keyspaces status, antal regioner, listen over lagre (inklusive `slow_score`, hvis den angives af PD) samt klartekstforbindelse og `SSLRequest`-svar på PostgreSQL-porten. En exitkode ulig nul returneres, hvis sondringer af PD, TiKV (antal regioner eller lagrestatus) eller PostgreSQL fejler, eller hvis en keyspace mangler eller er deaktiveret, et lager er offline eller fjernet, eller `slow_score` overstiger 1; den fulde diagnostiske output genereres stadig.

## TLS-bemærkninger

- `disable`: Sender kun en klartekst-`StartupMessage`.
- `allow`: Sender først en klartekst-`StartupMessage`; hvis serveren afviser den (f.eks. med `28000`), oprettes forbindelsen igen og opgraderes til TLS via `SSLRequest`. Overensstemmende med libpq.
- `prefer`: Sender `SSLRequest` først; opgraderer til TLS, hvis serveren accepterer, og falder tilbage til klartekst, hvis den afvises eller håndtrykket fejler.
- `require`: TLS-opgradering er obligatorisk, men certifikatet valideres ikke (overensstemmende med libpq-semantik).
- `verify-ca`: Validerer certifikatkæden, men ikke værtsnavnet; `verify-full`: validerer både kæden og værtsnavnet. Rodcertifikatet læses først fra `SSL_CERT_FILE`; ellers sondres almindelige systemcertifikatbunde (Debian, RHEL, Alpine og andre stier) sekventielt, med endeligt fallback til `SSL_CERT_DIR`-kataloget.

## Kendte begrænsninger

- `repl slot-status` udskriver den rå LSN fra `pg_replication_slots`; ende-til-ende-latens for `pgoutput` og TiKV `ResolvedTs` kræver en direkte forbindelse til TiKV/CDC-køretiden, som denne CLI ikke opretter.
- `doctor` rapporterer PD, keyspace, det samlede antal regioner, lagres sundhed (inklusive den `slow_score`, som PD offentliggør) samt tilgængeligheden af PG-porten; regionfordeling pr. tabel og detektion af hotspots kræver yderligere PD-statistikgrænseflader.

## Test

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testdækning:

- `clap_args`-parsning, `serde_nt`-konfigurationsprioritet, `--sslmode` / `--no-tls` samt formatering af `role@org`-mål.
- SQL-generering, varighedsparsning, JSON/CSV-formatering samt logik til hash-chunking.
- En letvægtsmock-responder til PG Wire bygget på en `pg/net`-lytter: klartekst- og SCRAM-SHA-256-godkendelse, `shell -c`, validering af DDL-gennemførsel for `billing current` og `org create` samt passthrough af `42501`.
- `sslmode=allow` opretter forbindelsen igen og opgraderer til TLS, efter at klartekst er afvist med `28000`; forbindelsen kan genbruges efter en `hash_page`-fejl.
- Simulerer PD- og PG-slutpunkter for at verificere, at `doctor` returnerer en exitkode, der ikke er nul, når en Store er offline eller overbelastet, regionantallet mangler, eller den krævede TLS afvises.
