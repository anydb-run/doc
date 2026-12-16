# anydb_cli

`anydb` er det enhetlige kommandolinjeinngangspunktet for anydb: det er både en ren Rust-basert interaktiv klient for PostgreSQL v3 og et komplett driftsverktøy for organisasjoner, databaser, roller, replikering og fakturering. Binærfilen heter `anydb`, crate-en heter `anydb_cli`, og den unngår bevisst å avhenge av `app/embed` slik at den kan bygges parallelt med den innebygde motoren.

Protokollaget gjenbruker direkte rammeverk og TLS-transport fra [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), samt oppstartspakker, SCRAM-SHA-256, `RowDescription` og koding/avkoding av `DataRow` fra [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Kommandoer for nøkkelrom og helsetjekker tilgås via PD HTTP API v2 og krever ikke at TiKV-klientkjøretiden startes.

## Funksjoner

- På en `hio`-kjøring med én kjerne håndteres forbindelser, TLS og PD HTTP-forespørsler alle på den aktuelle kjernen, uten delt tilstand mellom tråder.
- `clap_args` håndterer kommandolinjeparsing og støtter automatisk `--version` / `--help`; hver underkommando har sin egen dedikerte hjelpeside.
- `serde_nt` leser NestedText-konfigurasjon; prioriteringen er fast: kommandolinje > miljøvariabler > `.nt` > standardverdier.
- Autentisering støtter klartekst, MD5 og SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` og `--no-tls` styrer transportsikkerhet; `--no-tls` har høyest prioritet.
- Resultater skrives konsekvent ut som justerte tabeller, CSV eller JSON; i JSON beholder heltall, flyttall og booleske verdier sine opprinnelige typer, mens alle andre verdier sendes ut som strenger.
- Når `42501` returneres av serveren, avsluttes prosessen med en ikke-null-kode og skriver ut en handlingsorientert HINT.

## Bygg og kjør

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Du kan også kjøre den direkte:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globale alternativer

| Alternativ | Beskrivelse |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd-adresse, standard `127.0.0.1` |
| `--port <PORT>` | Port, standard `5432` |
| `--user <USER>` | Innloggingsrolle, som kan skrives som `rolle@organisasjon` |
| `--password <PASSWORD>` | Passord; hvis ikke oppgitt, leses `PGPASSWORD` |
| `--database <DATABASE>` | Måldatabase |
| `--org <ORG>` | Sessjonsorganisasjon; har forrang fremfor organisasjonen i `rolle@organisasjon` |
| `--keyspace-prefix <PREFIX>` | Nøkkelromsprefiks for API v2, standard `anydb` |
| `--pd <PD>` | PD HTTP-adresse, standard `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Tving klartekst, ignorer `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; standard `table` |
| `--config <PATH>` | Leser en `.nt`-konfigurasjonsfil |

En eksplisitt angitt `--keyspace-prefix` sendes til anydbd som oppstartsmaskinparameteren `keyspace` og brukes samtidig av underkommandoene `keyspace` / `doctor` for å få tilgang til PD API v2.

Innloggingsrutingen er tilpasset `pg/server`:

1. `--org` sendes via oppstartsmaskinparameteren `org` og `options=-c org=...`.
2. `--user role@org` sender det sammensatte rollenavnet direkte til serveren for oppløsning.
3. TLS SNI bruker `--host`; når et sertifikat overstyrer `<org>.domain`-konvensjonen, løser serveren opp org fra den venstreste etiketten.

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

`default_org_timeout` fungerer som en reserveverdi for `statement_timeout` bare når ingen timeout-parametere er eksplisitt angitt i `org create` / `org set-timeout`. Kommandolinjeverktøyet pålegger ingen global hard grense; den effektive grensen er den minste ikke-null-verdien på tvers av org-, database-, rolle- og sesjonslagene.

## Underkommandoer

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` kan gjentas. I interaktiv modus avsluttes setninger med `;`, og `\q`, `quit` eller `exit` avslutter sesjonen. `RowDescription` og `DataRow` analyseres direkte av protokollaget; tabellmodus samler inn rader for å beregne kolonnebredder; CSV / JSON støttes også.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` utfører som standard bare lasting; hvis keyspace mangler, legg til `--auto-create` for å sende en `POST /pd/api/v2/keyspaces`-forespørsel. `state` returnerer en ikke-null utgangskode når tilstanden ikke er `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` utfører `SET anydb.org` i den gjeldende sesjonen og vedvarer ikke etter at prosessen avsluttes; etterfølgende kommandoer bør eksplisitt angi `--org acme`.

Tidsutløpsparametrene støtter suffiksene `ms`, `s`, `m`, `h` og `d` og genererer `CREATE ORG ... WITH (...)` eller `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Når `SET` overskrider den gjeldende org-grensen eller setter en org-internal grense til `0`, returnerer serveren `42501`; CLI-en viser den som den er og foreslår å senke verdien eller kontakte `OrgAdmin`. `RESET` får datterlaget til å arve org-grensen på nytt.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roller lagres i `SYS_META_ROLE` (fysisk tabell 14) og er isolert per org; en rolle med samme navn er usynlig i andre org-er. `--conn-limit` og tidsutløpsgrenser begrenses på samme måte av org-taket.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` utfører nøkkelsett-paginering via `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) og beregner en 256-biters deterministisk XOF-hash (`ihash`) strømmende, rad for rad, med O(1)-minnebruk. Hver blokk sammenligner antall rader og hashen; den første avvikelsen skriver ut antallet verifiserte rader og returnerer en ikke-null-utgangskode. `--sslmode` / `--no-tls` gjelder for begge ender samtidig.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Lesbare spørringer mot `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` og `pg_billing_usage_daily`. `export` går automatisk tilbake til CSV når det globale formatet er `table`; bruk `--format json` for å eksportere som JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Kontrollerer sekvensielt PD-versjon, API v2-keyspaces-status, antall regioner, listen over lagringsenheter (inkludert `slow_score` dersom PD oppgir den) og klartekst-tilkobling samt `SSLRequest`-respons på PostgreSQL-porten. En ikke-null-utgangskode returneres når PD-, TiKV- (antall regioner eller lagringsenhetstatus) eller PostgreSQL-undersøkelsene mislykkes, eller når en keyspace mangler eller er deaktivert, en lagringsenhet er frakoblet eller tombstoned, eller `slow_score` overstiger 1; den komplette diagnostiske utdataen produseres likevel.

