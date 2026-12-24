# anydb_cli

`anydb` er det samlde kommandoradlinjegangspunktet for anydb: det er både ein rein Rust-basert interaktiv klient for PostgreSQL v3 og eit omfattande operasjonsverktøy for organisasjonar, databasar, roller, replisering og fakturering. Binærfila er kalla `anydb`, crate er kalla `anydb_cli`, og den unngår bevisst avhengigheit av `app/embed` slik at den kan byggjast parallelt med den innebygde motoren.

Protokollaget gjenbruker direkte rammeformatet og TLS-overføringa frå [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), samt koding/avkoding av startpakkar, SCRAM-SHA-256, `RowDescription` og `DataRow` frå [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Nøkkelroms- og helsetestkommandoar utførast via PD HTTP API v2, utan å starta TiKV-klientruntiden.

## Funksjonar

- I den enkjerne `hio`-runtiden handterst tilkoblingar, TLS og PD HTTP-forespurnadar på den gjeldande kjernen; ingen tilstand delast mellom trådane.
- `clap_args` handterer kommandoradtolking og støttar automatisk levering av `--version` / `--help`; kvar underkommando har si eiga hjelpeside.
- `serde_nt` blir brukt til å lese NestedText-konfigurasjonar; prioriteten er fastsett slik: kommandorad > miljøvariar > `.nt`-fil > standardverdi.
- Autentisering støttar klartekst, MD5 og SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` og `--no-tls` styr overføringssikkerheit; der `--no-tls` har høgste prioritet.
- Resultat visast i justert tabell, CSV eller JSON-format; i JSON bevare heiltal, flyttetal og boolske verdiar sine innebygde typar, medan alle andre verdiar gjevast som strenger.
- Når tenaren returnerer `42501`, avsluttar prosessen med ei ikkje-noll-avsluttkode og skriv ut ein handteringbar HINT-melding.

## Bygg og køyr

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Du kan òg køre det direkte:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globale alternativ

| Alternativ | Skildring |
| --- | --- |
| `--host <HOST>` | PostgreSQL-/anydbd-adresse, standard `127.0.0.1` |
| `--port <PORT>` | Port, standard `5432` |
| `--user <USER>` | Innloggingsrolle, kan skrivast som `role@org` |
| `--password <PASSWORD>` | Løyndord; om ikkje oppgitt, lesast frå `PGPASSWORD` |
| `--database <DATABASE>` | Måldatabase |
| `--org <ORG>` | Sesjonsorganisasjon; har høgare prioritet enn organisasjonen i `role@org` |
| `--keyspace-prefix <PREFIX>` | Nøkkelromsprefiks for API v2, standard `anydb` |
| `--pd <PD>` | PD HTTP-adresse, standard `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Tvingar klartekstoverføring, ignorerer `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; standard `table` |
| `--config <PATH>` | Les ein `.nt`-konfigurasjonsfil |

Eit eksplisitt oppgitt `--keyspace-prefix` vert overre som `keyspace`-startparameter til anydbd, og blir òg brukt av `keyspace` / `doctor`-underkommandoar for å aksessere PD API v2.

Rutinga for innlogging er i samsvar med `pg/server`:

1. `--org` vert overre via `org`-startparameter og `options=-c org=...`.
2. `--user role@org` vert overre med samansett rollenamn direkte til tenaren for tolking.
3. TLS SNI bruker `--host`; når sertifikatet dekkjer `<org>.domain`-konvensjonen, tolkar tenaren org ut frå venyreiste merke.

## Konfigurasjonsfiler

Døme på NestedText-konfigurasjon:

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

`default_org_timeout` vert berre brukt som tilbakefallsverdi for `statement_timeout` når ingen eksplicit timeout-parameter er oppgitt i `org create` / `org set-timeout`. CLI-setjinga har ingen globalt hardt tak; den faktiske gjeldande grensa er den minste ikkje-noll-verdien på organisasjons-, database-, rolle- og sesjonsnivå.

## Underkommandoar

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` kan brukast fleire gonger. I interaktiv modus er setningar avslutta med `;`, og `\q`, `quit` eller `exit` sluttar sesjonen. `RowDescription` og `DataRow` vert tolka direkte av protokollaget; tabellmodus samlar rader for å rekne ut kolonnebreidd; CSV/JSON-format er òg støtta.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` utfører berre lasteoperasjonen som standard; om keyspace ikkje finst, kan `--auto-create` leggjast til for å sende `POST /pd/api/v2/keyspaces`-forespurnad. Når tilstand ikkje er `ENABLED`, gjev `state` ei ikkje-noll-avsluttkode.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` utfører `SET anydb.org` i den gjeldande sesjonen, men setjinga vert ikkje bevart etter at prosessen er over; etterfølgjande kommandoar bør eksplisitt overre `--org acme`.

Timeout-parametrar støttar suffiks `ms`, `s`, `m`, `h` og `d`, og generer `CREATE ORG ... WITH (...)` eller `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Når `SET` overskrir den gjeldande organisasjonsgrensa, eller når den indre organisasjonsgrensa vert sett til `0`, returnerer tenaren `42501`; CLI viser feilen uendra og foreslår å senke verdien eller ta kontakt med `OrgAdmin`. `RESET` gjer at undernivået arvar organisasjonsgrensa på ny.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roller lagrast i `SYS_META_ROLE` (fysisk tabell 14) og er isolerte per organisasjon; roller med same namn er ikkje synlege i andre organisasjonar. `--conn-limit` og timeout-grensar er òg bundne av organisasjonsgrenser.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` utfører nøkkelsett-pagering via `ORDER BY <pk>` (dvs. `WHERE (pk...) > (last_pk...)`) og reknar 256-bit deterministisk XOF-hash (`ihash`) strøymande rad for rad med O(1) minnebruk. Kvar blokk samanliknar radetal og hash; ved første avvik skriv ho ut talet på verifiserte rader og returnerer ei ikkje-noll-avsluttkode. `--sslmode` / `--no-tls` blir brukt på begge endar.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Kvarar i berre-lese-modus mot `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` og `pg_billing_usage_daily`. Når det globale formatet er `table`, fell `export` automatisk tilbake til CSV; med `--format json` kan ein eksportere som JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Sjekkar sekvensielt PD-versjon, API v2-nøkkelromstatus, Region-tal, Store-lista (og `slow_score` om PD gir denne), samt klartekst-tilknyting til PostgreSQL-porten og `SSLRequest`-respons. Når ein PD-, TiKV- (Region-tal eller Store-status) eller PostgreSQL-sonde feilslår, eller når nøkkelrom manglar/er deaktivert, Store er offline/er gravlagt, eller `slow_score` overstig 1, returnerer programmet ein ikkje-null avslutningskode; full diagnostikkutskrift blir likevel generert.

## Merknader om TLS

- `disable`: sender berre klartekst-`StartupMessage`.
- `allow`: sender først klartekst-`StartupMessage`; om serveren avvís (t.d. svarar med `28000`), opprettest ny tilknyting og oppgradering til TLS via `SSLRequest`. Samsvar med libpq-atferd.
- `prefer`: sender først `SSLRequest`; om serveren godtek, blir det oppgradering til TLS, om han avviser eller hanskje mislukkar, fell det tilbake til klartekst-tilknyting.
- `require`: må oppgradere til TLS, men verifierer ikkje sertifikatet (samme semantikk som libpq).
- `verify-ca`: verifierer sertifikatkjeda, men ikkje vertsnamnet; `verify-full`: verifierer både sertifikatkjeda og vertsnamnet. Les først rota sertifikatar frå `SSL_CERT_FILE`; om ikkje funne, prøv vanlege systemsertifikatpakkar (Debian, RHEL, Alpine og andre stadar) før fallback til `SSL_CERT_DIR`-mappa.

## Kjende avgrensingar

- Utgangen frå `repl slot-status` er rå LSN frå `pg_replication_slots`; end-to-end-forseining for `pgoutput` og TiKV `ResolvedTs` krev direkte tilknyting til TiKV/CDC-køyringa, noko dette CLI-et ikkje opprettheld.
- `doctor` rapporterer PD, nøkkelrom, samla Region-tal, Store-helse (inkludert `slow_score` frå PD) og PG-port-nåeleg; tabell-nivå Region-fordeling og hotpunkt-deteksjon krev ekstra PD-statistiske interface.

## Testar

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testdekning:

- Parsing av `clap_args`, konfigprioritet for `serde_nt`, `--sslmode` / `--no-tls` og `role@org` målformat.
- SQL-generering, varigheits-parsing, JSON/CSV-formatering og hasjblokk-logikk.
- Lettdrive PG Wire-simuleringssvar bygd på `pg/net`-lyttar: støttar klartekst- og SCRAM-SHA-256-autentisering, `shell -c`, `billing current`, `org create` DDL-passthrough-verifisering og `42501`-passthrough.
- `sslmode=allow` gjenopprettar og oppgraderer til TLS etter at klartekst-tilknyting avvises med `28000`-feil; tilknytinga er likevel gjenbrukbar sjølv ved `hash_page`-feil.
- Simulerer PD- og PG-endepunkt for å verifisere at `doctor` returnerer ein ikkje-null avslutningskode når Store er offline eller overlasta, Region-tal manglar, eller krevd TLS avvises.
