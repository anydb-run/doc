# anydb_cli

`anydb` is de uniforme commandoregelinterface van anydb: het is zowel een pure Rust interactieve client voor PostgreSQL v3 als een operationeel hulpmiddel voor organisaties, databases, rollen, replicatie en facturering. Het binaire bestand heet `anydb`, de crate heet `anydb_cli` en er wordt bewust geen afhankelijkheid van `app/embed` gebruikt, zodat het parallel aan de ingebedde engine kan worden gebouwd.

De protocollaag maakt rechtstreeks gebruik van het frameformaat en de TLS-transportlaag uit [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), evenals de codering/decodering van het startpakket, SCRAM-SHA-256, `RowDescription` en `DataRow` uit [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto).

## Functionaliteit

- Onder een single-core `hio`-runtime worden zowel de verbinding als de TLS-handshake op de huidige core verwerkt; er wordt geen status gedeeld tussen threads.
- `clap_args` is verantwoordelijk voor command-line-parsing en ondersteunt automatisch het tonen van `--version` / `--help`; elk subcommando heeft een eigen help-pagina.
- `serde_nt` wordt gebruikt om NestedText-configuraties in te lezen; de prioriteitsvolgorde is vast: command line > omgevingsvariabelen > `.nt`-bestand > standaardwaarden.
- De authenticatie ondersteunt plain text, MD5 en SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` en `--no-tls` bepalen de transportveiligheid; daarbij heeft `--no-tls` de hoogste prioriteit.
- Resultaten worden consistent weergegeven als gelijnde tabel, CSV of JSON; in JSON behouden gehele getallen, drijvende-kommagetten en boole waarden hun oorspronkelijke type, terwijl alle andere waarden als string worden weergegeven.
- Wanneer de server `42501` teruggeeft, eindigt het proces met een niet-nul exitcode en wordt een werkbaar HINT-bericht weergegeven.

## Bouwen en uitvoeren

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

U kunt ook rechtstreeks het volgende uitvoeren:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globale opties

- `--host <HOST>`: adres van PostgreSQL / anydbd, standaard `127.0.0.1`
- `--port <PORT>`: poort, standaard `5432`
- `--user <USER>`: inlogrol; kan worden opgegeven in de vorm `role@org`
- `--password <PASSWORD>`: wachtwoord; als dit niet wordt opgegeven, wordt `PGPASSWORD` gelezen
- `--database <DATABASE>`: doeldatabase
- `--org <ORG>`: sessieorganisatie; deze heeft voorrang op de organisatie in `role@org`
- `--keyspace-prefix <PREFIX>`: gemeenschappelijke keyspace-prefix voor alle engines, standaard `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: dwingt onversleuteld transport af en negeert `sslmode`
- `--format <FORMAT>`: `table`, `json`, `csv`; standaard `table`
- `--config <PATH>`: leest een `.nt`-configuratiebestand

Een expliciet opgegeven `--keyspace-prefix` wordt als startparameter `keyspace` doorgegeven aan anydbd.

Het inlogrouting-schema is consistent met `pg/server`:

1. `--org` wordt doorgegeven via de `org`-startparameter en `options=-c org=...`.
2. `--user role@org` geeft de samengestelde rolnaam rechtstreeks door aan de server om te parsen.
3. TLS SNI gebruikt `--host`; wanneer het certificaat de `<org>.domain`-conventie dekt, parseert de server de org uit het leftste label.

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
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` fungeert uitsluitend als fallback voor `statement_timeout` wanneer in `org create` / `org set-timeout` geen expliciete timeout-parameter is opgegeven. De CLI stelt geen globale harde limiet in; de daadwerkelijk geldende beperking is de kleinste niet-nulwaarde over de niveaus org, database, rol en sessie.

## Subcommando's

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` kan meerdere keren worden gebruikt. In interactieve modus worden statementen afgesloten met `;`, en `\q`, `quit` of `exit` beëindigt de sessie. `RowDescription` en `DataRow` worden door de protocol-laag rechtstreeks geparst; in tabelmodus worden rijen verzameld om de kolombreedtes te berekenen; CSV / JSON-indeling wordt eveneens ondersteund.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` voert in de huidige sessie `SET anydb.org` uit, maar deze instelling blijft niet behouden nadat het proces is beëindigd; voor opvolgende commando's moet `--org acme` expliciet worden doorgegeven.

De timeout-parameters ondersteunen de achteraanduidingen `ms`, `s`, `m`, `h` en `d` en genereren `CREATE ORG ... WITH (...)` of `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Wanneer `SET` de huidige organisatiele limiet overschrijdt of de interne organisatiele limiet op `0` wordt gezet, geeft de server `42501` terug; de CLI toont deze fout ongewijzigd en adviseert de waarde te verlagen of contact op te nemen met `OrgAdmin`. `RESET` zorgt ervoor dat lagere niveaus de organisatiele limiet opnieuw overerven.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rollen worden opgeslagen in `SYS_META_ROLE` (fysieke tabel 14) en zijn geïsoleerd per organisatie; rollen met dezelfde naam zijn niet zichtbaar in andere organisaties. `--conn-limit` en de timeout-limiet zijn eveneens gebonden aan de organisatiele limiet.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` voert keyset-paginatie uit via `ORDER BY <pk>` (d.w.z. `WHERE (pk...) > (last_pk...)`) en berekent per rij, met O(1) geheugengebruik, een deterministische 256-bits XOF-hash (`ihash`) via streaming. Per blok worden het aantal rijen en de hashwaarde vergeleken; bij de eerste afwijking wordt het aantal geverifieerde rijen weergegeven en wordt een niet-nul exitcode geretourneerd. `--sslmode` / `--no-tls` worden zowel aan de client- als de serverkant toegepast.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Alleen-lezen-query's op `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` en `pg_billing_usage_daily`. Wanneer het globale formaat `table` is, schakelt `export` automatisch terug naar CSV; gebruik `--format json` om naar JSON te exporteren.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Geeft de geconfigureerde keyspace-prefix en de geselecteerde engine (`--engine`) weer, en controleert bij gebruik van `pg` de onversleutelde bereikbaarheid van de PostgreSQL-poort en de `SSLRequest`-respons. Als `--engine` ongeldig is, de PostgreSQL-detectie mislukt of time-out, of als TLS wordt vereist maar geweigerd, wordt een exitcode ongelijk aan nul geretourneerd; de volledige diagnostische uitvoer wordt desondanks gegenereerd.

## Toelichting over TLS

- `disable`: Verzend alleen een onversleutelde `StartupMessage`.
- `allow`: Verzend eerst een onversleutelde `StartupMessage`; als de server deze weigert (bijvoorbeeld met `28000`), wordt opnieuw verbinding gemaakt en via `SSLRequest` naar TLS geüpgraded. Gedrag is identiek aan dat van libpq.
- `prefer`: Verzend eerst `SSLRequest`; als de server deze accepteert, wordt naar TLS geüpgraded. Als de server weigert of de handshake mislukt, wordt teruggevallen op een onversleutelde verbinding.
- `require`: TLS-upgrade is verplicht, maar certificaten worden niet geverifieerd (semantiek is identiek aan die van libpq).
- `verify-ca`: Verifieert de certificaatketen, maar niet de hostnaam; `verify-full`: verifieert zowel de certificaatketen als de hostnaam. Eerst worden de rootcertificaten gelezen uit `SSL_CERT_FILE`; als die niet worden gevonden, worden achtereenvolgens gangbare systeemcertificaatpakketten geprobeerd (Debian, RHEL, Alpine en andere paden), waarna uiteindelijk wordt teruggevallen op de map `SSL_CERT_DIR`.

## Bekende beperkingen

- `repl slot-status` geeft de ruwe LSN uit `pg_replication_slots` weer; de end-to-endvertraging van `pgoutput` en de replicatiewaterlijn moet rechtstreeks via de replicatieruntime van de server worden opgevraagd.
- `doctor` controleert de bereikbaarheid van nodes, de TLS-onderhandeling en de configuratie van engine-schakelaars, maar geeft geen informatie over de shard-verdeling op tabellaag.

## Tests

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testdekking:

- Parsing van `clap_args`, configuratieprioriteit van `serde_nt`, `--sslmode` / `--no-tls` en het doelformaat `role@org`.
- SQL-generatie, parsing van duur, JSON/CSV-formattering en logica voor hash-chunking.
- Een lichtgewicht PG Wire-simulatiereageerder gebouwd op basis van de `pg/net`-listener: ondersteunt onversleutelde verbinding en SCRAM-SHA-256-authenticatie, `shell -c`, doorsturing en verificatie van DDL voor `billing current` en `org create`, en doorsturing van `42501`.
- Bij `sslmode=allow` wordt na weigering van een onversleutelde verbinding vanwege een `28000`-fout opnieuw verbinding gemaakt en naar TLS geüpgraded; zelfs bij een `hash_page`-fout kan de verbinding opnieuw worden gebruikt.
- Simuleert de TCP- en `SSLRequest`-endpoints van PostgreSQL om te verifiëren of `doctor` een exitcode ongelijk aan nul retourneert wanneer de poort onbereikbaar is of het vereiste TLS wordt geweigerd.