## TLS-merknader

- `disable`: Sender bare en klartekst-`StartupMessage`.
- `allow`: Sender først en klartekst-`StartupMessage`; dersom serveren avviser den (f.eks. `28000`), kobles forbindelsen på nytt og oppgraderes til TLS via `SSLRequest`. Samsvarer med libpq.
- `prefer`: Sender `SSLRequest` først; oppgraderer til TLS dersom serveren godtar, og går tilbake til klartekst dersom den avvises eller håndtrykket mislykkes.
- `require`: TLS-oppgradering er obligatorisk, men sertifikatet valideres ikke (samsvarer med libpq-semantikken).
- `verify-ca`: Validerer sertifikatkjeden, men ikke vertsnavnet; `verify-full`: validerer både kjeden og vertsnavnet. Rotsertifikatet leses først fra `SSL_CERT_FILE`; ellers undersøkes vanlige systempakker (Debian, RHEL, Alpine og andre stier) sekvensielt, med `SSL_CERT_DIR`-katalogen som siste fallback.

## Kjente begrensninger

- `repl slot-status` skriver ut den rå LSN-verdien fra `pg_replication_slots`; ende-til-ende-latens for `pgoutput` og TiKV `ResolvedTs` krever en direkte tilkobling til TiKV/CDC-runtime, noe denne CLI-en ikke etablerer.
- `doctor` rapporterer PD, keyspace, totalt antall regioner, helse for lagringsenhetene (inkludert `slow_score` som PD eksponerer) og tilgjengelighet til PG-porten; regionfordeling per tabell og oppdagelse av hotspots krever ytterligere PD-statistikkgrensesnitt.

## Tester

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testdekning:

- `clap_args`-parsing, prioritering for `serde_nt`-konfigurasjon, `--sslmode` / `--no-tls` og formatering av `role@org`-mål.
- SQL-generering, parsing av varighet, JSON/CSV-formatering og logikk for hasjoppdeling.
- En lettvekts mock-PG Wire-responder bygget på en `pg/net`-lytter: autentisering med klartekst og SCRAM-SHA-256, `shell -c`, validering av DDL-videreformidling for `billing current` og `org create`, samt videreføring av `42501`.
- `sslmode=allow` kobler på nytt og oppgraderer til TLS etter at klartekst er avvist med `28000`; forbindelsen kan fortsatt gjenbrukes etter en `hash_page`-feil.
- Simulerer PD- og PG-sluttpunkter for å verifisere at `doctor` returnerer en ikke-null-utgangskode når en Store er frakoblet eller overbelastet, antallet regioner mangler, eller nødvendig TLS avslås.
