# anydb_cli

`anydb` is het uniforme commandline-ingangspunt voor anydb: het is zowel een pure-Rust-interactieve client voor PostgreSQL v3 als een alles-in-één operationeel hulpmiddel voor organisaties, databases, rollen, replicatie en facturering. De binary heet `anydb`, de crate heet `anydb_cli`, en het vermijdt bewust een afhankelijkheid van `app/embed` zodat het parallel aan de ingebedde engine kan worden gebouwd.

De protocollaag hergebruikt rechtstreeks de framing en de TLS-transportlaag uit [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), alsook de startpakketten, SCRAM-SHA-256 en de codering/decodering van `RowDescription` en `DataRow` uit [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Keyspace- en health-check-opdrachten worden aangeropen via de PD HTTP API v2 en vereisen niet dat de TiKV-clientruntime wordt gestart.

## Functies

- Op een single-core-`hio`-runtime worden verbindingen, TLS en PD HTTP-verzoeken allemaal op de huidige core afgehandeld, zonder gedeelde status tussen threads.
- `clap_args` regelt het parsen van commandline-argumenten en ondersteunt automatisch `--version` / `--help`; elk subcommando heeft een eigen help-pagina.
- `serde_nt` leest NestedText-configuratie; de prioriteit is vastgelegd als commandline > omgevingsvariabelen > `.nt` > standaardwaarden.
- Authenticatie ondersteunt cleartext, MD5 en SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` en `--no-tls` bepalen de transportbeveiliging; `--no-tls` heeft de hoogste prioriteit.
- Resultaten worden uniform weergegeven als uitgelijnde tabellen, CSV of JSON; in JSON behouden gehele getallen, drijvende-kommagetallen en booleaanse waarden hun oorspronkelijke type, terwijl alle andere waarden als strings worden uitgevoerd.
- Wanneer de server `42501` retourneert, beëindigt het proces met een niet-nul exitcode en toont het een bruikbare HINT.

## Bouwen en uitvoeren

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Je kunt het ook rechtstreeks uitvoeren:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globale opties

| Optie | Beschrijving |
| --- | --- |
| `--host <HOST>` | PostgreSQL-/anydbd-adres, standaard `127.0.0.1` |
| `--port <PORT>` | Poort, standaard `5432` |
| `--user <USER>` | Inlogrol, die kan worden geschreven als `role@org` |
| `--password <PASSWORD>` | Wachtwoord; als dit niet wordt opgegeven, wordt `PGPASSWORD` gelezen |
| `--database <DATABASE>` | Doeldatabase |
| `--org <ORG>` | Sessie-organisatie; heeft voorrang op de organisatie in `role@org` |
| `--keyspace-prefix <PREFIX>` | Keyspace-prefix voor API v2, standaard `anydb` |
| `--pd <PD>` | PD HTTP-adres, standaard `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Forceer cleartext, waarbij `sslmode` wordt genegeerd |
| `--format <FORMAT>` | `table`, `json`, `csv`; standaard `table` |
| `--config <PATH>` | Leest een `.nt`-configuratiebestand |

Een expliciet opgegeven `--keyspace-prefix` wordt naar anydbd gestuurd als de `keyspace`-startparameter en tegelijkertijd gebruikt door de subcommando's `keyspace` / `doctor` om toegang te krijgen tot de PD API v2.

Inlogroutering is afgestemd op `pg/server`:

1. `--org` wordt doorgegeven via de `org`-startparameter en `options=-c org=...`.
2. `--user role@org` geeft de samengestelde rolnaam rechtstreeks door aan de server voor resolutie.
3. TLS SNI gebruikt `--host`; wanneer een certificaat de `<org>.domain`-conventie overschrijft, lost de server de org op vanuit het meest linkse label.

## Configuratiebestanden

Voorbeeld van een NestedText-configuratie:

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

`default_org_timeout` dient als fallback voor `statement_timeout` alleen wanneer er geen timeout-parameters expliciet zijn opgegeven in `org create` / `org set-timeout`. De CLI legt geen globale harde limiet op; de effectieve limiet is de kleinste niet-nulwaarde over de org-, database-, rol- en sessieniveaus.

## Subcommando's

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` kan herhaald worden. In interactieve modus eindigen instructies op `;`, en `\q`, `quit` of `exit` beëindigen de sessie. `RowDescription` en `DataRow` worden rechtstreeks door de protocollaag ontdekt; tabelmodus verzamelt rijen om kolombreedtes te berekenen; CSV / JSON worden eveneens ondersteund.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` voert standaard een alleen-lezen-operatie uit; als de keyspace ontbreekt, voegt u `--auto-create` toe om een `POST /pd/api/v2/keyspaces`-verzoek te verzenden. `state` geeft een niet-nul-afsluitcode terug wanneer de status niet `ENABLED` is.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` voert `SET anydb.org` uit in de huidige sessie en wordt niet behouden nadat het proces is afgesloten; volgende commando's moeten expliciet `--org acme` doorgeven.

Timeoutparameters ondersteunen de suffixen `ms`, `s`, `m`, `h` en `d`, en genereren `CREATE ORG ... WITH (...)` of `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Wanneer `SET` de huidige org-limiet overschrijdt of een intra-org-limiet op `0` zet, retourneert de server `42501`; de CLI toont dit ongewijzigd en suggereert de waarde te verlagen of contact op te nemen met `OrgAdmin`. `RESET` zorgt ervoor dat de onderliggende laag de org-limiet opnieuw overneemt.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rollen worden opgeslagen in `SYS_META_ROLE` (fysieke tabel 14) en zijn geïsoleerd per org; een rol met dezelfde naam is onzichtbaar in andere orgs. `--conn-limit` en timeoutlimieten worden eveneens beperkt door de org-limiet.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` voert keyset-paginatie uit via `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), waarbij een 256-bit deterministische XOF-hash (`ihash`) stroomsgewijs rij voor rij wordt berekend met O(1) geheugen. Elk blok vergelijkt het aantal rijen en de hash; bij de eerste discrepantie wordt het aantal geverifieerde rijen weergegeven en een exitcode ongelijk aan nul geretourneerd. `--sslmode` / `--no-tls` worden tegelijkertijd op beide uiteinden toegepast.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Alleen-lezen queries tegen `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` en `pg_billing_usage_daily`. `export` valt automatisch terug op CSV wanneer de globale opmaak `table` is; gebruik `--format json` om als JSON te exporteren.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Controleert achtereenvolgens de PD-versie, de status van de keyspace voor API v2, het aantal regio's, de storelijst (inclusief `slow_score` indien door PD opgegeven) en de plaintext-connectiviteit, plus de `SSLRequest`-respons op de PostgreSQL-poort. Een niet-nul exitcode wordt geretourneerd wanneer de probes voor PD, TiKV (aantal regio's of storestatus) of PostgreSQL mislukken, of wanneer een keyspace ontbreekt of is uitgeschakeld, een store offline of tombstoned is, of `slow_score` groter is dan 1; de volledige diagnostische uitvoer wordt desondanks geproduceerd.

