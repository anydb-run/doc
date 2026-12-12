# anydb_cli

`anydb` er anydbs enhedlige kommandolinjeindgang: Den er både en interaktiv PostgreSQL v3-klient implementeret udelukkende i Rust og et alt-i-et driftsværktøj til lejere, databaser, roller, replikering og fakturering. Binærfilen hedder `anydb`, crate-navnet er `anydb_cli`, og den undgår bevidst at have en afhængighed af `app/embed`, så den kan bygges sideløbende med den indlejrede motor.

Protokol laget genbruger direkte [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)s pakkeopdeling og TLS-overførsel samt [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)s startpakker, SCRAM-SHA-256 og kodning/afkodning af `RowDescription` og `DataRow`. Keyspace- og inspektionskommandoer tilgås via PD HTTP API v2 uden at skulle starte TiKV-klientens runtime.

## Funktioner

- Single-core `hio`-runtime; forbindelser, TLS og PD HTTP-anmodninger håndteres alle på den aktuelle kerne, uden delt tilstand mellem tråde.
- `clap_args` står for kommandolinjeparsing og understøtter automatisk `--version` / `--help`; hver underkommando har sin egen hjælpeside.
- `serde_nt` læser NestedText-konfigurationer; prioriteringsrækkefølgen er fast: kommandolinje > miljøvariabler > `.nt` > standardværdier.
- Godkendelse understøtter cleartext, MD5 og SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` og `--no-tls` styrer overførselssikkerheden; `--no-tls` har højeste prioritet.
- Resultater udskrives konsekvent som justeret tabel, CSV eller JSON; i JSON bevares heltal, flydende tal og booleske værdier som deres oprindelige typer, mens resten udskrives som strenge.
- Når serveren returnerer `42501`, afslutter processen med en ikke-nul afgangskode og udskriver en håndterbar HINT.

## Bygning og kørsel

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Man kan også køre den direkte:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globale valgmuligheder

| Valgmulighed | Beskrivelse |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd-adresse, standard `127.0.0.1` |
| `--port <PORT>` | Port, standard `5432` |
| `--user <USER>` | Loginrolle; kan skrives som `role@tenant` |
| `--password <PASSWORD>` | Adgangskode; hvis ikke angivet, læses `PGPASSWORD` |
| `--database <DATABASE>` | Måldatabase |
| `--tenant <TENANT>` | Sessionens lejer; har forrang frem for lejeren i `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Præfiks til API v2-keyspace, standard `anydb` |
| `--pd <PD>` | PD HTTP-adresse, standard `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Tvinger klartekst og ignorerer `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, standard `table` |
| `--config <PATH>` | Læser `.nt`-konfigurationsfil |

En eksplicit angivet `--keyspace-prefix` sendes til anydbd som startparameteren `keyspace` og bruges samtidig af `keyspace` / `doctor`-underkommandoerne til at tilgå PD API v2.

Loginroutningen er afstemt med `pg/server`:

1. `--tenant` videregives via startparameteren `tenant` og `options=-c tenant=...`.
2. `--user role@tenant` overlader den sammensatte rollenavn direkte til serveren at fortolke.
3. TLS SNI bruger `--host`; når certifikater overskrives ifølge `<tenant>.domain`-konventionen, udleder serveren lejeren ud fra det venstreste label.

## Konfigurationsfil

