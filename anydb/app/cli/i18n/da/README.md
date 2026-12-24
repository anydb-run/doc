# anydb_cli

`anydb` er anydbs ensartede kommandolinjeindgang: den er både en ren Rust-baseret interaktiv klient til PostgreSQL v3 og et omfattende driftsværktøj til organisationer, databases, roller, replikering og fakturering. Binærfilen er navngivet `anydb`, crate'et er navngivet `anydb_cli`, og den bevidst undlader at have en afhængighed af `app/embed`, så den kan bygges parallelt med den indlejrede engine.

Protokollagen genbruger direkte rammeformatet og TLS-overførslen fra [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) samt kodek/afkodning af startpakker, SCRAM-SHA-256, `RowDescription` og `DataRow` fra [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Keyspace- og helhedstjekkommandoer tilgås via PD HTTP API v2 uden behov for at starte en TiKV-klientruntime.

## Funktioner

- I den enkelte-kernet `hio`-runtime behandles forbindelser, TLS og PD HTTP-anmodninger på den aktuelle kerne, og der deles ingen tilstand mellem trådene.
- `clap_args` håndterer kommandolinjeparsing og understøtter automatisk levering af `--version` / `--help`; hver underkommando har en uafhængig hjælpeside.
- `serde_nt` bruges til at læse NestedText-konfiguration; prioriteringen er fastlagt til: kommandolinje > miljøvariable > `.nt`-fil > standardværdi.
- Godkendelse understøtter klartekst, MD5 og SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` og `--no-tls` bruges til at kontrollere overførssikkerhed; heraf har `--no-tls` den højeste prioritet.
- Resultater udskrives ensartet som justerede tabeller, CSV eller JSON; i JSON bevarer heltal, flydende tal og boolske værdier deres native type, mens alle øvrige værdier udskrives som streng.
- Når serveren returnerer `42501`, afslutter processen med en ikke-nul afslutningskode og udskriver en håndterbar HINT-meddelelse.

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
| `--user <USER>` | Logon-rolle, kan skrives som `role@org` |
| `--password <PASSWORD>` | Adgangskode; hvis ikke angivet, læses `PGPASSWORD` |
| `--database <DATABASE>` | Måldatabase |
| `--org <ORG>` | Sessionsorganisation; har højere prioritet end organisationen i `role@org` |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace-præfiks, standard `anydb` |
| `--pd <PD>` | PD HTTP-adresse, standard `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Tvinger klartekst-overførsel, ignorerer `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; standard `table` |
| `--config <PATH>` | Læser en `.nt`-konfigurationsfil |

Et eksplicit angivet `--keyspace-prefix` overdrages som `keyspace`-startparameter til anydbd og bruges samtidig af `keyspace` / `doctor`-underkommandoerne til at tilgå PD API v2.

Logon-routingen er i overensstemmelse med `pg/server`:

1. `--org` overdrages via `org`-startparameter og `options=-c org=...`.
2. `--user role@org` overdrager det kompositte rollenavn direkte til serveren til parse.
3. TLS SNI bruger `--host`; når certifikatet dækker `<org>.domain`-konventionen, parser serveren org ud fra den venstreste etiket.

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

`default_org_timeout` fungerer kun som reserveværdi for `statement_timeout`, når der ikke eksplicit angives en timeout-parameter i `org create` / `org set-timeout`. CLI'et sætter ingen global hård øvre grænse; den faktisk gældende begrænsning er den mindste ikke-nul-værdi på henholdsvis org-, database-, rolle- og sessionniveau.

## Underkommandoer

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` kan bruges gentagne gange. I interaktiv tilstand afsluttes udsagn med `;`, og `\q`, `quit` eller `exit` afslutter sessionen. `RowDescription` og `DataRow` parse direkte af protokollagen; tabeltilstand samler rækker for at beregne kolonnebredde; CSV / JSON-format understøttes ligeledes.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` udfører som standard kun load-handlingen; hvis keyspace'et ikke eksisterer, kan `--auto-create` tilføjes for at udsende en `POST /pd/api/v2/keyspaces`-anmodning. Når status ikke er `ENABLED`, returnerer `state` en ikke-nul afslutningskode.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` udfører `SET anydb.org` i den aktuelle session, men indstillingen opretholdes ikke efter at processen er afsluttet; efterfølgende kommandoer bør eksplicit overdrage `--org acme`.

Timeout-parametre understøtter suffikserne `ms`, `s`, `m`, `h` og `d` og genererer `CREATE ORG ... WITH (...)` eller `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Når `SET` overstiger den aktuelle organisations øvre grænse, eller den interne organisationsgrænse sættes til `0`, returnerer serveren `42501`; CLI'et viser fejlen som den er og anbefaler at nedsætte værdien eller kontakte `OrgAdmin`. `RESET` får underniveauet til at arve organisationsgrænsen igen.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roller opbevares i `SYS_META_ROLE` (fysisk tabel 14) og isoleres pr. organisation; roller med samme navn er ikke synlige i andre organisationer. `--conn-limit` og timeout-grænser er ligeledes underlagt organisationsgrænsen.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` udfører keys-pagination via `ORDER BY <pk>` (dvs. `WHERE (pk...) > (last_pk...)`) og beregner en 256-bit deterministisk XOF-hash (`ihash`) rækker for rækker i streaming med O(1) hukommelse. Hver blok sammenligner rækkeantal med hash-værdien; ved første afvigelse udskrives antallet af verificerede rækker, og en ikke-nul afslutningskode returneres. `--sslmode` / `--no-tls` anvendes på begge ender.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Læsebeskyttede forespørgsler mod `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` og `pg_billing_usage_daily`. Når den globale formatindstilling er `table`, falder `export` automatisk tilbage til CSV; brug `--format json` for at eksportere som JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Kontrollér efter tur PD-versionen, key space-statussen for API v2, antallet af regioner, listen over stores (og `slow_score`, hvis PD leverer den) samt PostgreSQL-portens klartekstforbindelse og `SSLRequest`-responsen. Hvis sondringen af PD, TiKV (antallet af regioner eller store-statussen) eller PostgreSQL mislykkes, eller hvis key space mangler/er deaktiveret, en store er offline/er blevet tombstonet, eller `slow_score` overstiger 1, returnerer programmet en exitkode ulig nul; den fuldstændige diagnostiske output genereres dog stadig.

## TLS-relaterede oplysninger

- `disable`: Send kun klartekst-`StartupMessage`.
- `allow`: Send først klartekst-`StartupMessage`; hvis serveren afviser den (f.eks. ved at returnere `28000`), oprettes forbindelsen på ny og opgraderes til TLS via `SSLRequest`. Adfærden er identisk med libpq.
- `prefer`: Send først `SSLRequest`; hvis serveren accepterer, opgraderes forbindelsen til TLS, mens den falder tilbage til klartekst, hvis den afvises eller håndtrykket mislykkes.
- `require`: TLS-opgradering er obligatorisk, men certifikater valideres ikke (semantikken er identisk med libpq).
- `verify-ca`: Valider certifikatkæden, men ikke værtnavnet; `verify-full`: Valider både certifikatkæden og værtnavnet. Læs først rodcertifikaterne fra `SSL_CERT_FILE`; hvis de ikke findes, forsøges almindelige systemcertifikatpakker efter tur (Debian, RHEL, Alpine og andre stier), og til sidst faldes der tilbage på kataloget `SSL_CERT_DIR`.

## Kendte begrænsninger

- `repl slot-status` udskriver den oprindelige LSN fra `pg_replication_slots`; end-to-end-forsinkelsen mellem `pgoutput` og TiKV `ResolvedTs` kræver en direkte forbindelse til TiKV/CDC-køretiden, men denne CLI etablerer ikke en sådan forbindelse.
- `doctor` rapporterer PD, key space, det samlede antal regioner, stores helbredstilstand (herunder `slow_score` fra PD) samt PG-portens tilgængelighed; regionfordeling på tabelniveau og detektion af hotspots kræver yderligere PD-statistikgrænseflader.

## Test

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testdækning:

- `clap_args`-parsning, konfigurationsprioriteter for `serde_nt`, `--sslmode` / `--no-tls` samt målformatet `role@org`.
- SQL-generering, tidsanalyse, JSON/CSV-formatering og logik for hash-baseret opdeling.
- En letvægts PG Wire-simuleret responder bygget oven på `pg/net`-lytteren: understøtter klartekst- og SCRAM-SHA-256-godkendelse, `shell -c`, `billing current`, gennemsigtig validering af `org create`-DDL samt gennemsigtig viderestilling af `42501`.
- `sslmode=allow` opretter forbindelsen på ny og opgraderer den til TLS, efter at klartekstforbindelsen er blevet afvist med `28000`-fejlen; forbindelsen kan genbruges, selv hvis der opstår en `hash_page`-fejl.
- Simulér PD- og PG-endepunkter for at verificere, om `doctor` returnerer en exitkode ulig nul, når en store er offline eller overbelastet, regiontællingen mangler, eller den krævede TLS afvises.