## TLS-notities

- `disable`: Verstuurt alleen een plaintext `StartupMessage`.
- `allow`: Verstuurt eerst een plaintext `StartupMessage`; als de server deze afwijst (bijv. `28000`), maakt het opnieuw verbinding en upgradet via `SSLRequest` naar TLS. In overeenstemming met libpq.
- `prefer`: Verstuurt eerst `SSLRequest`; upgradet naar TLS als de server dit accepteert, en valt terug op plaintext als dit wordt afgewezen of als de handshake mislukt.
- `require`: Een TLS-upgrade is verplicht, maar het certificaat wordt niet gevalideerd (in overeenstemming met de semantiek van libpq).
- `verify-ca`: Valideert de certificaatketen maar niet de hostnaam; `verify-full`: valideert zowel de keten als de hostnaam. Het rootcertificaat wordt eerst gelezen uit `SSL_CERT_FILE`; anders worden gangbare systeembundels (Debian, RHEL, Alpine en andere paden) achtereenvolgens gecontroleerd, met als laatste fallback de map `SSL_CERT_DIR`.

## Bekende beperkingen

- `repl slot-status` geeft de ruwe LSN uit `pg_replication_slots` weer; de end-to-end latentie voor `pgoutput` en TiKV `ResolvedTs` vereist een directe verbinding met de TiKV/CDC-runtime, die deze CLI niet tot stand brengt.
- `doctor` rapporteert PD, keyspace, het totale aantal regio's, de storestatus (inclusief de door PD blootgestelde `slow_score`) en de bereikbaarheid van de PG-poort; de regioverdeling per tabel en de hotspotdetectie vereisen aanvullende PD-statistiekinterfaces.

## Tests

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testdekking:

- Parsing van `clap_args`, de configuratieprioriteit van `serde_nt`, `--sslmode` / `--no-tls` en de doel-opmaak in de vorm `role@org`.
- SQL-generatie, duurparsing, JSON/CSV-opmaak en hash-chunklogica.
- Een lichtgewicht mock-PG-Wire-responder, gebouwd op een `pg/net`-listener: cleartext- en SCRAM-SHA-256-authenticatie, `shell -c`, `billing current`, doorgeefvalidatie van DDL voor `org create` en doorgeven van `42501`.
- `sslmode=allow` maakt opnieuw verbinding en upgradet naar TLS nadat plaintext is afgewezen met `28000`; de verbinding blijft herbruikbaar na een `hash_page`-fout.
- Simuleert PD- en PG-eindpunten om te verifiëren dat `doctor` een exitcode ongelijk aan nul retourneert wanneer een Store offline of overbelast is, het aantal regio's ontbreekt, of de vereiste TLS wordt afgewezen.
