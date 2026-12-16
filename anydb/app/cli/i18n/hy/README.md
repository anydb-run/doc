# anydb_cli

`anydb`-ը anydb-ի միասնական հրամանագծային մուտքի կետն է․ այն միաժամանակ PostgreSQL v3-ի զուտ Rust-ով գրված ինտերակտիվ հաճախորդն է և կազմակերպությունների, տվյալների բազաների, դերերի, ռեպլիկացիայի ու վճարման համար համակցված գործառնական գործիք։ Բինար ֆայլը կոչվում է `anydb`, կրեյթը՝ `anydb_cli`, և այն դիտավորյալ չի կախվում `app/embed`-ից՝ կարելի լինելու համար կառուցվել ներկառուցված շարժիչի հետ զուգահեռ։

Պրոտոկոլային շերտն ուղղակիորեն վերօգտագործում է [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)-ի շրջանակավորումն ու TLS փոխանցումը, ինչպես նաև [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)-ի մեկնարկային փաթեթները, SCRAM-SHA-256-ը, `RowDescription`-ի և `DataRow`-ի կոդավորումն ու ապակոդավորումը։ Keyspace-ի և առողջության ստուգման հրամաններին հասանելիությունը իրականացվում է PD HTTP API v2-ի միջոցով և չի պահանջում TiKV հաճախորդի գործառնական միջավայրը գործարկելը։

## Հնարավորություններ

- Մեկ-ուլուզ `hio` գործառնական միջավայրում կապերը, TLS-ը և PD HTTP հարցումները բոլորը մշակվում են ներկայիս կորիզում՝ առանց թրեդների միջև կիսված վիճակի։
- `clap_args`-ը կատարում է հրամանագծային վերլուծություն և աջակցում է `--version` / `--help`-ի ավտոմատ աշխատանքին․ յուրաքանչյուր ենթահրաման ունի իր առանձնացված օգնության էջը։
- `serde_nt`-ը կարդում է NestedText կարգավորումները․ առաջնահերթությունը հաստատված է հետևյալ հաջորդականությամբ՝ հրամանագիծ > միջավայրի փոփոխականներ > `.nt` > ստանդարտ արժեքներ։
- Հավաստագրումն աջակցում է բաց տեքստին, MD5-ին և SCRAM-SHA-256-ին (RFC 5802 / 7677)։
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` և `--no-tls` կարգավորումները վերահսկում են փոխանցման անվտանգությունը․ `--no-tls`-ն ունի ամենաբարձր առաջնահերթությունը։
- Արդյունքները միատեսակ արտաբերվում են որպես հարթված աղյուսակներ, CSV կամ JSON․ JSON-ում ամբողջ թվերը, կոտորակային թվերն ու բուլյան արժեքները պահպանում են իրենց բնիկ տեսակները, մինչդեռ բոլոր մյուս արժեքները արտաբերվում են որպես տեքստային միացումներ։
- Երբ սերվերը վերադարձնում է `42501` կոդ, գործընթացը ավարտվում է ոչ զրոյական կոդով և տպում գործնական ցուցում։

## Կառուցում և գործարկում

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Կարող եք այն գործարկել նաև ուղղակիորեն՝

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Գլոբալ կարգավորումներ

| Կարգավորում | Նկարագրություն |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd հասցե, ստանդարտ՝ `127.0.0.1` |
| `--port <PORT>` | Պորտ, ստանդարտ՝ `5432` |
| `--user <USER>` | Մուտքի դեր, որը կարելի է գրել որպես `role@org` |
| `--password <PASSWORD>` | Գաղտնաբառ․ եթե չի նշված, կարդում է `PGPASSWORD` |
| `--database <DATABASE>` | Թիրախային տվյալների բազա |
| `--org <ORG>` | Սեսիայի կազմակերպություն․ առաջնահերթություն ունի `role@org`-ի կազմակերպության նկատմամբ |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace-ի նախածանց, ստանդարտ՝ `anydb` |
| `--pd <PD>` | PD HTTP հասցե, ստանդարտ՝ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Ստիպողաբար օգտագործել պարզ տեքստ՝ անտեսելով `sslmode`-ը |
| `--format <FORMAT>` | `table`, `json`, `csv`; լռելյայն՝ `table` |
| `--config <PATH>` | Կարդում է `.nt` կազմաձևման ֆայլ |

Ակնհայտորեն տրամադրված `--keyspace-prefix`-ը փոխանցվում է anydbd-ին որպես `keyspace` մեկնարկային պարամետր և միաժամանակ օգտագործվում է `keyspace` / `doctor` ենթահրամանների կողմից՝ PD API v2-ին մուտք գործելու համար։

Մուտքի ուղղորդումը համապատասխանեցված է `pg/server`-ին․

1. `--org`-ը փոխանցվում է `org` մեկնարկային պարամետրի և `options=-c org=...` միջոցով։
2. `--user role@org`-ը կոմպոզիտ դերի անունն անմիջապես փոխանցում է սերվերին՝ այն լուծելու համար։
3. TLS SNI-ն օգտագործում է `--host`-ը․ երբ վկայականը խախտում է `<org>.domain` կոնվենցիան, սերվերը կազմակերպությունը որոշում է ձախից առաջին պիտակից։

## Կարգավորման ֆայլեր

NestedText կարգավորման օրինակ՝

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

`default_org_timeout`-ը `statement_timeout`-ի համար պահուստային արժեք է միայն այն դեպքում, երբ `org create` / `org set-timeout`-ում ակնհայտորեն չեն նշված ժամանակի սահմանափակման պարամետրեր։ CLI-ն համընդհանուր կոշտ սահմանափակում չի դնում․ գործնական սահմանափակումը կազմակերպության, տվյալների բազայի, դերի և նստաշրջանի մակարդակների ոչ զրոյական արժեքներից ամենափոքրն է։

## Ենթահրամաններ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c`-ը կարելի է կրկնել։ Ինտերակտիվ ռեժիմում հրամաններն ավարտվում են `;`-ով, իսկ `\q`, `quit` կամ `exit`-ը ավարտում են նստաշրջանը։ `RowDescription`-ը և `DataRow`-ը ուղղակիորեն մեկնաբանվում են արձանագրության շերտի կողմից․ աղյուսակային ռեժիմը հավաքում է տողերը՝ սյունակների լայնությունները հաշվարկելու համար․ աջակցվում են նաև CSV / JSON ձևաչափերը։

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load`-ը լռելյայն կատարում է միայն բեռնում․ եթե keyspace-ը բացակայում է, ավելացրեք `--auto-create`՝ `POST /pd/api/v2/keyspaces` հարցում ուղարկելու համար։ `state`-ը ոչ զրոյական ելքի կոդ է վերադարձնում, երբ վիճակը `ENABLED` չէ։

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use`-ը ներկա նստաշրջանում կատարում է `SET anydb.org` և գործընթացի ավարտից հետո չի պահպանվում․ հաջորդող հրամանները պետք է ակնհայտորեն փոխանցեն `--org acme`։

