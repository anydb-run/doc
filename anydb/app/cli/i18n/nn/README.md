# anydb_cli

`anydb` er det samla kommandolinjeinngangspunktet for anydb: Det er både ein interaktiv rein-Rust-klient for PostgreSQL v3 og eit komplett driftsverktøy for organisasjonar, databasar, roller, replikering og fakturering. Binærfila heiter `anydb`, crate-en heiter `anydb_cli`, og han unngår medvite å vere avhengig av `app/embed`, slik at han kan byggjast parallelt med den innebygde motoren.

Protokollaget gjenbrukar direkte raminga og TLS-transporten frå [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), og oppstarts-pakkar, SCRAM-SHA-256, `RowDescription` og koding/avkoding av `DataRow` frå [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Kommandoar for keyspaces og helsekontrollar nåast via PD HTTP API v2 og krev ikkje at TiKV-klientkjøretida startast.

## Funksjonar

- På ein `hio`-køyring med éin kjerne blir samband, TLS og PD HTTP-førespurnader handterte på den gjeldande kjernen, utan delt tilstand mellom trådar.
- `clap_args` handterer kommandolinjeparsing og støttar automatisk `--version` / `--help`; kvar underkommando har si eiga hjelpeside.
- `serde_nt` les NestedText-konfigurasjonar; prioriteringa er fastsett som kommandolinje > miljøvariablar > `.nt` > standardverdiar.
- Autentisering støttar klartekst, MD5 og SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` og `--no-tls` styrer transportsikkerheita; `--no-tls` har høgast prioritet.
- Resultat blir konsekvent skrive ut som justerte tabellar, CSV eller JSON; i JSON beheld heiltal, flyttal og booleske verdiar dei opphavlege typane sine, medan alle andre verdiar blir sende ut som strengar.
- Når `42501` blir returnert av tenaren, avsluttar prosessen med ein kode som ikkje er null, og skriv ut eit handlingsorientert HINT.

## Bygg og køyr

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Du kan òg køyre han direkte:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globale alternativ

| Alternativ | Skildring |
| --- | --- |
| `--host <HOST>` | PostgreSQL-/anydbd-adresse, standard `127.0.0.1` |
| `--port <PORT>` | Port, standard `5432` |
| `--user <USER>` | Innloggingsrolle, som kan skrivast som `role@org` |
| `--password <PASSWORD>` | Passord; dersom det ikkje blir oppgjeve, les han `PGPASSWORD` |
| `--database <DATABASE>` | Måldatabase |
| `--org <ORG>` | Økta organisasjon; har prioritet framfor organisasjonen i `role@org` |
| `--keyspace-prefix <PREFIX>` | API v2-prefiks for keyspaces, standard `anydb` |
| `--pd <PD>` | PD HTTP-adresse, standard `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Tving fram klartekst, ignorerer `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; standard er `table` |
| `--config <PATH>` | Les ein `.nt`-konfigurasjonsfil |

Eit uttrykkeleg oppgjeve `--keyspace-prefix` blir sendt til anydbd som startparametern `keyspace` og blir samstundes brukt av underkommandoane `keyspace` / `doctor` for å få tilgang til PD API v2.

Påloggingrutinga er samordna med `pg/server`:

1. `--org` blir sendt via startparametern `org` og `options=-c org=...`.
2. `--user role@org` sender det sammensette rollenamnet direkte til tenaren for oppløysing.
3. TLS SNI bruker `--host`; når eit sertifikat overskriv konvensjonen `<org>.domain`, løyser tenaren ut org frå den venstreste labelen.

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

`default_org_timeout` fungerer som reserveverdi for `statement_timeout` berre når ingen timeout-parametrar er uttrykkeleg oppgjevne i `org create` / `org set-timeout`. Kommandolinjeverktøyet set ingen global hard grense; den gjeldande grensa er den minste ikkje-null-verdien på org-, database-, rolle- og sessjonslag.

## Underkommandoar

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` kan brukast fleire gonger. I interaktiv modus sluttar setningar med `;`, og `\q`, `quit` eller `exit` avsluttar sesjonen. `RowDescription` og `DataRow` blir tolka direkte av protokollaget; tabellmodus samlar inn rekkjer for å rekne ut kolonnebreiddene; CSV og JSON støttast òg.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` utfører som standard berre ein lasting; dersom keyspace manglar, legg du til `--auto-create` for å sende ein `POST /pd/api/v2/keyspaces`-forespurnad. `state` returnerer ein ikkje-null-avslutningskode når tilstanden ikkje er `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` køyrer `SET anydb.org` i den noverande sesjonen og verkar ikkje etter at prosessen er avslutta; følgjande kommandoar bør uttrykkeleg sende `--org acme`.

Tidsavgrenseparametrar støttar suffiksa `ms`, `s`, `m`, `h` og `d`, og genererer `CREATE ORG ... WITH (...)` eller `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Når `SET` overskrid den gjeldande org-grensa eller set ei grense innanfor org-en til `0`, returnerer tenaren `42501`; CLI-en viser den slik han er og føreslår å senke verdien eller kontakte `OrgAdmin`. `RESET` får underlaget til å arve org-grensa på nytt.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rollar blir lagrade i `SYS_META_ROLE` (fysisk tabell 14) og er isolerte per org; ei rolle med same namn er usynleg i andre org-ar. `--conn-limit` og tidsavgrensingar er på same måte bundne av org-grensa.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` utfører nøkkelsett-pagering med `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) og reknar ut ein deterministisk 256-bitars XOF-hash (`ihash`) strøymvis, rad for rad, med O(1)-minnebruk. Kvart blokk samanliknar rekketal og hash; ved den første avvikelen skriv programmet ut talet på verifiserte rekker og returnerer ein ikkje-null avsluttingskode. `--sslmode` / `--no-tls` gjeld for begge endane samstundes.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Berre-les-spørsmål mot `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` og `pg_billing_usage_daily`. `export` går automatisk over til CSV når den globale formatinnstillinga er `table`; bruk `--format json` for å eksportere som JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Kontrollerer rekkjefølgjeleg PD-versjon, API v2-keyspace-status, talet på regionar, lista over storar (inkludert `slow_score` dersom PD oppgjev han) og klarteksttilkopling i tillegg til `SSLRequest`-svaret på PostgreSQL-porten. Ein ikkje-null utgangskode blir returnert når undersøkingar av PD, TiKV (regiontal eller storstatus) eller PostgreSQL mislykkast, eller når ein keyspace manglar eller er deaktivert, ein stor er fråkopla eller tombstoned, eller `slow_score` overstig 1; heile diagnostikkutskrifta blir likevel produsert.

