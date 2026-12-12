# anydb_cli

`anydb` is het uniforme commandoregeltoegangspunt van anydb: het is zowel een interactieve PostgreSQL v3-client, volledig in Rust geschreven, als een alles-in-eén operationeel hulpmiddel voor tenants, databases, rollen, replicatie en facturering. De binairnaam is `anydb`, de crate-naam is `anydb_cli`; bewust zonder afhankelijkheid van `app/embed`, zodat het parallel met de ingebouwde engine gebouwd kan worden.

De protocollaag hergebruikt direct de framing- en TLS-overdracht van [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) evenals de startpakketten, SCRAM-SHA-256 en de codering/decodering van `RowDescription` en `DataRow` uit [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Keyspace- en inspectiecommando's gebruiken de PD HTTP API v2; er hoeft geen TiKV-client-runtime gestart te worden.

## Functionaliteit

- Enkeldraads `hio`-runtime: verbindingen, TLS en PD HTTP-verzoeken worden allemaal op de huidige core afgerond, zonder gedeelde status tussen threads.
- `clap_args` verzorgt de commandoregelanalyse en ondersteunt automatische `--version` / `--help`; elk subcommand heeft een eigen help-pagina.
- `serde_nt` leest NestedText-configuratie; de prioriteit is vast: commandoregel > omgevingsvariabelen > `.nt` > standaardwaarden.
- Authenticatie ondersteunt cleartext, MD5 en SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` en `--no-tls` bepalen de overdrachtbeveiliging; `--no-tls` heeft de hoogste prioriteit.
- Resultaten worden uniform weergegeven als uitgelijnde tabellen, CSV of JSON; in JSON behouden gehele getallen, drijvendekommalleters en booleans hun native types, de rest wordt als string weergegeven.
- Wanneer de server `42501` teruggeeft, sluit het proces af met een niet-nul exit code en toont het een operationele HINT.

## Bouwen en uitvoeren

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Direct uitvoeren kan eveneens:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globale opties

| Optie | Omschrijving |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd-adres, standaard `127.0.0.1` |
| `--port <PORT>` | Poort, standaard `5432` |
| `--user <USER>` | Aanmeldrol, kan ook als `role@tenant` worden geschreven |
| `--password <PASSWORD>` | Wachtwoord; ontbreekt dit, dan wordt `PGPASSWORD` gelezen |
| `--database <DATABASE>` | Doeldatabase |
| `--tenant <TENANT>` | Sessietenant; heeft voorrang op de tenant in `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Keyspace-voorvoegsel voor API v2, standaard `anydb` |
| `--pd <PD>` | PD HTTP-adres, standaard `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Dwang platte tekst, negeert `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, standaard `table` |
| `--config <PATH>` | Leest een `.nt`-configuratiebestand |

Een expliciet opgegeven `--keyspace-prefix` wordt als startparameter `keyspace` naar anydbd gestuurd en tegelijkertijd gebruikt door de `keyspace` / `doctor` subcommando's om PD API v2 te benaderen.

De aanmeldrouting is in lijn met `pg/server`:

1. `--tenant` wordt doorgegeven via de startparameter `tenant` en `options=-c tenant=...`.
2. `--user role@tenant` geeft de gecombineerde rolnaam direct aan de server voor ontleding.
3. TLS SNI gebruikt `--host`; wanneer certificaten het `<tenant>.domain`-conventie volgen, neemt de server de tenant uit de meest linkse label.

## Configuratiebestand

NestedText-configuratievoorbeeld:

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

`default_tenant_timeout` wordt alleen gebruikt wanneer `tenant create` / `tenant set-timeout` geen expliciete timeout-parameter bevat, als `statement_timeout`-val. De CLI stelt geen globale harde limiet in; de uiteindelijke limiet wordt bepaald door de laagste niet-nulwaarde over de vier lagen tenant, database, rol en sessie.

## Subcommando's

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` kan worden herhaald. In de interactieve modus eindt een statement op `;`; `\q`, `quit` of `exit` verlaat de sessie. `RowDescription` en `DataRow` worden direct door de protocollaag ontleed; tabelmodus verzamelt rijen om kolombreedtes te berekenen; CSV / JSON wordt eveneens ondersteund.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` laadt standaard alleen; bij ontbreken kan `--auto-create` worden toegevoegd voor `POST /pd/api/v2/keyspaces`. `state` geeft een niet-nul exit code wanneer de status niet `ENABLED` is.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` voert `SET anydb.tenant` uit in de huidige sessie; dit wordt niet behouden nadat het proces is afgesloten. Voer voor volgende commando's expliciet `--tenant acme` door.

Time-outparameters ondersteunen de suffixen `ms`, `s`, `m`, `h`, `d` en genereren `CREATE TENANT ... WITH (...)` of `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Wanneer `SET` de huidige tenantlimiet overschrijdt of de binnen-tenantlimiet op `0` zet, geeft de server `42501` terug; de CLI toont dit letterlijk en adviseert om de waarde te verlagen of contact op te nemen met `TenantAdmin`. `RESET` laat lagere lagen de tenantlimiet opnieuw overerven.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rollen zijn opgeslagen in `SYS_META_ROLE` (fysieke tabel 14) en per tenant geïsoleerd; een rol met dezelfde naam is in andere tenants niet zichtbaar. `--conn-limit` en de timeoutlimiet worden eveneens begrensd door het tenant-plafond.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` werkt met keyset-paginatie via `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), berekent per regel stroomsgewijs een deterministische 256-bits XOF-hash (`ihash`) en gebruikt O(1) geheugen. Per blok worden het aantal regels en de hash vergeleken; bij het eerste verschil wordt het aantal reeds geverifieerde regels weergegeven en wordt een niet-nul exitcode geretourneerd. `--sslmode` / `--no-tls` is van toepassing op beide eindpunten.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Read-only-queries voor `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` en `pg_billing_usage_daily`. Bij `export` met het globale formaat `table` wordt automatisch CSV gebruikt; met `--format json` kan JSON worden geëxporteerd.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Controleert achtereenvolgens de PD-versie, de status van de API v2-keyspace, het aantal regio's, de store-lijst (inclusief `slow_score`, indien PD deze aanbiedt) en de cleartext-bereikbaarheid van de PostgreSQL-poort met de `SSLRequest`-respons. Als de detectie van PD, TiKV (aantal regio's of storestatus) of PostgreSQL mislukt, of als de keyspace ontbreekt, niet is ingeschakeld, een store offline is, een tombstone aanwezig is of `slow_score` hoger is dan 1, wordt een niet-nul exitcode geretourneerd; de diagnostische output wordt desondanks volledig weergegeven.