Eksempel på NestedText-konfiguration:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` bruges kun som fallback for `statement_timeout`, når der ved `tenant create` / `tenant set-timeout` ikke eksplicit angives nogen timeout-parameter. CLI'en pålægger ingen global hård grænse; den endelige begrænsning er den mindste ikke-nul-værdi blandt lejer, database, rolle og session.

## Underkommandoer

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` kan gentages. I interaktiv tilstand afsluttes sætninger med `;`, og `\q`, `quit` eller `exit` afslutter programmet. `RowDescription` og `DataRow` afkodes direkte af protokol laget; tabeltilstanden samler rækker for at beregne kolonnebredder, mens CSV / JSON også understøttes.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` indlæser som standard kun; hvis keyspace mangler, tilføjes `--auto-create`, så `POST /pd/api/v2/keyspaces` udføres. `state` returnerer en ikke-nul afgangskode, hvis status ikke er `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` udfører `SET anydb.tenant` i den aktuelle session, men ændringen beholdes ikke efter processens afslutning; efterfølgende kommandoer skal eksplicit angive `--tenant acme`.

Timeoutparametre understøtter suffikserne `ms`, `s`, `m`, `h` og `d` og genererer `CREATE TENANT ... WITH (...)` eller `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Når `SET` overskrider den aktuelle lejers grænse eller sætter en grænse inden for lejeren til `0`, returnerer serveren `42501`; CLI'en viser den ubehandlet og anbefaler at sænke værdien eller kontakte `TenantAdmin`. `RESET` får underliggende lag til igen at arve lejerens grænser.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roller gemmes i `SYS_META_ROLE` (fysisk tabel 14) og isoleres efter lejer; roller med samme navn er usynlige i andre lejere. `--conn-limit` og timeoutgrænserne er ligeledes underlagt lejerens øvre grænse.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` udfører keyset-sideinddeling efter `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) og beregner strømbaseret en deterministisk 256-bit XOF-hash (`ihash`) række for række med et hukommelsesforbrug på O(1). For hvert blok sammenlignes antallet af rækker og hashen; ved den første afvigelse udskrives antallet af validerede rækker, og der returneres en exitkode ulig nul. `--sslmode` / `--no-tls` gælder for begge ender samtidigt.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Læseforespørgsler på `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` og `pg_billing_usage_daily`. Når `export` anvendes med global formatindstillingen `table`, skifter den automatisk til CSV; JSON kan eksporteres med `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Kontrollerer efter tur PD-versionen, API v2 keyspace-status, antallet af regioner, listen over stores (inklusive `slow_score`, hvis PD tilvejebringer den) samt klartekstforbindelsen til PostgreSQL-porten og svaret på `SSLRequest`. Hvis sondning af PD, TiKV (antal regioner eller store-status) eller PostgreSQL mislykkes, eller hvis keyspace mangler, ikke er aktiveret, en store er offline, er et tombstone til stede, eller `slow_score` er højere end 1, returneres en exitkode ulig nul; den fulde diagnosticeringsoutput udskrives stadig.

## TLS-beskrivelse

- `disable`: Udsender kun klartekst-`StartupMessage`.
- `allow`: Udsender først klartekst-`StartupMessage`; hvis serveren afviser (f.eks. med `28000`), oprettes forbindelsen på ny, og TLS opgraderes via `SSLRequest`. Overensstemmer med libpq.
- `prefer`: Udsender først `SSLRequest`; hvis serveren accepterer, opgraderes TLS, hvis den afviser eller håndtrykket fejler, falder den tilbage til klartekst.
- `require`: TLS-opgradering er obligatorisk, men certifikater valideres ikke (semantikken er identisk med libpq).
- `verify-ca`: Validerer certifikatkæden, men ikke værtnavnet; `verify-full`: Validerer både certifikatkæden og værtnavnet. Rodcertifikater læses først fra `SSL_CERT_FILE`; ellers søges der efter almindelige systembundler (stier til Debian, RHEL, Alpine osv.), og til sidst falder den tilbage på kataloget `SSL_CERT_DIR`.

## Kendte begrænsninger

- `repl slot-status` udskriver den oprindelige LSN fra `pg_replication_slots`; ende-til-ende-forsinkelsen for `pgoutput` og TiKV's `ResolvedTs` kræver en direkte forbindelse til TiKV/CDC-køretiden, som denne CLI ikke opretter.
- `doctor` oplyser status for PD, keyspace, det samlede antal regioner, stores helbred (inklusive den af PD offentliggjorte `slow_score`) samt tilgængeligheden af PG-porten; regionfordeling og hotspots per tabel kræver yderligere PD-statistik-API'er.

## Tests

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testdækning:

- `clap_args`-parsning, konfigurationsprioriteter for `serde_nt`, `--sslmode` / `--no-tls` samt formatering af mål i formatet `role@tenant`.
- SQL-generering, tidsberegning, JSON/CSV-formatering samt logik for hashblokke.
- En letvægts mock-PG Wire-responder opbygget med en `pg/net`-lytter: klartekst- og SCRAM-SHA-256-godkendelse, `shell -c`, `billing current`, DDL for `tenant create` valideres ordret, og `42501` videresendes gennemsigtigt.
- `sslmode=allow` opretter en ny forbindelse og opgraderer til TLS, efter at klartekstforbindelsen er afvist med `28000`; forbindelsen kan fortsat genbruges, hvis `hash_page` fejler.
- Simulerer PD- og PG-endepunkter og verificerer, at `doctor` returnerer en exitkode ulig nul, når en store er offline eller under høj belastning, antallet af regioner mangler, eller obligatorisk TLS afvises.
