# anydb_cli

`anydb` är anydbs enhetliga kommandoradsgränssnitt: både en interaktiv PostgreSQL v3-klient helt implementerad i Rust och ett allt-i-ett underhållsverktyg för hyresgäster, databaser, roller, replikering och fakturering. Binärfilen heter `anydb`, crate-namnet är `anydb_cli`, och den undviker medvetet att bero på `app/embed`, vilket gör att den kan byggas parallellt med den inbäddade motorn.

Protokollskiktet återanvänder direkt [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) för ramindelning och TLS-överföring samt [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) för startpaket, SCRAM-SHA-256 och kodning/avkodning av `RowDescription` och `DataRow`. Keyspace- och inspektionskommandon anropas via PD HTTP API v2 utan att en TiKV-klientkörning behöver startas.

## Funktioner

- En enkelkärnig `hio`-körning: anslutningar, TLS och PD HTTP-anrop hanteras helt på den aktuella kärnan, utan delat tillstånd mellan trådar.
- `clap_args` sköter kommandoradsanalysen och stöder automatiskt `--version` / `--help`; varje underkommando har en egen hjälpsida.
- `serde_nt` läser NestedText-konfigurationer; prioriteringsordningen är fast: kommandorad > miljövariabler > `.nt` > standardvärden.
- Autentisering stöder cleartext, MD5 och SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` och `--no-tls` styr överföringssäkerheten; `--no-tls` har högsta prioritet.
- Resultat skrivs konsekvent som justerad tabell, CSV eller JSON; i JSON behålls heltal, flyttal och booleska värden som sina ursprungliga typer, medan allt annat skrivs som strängar.
- När `42501` returneras av servern avslutas processen med icke-nollstatuskod och en åtgärdbar HINT skrivs ut.

## Byggning och körning

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Det går även att köra direkt:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globala alternativ

| Alternativ | Beskrivning |
| --- | --- |
| `--host <HOST>` | PostgreSQL-/anydbd-adress, standard `127.0.0.1` |
| `--port <PORT>` | Port, standard `5432` |
| `--user <USER>` | Inloggningsroll, kan anges som `role@tenant` |
| `--password <PASSWORD>` | Lösenord; om det inte anges läses `PGPASSWORD` |
| `--database <DATABASE>` | Måldatabas |
| `--tenant <TENANT>` | Sessionshyresgäst; har företräde framför hyresgästen i `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Prefix för API v2-keyspaces, standard `anydb` |
| `--pd <PD>` | PD HTTP-adress, standard `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Tvingar fram cleartext och ignorerar `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, standard `table` |
| `--config <PATH>` | Läser en `.nt`-konfigurationsfil |

Ett explicit angivet `--keyspace-prefix` skickas som startparametern `keyspace` till anydbd och används samtidigt av underkommandona `keyspace` / `doctor` för att anropa PD API v2.

Inloggningsstyrningen är synkroniserad med `pg/server`:

1. `--tenant` skickas via startparametern `tenant` och `options=-c tenant=...`.
2. `--user role@tenant` skickar det sammansatta rollnamnet direkt till servern för tolkning.
3. TLS SNI använder `--host`; om certifikatet enligt konventionen `<tenant>.domain` överskrivs, hämtar servern hyresgästen utifrån den vänstra etiketten.

## Konfigurationsfil

Exempel på NestedText-konfiguration:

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

`default_tenant_timeout` används endast som reserv för `statement_timeout` när ingen timeout anges explicit i `tenant create` / `tenant set-timeout`. CLI:t inför ingen global absolut övre gräns; den slutliga begränsningen bestäms av det lägsta icke-nollvärdet bland hyresgäst-, databas-, roll- och sessionsnivåerna.

## Underkommandon

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` kan upprepas. I interaktivt läge avslutas ett kommando med `;`, och `\q`, `quit` eller `exit` avslutar sessionen. `RowDescription` och `DataRow` tolkas direkt av protokollskiktet; tabellläge samlar in rader för att beräkna kolumnbredder, och CSV / JSON stöds på samma sätt.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` laddar som standard endast; om det saknas läggs `--auto-create` till för att köra `POST /pd/api/v2/keyspaces`. `state` returnerar en icke-nollstatuskod om tillståndet inte är `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` kör `SET anydb.tenant` i den aktuella sessionen, men inställningen sparas inte efter att processen avslutats; följande kommandon måste därför explicit ange `--tenant acme`.

