# anydb_cli

`anydb`-ը anydb-ի միասնական կոմանդային գծի մուտքն է․ զուտ Rust-ով իրականացված PostgreSQL v3 փոխազդող կլիենտ և՛ տենանտների, շտեմարանների, դերերի, կրկնօրինակման ու վճարման համար համակցված գործառնական գործիք։ Երկկետանի անունը՝ `anydb`, crate-ի անունը՝ `anydb_cli`․ դիտավորված կերպով կախված չէ `app/embed`-ից, ուստի կարող է զուգահեռ կառուցվել ներկառուցված շարժիչի հետ։

Արձանագրության շերտը ուղղակիորեն վերօգտագործում է [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)-ի շրջանակավորումն ու TLS փոխանցումը, ինչպես նաև [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)-ի մեկնարկային փաթեթը, SCRAM-SHA-256-ը, `RowDescription`-ի և `DataRow`-ի կոդավորումն ու ապակոդավորումը։ Keyspace-ի ու ստուգման հրահանգները հասանելի են PD HTTP API v2-ի միջոցով՝ առանց TiKV կլիենտի ռունտայմը գործարկելու անհրաժեշտության։

## Հնարավորություններ

- Միամիջուկ `hio` ռունտայմում կապերը, TLS-ը և PD HTTP հարցումները կատարվում են նույն միջուկում՝ առանց զուգահեռ հոսքերի միջև ընդհանուր վիճակի։
- `clap_args`-ը պատասխանատու է կոմանդային գծի վերլուծության համար և աջակցում է ավտոմատ `--version` / `--help`-ին․ յուրաքանչյուր ենթահրահանգ ունի առանձին օգնության էջ։
- `serde_nt`-ը կարդում է NestedText կարգավորումները․ նախապատվությունների հերթականությունը հաստատուն է՝ կոմանդային գիծ > միջավայրի փոփոխականներ > `.nt` > լռելյայն արժեքներ։
- Հավաստագրումն աջակցում է cleartext-ի, MD5-ի և SCRAM-SHA-256-ի (RFC 5802 / 7677)։
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full`-ը և `--no-tls`-ը կառավարում են փոխանցման անվտանգությունը․ `--no-tls`-ն ունի ամենաբարձր նախապատվությունը։
- Արդյունքները միասնականորեն դուրս են բերվում հավասարեցված աղյուսակի, CSV-ի կամ JSON-ի տեսքով․ JSON-ում ամբողջական, կոտորակային և բուլյան արժեքները պահպանում են իրենց բնիկ տեսակները, իսկ մնացածը դուրս է բերվում որպես տեքստ։
- Երբ սերվերը վերադարձնում է `42501`-ը, գործընթացը դուրս է գալիս ոչ զրոյական ելքի կոդով և տպում գործող HINT։

## Կառուցում և գործարկում

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Կարելի է նաև ուղղակի գործարկել՝

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Գլոբալ տարբերակներ

| Տարբերակ | Նկարագրություն |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd հասցե, լռելյայն՝ `127.0.0.1` |
| `--port <PORT>` | Պորտ, լռելյայն՝ `5432` |
| `--user <USER>` | Մուտքի դեր, կարելի է գրել `role@tenant` տեսքով |
| `--password <PASSWORD>` | Գաղտնաբառ․ եթե չի նշված, կարդում է `PGPASSWORD`-ը |
| `--database <DATABASE>` | Թիրախային շտեմարան |
| `--tenant <TENANT>` | Սեսիայի տենանտ․ նախապատվություն ունի `role@tenant`-ի տենանտի նկատմամբ |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace-ի նախածանց, լռելյայն՝ `anydb` |
| `--pd <PD>` | PD HTTP հասցե, լռելյայն՝ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Հարկադրում է պարզ տեքստ՝ անտեսելով `sslmode`-ը |
| `--format <FORMAT>` | `table`, `json`, `csv`, լռելյայն՝ `table` |
| `--config <PATH>` | Կարդում է `.nt` կարգավորման ֆայլը |

Ակտիվորեն նշված `--keyspace-prefix`-ը որպես մեկնարկային պարամետր `keyspace` փոխանցվում է anydbd-ին և միաժամանակ հասանելի է `keyspace` / `doctor` ենթահրահանգներին՝ PD API v2-ին դիմելու համար։

Մուտքի ուղղորդումը համապատասխանեցված է `pg/server`-ին՝

1. `--tenant`-ը փոխանցվում է մեկնարկային պարամետրով `tenant`-ի և `options=-c tenant=...`-ի միջոցով։
2. `--user role@tenant`-ը կոմպոզիտ դերի անունն ուղղակիորեն փոխանցում է սերվերին՝ վերլուծելու համար։
3. TLS SNI-ի համար օգտագործվում է `--host`-ը․ երբ հավաստագրերը `<tenant>.domain` կոնվենցիայով փոխարինվում են, սերվերը տենանտը որոշում է ամենաձախ պիտակից։

## Կարգավորման ֆայլեր

NestedText կարգավորման օրինակ՝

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

`default_tenant_timeout`-ը միայն այն դեպքում է օգտագործվում որպես `statement_timeout`-ի պահուստային արժեք, երբ `tenant create` / `tenant set-timeout`-ի ժամանակ ակտիվորեն չի նշված որևէ ժամանակաշեմ։ CLI-ն որևէ գլոբալ կոշտ սահմանափակում չի կիրառում․ վերջնական սահմանափակումը որոշվում է տենանտի, շտեմարանի, դերի և սեսիայի չորս շերտերից՝ չզրոյական արժեքներից փոքրագույնը վերցնելով։

## Որոնքահրահանգներ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c`-ն կարելի է կրկնել։ Փոխազդող ռեժիմում հրահանգն ավարտվում է `;`-ով, իսկ `\q`, `quit`, `exit`-ը դուրս են բերում։ `RowDescription`-ն ու `DataRow`-ն ուղղակիորեն վերլուծվում են արձանագրության շերտի կողմից, իսկ աղյուսակային ռեժիմում տողերը հավաքվում են սյունակների լայնությունը հաշվարկելու համար․ CSV / JSON-ն նույնպես աջակցվում է։

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load`-ը լռելյայն միայն բեռնում է․ եթե անհասանելի է, `--auto-create`-ով կատարվում է `POST /pd/api/v2/keyspaces`-ը։ `state`-ը, եթե վիճակը `ENABLED` չէ, վերադարձնում է ոչ զրոյական ելքի կոդ։

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use`-ը ներկա սեսիայում կատարում է `SET anydb.tenant`-ը և արդյունքը չի պահպանվում գործընթացի ավարտից հետո․ հաջորդ հրահանգներում ակտիվորեն փոխանցեք `--tenant acme`-ը։