## Uitleg over TLS

- `disable`: stuurt uitsluitend een cleartext-`StartupMessage`.
- `allow`: stuurt eerst een cleartext-`StartupMessage`; weigert de server (bijv. met `28000`), dan wordt er opnieuw verbinding gemaakt en naar TLS geüpgraded via `SSLRequest`. Gedraagt zich conform libpq.
- `prefer`: stuurt eerst `SSLRequest`; accepteert de server deze, dan wordt naar TLS geüpgraded. Bij weigering of een mislukte handshake wordt teruggevallen op cleartext.
- `require`: TLS-upgrade is verplicht, maar certificaten worden niet gevalideerd (zelfde semantiek als libpq).
- `verify-ca`: valideert de certificaatketen maar niet de hostnaam; `verify-full`: valideert zowel de certificaatketen als de hostnaam. Voor de rootca wordt voorrang gegeven aan `SSL_CERT_FILE`; ontbreekt die, dan worden achtereenvolgens gangbare systeem-bundles (paden voor Debian, RHEL, Alpine, enz.) doorlopen. Tot slot wordt teruggevallen op de map `SSL_CERT_DIR`.

## Bekende beperkingen

- `repl slot-status` toont de oorspronkelijke LSN uit `pg_replication_slots`. Voor de end-to-end-latentie van `pgoutput` en de `ResolvedTs` van TiKV is een directe verbinding met de TiKV/CDC-runtime vereist; deze CLI legt die verbinding niet aan.
- `doctor` geeft informatie over PD, de keyspace, het totaal aantal regio's, de storegezondheid (inclusief de door PD gerapporteerde `slow_score`) en de bereikbaarheid van de PG-poort. De regioverdeling en hotspots per tabel vereisen aanvullende PD-statistiekinterfaces.

## Tests

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testdekking:

- Parsing van `clap_args`, configuratieprioriteit van `serde_nt`, `--sslmode` / `--no-tls` en de doelformattering van `role@tenant`.
- SQL-generatie, parsing van tijdsduren, JSON/CSV-formattering en de logica voor het opdelen in hashblokken.
- Een lichtgewicht mock-PG-Wire-responder op basis van de `pg/net`-listener: cleartext- en SCRAM-SHA-256-authenticatie, `shell -c`, `billing current`, letterlijke DDL--validatie voor `tenant create` en doorsturing van `42501`.
- Bij `sslmode=allow` wordt na weigering van cleartext met `28000` opnieuw verbinding gemaakt en naar TLS geüpgraded; na een fout in `hash_page` kan de verbinding nog steeds worden hergebruikt.
- Simuleert PD- en PG-eindpunten en verifieert dat `doctor` een niet-nul exitcode retourneert bij offline of overbelaste stores, een ontbrekend aantal regio's of een geweigerde verplichte TLS-verbinding.
