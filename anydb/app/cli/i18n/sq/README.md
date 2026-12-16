# anydb_cli

`anydb` është pika e unifikuar hyrëse në linjën e komandave për anydb: shërben si klient interaktiv i shkruar plotësisht në Rust për PostgreSQL v3, si dhe si mjet i gjithanshëm operativ për organizata, baza të dhënash, role, replikim dhe faturim. Binari quhet `anydb`, kargoja quhet `anydb_cli` dhe, në mënyrë të qëllimshme, nuk varet nga `app/embed`, për të mundësuar ndërtimin paralelisht me motorin e integruar.

Shtresa e protokollit ripërdor drejtpërdrejt kornizimin dhe transportin TLS nga [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), si dhe paketat e nisjes, SCRAM-SHA-256, kodimin dhe dekodimin e `RowDescription` dhe `DataRow` nga [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Komandat për hapësirën e çelësave dhe kontrollin e shëndetit arrihen përmes PD HTTP API v2 dhe nuk kërkojnë nisjen e rrethit të punës të klientit TiKV.

## Karakteristikat

- Në një rreth pune `hio` me një bërthamë të vetme, lidhjet, TLS-ja dhe kërkesat PD HTTP trajtohen të gjitha në bërthamën aktuale, pa gjendje të përbashkët midis fijeve.
- `clap_args` merret me analizimin e linjës së komandave dhe mbështet automatikisht `--version` / `--help`; çdo nënkomandë ka faqen e vet të dedikuar të ndihmës.
- `serde_nt` lexon konfigurimin NestedText; përparësia përcaktohet në mënyrë të fikse: linja e komandave > variablat mjedisorë > `.nt` > vlerat parazgjedhëse.
- Autentifikimi mbështet tekstin e thjeshtë, MD5 dhe SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` dhe `--no-tls` kontrollojnë sigurinë e transportit; `--no-tls` ka përparësinë më të lartë.
- Rezultatet paraqiten në mënyrë të njëtrajtshme si tabela të rreshtuara, CSV ose JSON; në JSON, numrat e plotë, numrat me presje lundruese dhe vlerat logjike ruajnë llojet e tyre origjinale, ndërsa të gjitha vlerat e tjera shfaqen si vargje.
- Kur serveri kthen `42501`, procesi përfundon me kod jozero dhe shtyp HINT të zbatueshëm.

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
| `--user <USER>` | Roli i hyrjes, i cili mund të shkruhet si `role@org` |
| `--password <PASSWORD>` | Fjalëkalimi; nëse nuk jepet, lexon `PGPASSWORD` |
| `--database <DATABASE>` | Baza e dhënash synuar |
| `--org <ORG>` | Organizata e seancës; ka përparësi ndaj organizatës në `role@org` |
| `--keyspace-prefix <PREFIX>` | Paraemëtimi i hapësirës së çelësave për API v2, parazgjedhja `anydb` |
| `--pd <PD>` | Adresa PD HTTP, parazgjedhja `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Detyron përdorimin e tekstit të hapur, duke shpërfillur `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; parazgjedhje `table` |
| `--config <PATH>` | Lexon një skedar konfigurimi `.nt` |

Një `--keyspace-prefix` i dhënë shprehimisht i dërgohet anydbd-së si parametri i nisjes `keyspace` dhe njëkohësisht përdoret nga nënkomandat `keyspace` / `doctor` për të qasur PD API v2.

Rrugëtimi i hyrjes është i përputhur me `pg/server`:

1. `--org` përcillet përmes parametrit të nisjes `org` dhe `options=-c org=...`.
2. `--user role@org` e përcell drejtpërdrejt emrin e përbërë të rolit te serveri për zgjidhje.
3. SNI-ja e TLS përdor `--host`; kur një certifikatë e zëvendëson konventën `<org>.domain`, serveri e përcakton org-në nga etiketa më e majtë.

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

`default_org_timeout` shërben si zgjidhje rezervë për `statement_timeout` vetëm kur nuk specifikohen shprehimisht parametra afati në `org create` / `org set-timeout`. CLI-ja nuk vendos asnjë kufi global të ashpër; kufiri efektiv është vlera më e vogël jo-zero midis shtresave org, bazë të dhënash, rol dhe seance.

## Nënkomandat

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` mund të përsëritet. Në modalitetin interaktiv, deklaratat përfundojnë me `;`, ndërsa `\q`, `quit` ose `exit` e mbyllin seancën. `RowDescription` dhe `DataRow` analizohen drejtpërdrejt nga shtresa e protokollit; modaliteti tabelar i mbledh rreshtat për të llogaritur gjerësitë e kolonave; mbështeten gjithashtu CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` kryen vetëm ngarkim si parazgjedhje; nëse keyspace-u mungon, shtoni `--auto-create` për të dërguar një kërkesë `POST /pd/api/v2/keyspaces`. `state` kthen një kod daljeje jo-zero kur gjendja nuk është `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` ekzekuton `SET anydb.org` në seancën aktuale dhe nuk mbahet pas daljes së procesit; komandat pasuese duhet të përcjellin shprehimisht `--org acme`.

Parametrat e skadimit mbështesin prapashtesat `ms`, `s`, `m`, `h` dhe `d`, duke gjeneruar `CREATE ORG ... WITH (...)` ose `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Kur `SET` tejkalon kufirin aktual të org-ut ose vendos një kufi brenda org-ut në `0`, serveri kthen `42501`; CLI-ja e shfaq atë siç është dhe sugjeron uljen e vlerës ose kontaktimin e `OrgAdmin`. `RESET` bën që shtresa e fëmijës të rimarrë kufirin e org-ut.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Role-t ruhen në `SYS_META_ROLE` (tabelë fizike 14) dhe janë të izoluara sipas org-ut; një rol me të njëjtin emër është i padukshëm në org-e të tjera. `--conn-limit` dhe kufijtë e skadimit janë gjithashtu të kufizuara nga tavani i org-ut.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` kryen pagimin e bashkësisë përmes `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), duke llogaritur rrjedhshëm, rresht pas rreshti, një hash XOF determinist 256-bitësh (`ihash`) me memorie O(1). Çdo bllok krahason numrin e rreshtave dhe hash-in; mosmarrëveshja e parë shfaq numrin e rreshtave të verifikuara dhe kthen një kod daljeje jo-zero. `--sslmode` / `--no-tls` zbatohen njëkohësisht në të dyja skajet.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Pyetje vetëm-leximi kundër `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` dhe `pg_billing_usage_daily`. `export` kthehet automatikisht te CSV kur formati global është `table`; përdorni `--format json` për të eksportuar si JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Kontrollon me radhë versionin e PD-së, statusin e keyspace-ut të API v2, numrin e Rajoneve, listën e Store-ve (përfshirë `slow_score` nëse ofrohet nga PD-ja) si dhe lidhshmërinë me tekst të thjeshtë dhe përgjigjen e `SSLRequest` në portin e PostgreSQL. Kthehet një kod daljeje jo-zero kur provat e PD-së, TiKV (numri i Rajoneve ose statusi i Store-it) ose të PostgreSQL dështojnë, ose kur mungon ose është çaktivizuar një keyspace, kur një Store është jashtë linje ose i shënuar si i fshirë, ose kur `slow_score` tejkalon 1; megjithatë, dalja diagnostikuese e plotë vazhdon të prodhohet.