Ժամանակաշեմի պարամետրերն աջակցում են `ms`, `s`, `m`, `h`, `d` հավելումներին և առաջացնում են `CREATE TENANT ... WITH (...)` կամ `ALTER TENANT ... SET (...)`։

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Երբ `SET`-ը գերազանցում է ներկա տենանտի վերին սահմանը կամ տենանտի ներսի սահմանը դարձնում է `0`, սերվերը վերադարձնում է `42501`․ CLI-ն այն ցուցադրում է անփոփոխ և առաջարկում նվազեցնել արժեքը կամ կապվել `TenantAdmin`-ի հետ։ `RESET`-ը ստիպում է ենթաշերտերին կրկին ժառանգել տենանտի վերին սահմանը։

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Դերերը պահվում են `SYS_META_ROLE`-ում (ֆիզիկական աղյուսակ 14) և մեկուսացված են տենանտներով․ նույնանուն դերերը մյուս տենանտներում անտեսանելի են։ `--conn-limit`-ն ու ժամանակաշեմի վերին սահմանը նույնպես ենթակա են տենանտի վերին սահմանին։

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

«verify-sync»-ը կատարում է keyset էջավորում `ORDER BY <pk>`-ով (`WHERE (pk...) > (last_pk...)`), շարք առ շարք հոսքային կերպով հաշվարկում է 256 բիթի որոշակի XOF հեշ («ihash»), իսկ հիշողության ծախսը O(1) է։ Յուրաքանչյուր բլոկում համեմատվում են շարքերի քանակն ու հեշը, առաջին տարբերության դեպքում դուրս է գրվում ստուգված շարքերի քանակը և վերադարձվում է ոչ զրոյական ավարտի կոդ։ `--sslmode`/`--no-tls`-ը միաժամանակ կիրառվում են երկու կողմերի նկատմամբ։

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Կարդումից միայն հարցումներ՝ `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` և `pg_billing_usage_daily`։ Եթե `export`-ի ընդհանուր ձևաչափը `table` է, այն ինքնաբերաբար անցնում է CSV, իսկ JSON արտածելու համար կարելի է օգտագործել `--format json`։

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Հերթականությամբ ստուգվում են PD-ի տարբերակը, API v2 keyspace-ի վիճակը, Region-ների քանակը, Store-ների ցուցակը (ներառյալ `slow_score`-ը, եթե PD-ն ապահովում է) և PostgreSQL-ի պորտի պարզ տեքստային հաղորդակցվածությունը և `SSLRequest`-ի արձագանքը։ PD-ի, TiKV-ի (Region-ների քանակի կամ Store-ների վիճակի առումով) կամ PostgreSQL-ի հայտնաբերման ձախողման, keyspace-ի բացակայության կամ անջատված լինելու, Store-ի անցանց լինելու, անգրավի առկայության կամ `slow_score`-ի 1-ից բարձր լինելու դեպքում վերադարձվում է ոչ զրոյական ավարտի կոդ, սակայն ախտորոշման արդյունքները լիարժեքորեն դուրս են գրվում։

