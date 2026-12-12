# anydb_cli

`anydb` er den samla kommandolinjeinngangen til anydb: både ein interaktiv PostgreSQL v3-klient rein implementert i Rust og eit alt-i-eitt driftsverktøy for leigetarar, databasar, roller, replikering og fakturering. Det binære filnamnet er `anydb`, crate-namnet er `anydb_cli`, og prosjektet unngår medvite å vere avhengig av `app/embed`, slik at det kan byggjast parallelt med den innbygde motoren.

Protokollaget gjenbrukar direkte rammesplittinga og TLS-overføringa frå [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), samt oppstarts-pakkar, SCRAM-SHA-256, `RowDescription` og `DataRow`-kodering/avkoding frå [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Keyspace- og inspeksjonskommandoar får tilgang via PD HTTP API v2, utan at det er nødvendig å starte TiKV-klientkjøretida.

## Funksjonar

- I ein einkjerna `hio`-kjøring blir samband, TLS og PD HTTP-forespurnader handtera på den same kjerna, utan delte tilstandar mellom trådar.
- `clap_args` handterer kommandolinjeparsinga og støttar automatisk `--version` / `--help`; kvar underkommando har si eiga hjelpeside.
- `serde_nt` les NestedText-konfigurasjonar; prioriteringsrekkjefølgja er fast: kommandolinje > miljøvariablar > `.nt` > standardverdiar.
- Godkjenning støttar cleartext, MD5 og SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` og `--no-tls` styrer sikkerheita i overføringa; `--no-tls` har høgast prioritet.
- Resultata blir konsekvent skrive ut som justerte tabellar, CSV eller JSON; i JSON beheld heiltal, flyttal og booleske verdiar den opphavlege typen, medan alt anna blir skrive ut som strengar.
- Når `42501` blir returnert av tenaren, avsluttar prosessen med ein ikkje-null-utgangskode og skriv ut ein handterbar HINT.

## Bygging og køyring

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Du kan òg køyre det direkte:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globale alternativ

| Alternativ | Skildring |
| --- | --- |
| `--host <HOST>` | PostgreSQL-/anydbd-adresse, standard `127.0.0.1` |
| `--port <PORT>` | Port, standard `5432` |
| `--user <USER>` | Innloggingsrolle, kan skrivast som `role@tenant` |
| `--password <PASSWORD>` | Passord; dersom det ikkje blir oppgjeve, blir `PGPASSWORD` lese |
| `--database <DATABASE>` | Måldatabase |
| `--tenant <TENANT>` | Leigetakaren for økta; har prioritet framfor leigetakaren i `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Prefiks for API v2-keyspace, standard `anydb` |
| `--pd <PD>` | PD HTTP-adresse, standard `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Tvingar klartekst og overser `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, standard `table` |
| `--config <PATH>` | Les `.nt`-konfigurasjonsfil |

Eit uttrykksamt oppgjeve `--keyspace-prefix` blir sendt til anydbd som oppstartsparameteren `keyspace`, og er samstundes tilgjengeleg for underkommandoane `keyspace` / `doctor` når dei kallar PD API v2.

Innloggingsrutinga er samsvarende med `pg/server`:

1. `--tenant` blir overført via oppstartsparameteren `tenant` og `options=-c tenant=...`.
2. `--user role@tenant` sender det sammensette rollenamnet direkte til tenaren for fortolking.
3. TLS SNI bruker `--host`; når sertifikata følgjer konvensjonen `<tenant>.domain` og overskriv kvarandre, hentar tenaren leigetakaren frå den mest venstre etiketten.

## Konfigurasjonsfil

Døme på NestedText-konfigurasjon:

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

`default_tenant_timeout` blir berre brukt som ein sikkerheitsventil for `statement_timeout` når ingen timeout-verdiar blir oppgjevne uttrykksamt i `tenant create` / `tenant set-timeout`. CLI-en pålegg ingen global fast øvre grense; den endelege avgrensinga blir henta som den minste ikkje-null-verdien frå dei fire nivåa leigetakaren, databasen, rollen og økta.

## Underkommandoar

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` kan brukast fleire gonger. I interaktiv modus avsluttar `;` ei setning, medan `\q`, `quit` og `exit` avsluttar programmet. `RowDescription` og `DataRow` blir tolka direkte av protokollaget; tabellmodus samlar inn radene for å rekne ut kolonnebreiddene. CSV / JSON blir òg støtta.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` lastar som standard berre inn; dersom keyspace-området manglar, blir `--auto-create` lagt til, og `POST /pd/api/v2/keyspaces` blir kalla. `state` returnerer ein ikkje-null-utgangskode dersom tilstanden ikkje er `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` køyrer `SET anydb.tenant` i den gjeldande økta, men endringa blir ikkje teken vare på etter at prosessen avsluttast; følgjande kommandoar må uttrykksamt sende `--tenant acme`.

Timeout-verdiar støttar suffiksa `ms`, `s`, `m`, `h` og `d`, og genererer `CREATE TENANT ... WITH (...)` eller `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Når `SET` overskrir øvre grensa for den gjeldande leigetakaren, eller set den indre grensa for leigetakaren til `0`, returnerer tenaren `42501`; CLI-en viser feilen som han er og oppmodar om å redusere verdien eller kontakte `TenantAdmin`. `RESET` får underliggjande lag att å arve leigetakaravgrensingane.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roller blir lagrade i `SYS_META_ROLE` (fysisk tabell 14) og er isolerte per leigetakaren; roller med same namn er usynlege i andre leigetakars. `--conn-limit` og timeout-grensene er òg underlagde taket til leigetakaren.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` utfører keyset-sidering etter `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) og reknar ut ein deterministisk 256-bitars XOF-hashing (`ihash`) i strøymodus, rad for rad, med O(1) minnebruk. For kvar blokk samanliknar han talet på rader og hashinga; ved den første avvikelsen skriv han ut talet på validera rader og returnerer ein ikkje-null-utgangskode. `--sslmode` / `--no-tls` gjeld for begge endar samstundes.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Berre-les-spørsmål mot `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` og `pg_billing_usage_daily`. Når `export` nyttar globalt format `table`, går han automatisk over til CSV; JSON kan eksporterast med `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Han kontrollerer i rekkjefølgje PD-versjon, keyspace-status for API v2, tal på Regionar, Store-lista (inkludert `slow_score` dersom PD tilgjev han) og klårtekoblinga til PostgreSQL-porten samt `SSLRequest`-svaret. Dersom undersøkinga av PD, TiKV (talen på Regionar eller Store-status) eller PostgreSQL mislykkast, eller keyspace manglar, ikkje er aktivert, ein Store er frakopla, er ei gravstein eller `slow_score` er høgare enn 1, returnerer han ein ikkje-null-utgangskode, men skriv likevel ut eit fullstendig diagnostisk resultat.

## TLS-forklaring

- `disable`: Sender berre klårtekst-`StartupMessage`.
- `allow`: Sender først ein klårtekst-`StartupMessage`; dersom tenaren avviser han (til dømes med `28000`), koplar han om og oppgraderer til TLS via `SSLRequest`. Samsvarar med libpq.
- `prefer`: Sender først `SSLRequest`; dersom tenaren godtek han, oppgraderer han til TLS, elles fell han tilbake på klårtekst dersom avvisinga eller handskakinga mislykkast.
- `require`: TLS må oppgraderast, men sertifikatet blir ikkje validert (semantikken samsvarar med libpq).
- `verify-ca`: Validerer sertifikatkjeda, men ikkje vertsnamnet; `verify-full`: Validerer både sertifikatkjeda og vertsnamnet. Rotsertifikatet blir først lese frå `SSL_CERT_FILE`; elles blir vanlege systembundlar (sveitar for Debian, RHEL, Alpine osv.) undersøkte i rekkjefølgje, og til slutt fell han tilbake på katalogen `SSL_CERT_DIR`.

## Kjende avgrensingar

- `repl slot-status` skriv ut den opphavlege LSN-en frå `pg_replication_slots`; ende-til-ende-forsinkinga til `pgoutput` og `ResolvedTs` i TiKV krev ei direkte tilkopling til TiKV/CDC-køyrerunnen, og denne CLI-en opprettar ikkje ei slik tilkopling.
- `doctor` opplyser om PD, keyspace, totalt tal på Regionar, helsestatusen til Store (inkludert `slow_score` som PD gjev ut) og om PG-porten er nåbar; Region-distribusjon og varme punkt per tabell krev ekstra statistikkinterfacs frå PD.

## Testar

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testdekning:

- `clap_args`-parsing, prioriteringsrekkjefølgja for `serde_nt`-konfigurasjon, `--sslmode` / `--no-tls` og formatering av mål i stilen `role@tenant`.
- SQL-generering, tidsanalyse, JSON/CSV-formatering og logikk for hashing i blokker.
- Ein lettvekts mock-PG Wire-responser bygd med `pg/net`-lyttaren: klårtekst- og SCRAM-SHA-256-autentisering, `shell -c`, `billing current`, DDL for `tenant create` validera ordrett, og vidareføring av `42501`.
- `sslmode=allow` koplar om og oppgraderer til TLS etter at klårteksten er avvist med `28000`; tilkoplinga kan framleis gjenbrukast dersom `hash_page` feilar.
- Simulerer PD- og PG-endepunkt for å verifisere at `doctor` returnerer ein ikkje-null-utgangskode når ein Store er frakopla eller overbelast, når Region-talet manglar, eller når obligatorisk TLS blir avvist.