## Shënime për TLS

- `disable`: Dërgon vetëm një `StartupMessage` me tekst të thjeshtë.
- `allow`: Dërgon fillimisht një `StartupMessage` me tekst të thjeshtë; nëse serveri e refuzon (p.sh., `28000`), rikthe lidhjen dhe e përmirëson në TLS përmes `SSLRequest`. Në përputhje me libpq.
- `prefer`: Dërgon fillimisht `SSLRequest`; e përmirëson lidhjen në TLS nëse serveri e pranon, ndërsa kthehet në tekst të thjeshtë nëse refuzohet ose dështon dorëzimi.
- `require`: Përmirësimi në TLS është i detyrueshëm, por certifikata nuk vërtetohet (në përputhje me semantikën e libpq).
- `verify-ca`: Vërteton zinxhirin e certifikatave, por jo emrin e hostit; `verify-full`: vërteton si zinxhirin, ashtu edhe emrin e hostit. Certifikata rrënjësore lexohet fillimisht nga `SSL_CERT_FILE`; përndryshe, provohen me radhë paketat e zakonshme të sistemit (Debian, RHEL, Alpine dhe shtigje të tjera), me një kthim përfundimtar te direktoria `SSL_CERT_DIR`.

## Kufizime të njohura

- `repl slot-status` prodhon LSN-në e papërpunuar nga `pg_replication_slots`; vonesa nga skaj në skaj për `pgoutput` dhe `ResolvedTs` të TiKV kërkon një lidhje të drejtpërdrejtë me runtime-in e TiKV/CDC, e cila kjo CLI nuk e krijon.
- `doctor` raporton PD-në, keyspace-in, numrin e përgjithshëm të Rajoneve, shëndetin e Store-ve (përfshirë `slow_score` të eksponuar nga PD-ja) dhe arritshmërinë e portit PG; shpërndarja e Rajoneve për çdo tabelë dhe zbulimi i pikave të nxehta kërkojnë ndërfaqe shtesë statistikore të PD-së.

## Teste

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Mbuloja e testeve:

- Përpunimi i `clap_args`, përparësia e konfigurimit `serde_nt`, `--sslmode` / `--no-tls` dhe formatimi i objektivit `role@org`.
- Gjenerimi i SQL, përpunimi i kohëzgjatjes, formatimi JSON/CSV dhe logjika e ndarjes në copa me hash.
- Një përgjigjës i lehtë i protokollit PG Wire, i ndërtuar mbi një dëgjues `pg/net`: autentikim me tekst të thjeshtë dhe SCRAM-SHA-256, `shell -c`, vërtetimi i përcjelljes së DDL për `billing current` dhe `org create`, si dhe përcjellja e gabimit `42501`.
- `sslmode=allow` rikthen lidhjen dhe e përmirëson në TLS pasi teksti i thjeshtë refuzohet me `28000`; lidhja mbetet e ripërdorshme pas një gabimi `hash_page`.
- Simulohet pikat e skajit PD dhe PG për të verifikuar se `doctor` kthen një kod daljeje jozero kur një Store është jashtë funksionit ose i ngarkuar tepër, numri i Rajoneve mungon, ose TLS-ja e kërkuar refuzohet.
