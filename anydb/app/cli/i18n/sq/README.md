# anydb_cli

`anydb` është hyrja e unifikuar e komandave në linjën e komandave për anydb: ai është si klient ndërveprues i shkruar plotësisht në Rust për PostgreSQL v3, ashtu edhe mjet i përgjithshëm operativ për organizatat, bazat e të dhënave, rolet, replikimin dhe faturimin. Ky binar quhet `anydb`, crate-i quhet `anydb_cli`, dhe ai shmang qëllimisht varësitë nga `app/embed`, që të mund të ndërtohet paralelisht me motorin e integruar.

Shtresa e protokollit ripërdor drejtpërdrejt formatin e kuadrove dhe transmetimin TLS nga [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), si dhe paketat e nisjes, SCRAM-SHA-256, kodimin/dekodimin e `RowDescription` dhe `DataRow` nga [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Hapësira e çelësave dhe komandat e kontrollit të shëndetit qasen përmes PD HTTP API v2, pa u nevojitur të niset runtime-i i klientit TiKV.

## Karakteristikat

- Nën një runtime `hio` me një bërthamë, lidhjet, TLS-ja dhe kërkesat PD HTTP trajto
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

Mund ta ekzekutoni edhe drejtpërdrejt:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opsionet globale

| Opsioni | Përshkrimi |
| --- | --- |
| `--host <HOST>` | Adresa e PostgreSQL / anydbd, parazgjedhja `127.0.0.1` |
| `--port <PORT>` | Porta, parazgjedhja `5432` |
| `--user <USER>` | roli i hyrjes, mund të shkruhet në formën `role@org` |
| `--password <PASSWORD>` | fjala kalim; nëse nuk jepet, lexohet nga `PGPASSWORD` |
| `--database <DATABASE>` | Baza e dhënash synuar |
| `--org <ORG>` | organizata e seancës; përparësia e saj është më e lartë se organizata në `role@org` |
| `--keyspace-prefix <PREFIX>` | prefiksi i hapësirës së çelësave për API v2, parazgjedhja `anydb` |
| `--pd <PD>` | Adresa PD HTTP, parazgjedhja `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | detyron përdorimin e transmetimit me tekst të thjeshtë, shpërfill `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; parazgjedhja `table` |
| `--config <PATH>` | Lexon një skedar konfigurimi `.nt` |

`--keyspace-prefix` i dhënë shprehimisht i përcellet anydbd-së si parametri i nisjes `keyspace` dhe përdoret gjithashtu nga nënkomandatet `keyspace` / `doctor` për të hyrë në PD API v2.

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
pd: 127.0.0.1:2379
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

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` në mënyrë parazgjedhje kryen vetëm veprimin e ngarkimit; nëse hapësira e çelësave nuk ekziston, mund të shtohet `--auto-create` për të dërguar kërkesën `POST /pd/api/v2/keyspaces`. Kur gjendja nuk është `ENABLED`, `state` kthen një kod daljeje jo-zero.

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

Kontrolloni radhazi versionin e PD-së, gjendjen e hapësirës së çelësave të API-së v2, numrin e Region-eve, listën e Store-ve (nëse PD-ja ofron `slow_score`, kontrolloni edhe atë), si dhe lidhjen në tekst të thjeshtë dhe përgjigjen e `SSLRequest` në portin e PostgreSQL. Kur zbulimi i PD-së, TiKV (numri i Region-eve ose gjendja e Store-ve) ose PostgreSQL dështon, ose kur hapësira e çelësave mungon/është e çaktivizuar, Store është jashtë rrjetit/është shenjuar për heqje, ose `slow_score` tejkalon 1, programi do të kthejë një kod daljeje jozero; megjithatë, do të gjenerohet ende një dalje e plotë diagnostikuese.

## Shpjegime lidhur me TLS

- `disable`: Dërgon vetëm `StartupMessage` në tekst të thjeshtë.
- `allow`: Fillimisht dërgon `StartupMessage` në tekst të thjeshtë; nëse serveri e refuzon (p.sh., duke kthyer `28000`), rihap lidhjen dhe përditëson nëpërmjet `SSLRequest` në TLS. Vepron në mënyrë të njëjtë me libpq.
- `prefer`: Fillimisht dërgon `SSLRequest`; nëse serveri e pranon, përditëson në TLS, ndërsa nëse e refuzon ose dështon dorëzimi, kthehet në lidhje në tekst të thjeshtë.
- `require`: Duhet patjetër të përditësohet në TLS, por certifikatat nuk verifikohen (në përputhje me semantikën e libpq).
- `verify-ca`: Verifikon zinxhirin e certifikatave, por jo emrin e hostit; `verify-full`: Verifikon si zinxhirin e certifikatave, ashtu edhe emrin e hostit. Fillimisht lexon certifikatën rrënjë nga `SSL_CERT_FILE`; nëse nuk gjendet, provon radhazi paketat e zakonshme të certifikatave të sistemit (Debian, RHEL, Alpine dhe shtigje të tjera) dhe, në fund, kthehet te direktoria `SSL_CERT_DIR`.

## Kufizime të njohura

- `repl slot-status` shfaq LSN-në origjinale nga `pg_replication_slots`; vonesa nga njëri skaj në tjetër e `pgoutput` dhe `ResolvedTs` të TiKV kërkon lidhje të drejtpërdrejtë me runtime-et e TiKV/CDC, ndërsa ky CLI nuk krijon lidhje të tilla.
- `doctor` raporton gjendjen e PD-së, të hapësirës së çelësave, numrin e përgjithshëm të Region-eve, shëndetin e Store-ve (përfshirë `slow_score` të ofruar nga PD-ja) dhe arritshmërinë e portit PG; shpërndarja e Region-eve në nivel tabelë dhe zbulimi i pikave të nxehta kërkojnë ndërfaqe shtesë statistikore të PD-së.

## Teste

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Mbuloja e testimit:

- Analiza e `clap_args`, përparësia e konfigurimit `serde_nt`, `--sslmode` / `--no-tls` dhe formati i synimit `role@org`.
- Gjenerimi i SQL, analiza e kohëzgjatjes, formatimi JSON/CSV dhe logjika e ndarjes në blloqe me hash.
- Simulator lehtë i përgjigjeve PG Wire, i ndërtuar mbi dëgjuesin `pg/net`: mbështet autentikimin në tekst të thjeshtë dhe SCRAM-SHA-256, `shell -c`, `billing current`, verifikimin e transmetimit të DDL-së `org create` dhe transmetimin e `42501`.
- `sslmode=allow` rihap lidhjen dhe përditëson në TLS pasi lidhja në tekst të thjeshtë refuzohet me gabimin `28000`; lidhja mund të ripërdoret edhe në rast të një gabimi `hash_page`.
- Simuloni pikat përfundimtare të PD-së dhe PG për të verifikuar nëse `doctor` kthen një kod daljeje jozero kur Store është jashtë rrjetit ose i ngarkuar tepër, kur mungon numri i Region-eve ose kur TLS-ja e kërkuar refuzohet.
