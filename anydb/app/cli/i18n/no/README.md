# anydb_cli

`anydb` er den enhetlige kommandolinje-inngangen til anydb: Den er både en ren Rust-basert interaktiv klient for PostgreSQL v3 og et omfattende drifts- og vedlikeholdsverktøy for organisasjoner, databaser, roller, replikering og fakturering. Den binære filen heter `anydb`, crate-en heter `anydb_cli`, og man unngår bevisst å avhenge av `app/embed` slik at den kan bygges parallelt med den innebygde motoren.

Protokollaget gjenbruker direkte rammformatet og TLS-overføringen fra [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), samt kodingen og dekodingen av startpakker, SCRAM-SHA-256, `RowDescription` og `DataRow` fra [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Nøkkelrom og helsekontrollkommandoer nås via PD HTTP API v2, uten at det er nødvendig å starte TiKV-klientens kjøretid.

## Funksjoner

- Under en enkeltkjernetidsløp for `hio` behandles forbindelser, TLS og PD HTTP-forespørsler på den aktuelle kjernen, og ingen tilstand deles mellom trådene.
- `clap_args` håndterer kommandolinjeparsing og støtter automatisk tilgang til `--version` / `--help`; hver underkommando har sin egen hjelpeside.
- `serde_nt` brukes til å lese NestedText-konfigurasjoner; prioriteringsrekkefølgen er fast: kommandolinje > miljøvariabler > `.nt`-fil > standardverdier.
- Godkjenning støtter klartekst, MD5 og SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` og `--no-tls` brukes til å styre sikkerheten i overføringen; `--no-tls` har høyest prioritet.
- Resultater returneres konsekvent som en justert tabell, CSV eller JSON. I JSON beholdes heltall, flyttall og booleske verdier som sine opprinnelige typer, mens alle andre verdier returneres som strenger.
- Når serveren returnerer `42501`, avsluttes prosessen med en ikke-null-avslutningskode og skriver ut et operasjonelt HINT-tilbud.

## Bygg og kjør

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Du kan også kjøre direkte:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globale alternativer

| Alternativ | Beskrivelse |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd-adresse, standard `127.0.0.1` |
| `--port <PORT>` | Port, standard `5432` |
| `--user <USER>` | Logg inn på en rolle; kan skrives som `role@org` |
| `--password <PASSWORD>` | Passord; hvis det ikke oppgis, leses `PGPASSWORD` |
| `--database <DATABASE>` | Måldatabase |
| `--org <ORG>` | Øktorganisasjon; har høyere prioritet enn organisasjonen i `role@org` |
| `--keyspace-prefix <PREFIX>` | Forprefiks for nøkkelrommet i API v2, standard `anydb` |
| `--pd <PD>` | PD HTTP-adresse, standard `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Tving bruk av klartekstoverføring og ignorer `sslmode` |
| `--format <FORMAT>` | `table`, `json` eller `csv`; standard `table` |
| `--config <PATH>` | Leser en `.nt`-konfigurasjonsfil |

En eksplisitt oppgitt `--keyspace-prefix` sendes som startparameteren `keyspace` til anydbd, og brukes også av underkommandoene `keyspace` / `doctor` til å få tilgang til PD API v2.

Innloggingsrutingen er identisk med `pg/server`:

1. `--org` sendes via startparameteren `org` og `options=-c org=...`.
2. `--user role@org` sender det sammensatte rollenavnet direkte til serveren for fortolkning.
3. TLS SNI bruker `--host`; når sertifikatet dekker avtalen `<org>.domain`, analyserer serveren org fra den venstremerket etiketten.

## Konfigurasjonsfiler

Eksempel på NestedText-konfigurasjon:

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

`default_org_timeout` brukes bare som reserveverdi for `statement_timeout` når det ikke er oppgitt en eksplisitt timeout-parameter i `org create` / `org set-timeout`. CLI-en har ingen global, fast øvre grense; den gjeldende begrensningen er den minste ikke-null-verdien på organisasjons-, database-, rolle- og øktnivå.

## Underkommandoer

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` kan brukes flere ganger. I interaktiv modus slutter setninger med `;`, og `\q`, `quit` eller `exit` avslutter økten. `RowDescription` og `DataRow` analyseres direkte av protokollaget; tabellmodus samler inn rader for å beregne kolonnebredder; CSV- og JSON-formater støttes også.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` utfører som standard bare lasting; hvis keyspace ikke finnes, kan `--auto-create` legges til for å sende en `POST /pd/api/v2/keyspaces`-forespørsel. Når tilstanden ikke er `ENABLED`, returnerer `state` en ikke-null-avslutningskode.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` utfører `SET anydb.org` i den aktuelle økten, men denne innstillingen bevares ikke etter at prosessen avsluttes; påfølgende kommandoer bør eksplisitt oppgi `--org acme`.

Timeout-parametere støtter suffiksene `ms`, `s`, `m`, `h` og `d`, og genererer `CREATE ORG ... WITH (...)` eller `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Når `SET` overskrider den aktuelle organisasjonens grense, eller når en intern grense for organisasjonen settes til `0`, returnerer serveren `42501`; CLI-en viser feilen uendret og anbefaler å senke verdien eller kontakte `OrgAdmin`. `RESET` får underlagene til å arve organisasjonens grense på nytt.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roller lagres i `SYS_META_ROLE` (fysisk tabell 14) og er isolert per organisasjon; roller med samme navn er ikke synlige i andre organisasjoner. `--conn-limit` og timeout-grensene er også underlagt organisasjonens grenser.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` utfører sidevise nøkkelromsforespørsler med `ORDER BY <pk>` (det vil si `WHERE (pk...) > (last_pk...)`) og beregner en 256-biters deterministisk XOF-hashing (`ihash`) ved å strømme rad for rad med O(1)-minnebruk. For hvert blokk sammenlignes antall rader og hashverdien; ved den første avvikelsen skrives antallet verifiserte rader ut, og en ikke-null-avslutningskode returneres. `--sslmode` / `--no-tls` brukes på begge ender.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Bare read-only queries against `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` and `pg_billing_usage_daily`. When the global format is `table`, `export` automatically falls back to CSV; use `--format json` to export as JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Checks the PD version, API v2 keyspace status, region count, and store list (and `slow_score` as well if PD provides it) in sequence, as well as the plaintext connection and `SSLRequest` response on the PostgreSQL port. The program returns a non-zero exit code when probing PD, TiKV (region count or store status), or PostgreSQL fails, or when a keyspace is missing/disabled, a store is offline/tombstoned, or `slow_score` exceeds 1; however, the full diagnostic output is still generated.

## TLS notes

- `disable`: Sends only a plaintext `StartupMessage`.
- `allow`: Sends a plaintext `StartupMessage` first; if the server rejects it (e.g. returns `28000`), reconnects and upgrades to TLS via `SSLRequest`. Consistent with libpq behaviour.
- `prefer`: Sends `SSLRequest` first; if the server accepts, upgrades to TLS; if rejected or the handshake fails, falls back to a plaintext connection.
- `require`: TLS upgrade is mandatory, but certificates are not verified (consistent with libpq semantics).
- `verify-ca`: Validates the certificate chain but not the hostname; `verify-full`: Validates both the certificate chain and the hostname. Root certificates are first read from `SSL_CERT_FILE`; if not found, common system certificate bundles are tried in sequence (Debian, RHEL, Alpine, and other paths), with a final fallback to the `SSL_CERT_DIR` directory.

## Known limitations

- `repl slot-status` outputs the raw LSN from `pg_replication_slots`; end-to-end latency between `pgoutput` and TiKV `ResolvedTs` requires a direct connection to the TiKV/CDC runtime, which this CLI does not establish.
- `doctor` reports on PD, keyspace, total region count, store health (including `slow_score` provided by PD), and PG port reachability; per-table region distribution and hotspot detection require additional PD statistics interfaces.

## Tester

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Test coverage:

- `clap_args` parsing, `serde_nt` configuration precedence, `--sslmode` / `--no-tls`, and the `role@org` target format.
- SQL generation, duration parsing, JSON/CSV formatting, and hash-chunking logic.
- A lightweight PG Wire mock responder built on the `pg/net` listener: supports plaintext and SCRAM-SHA-256 authentication, `shell -c`, `billing current`, DDL pass-through verification for `org create`, and `42501` pass-through.
- With `sslmode=allow`, after a plaintext connection is rejected with a `28000` error, it reconnects and upgrades to TLS; even if a `hash_page` error occurs, the connection remains reusable.
- Simulates PD and PG endpoints to verify that `doctor` returns a non-zero exit code when a store is offline or overloaded, region counts are missing, or the required TLS is rejected.
