# anydb_cli

`anydb` er den enhetlige kommandolinje-inngangen til anydb: Den er både en interaktiv PostgreSQL v3-klient implementert utelukkende i Rust, og et alt-i-ett-driftsverktøy for leietakere, databaser, roller, replikering og fakturering. Binærfilen heter `anydb`, crate-navnet er `anydb_cli`, og den unngår bevisst å avhenge av `app/embed`, slik at den kan bygges parallelt med den innebygde motoren.

Protokollaget gjenbruker direkte rammeverk og TLS-overføring fra [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), samt oppstarts-pakker, SCRAM-SHA-256, `RowDescription` og `DataRow`-koding/avkoding fra [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Keyspace- og inspeksjonskommandoer nås via PD HTTP API v2, uten at det kreves at TiKV-klientkjøretiden startes.

## Funksjoner

- En enkeltkjernetidsløp `hio` håndterer forbindelser, TLS og PD HTTP-forespørsler på den aktuelle kjernen, uten delt tilstand mellom tråder.
- `clap_args` håndterer kommandolinjeparsing og støtter automatisk `--version` / `--help`; hver underkommando har sin egen hjelpeside.
- `serde_nt` leser NestedText-konfigurasjonen; prioriteringsrekkefølgen er fast: kommandolinje > miljøvariabler > `.nt` > standardverdier.
- Godkjenning støtter cleartext, MD5 og SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` og `--no-tls` styrer sikkerheten i overføringen; `--no-tls` har høyest prioritet.
- Resultater skrives konsekvent som justerte tabeller, CSV eller JSON; i JSON beholdes heltall, flyttall og booleske verdier som sine opprinnelige typer, mens alt annet skrives som strenger.
- Når `42501` returneres av serveren, avsluttes prosessen med en ikke-null-utgangskode og skriver ut en handlingsorientert HINT.

## Bygging og kjøring

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Den kan også kjøres direkte:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globale alternativer

| Alternativ | Beskrivelse |
| --- | --- |
| `--host <HOST>` | PostgreSQL-/anydbd-adresse, standard `127.0.0.1` |
| `--port <PORT>` | Port, standard `5432` |
| `--user <USER>` | Innloggingsrolle, kan skrives som `role@tenant` |
| `--password <PASSWORD>` | Passord; hvis det ikke oppgis, leses `PGPASSWORD` |
| `--database <DATABASE>` | Måldatabase |
| `--tenant <TENANT>` | Øktleietaker; har prioritet over leietakeren i `role@tenant` |
| `--keyspace-prefix <PREFIX>` | API v2-prefix for keyspace, standard `anydb` |
| `--pd <PD>` | PD HTTP-adresse, standard `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Tvinger klartekst og ignorerer `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, standard `table` |
| `--config <PATH>` | Leser `.nt`-konfigurasjonsfil |

Et eksplisitt oppgitt `--keyspace-prefix` sendes til anydbd som oppstartsparameteren `keyspace`, og er samtidig tilgjengelig for underkommandoene `keyspace` / `doctor` når de ringer PD API v2.

Innloggingsrutingen er justert mot `pg/server`:

1. `--tenant` overføres via oppstartsparameteren `tenant` og `options=-c tenant=...`.
2. `--user role@tenant` sender det sammensatte rollenavnet direkte til serveren for fortolkning.
3. TLS SNI bruker `--host`; når sertifikater overskrives i samsvar med avtalen `<tenant>.domain`, henter serveren leietakeren ut fra den ytterste venstre etiketten.

## Konfigurasjonsfil

Eksempel på NestedText-konfigurasjon:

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

`default_tenant_timeout` brukes bare som fallback for `statement_timeout` når ingen timeout-verdier uttrykkelig oppgis i `tenant create` / `tenant set-timeout`. CLI-en pålegger ingen global absolutt øvre grense; den endelige grensen bestemmes ved å ta den minste ikke-null-verdien blant leietaker, database, rolle og økt.

## Underkommandoer

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` kan brukes flere ganger. I interaktiv modus avsluttes setninger med `;`, og `\q`, `quit` eller `exit` avslutter programmet. `RowDescription` og `DataRow` parses direkte av protokollaget; tabellmodus samler inn radene for å beregne kolonnebredder, og CSV / JSON støttes på samme måte.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` laster som standard bare; hvis det mangler, legges `--auto-create` til og `POST /pd/api/v2/keyspaces` kjøres. `state` returnerer en ikke-null-utgangskode dersom tilstanden ikke er `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` utfører `SET anydb.tenant` i den aktuelle økten, men endringen bevares ikke etter at prosessen avsluttes; påfølgende kommandoer må eksplisitt oppgi `--tenant acme`.

Timeout-verdier støtter suffiksene `ms`, `s`, `m`, `h` og `d`, og genererer `CREATE TENANT ... WITH (...)` eller `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Når `SET` overskrider grensen for den aktuelle leietakeren, eller setter en grense innenfor leietakeren til `0`, returnerer serveren `42501`; CLI-en viser dette uendret og anbefaler å redusere verdien eller kontakte `TenantAdmin`. `RESET` får underliggende lag igjen å arve leietakerens grense.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roller lagres i `SYS_META_ROLE` (fysisk tabell 14) og isoleres per leietaker; roller med samme navn er usynlige i andre leietakere. `--conn-limit` og timeout-grensene er også underlagt leietakerens tak.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` utfører keyset-sidering i henhold til `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), beregner en deterministisk 256-bit XOF-hash (`ihash`) strømbasert rad for rad, og har O(1) minnebruk. For hver blokk sammenlignes antall rader og hashen; ved den første avvikelsen skrives antallet validerede rader ut og en ikke-null avslutningskode returneres. `--sslmode` / `--no-tls` gjelder for begge ender samtidig.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Bare-les-spørringer mot `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` og `pg_billing_usage_daily`. `export` skifter automatisk til CSV når globalt format er `table`; JSON kan eksporteres med `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Sjekker sekvensielt PD-versjon, API v2-keyspaces status, antall regioner, listen over lagringsenheter (inkludert `slow_score` dersom PD tilbyr den) samt klarteksttilkobling og `SSLRequest`-respons for PostgreSQL-porten. Returnerer ikke-null avslutningskode når utforsking av PD, TiKV (antall regioner eller lagringsenhetens status) eller PostgreSQL mislykkes, og når keyspace mangler, er deaktivert, en lagringsenhet er frakoblet, har gravsteinmerke eller `slow_score` er høyere enn 1. Diagnoseresultatene skrives likevel fullstendig ut.

## TLS-beskrivelse

- `disable`: Sender kun klartekst-`StartupMessage`.
- `allow`: Sender først klartekst-`StartupMessage`; når serveren avslår (f.eks. `28000`), tilkobles det på nytt og TLS oppgraderes via `SSLRequest`. Samsvarer med libpq.
- `prefer`: Sender først `SSLRequest`; dersom serveren godtar det, oppgraderes TLS. Ved avslag eller mislykket håndtrykk tilbakestilles til klartekst.
- `require`: Må oppgradere TLS, men validerer ikke sertifikatet (samsvarer med libpq-semantikk).
- `verify-ca`: Validerer sertifikatkjeden, men ikke vertsnavnet; `verify-full`: Validerer både sertifikatkjeden og vertsnavnet. Rotcertifikatet leses foretrukket fra `SSL_CERT_FILE`; ellers søkes vanlige systembundler (stier for Debian, RHEL, Alpine osv.) gjennom én etter én, og som siste tilbakeleggelse brukes `SSL_CERT_DIR`-katalogen.

## Kjente grenser

- `repl slot-status` skriver ut den råe LSN-verdien fra `pg_replication_slots`; ende-til-ende-forsinkelse for `pgoutput` og TiKV `ResolvedTs` krever direkte tilkobling til TiKV/CDC-kjøretiden – denne CLI-en oppretter ikke denne tilkoblingen.
- `doctor` rapporterer om PD, keyspace, totalt antall regioner, lagringsenhetenes helse (inkludert `slow_score` som PD eksponerer) og tilgjengelighet for PG-porten; regional fordeling og hotspots per tabell krever ytterligere PD-statistikkgrensesnitt.

## Tester

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testdekning:

- `clap_args`-parsing, `serde_nt`-konfigurasjonsprioritering, `--sslmode` / `--no-tls` og formatering av `role@tenant`-mål.
- SQL-generering, varighetsparsing, JSON/CSV-formatering og logikk for hashing i blokker.
- En lettvekts mock PG Wire-responder opprettet med `pg/net`-lytteren: klartekst- og SCRAM-SHA-256-autentisering, `shell -c`, `billing current`, `tenant create` DDL valideres ordrett, samt `42501`-gjennomføring.
- `sslmode=allow` tilkobler på nytt og oppgraderer til TLS etter at klartekst er avslått med `28000`; tilkoblingen kan fortsatt gjenbrukes etter en `hash_page`-feil.
- Simulerer PD- og PG-endepunkter og verifiserer at `doctor` returnerer ikke-null avslutningskode når en lagringsenhet er frakoblet eller overbelastet, antall regioner mangler, eller obligatorisk TLS avslås.