Timeout-parametrar stöder suffixen `ms`, `s`, `m`, `h` och `d` och genererar `CREATE TENANT ... WITH (...)` eller `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

När `SET` överskrider den aktuella hyresgästens gräns eller sätter en gräns inom hyresgästen till `0` returnerar servern `42501`; CLI:t visar felet oförändrat och uppmanar att minska värdet eller kontakta `TenantAdmin`. `RESET` får underliggande nivåer att återigen ärva hyresgästens gränser.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roller lagras i `SYS_META_ROLE` (fysisk tabell 14) och isoleras per hyresgäst; roller med samma namn är inte synliga i andra hyresgäster. `--conn-limit` och timeout-gränser begränsas på samma sätt av hyresgästens tak.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` utför keyset-sidoringsning enligt `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) och beräknar strömsätt en 256-bitars deterministisk XOF-hash (`ihash`) rad för rad, med O(1) minnesanvändning. För varje block jämförs radantalet och hashen; vid den första avvikelsen skrivs det verifierade radantalet ut och en icke-noll avslutningskod returneras. `--sslmode` / `--no-tls` gäller för båda ändarna samtidigt.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Endast läsförfrågningar mot `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` och `pg_billing_usage_daily`. När `export` använder det globala formatet `table` byts det automatiskt till CSV; `--format json` kan användas för att exportera JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Kontrollerar i tur och ordning PD-versionen, API v2 keyspace-status, antalet regioner, Store-listan (inklusive `slow_score` om PD tillhandahåller den) samt klartextanslutningsbarheten till PostgreSQL-porten med `SSLRequest`-svar. Om detektiering av PD, TiKV (Region-antal eller Store-status) eller PostgreSQL misslyckas, eller om keyspace saknas, inte är aktiverad, en Store är offline, en tombstone finns eller `slow_score` är högre än 1, returneras en icke-noll avslutningskod; diagnostikresultaten skrivs dock fortfarande ut i sin helhet.

## TLS-information

- `disable`: Skickar endast klartext-`StartupMessage`.
- `allow`: Skickar först klartext-`StartupMessage`; om servern avvisar (t.ex. med `28000`) ansluts om och TLS uppgraderas via `SSLRequest`. Överensstämmer med libpq.
- `prefer`: Skickar först `SSLRequest`; om servern accepterar uppgraderas TLS, vid avvisning eller handskakningsfel återgår anslutningen till klartext.
- `require`: TLS måste uppgraderas, men certifikatet valideras inte (semantiken överensstämmer med libpq).
- `verify-ca`: Validerar certifikatkedjan men inte värdnamnet; `verify-full`: Validerar både certifikatkedjan och värdnamnet. Rotcertifikatet läses först från `SSL_CERT_FILE`; om det inte finns det söks vanliga systembundlar (Debian, RHEL, Alpine m.fl. sökvägar) i tur och ordning, och slutligen återfalls till katalogen `SSL_CERT_DIR`.

## Kända begränsningar

- `repl slot-status` skriver ut det råa LSN-värdet från `pg_replication_slots`; för `pgoutput` end-to-end-fördröjning och TiKVs `ResolvedTs` krävs en direkt anslutning till TiKV/CDC-runtime, vilken denna CLI inte etablerar.
- `doctor` rapporterar PD, keyspace, totalt Region-antal, Store-hälsa (inklusive den `slow_score` som PD exponerar) samt PG-portens nåbarhet; Region-fördelning och hetpunkter per tabell kräver ytterligare PD-statistikgränssnitt.

## Testning

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testtäckning:

- `clap_args`-parsning, konfigurationsprioritet för `serde_nt`, `--sslmode` / `--no-tls` samt målformatering av `role@tenant`.
- SQL-generering, tidsvaradsparsning, JSON/CSV-formatering och logik för hashning i block.
- En lättvikts mock PG Wire-responder byggd med `pg/net`-lyssnaren: autentisering med cleartext och SCRAM-SHA-256, `shell -c`, `billing current`, DDL för `tenant create` valideras ordagrant, samt `42501` vidarebefordras.
- `sslmode=allow` ansluter om och uppgraderar TLS efter att klartext avvisats med `28000`; anslutningen kan återanvändas även om `hash_page` ger ett fel.
- Simulera PD- och PG-slutpunkter för att verifiera att `doctor` returnerar en icke-noll avslutningskod när en Store är offline eller under hög belastning, Region-antal saknas eller obligatorisk TLS avvisas.
