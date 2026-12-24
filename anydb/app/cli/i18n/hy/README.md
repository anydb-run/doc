# anydb_cli

`anydb`-ը anydb-ի միասնական հրամանագրի տողի մուտքն է. այն ինչպես PostgreSQL v3-ի համար ամբողջությամբ Rust փոխազդային բեյն է, այնպես էլ կազմակերպությունների, տվյալների բազների, դերերի, պատճենման և հաշվառության համար ամբողջական օպերացիոն գործիք: Բինարային ֆայլը կոչվում է `anydb`, crate-ը՝ `anydb_cli`, և մտադիր խուսափում է `app/embed`-ի կախվածությունից, որպեսզի կարողանա զուգահեռ կառուցել խնդիր խնդիր:

Գործիքի խնդիր ուղիղ հատուկ է [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) խնդիր ֆրեյմի ձևաչափը և TLS փոխանցումը, ինչպես նաև [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) խնդիր start packet-ը, SCRAM-SHA-256, `RowDescription` և `DataRow`-ի կոդավորում/պարզաբանում: Տիրույթների և առողջության ստուգման հրամանները մատչելի են PD HTTP API v2-ի միջոցով, առանց TiKV բեյնված բեյնի աշխատանքային իրականացման:

## Հատկանիշներ

- Մեկ հիմքով `hio` բեյնում կապերը, TLS-ը և PD HTTP հարցումները բոլորն էլ մշակվում են իմաստալի հիմքի վրա, և ճանապարհորդները միմյանց միջև խնդիր խնդիր չեն:
- `clap_args`-ը պատասխանատու է հրամանագրի տողի վերլուծության համար և ապահովում է `--version` / `--help`-ի ավտոմատ տարբերակը: Ամեն ձգչախոսություն ունի անկախ օգնության էջ:
- `serde_nt`-ը օգտագործվում է NestedText կարգավորումների կարդալու համար: Ներգրավման հերթականությունը ֆիքսված է. հրամանագրի տող > միջավայրի փոփոխականներ > `.nt` ֆայլ > լռելյայն արժեք:
- Հաստատումը ապահովում է անսովոր, MD5 և SCRAM-SHA-256 (RFC 5802 / 7677):
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` և `--no-tls`-ը մշակում են փոխանցման անվտանգությունը, որտեղ `--no-tls`-ը ունի ամենաբարձր ներգրավում:
- Արդյունքները միասնականորեն արտանետվում են հավասարեցված տաղանդ, CSV կամ JSON ձևաչափով: JSON-ում ամբողջ, թվային և ճիշտ/սխալ արժեքները պահպանում են իմաստալի տիպերը, իսկ բոլոր մյուս արժեքները արտանետվում են ճապոնյան կողմի ձևով:
- Երբ խնդիր ցույց է տալիս `42501`, գործընթացը կատարվում է ոչ զրոյական ավարտման փոփոխականով և ցույց է տալիս օպերացիոն HINT խորհուրդ:

## Կառուցում և գործարկում

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Դուք կարող եք նաև ուղիղ գործարկել.

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Գլոբալ կարգավորումներ

| Կարգավորում | Նկարագրություն |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd հասցե, ստանդարտ՝ `127.0.0.1` |
| `--port <PORT>` | Պորտ, ստանդարտ՝ `5432` |
| `--user <USER>` | Բեյնված դեր, կարող է գրվել `role@org` ձևով |
| `--password <PASSWORD>` | Անցում: եթե չի տրամադրվել, կարդացվում է `PGPASSWORD` |
| `--database <DATABASE>` | Թիրախային տվյալների բազա |
| `--org <ORG>` | Բեյնված կազմակերպություն: դրա ներգրավումը բարձր է `role@org`-ի կազմակերպությանից |
| `--keyspace-prefix <PREFIX>` | API v2 տիրույթի նախածանցիկ, լռելյայն՝ `anydb` |
| `--pd <PD>` | PD HTTP հասցե, ստանդարտ՝ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Բարձրացնում է անսովոր փոխանցում, անտարբերությունը `sslmode`-ից |
| `--format <FORMAT>` | `table`, `json`, `csv`: լռելյայն՝ `table` |
| `--config <PATH>` | Կարդում է `.nt` կազմաձևման ֆայլ |

Ամենաուղիղ տրամադրված `--keyspace-prefix`-ը որպես `keyspace` սկսման փոփոխական անցկացվում է anydbd-ին, ինչպես նաև օգտագործվում է `keyspace` / `doctor` ձգչախոսությունների համար PD API v2-ին մատչելի լինելու համար:

Բեյնված routing և `pg/server`-ը համընկնում են.

1. `--org`-ը անցկացվում է `org` սկսման փոփոխականով և `options=-c org=...`-ով:
2. `--user role@org`-ը բաղադրյալ դերի անունը ուղիղ անցկացնում է խնդիր, որտեղ այն վերլուծվում է:
3. TLS SNI-ն օգտագործում է `--host`: երբ սերտիֆիկատը ծավալվում է `<org>.domain` համաձայնմանը, խնդիր ամենաաջտյարից սլաքով անտեսում է org-ը:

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

`default_org_timeout`-ը խնդիր խնդիր է միայն `org create` / `org set-timeout`-ում ժամանակավորությունը ֆիքսված չըլլալու դեպքում, որպես `statement_timeout`-ի բալետ: CLI-ն չի կարգավորում ընդհանուր կոշկտ ամենամեծ սահման: Իմաստալի գործող սահմանը կազմակերպության, տվյալների բազի, դերի և բեյնված բալետներից ամենափոքր ոչ զրոյական արժեքն է:

## Ենթահրամաններ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c`-ը կարող է կրկին օգտագործվել: Փոխազդային խնդիրում պարբերությունները ավարտվում են `;`-ով, `\q`, `quit` կամ `exit`-ը կարող են ավարտել բեյնված: `RowDescription` և `DataRow`-ը ուղիղ վերլուծվում են խնդիր խնդիր: Դրացի ձևաչափը հավաքում է բալետներ խնդիր լայնքի հաշվարկի համար: CSV / JSON ձևաչափերը նաև աջակցվում են:

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load`-ը լռելյայն խնդիր փոխանցում է: Եթե տիրույթը չի գոյություն ունենում, կարելի է ավելացնել `--auto-create`, որպեսզի ուղարկի `POST /pd/api/v2/keyspaces` հարցում: Երբ վիճակը չի `ENABLED`, `state`-ը վերադարձնում է ոչ զրոյական ավարտման փոփոխական:

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use`-ը իմաստալի բեյնվածում կատարում է `SET anydb.org`, բայց այդ կարգավորումը չի պահպանվում գործընթացի ավարտից հետո: Երկարաժամկետ հրամանները պետք է ամենաուղիղ անցկացնեն `--org acme`:

Ժամանակավորության փոփոխականները ապահովում են `ms`, `s`, `m`, `h` և `d` վերջացումներ, ձևավորելով `CREATE ORG ... WITH (...)` կամ `ALTER ORG ... SET (...)`:

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Երբ `SET`-ը գերազանցում է իմաստալի կազմակերպության սահմանը, կամ կազմակերպության ներքին սահմանը կարգավորվում է `0`, խնդիր ցույց է տալիս `42501`: CLI-ն ցույց է տալիս այդ սխալը ամենայն, և խորհուրդ է տալիս փոքրացնել արժեքը կամ կապվել `OrgAdmin`-ի հետ: `RESET`-ը միջանկյալ բալետներին նորից ժառանգեցնում է կազմակերպության սահմանը:

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Դերերը պահվում են `SYS_META_ROLE`-ում (ֆիզիկական գույում 14) և բաժանվում են կազմակերպությունների համաձայն: Նույնանուն դերը մյուս կազմակերպություններում անտեսանելի է: `--conn-limit` և ժամանակավորության սահմանները նույնպես սահմանափակվում են կազմակերպության սահմաններով:

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync`-ը կատարում է բաղաղ թղթավորում `ORDER BY <pk>` (այսինքն `WHERE (pk...) > (last_pk...)`) միջոցով և O(1) հիշողությամբ ամենափոքր բալետով հոսուն կերպով հաշվարկում է 256 բիթային որոշիչ XOF հաշիվ (`ihash`): Ամենափոքր գոյանում է բալետների քանակի և հաշվի արժեքների համապատասխանությունը: Ամենափոքր տարբերությունը հայտնաբերելիս, ցույց է տալիս հաստատված բալետների քանակը և վերադարձնում է ոչ զրոյական ավարտման փոփոխական: `--sslmode` / `--no-tls`-ը միաժամանակ հավելվում են երկու ծայրերին:

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` և `pg_billing_usage_daily` աղյուսակների նկատմամբ միայն-կարդացող հարցումներ։ Երբ համընդհանուր ձևաչափը `table` է, `export`-ն ինքնաբերաբար կվերադարձնի CSV․ `--format json` օգտագործելով կարելի է արտածել JSON ձևաչափով։

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Հերթականությամբ ստուգվում են PD-ի տարբերակը, API v2-ի բանալիների տարածքի վիճակը, Region-ների քանակը, Store-ների ցանկը (եթե PD-ն ապահովում է `slow_score`, ապա այն նույնպես ստուգվում է), ինչպես նաև PostgreSQL-ի պորտի պարզ տեքստային կապը և `SSLRequest`-ի արձագանքը։ Եթե PD-ի, TiKV-ի (Region-ների քանակը կամ Store-ի վիճակ) կամ PostgreSQL-ի հայտնաբերումը ձախողվում է, կամ բանալիների տարածքը բացակայում/անջատված է, Store-ը օֆլայն/թափվան դարձած է, կամ `slow_score`-ը գերազանցում է 1-ը, ծրագիրը վերադարձնում է ոչ զրոյական ելքի կոդ․ սակայն ախտորոշման ամբողջական ելքը միև

