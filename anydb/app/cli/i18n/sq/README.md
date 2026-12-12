# anydb_cli

`anydb` është hyrja e unifikuar në linjën e komandave për anydb: si klient ndërveprues PostgreSQL v3 i implementuar plotësisht në Rust, ashtu edhe mjet i një-përpjekjeje për administrimin e tenantëve, bazave, roleve, replikimit dhe faturimit. Emri i binarit është `anydb`, emri i crate-it është `anydb_cli` dhe, qëllimisht pa varësi nga `app/embed`, mund të ndërtohet paralelisht me motorin e ngulitur.

Shtresa e protokollit ripërdor drejtpërdrejt ndarjen në kuadra dhe transmetimin TLS nga [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), paketën e nisjes, SCRAM-SHA-256, si dhe kodimin/dekodimin e `RowDescription` dhe `DataRow` nga [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Keyspace dhe komandat e inspektimit arrihen përmes PD HTTP API v2, pa pasur nevojë të niset rrethi i klientit TiKV.

## Karakteristika

- Rreth pune `hio` me një bërthamë: lidhjet, TLS dhe kërkesat PD HTTP përfundojnë të gjitha në bërthamën aktuale, pa shtete të ndara ndërmjet thread-eve.
- `clap_args` përgjigjet për analizimin e linjës së komandave dhe mbështet automatikisht `--version` / `--help`; çdo nënkomandë ka faqen e vet të ndihmës.
- `serde_nt` lexon konfigurimin NestedText; përparësia është e fiksuar: linja e komandave > ndryshoret e mjedisit > `.nt` > vlerat parazgjedhje.
- Autentifikimi mbështet cleartext, MD5 dhe SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` dhe `--no-tls` kontrollojnë sigurinë e transmetimit; `--no-tls` ka përparësinë më të lartë.
- Rezultatet dalin në mënyrë të unifikuar si tabela të rreshtuara, CSV ose JSON; në JSON, numrat e plotë, numrat me presje lundruese dhe vlerat logjike ruajnë llojet e tyre origjinale, ndërsa pjesa tjetër jepet si vargje.
- Kur `42501` kthehet nga serveri, procesi del me kod jozero dhe printon një HINT të veprueshëm.

## Ndërtimi dhe ekzekutimi

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Mund të ekzekutohet edhe drejtpërdrejt:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opsione globale

| Opsioni | Përshkrimi |
| --- | --- |
| `--host <HOST>` | Adresa e PostgreSQL / anydbd, parazgjedhje `127.0.0.1` |
| `--port <PORT>` | Porta, parazgjedhje `5432` |
| `--user <USER>` | Roli i hyrjes, mund të shkruhet si `role@tenant` |
| `--password <PASSWORD>` | Fjalëkalimi; nëse nuk jepet, lexohet nga `PGPASSWORD` |
| `--database <DATABASE>` | Baza e të dhënave synim |
| `--tenant <TENANT>` | Tenant-i i seancës; ka përparësi ndaj tenant-it në `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Prefiksi i keyspace-ut për API v2, parazgjedhje `anydb` |
| `--pd <PD>` | Adresa PD HTTP, parazgjedhje `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Detyron tekst të thjeshtë dhe shpërfill `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, parazgjedhje `table` |
| `--config <PATH>` | Lexon skedarin e konfigurimit `.nt` |

`--keyspace-prefix` i dhënë shprehimisht dërgohet si parametri i nisjes `keyspace` ndaj anydbd dhe, njëkohësisht, përdoret nga nënkomandat `keyspace` / `doctor` për të qasur PD API v2.

Rruga e hyrjes përputhet me `pg/server`:

1. `--tenant` përcillet përmes parametrave të nisjes `tenant` dhe `options=-c tenant=...`.
2. `--user role@tenant` ia përcjell drejtpërdrejt emrin e përbërë të rolit serverit për interpretim.
3. SNI i TLS përdor `--host`; kur certifikata mbulohet sipas rregullit `<tenant>.domain`, serveri merr tenant-in nga etiketa më e majtë.

## Skedari i konfigurimit

Shembull i konfigurimit NestedText:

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

`default_tenant_timeout` përdoret si mbrojtje për `statement_timeout` vetëm kur në `tenant create` / `tenant set-timeout` nuk jepet shprehimisht asnjë parametër afatkohor. CLI nuk vendos asnjë kufi të fortë global; kufizimi përfundimtar merret si vlera më e vogël jozero nga katër nivelet: tenant-i, baza, roli dhe seanca.

## Nënkomandat

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` mund të përsëritet. Në modalitetin ndërveprues, deklaratat përfundojnë me `;`, ndërsa `\q`, `quit` dhe `exit` dalin. `RowDescription` dhe `DataRow` analizohen drejtpërdrejt nga shtresa e protokollit; modaliteti i tabelës mbledh rreshtat për të llogaritur gjerësitë e kolonave; CSV / JSON gjithashtu mbështeten.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` në mënyrë parazgjedhje vetëm ngarkon; nëse mungon, shtohet `--auto-create` për të ekzekutuar `POST /pd/api/v2/keyspaces`. `state` kthen kod daljeje jozero kur gjendja nuk është `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` ekzekuton `SET anydb.tenant` në seancën aktuale; ndryshimi nuk ruhet pas daljes së procesit, prandaj komandat e mëvonshme duhet të përcjellin shprehimisht `--tenant acme`.

Parametrat e afatit kohor mbështetin prapashtesat `ms`, `s`, `m`, `h` dhe `d`, duke gjeneruar `CREATE TENANT ... WITH (...)` ose `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Kur `SET` e tejkalon kufirin e tenant-it aktual ose e vendos kufirin brenda tenant-it në `0`, serveri kthen `42501`; CLI e shfaq siç është dhe sugjeron uljen e vlerës ose kontaktimin e `TenantAdmin`. `RESET` i bën shtresat nënës të trashëgojnë sërish kufirin e tenant-it.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rolet ruhen në `SYS_META_ROLE` (tabella fizike 14) dhe janë të izoluara sipas tenant-it; role me të njëjtin emër nuk shihen në tenant-e të tjerë. `--conn-limit` dhe kufijtë e afatit kohor gjithashtu i nënshtrohen tavanit të tenant-it.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` kryen paginim me keyset sipas `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), duke llogaritur rresht pas rreshti në mënyrë fluksuese një hash XOF determinist 256-bitësh (`ihash`), me mbajtje në memorie O(1). Për çdo bllok krahasohet numri i rreshtave dhe hashi; te dallimi i parë shfaqet numri i rreshtave të verifikuara dhe kthehet një kod daljeje jozero. `--sslmode` / `--no-tls` zbatohen njëkohësisht në të dyja skajet.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Bën pyetje vetëm-lexuese ndaj `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` dhe `pg_billing_usage_daily`. Kur formati global i `export` është `table`, kalon automatikisht në CSV; mund të përdoret `--format json` për të eksportuar JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Kontrollon radhazi versionin e PD-së, gjendjen e keyspace-ut të API-së v2, numrin e Region-eve, listën e Store-eve (përfshirë `slow_score`, nëse PD-ja e ofron) si dhe lidhjen në tekst të thjeshtë të portës së PostgreSQL-it dhe përgjigjen e `SSLRequest`. Nëse sona e PD-së, TiKV-së (numri i Region-eve ose gjendja e Store-eve) ose PostgreSQL-it dështon, ose nëse keyspace-u mungon, nuk është aktivizuar, Store-ja është jashtë rrjetit, ka varre ose `slow_score` është më i madh se 1, kthehet një kod daljeje jozero; rezultatet e diagnostikimit gjithsej shfaqen plotësisht.

## Shpjegim për TLS

- `disable`: dërgon vetëm `StartupMessage` në tekst të thjeshtë.
- `allow`: fillimisht dërgon `StartupMessage` në tekst të thjeshtë; nëse serveri e refuzon (p.sh. me `28000`), rihap lidhjen dhe e ngrin TLS përmes `SSLRequest`. Në përputhje me libpq.
- `prefer`: fillimisht dërgon `SSLRequest`; nëse serveri e pranon, ngrin TLS, ndërsa nëse e refuzon ose dorëzimi dështon, kthehet në tekst të thjeshtë.
- `require`: ngritja në TLS është e detyrueshme, por certifikatat nuk kontrollohen (në përputhje me semantikën e libpq).
- `verify-ca`: kontrollon zinxhirin e certifikatave, por jo emrin e host-it; `verify-full`: kontrollon si zinxhirin e certifikatave, ashtu edhe emrin e host-it. Për certifikatën rrënjë, lexohet fillimisht `SSL_CERT_FILE`; në mungim, sondohen radhazi paketat e zakonshme të sistemit (shtigjet e Debian, RHEL, Alpine etj.) dhe, në fund, përdoret direktoriumi `SSL_CERT_DIR`.

## Kufizime të njohura

- `repl slot-status` shfaq LSN-në origjinale të `pg_replication_slots`; vonesa skaj-me-skaj e `pgoutput` dhe `ResolvedTs` e TiKV kërkojnë lidhje të drejtpërdrejtë me runtime-in e TiKV/CDC, por ky CLI nuk krijon një lidhje të tillë.
- `doctor` paraqet gjendjen e PD-së, keyspace-ut, numrit të përgjithshëm të Region-eve, shëndetin e Store-eve (përfshirë `slow_score` të ekspozuar nga PD-ja) dhe arritshmërinë e portës së PG-së; shpërndarja e Region-eve për çdo tabelë dhe pikat e nxehta kërkojnë ndërfaqe shtesë statistikash të PD-së.

## Testimi

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Mbuloja e testimeve:

- Analiza e `clap_args`, përparësia e konfigurimit të `serde_nt`, formatimi i `--sslmode` / `--no-tls` dhe i targetit `role@tenant`.
- Gjenerimi i SQL-it, analiza e kohëzgjatjes, formatimi JSON/CSV dhe logjika e ndarjes së hashit në blloqe.
- Një përgjigjës i lehtë mock PG Wire i ngritur me dëgjuesin `pg/net`: autentikimi me tekst të thjeshtë dhe SCRAM-SHA-256, `shell -c`, verifikimi i pandryshuar i DDL-ve `billing current` dhe `tenant create`, si dhe transmetimi i `42501`.
- `sslmode=allow` rihap lidhjen dhe e ngrin TLS pasi lidhja në tekst të thjeshtë refuzohet me `28000`; lidhja mund të ripërdoret edhe pas një gabimi në `hash_page`.
- Simulohen skajet e PD-së dhe PG-së për të verifikuar se `doctor` kthen një kod daljeje jozero kur Store-ja është jashtë rrjetit ose e ngarkuar, kur mungon numri i Region-eve ose kur TLS-ja e detyrueshme refuzohet.