## TLS-merknader

- `disable`: Sender berre ein klartekst-`StartupMessage`.
- `allow`: Sender først ein klartekst-`StartupMessage`; dersom tenaren avviser han (til dømes med `28000`), opprettar han sambandet på nytt og oppgraderer til TLS via `SSLRequest`. Samsvarar med libpq.
- `prefer`: Sender først `SSLRequest`; oppgraderer til TLS dersom tenaren godtek han, og fell tilbake til klartekst dersom han blir avvist eller handskakinga mislykkast.
- `require`: TLS-uppgradering er obligatorisk, men sertifikatet blir ikkje validert (samsvarar med semantikken i libpq).
- `verify-ca`: Validerer sertifikatkjeda, men ikkje vertsnamnet; `verify-full`: validerer både kjeda og vertsnamnet. Rotsertifikatet blir først lese frå `SSL_CERT_FILE`; elles blir vanlege systempakkar (Debian, RHEL, Alpine og andre stiar) undersøkte i rekkjefølgje, med ein endeleg tilbakeføring til katalogen `SSL_CERT_DIR`.

## Kjende avgrensingar

- `repl slot-status` skriv ut den rå LSN-en frå `pg_replication_slots`; ende-til-ende-latens for `pgoutput` og TiKV `ResolvedTs` krev ei direkte tilkopling til TiKV/CDC-runtime, noko denne CLI-en ikkje opprettar.
- `doctor` rapporterer PD, keyspace, totalt regiontal, helsestatus for storar (inkludert `slow_score` som PD gjer tilgjengeleg) og tilgjengelegheit til PG-porten; regionfordeling per tabell og oppdaging av hotspots krev ytterlegare statistikkgrensesnitt frå PD.

## Testar

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testdekning:

- Parsing av `clap_args`, konfigurasjonsprioritet for `serde_nt`, `--sslmode` / `--no-tls` og formatering av `role@org`-mål.
- SQL-generering, parsing av varigheit, JSON/CSV-formatering og logikk for hasjoppgjing.
- Ei lettvekts mock PG Wire-responsar bygd på ein `pg/net`-lyttar: autentisering med klartekst og SCRAM-SHA-256, `shell -c`, DDL-gjennomføring for `billing current` og `org create`, og vidareføring av `42501`.
- `sslmode=allow` opprettar sambandet på nytt og oppgraderer til TLS etter at klartekst blir avvist med `28000`; sambandet kan framleis brukast på nytt etter ein `hash_page`-feil.
- Simulerer PD- og PG-sluttpunkt for å verifisere at `doctor` returnerer ein ikkje-null utgangskode når ein Store er frakopla eller overbelasta, regiontalet manglar, eller den kravde TLS-en blir avvist.