## TLS-ի մասին

- `disable`․ ուղարկվում է միայն պարզ տեքստային `StartupMessage`։
- `allow`․ նախ ուղարկվում է պարզ տեքստային `StartupMessage`․ եթե սերվերը մերժում է (օրինակ՝ `28000` կոդով), կապը վերամիացվում և TLS-ով թարմացվում է `SSLRequest`-ի միջոցով։ Համապատասխանում է libpq-ին։
- `prefer`․ նախ ուղարկվում է `SSLRequest`․ եթե սերվերն ընդունում է, TLS-ը թարմացվում է, իսկ մերժման կամ ձեռքբերման ձախողման դեպքում հետ ենք գնում պարզ տեքստին։
- `require`․ TLS-ի թարմացումը պարտադիր է, սակայն վկայականները չեն ստուգվում (համապատասխանում է libpq-ի իմաստաբանությանը)։
- `verify-ca`․ ստուգվում է վկայականների շղթան, սակայն հյուրընկալողի անունը՝ ոչ․ `verify-full`․ ստուգվում են և՛ վկայականների շղթան, և՛ հյուրընկալողի անունը։ Ակնադիր վկայականի համար նախընտրվում է `SSL_CERT_FILE`-ը, ապա հաջորդաբար փնտրվում են համակարգի տարածված bundle-ները (Debian, RHEL, Alpine և այլնի ուղիները), իսկ վերջում օգտագործվում է `SSL_CERT_DIR` պանակը։

## Հայտնի սահմանային դեպքեր

- `repl slot-status`-ը դուրս է գրում `pg_replication_slots`-ի սկզբնական LSN-ը։ `pgoutput`-ի ծայրից ծայր ուշացումը և TiKV-ի `ResolvedTs`-ը պահանջում են ուղղակի կապ TiKV/CDC գործարկման շրջանակի հետ, սակայն այս CLI-ն այդպիսի կապ չի ստեղծում։
- `doctor`-ը տրամադրում է տեղեկություններ PD-ի, keyspace-ի, Region-ների ընդհանուր քանակի, Store-ների առողջության (ներառյալ PD-ի բացահայտած `slow_score`-ը) և PG պորտի հասանելիության մասին։ Ամեն աղյուսակի Region-ների բաշխումն ու շոգ կետերը պահանջում են PD-ի լրացուցիչ վիճակագրական ինտերֆեյսներ։

## Փորձարկումներ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Փորձարկումների ընդգրկումը՝

- `clap_args`-ի վերլուծում, `serde_nt`-ի կարգավորումների առաջնահերթություն, `--sslmode`/`--no-tls` և `role@tenant` թիրախի ձևաչափում։
- SQL-ի ձևավորում, տևողության վերլուծում, JSON/CSV ձևաչափում և հեշի բլոկավորման տրամաբանություն։
- Թեթևակի mock PG Wire արձագանքիչ՝ կառուցված `pg/net` լսարանի հիման վրա․ պարզ տեքստային և SCRAM-SHA-256 հաստատում, `shell -c`, `billing current`, `tenant create` DDL-ի բնօրինակ ստուգում և `42501`-ի անմիջական փոխանցում։
- `sslmode=allow`-ի դեպքում, եթե պարզ տեքստային կապը մերժվում է `28000` կոդով, կապը վերամիացվում և TLS-ով թարմացվում է․ `hash_page`-ի սխալից հետո կապը դեռ կարելի է վերօգտագործել։
- Մոդելավորվում են PD-ի և PG-ի կետերը՝ ստուգելու, թե անցանց կամ մեծ բեռնվածությամբ Store-ների, բացակայող Region-ների քանակի, անհրաժեշտ TLS-ի մերժման դեպքում `doctor`-ը վերադարձնում է ոչ զրոյական ավարտի կոդ։
