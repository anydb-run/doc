# anydb_cli

`anydb` është hyrja e unifikuar në linjën e komandave për anydb: si një klient ndërveprues i shkruar plotësisht në Rust për PostgreSQL v3, ashtu edhe një mjet operativ për organizatat, bazat e të dhënave, rolet, replikimin dhe faturimin. Ky binar quhet `anydb`, kreta quhet `anydb_cli` dhe i shmang qëllimisht varësitë nga `app/embed`, në mënyrë që të mund të ndërtohet paralelisht me motorin e integruar.

Shtresa e protokollit ripërdor drejtpërdrejt formatin e kuadrove dhe transmetimin TLS nga [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), si dhe paketimin e nisjes, SCRAM-SHA-256, `RowDescription` dhe kodimin/dekodimin e `DataRow` nga [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto).

## Karakteristikat

- Nën një rreth pune `hio` me një bërthamë, si lidhja, ashtu edhe dorëzimi TLS trajtohen në të njëjtën bërthamë, pa ndarë gjendje ndërmjet fijeve.
- `clap_args` përgjigjet për analizimin e linjës së komandave dhe mbështet ofrimin automatik të `--version` / `--help`; çdo nënkomandë ka faqen e vet të pavarur të ndihmës.
- `serde_nt` përdoret për të lexuar konfigurimin NestedText; përparësia është e fiksuar: linja e komandave > ndryshoret e mjedisit > skedarët `.nt` > vlerat parazgjedhje.
- Autentifikimi mbështet tekst të thjeshtë, MD5 dhe SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` dhe `--no-tls` përdoren për të kontrolluar sigurinë e transmetimit; ndër to, `--no-tls` ka përparësinë më të lartë.
- Rezultatet dalin në mënyrë të unifikuar në formën e tabelave të rreshtuara, CSV ose JSON; në JSON, numrat e plotë, numrat me presje dhe vlerat logjike ruajnë llojet e tyre origjinale, ndërsa të gjitha vlerat e tjera dalin si vargje.
- Kur serveri kthen `42501`, procesi përfundon me një kod daljeje jo-zero dhe printon një mesazh HINT të veprueshëm.

## Ndërtimi dhe ekzekutimi

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Mund të ekzekutohet edhe drejtpërdrejt:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opsionet globale

- `--host <HOST>`: adresa e PostgreSQL / anydbd, me vlerën parazgjedhëse `127.0.0.1`
- `--port <PORT>`: porti, me vlerën parazgjedhëse `5432`
- `--user <USER>`: roli i hyrjes, i shkruar mund të jetë në formën `role@org`
- `--password <PASSWORD>`: fjala e kalimit; nëse nuk jepet, lexohet nga `PGPASSWORD`
- `--database <DATABASE>`: baza e të dhënave synuar
- `--org <ORG>`: organizata e seancës; ka përparësi ndaj organizatës në `role@org`
- `--keyspace-prefix <PREFIX>`: parashtesa e përbashkët e hapësirës së çelësve për motorët, me vlerën parazgjedhëse `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: detyron përdorimin e transmetimit të paencuar dhe shpërfill `sslmode`
- `--format <FORMAT>`: `table`, `json`, `csv`; me vlerën parazgjedhëse `table`
- `--config <PATH>`: lexon skedarin e konfigurimit `.nt`

`--keyspace-prefix` i dhënë shprehimisht përcillet te anydbd si parametri i nisjes `keyspace`.

Rrugëtimi i hyrjes mbetet në përputhje me `pg/server`:

1. `--org` përcellet përmes parametrit të nisjes `org` dhe `options=-c org=...`.
2. `--user role@org` i përcelon serverit emrin e përbërë të rolit drejtpërdrejt për analizim.
3. TLS SNI përdor `--host`; kur certifikata e mbulon konventën `<org>.domain`, serveri e nxerr org-në nga etiketa më e majtë.

## Skedarët e konfigurimit

Shembull i konfigurimit NestedText:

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

`default_org_timeout` shërben si vlerë rezervë për `statement_timeout` vetëm kur në `org create` / `org set-timeout` nuk specifikohet shprehimisht parametri i kohës së skadencës. CLI-ja nuk vendos kufi global të rreptë; kufizimi që zbatohet në të vërtetë është vlera më e vogël jo-zero mes niveleve të organizatës, bazës së të dhënave, rolit dhe seancës.

## Nënkomandat

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` mund të përdoret disa herë. Në modalitetin ndërveprues, deklaratat përfundojnë me `;`, ndërsa `\q`, `quit` ose `exit` mund ta përfundojnë seancën. `RowDescription` dhe `DataRow` analizohen drejtpërdrejt nga shtresa e protokollit; modaliteti tabelor mbledh rreshtat për të llogaritur gjerësitë e kolonave; mbështeten gjithashtu formatet CSV / JSON.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` ekzekuton `SET anydb.org` në seancën aktuale, por ky vendim nuk ruhet pas daljes së procesit; komandat e mëvonshme duhet të kalojnë shprehimisht `--org acme`.