## TLS-ի վերաբերյալ նշումներ

- `disable`։ Միայն ուղարկում է մինիմալ `StartupMessage`-ը։
- `allow`։ Սկզբում ուղարկում է մինիմալ `StartupMessage`-ը։ Եթե սերվերը մերժում է (օրինակ՝ վերադարձնում `28000`), ապա միացումը վերաստեղծվում է և TLS-ի անցում կատարվում `SSLRequest`-ի միջոցով։ libpq-ի վարքագծին համահունչ։
- `prefer`։ Սկզբում ուղարկում է `SSLRequest`-ը։ Եթե սերվերը ընդունում է, անցնում է TLS. եթե մերժվում է կամ handshake-ը ձախողվում է, վերադառնում է մինիմալ միացման։
- `require`։ TLS անցումը անհրաժեշտ է, բայց սերտիֆիկատը չի ստուգվում (libpq-ի իմաստին համահունչ)։
- `verify-ca`։ Ստուգում է սերտիֆիկատների շղթան, բայց հոսթի անունը չի ստուգում։ `verify-full`։ Միաժամանակ ստուգում է ինչպես շղթան, այնպես էլ հոսթի անունը։ Սկզբում արմատային սերտիֆիկատները կարդացվում են `SSL_CERT_FILE`-ից։ Եթե չեն գտնվում, հաջորդապես փորձվում են տարածված համակարգային սերտիֆիկատների փաթեթները (Debian, RHEL, Alpine և այլ ուղիներ), ի վերջո՝ `SSL_CERT_DIR` ցուցակ։

## Հայտնի սահմանափակումներ

- `repl slot-status`-ը հանում է `pg_replication_slots`-ում գտնվող չֆիլտրված LSN-ը։ `pgoutput`-ի և TiKV `ResolvedTs`-ի end-to-end ուշադրությունը պահանջում է TiKV/CDC-ի ֆունկցիոնալ համակարգի հետ ուղղակի միացում, իսկ այս CLI-ն չի ստեղծում նման միացում։
- `doctor`-ը զեղծում է PD, keyspace, Region-ների ընդհանուր թիվ, Store-ի առողջության վիճակ (PD-ի ապահոված `slow_score`-ը ներառյալ) և PG պորտի հասանելիություն։ Պինդանի Region բաշխվածությունը և hotspot անդրադարձումը պահանջում են լրացուցիչ PD վիճակագրական միջերես։

## Փորձարկումներ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Թեստավորման ընդգրկման տիրույթ՝

- `clap_args`-ի վերլուծություն, `serde_nt` կարգավորումների առաջնահայտ, `--sslmode` / `--no-tls` և `role@org` նպատակի ձևաչափ։
- SQL-ի սինթեզ, տևողության վերլուծություն, JSON/CSV ձևաչափավորում և hash բալիստավորման հատույթ։
- `pg/net` listener-ի վրա կառուցված հեշտ PG Wire mock պատասխանատու։ Պատասխանում է մինիմալ և SCRAM-SHA-256 մուտքագործման, `shell -c`, `billing current`, `org create` DDL անցման ստուգման և `42501` անցման։
- `sslmode=allow`-ը, երբ մինիմալ միացումը `28000` սխալով մերժվում է, վերաշահում է միացումը և TLS-ի անցնում։ Եվս `hash_page` սխալի դեպքում միացումը կարող է կրկին օգտագործվել։
- PD և PG mock ակնկյունիներ, որպեսզի ստուգվի, որ `doctor`-ը զրոյական չեղած դուրս գալու կոդ է վերադարձնում, երբ Store-ը off է կամ overload-ում է, Region թվաքանակը բացակայում է, կամ անհրաժեշտ TLS-ը մերժվում է։