Անհպարտության պարամետրերը վարկանում են `ms`, `s`, `m`, `h` և `d` վերջավորությունները՝ ստեղծելով `CREATE ORG ... WITH (...)` կամ `ALTER ORG ... SET (...)`:

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Երբ `SET`-ը գերազանցում է ընթացիկ org-ի սահմանը կամ կարգավորում է org-ի ներքին սահմանը `0`-ի, սերվերը devճնում է `42501`: CLI-ն ցույց է տալիս այն անփոփոխ և առաջարկում է նվազեցնել արժեքը կամ կապի մեջ մտնել `OrgAdmin`-ի հետ: `RESET`-ը առաջացնում է երեխա շերտի համար org սահմանի նորից ժառանգելը:

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roll-երը պահպանվում են `SYS_META_ROLE`-ում (ֆիզիկական աղյուսակ 14) և առանձնացված են org-ով. նույն անունով roll-ը անտեսանելի է այլ org-երում: `--conn-limit`-ը և անհպարտության սահմանները նույնպես սահմանափակվում են org-ի վերին սահմանով:

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync`-ը կատարում է keyset pagination `ORDER BY <pk>` միջոցով (`WHERE (pk...) > (last_pk...)`)՝ հաշվելով 256-բիթանոց որոշյալ XOF հեշ (`ihash`) հոսքային կերպով բանալու ճանաչումով՝ O(1) հիշողությամբ: Յուրաքանչյուր բլոկը համեմատում է տողերի քանակը և հեշը. առաջին անհամապատասխանությունը ցույց է տալիս վերահսկված տողերի քանակը և devճնում ոչ զրոյական exit code: `--sslmode` / `--no-tls` համաժամանակ կիրառվում են երկու արկղին:

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Միայն-կարդման հարցումներ `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` և `pg_billing_usage_daily` աղյուսակների դեմ: `export`-ը ավտոմատ կերպով անցնում է CSV, երբ գլոբալ ձևաչափը `table` է. Օգտագործեք `--format json`՝ JSON-ով արտահանելու համար:

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Հերթականությամբ ստուգում է PD-ի տարբերակը, API v2-ի keyspace-ի վիճակը, տարածաշրջանների քանակը, պահեստների ցանկը (ներառյալ `slow_score`-ը, եթե այն տրամադրվում է PD-ի կողմից), ինչպես նաև պարզ տեքստային կապը և `SSLRequest`-ի արձագանքը PostgreSQL-ի պորտում։ Զրոյից տարբեր ելքի կոդ է վերադարձվում, եթե PD-ի, TiKV-ի (տարածաշրջանների քանակի կամ պահեստների վիճակի) կամ PostgreSQL-ի ստուգումները ձախողվում են, կամ եթե keyspace-ը բացակայում է կամ անջատված է, պահեստը օֆլայն է կամ հեռացված, կամ `slow_score`-ը գերազանցում է 1-ը․ ամբողջական ախտորոշման ելքը միևնույն է արտադրվում է։

## TLS-ի նշումներ

- `disable`: Ուղարկում է միայն պարզ տեքստային `StartupMessage`։
- `allow`: Նախ ուղարկում է պարզ տեքստային `StartupMessage`․ եթե սերվերը մերժում է այն (օրինակ՝ `28000`), վերամիանձնվում և `SSLRequest`-ի միջոցով անցնում է TLS-ի։ Համապատասխանում է libpq-ին։
- `prefer`: Նախ ուղարկում է `SSLRequest`․ եթե սերվերն ընդունում է, անցնում է TLS-ի, իսկ եթե մերժվում է կամ համաձայնեցումը ձախողվում է, վերադառնում է պարզ տեքստին։
- `require`: TLS-ի անցումը պարտադիր է, սակայն հավաստագիրը չի ստուգվում (համապատասխանում է libpq-ի իմաստաբանությանը)։
- `verify-ca`: Ստուգում է հավաստագրի շղթան, բայց ոչ հոսքանունը․ `verify-full`: ստուգում է և՛ շղթան, և՛ հոսքանունը։ Արմատային հավաստագիրը նախ կարդվում է `SSL_CERT_FILE`-ից․ այլապես հերթականությամբ ստուգվում են համակարգի տարածված փաթեթները (Debian, RHEL, Alpine և այլ ուղիներ), իսկ վերջում օգտագործվում է `SSL_CERT_DIR` պանակը։

## Հայտնի սահմանափակումներ

- `repl slot-status`-ը `pg_replication_slots`-ից արտադրում է LSN-ի հում արժեքը․ `pgoutput`-ի և TiKV-ի `ResolvedTs`-ի համար համակողմանի ուշացման չափումը պահանջում է ուղղակի կապ TiKV/CDC ռունտայմի հետ, որը այս CLI-ն չի հաստատում։
- `doctor`-ը հաղորդում է PD-ի, keyspace-ի, տարածաշրջանների ընդհանուր քանակի, պահեստների առողջական վիճակի (ներառյալ PD-ի կողմից հրապարակված `slow_score`-ի) և PG պորտի հասանելիության մասին․ աղյուսակներով տարածաշրջանների բաշխման և ջերմակետերի հայտնաբերման համար անհրաժեշտ են PD-ի վիճակագրության լրացուցիչ ինտերֆեյսներ։

## Փորձարկումներ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Փորձարկման ծածկույթ՝

- `clap_args`-ի վերլուծում, `serde_nt`-ի կարգավորման առաջնահերթությունը, `--sslmode` / `--no-tls` և `role@org` թիրախի ձևավորումը։
- SQL-ի ստեղծումը, տևողության վերլուծումը, JSON/CSV ձևավորումը և հեշի բլոկավորման տրամաբանությունը։
- Թեթևակի մոդելավորված PG Wire արձագանցող՝ կառուցված `pg/net` լսարանի վրա․ պարզ տեքստային և SCRAM-SHA-256 հավաստագրում, `shell -c`, `billing current`, `org create` DDL-ի անմիջական փոխանցման ստուգում և `42501` անմիջական փոխանցում։
- `sslmode=allow`-ը պարզ տեքստի `28000` կոդով մերժումից հետո վերամիանձնվում և անցնում է TLS-ի․ `hash_page` սխալից հետո կապը մնում է վերօգտագործելի։
- Նմուշարկում է PD-ի և PG-ի վերջնակայաններ՝ հաստատելու համար, որ `doctor`-ը վերադարձնում է զրոյական չլինող ավարտի կոդ, եթե Store-ը անցկամարել կամ գերբեռնված է, Region քանակը բացակայում է, կամ պահանջվող TLS-ը մերժված է։