Parametrat e kohës së skadencës mbështetin prapashtesat `ms`, `s`, `m`, `h` dhe `d`, duke gjeneruar `CREATE ORG ... WITH (...)` ose `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Kur `SET` kapërcen kufirin aktual të organizatës, ose kur kufiri i brendshëm i organizatës vendoset në `0`, serveri kthen `42501`; CLI-ja e shfaq gabimin ashtu siç është dhe sugjeron uljen e vlerës ose kontaktimin e `OrgAdmin`. `RESET` bën që nivelet nënordhitare të trashëgojnë sërish kufirin e organizatës.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rolet ruhen në `SYS_META_ROLE` (tabelë fizike 14) dhe janë të izoluara sipas organizatës; rolet me emër të njëjtë nuk shihen në organizata të tjera. `--conn-limit` dhe kufijtë e kohës së skadencës po ashtu i nënshtrohen kufijve të organizatës.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` kryen faqësimin me keys duke përdorur `ORDER BY <pk>` (pra `WHERE (pk...) > (last_pk...)`), duke llogaritur në rrjedhë, rresht pas rreshti dhe me memorie O(1), një hash XOF determinist 256-bitësh (`ihash`). Për çdo bllok krahasohet numri i rreshtave me vlerën e hash-it; kur zbulohet dallimi i parë, shfaqet numri i rreshtave të verifikuar dhe kthehet një kod daljeje jo-zero. `--sslmode` / `--no-tls` zbatohen njëkohësisht në të dyja anët.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Pyetje vetëm leximi për `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` dhe `pg_billing_usage_daily`. Kur formati global është `table`, `export` do të kthehet automatikisht në CSV; përdorni `--format json` për të eksportuar në JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Raporton parashtesën e konfiguruar të hapësirës së çelësve dhe motorin e zgjedhur (`--engine`), dhe kur `pg` është aktivizuar, kontrollon lidhshmërinë në tekst të thjeshtë të portit të PostgreSQL-it dhe përgjigjen e `SSLRequest`. Kur `--engine` ka një vlerë të pavlefshme, zbulimi i PostgreSQL-it dështon ose skadon, ose TLS kërkohet por refuzohet, kthehet një kod daljeje jozero; megjithatë, prodhohet ende dalja e plotë diagnostikuese.

## Shpjegime lidhur me TLS

- `disable`: Dërgon vetëm `StartupMessage` në tekst të thjeshtë.
- `allow`: Fillimisht dërgon `StartupMessage` në tekst të thjeshtë; nëse serveri e refuzon (p.sh., duke kthyer `28000`), rihap lidhjen dhe përditëson nëpërmjet `SSLRequest` në TLS. Vepron në mënyrë të njëjtë me libpq.
- `prefer`: Fillimisht dërgon `SSLRequest`; nëse serveri e pranon, përditëson në TLS, ndërsa nëse e refuzon ose dështon dorëzimi, kthehet në lidhje në tekst të thjeshtë.
- `require`: Duhet patjetër të përditësohet në TLS, por certifikatat nuk verifikohen (në përputhje me semantikën e libpq).
- `verify-ca`: Verifikon zinxhirin e certifikatave, por jo emrin e hostit; `verify-full`: Verifikon si zinxhirin e certifikatave, ashtu edhe emrin e hostit. Fillimisht lexon certifikatën rrënjë nga `SSL_CERT_FILE`; nëse nuk gjendet, provon radhazi paketat e zakonshme të certifikatave të sistemit (Debian, RHEL, Alpine dhe shtigje të tjera) dhe, në fund, kthehet te direktoria `SSL_CERT_DIR`.

## Kufizime të njohura

- `repl slot-status` shfaq LSN-në origjinale nga `pg_replication_slots`; vonesa fundorë-fundorë e `pgoutput` dhe e nivelit të replikimit duhet të verifikohet duke pyetur drejtpërdrejt gjendjen e ekzekutimit të replikimit të serverit.
- `doctor` kontrollon arritshmërinë e nyjës, negociatën TLS dhe konfigurimin e ndezjes/fikjes së motorit, por nuk ofron informacion mbi shpërndarjen e fragmenteve në nivel tabelë.

## Teste

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Mbuloja e testimit:

- Analiza e `clap_args`, përparësia e konfigurimit `serde_nt`, `--sslmode` / `--no-tls` dhe formati i synimit `role@org`.
- Gjenerimi i SQL, analiza e kohëzgjatjes, formatimi JSON/CSV dhe logjika e ndarjes në blloqe me hash.
- Simulator lehtë i përgjigjeve PG Wire, i ndërtuar mbi dëgjuesin `pg/net`: mbështet autentikimin në tekst të thjeshtë dhe SCRAM-SHA-256, `shell -c`, `billing current`, verifikimin e transmetimit të DDL-së `org create` dhe transmetimin e `42501`.
- `sslmode=allow` rihap lidhjen dhe përditëson në TLS pasi lidhja në tekst të thjeshtë refuzohet me gabimin `28000`; lidhja mund të ripërdoret edhe në rast të një gabimi `hash_page`.
- Simulohen pika e fundit TCP e PostgreSQL-it dhe `SSLRequest`, për të verifikuar nëse `doctor` kthen një kod daljeje jozero kur porti është i paarritshëm ose TLS-ja e kërkuar refuzohet.
