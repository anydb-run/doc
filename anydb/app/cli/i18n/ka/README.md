# anydb_cli

`anydb` არის anydb-ის ერთიანი საკომანდო ხაზის შესასვლელი: ის არის როგორც სრულად Rust-ში განხორციელებული PostgreSQL v3-ის ინტერაქტიული კლიენტი, ისე ტენანტების, მონაცემთა ბაზების, როლების, რეპლიკაციისა და დათვლის ერთიანი ოპერატიული მართვის ინსტრუმენტი. ბაინარის სახელწოდებაა `anydb`, crate-ის სახელწოდება — `anydb_cli`; მას განზრახ არ აქვს დამოკიდებულება `app/embed`-ზე, ამიტომ მისი შედგენა ჩაშენებულ ძრავასთან პარალელურად არის შესაძლებელი.

პროტოკოლის ფენა პირდაპირ იყენებს [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)-ის ჩარჩოების დაყოფასა და TLS გადაცემას, [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)-ის საწყის პაკეტებს, SCRAM-SHA-256-ს, `RowDescription`-ისა და `DataRow`-ის კოდირება-დეკოდირებას. keyspace-სა და შემოწმების ბრძანებებზე წვდომა ხდება PD HTTP API v2-ის მეშვეობით, TiKV-ის კლიენტის რუნტაიმის გაშვების გარეშე.

## მახასიათებლები

- ერთბირთვიანი `hio` რუნტაიმში კავშირები, TLS და PD HTTP მოთხოვნები სრულდება მიმდინარე ბირთვზე და თრედებს შორის საერთო მდგომარეობა არ არსებობს.
- `clap_args` პასუხისმგებელია საკომანდო ხაზის განხილვაზე და მხარს უჭერს ავტომატურ `--version` / `--help`-ს; თითოეულ ქვებრძანებას აქვს დამოუკიდებელი დახმარების გვერდი.
- `serde_nt` კითხულობს NestedText კონფიგურაციას; პრიორიტეტის მყარი თანმიმდევრობაა: საკომანდო ხაზი > გარემოს ცვლადები > `.nt` > ნაგულისხმევი მნიშვნელობები.
- აუთენტიფიკაცია მხარს უჭერს cleartext-ს, MD5-სა და SCRAM-SHA-256-ს (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` და `--no-tls` აკონტროლებს გადაცემის უსაფრთხოებას; `--no-tls`-ს უმაღლესი პრიორიტეტი აქვს.
- შედეგები ერთიანად გამოდის დალაგებული ცხრილის, CSV-ის ან JSON-ის სახით; JSON-ში მთელი რიცხვები, ნამდვილი რიცხვები და ლოგარitmული მნიშვნელობები ინარჩუნებს თავდაპირველ ტიპს, დანარჩენი კი სტრიქონებად გამოდის.
- როდესაც სერვერი აბრუნებს `42501`-ს, პროცესი ნულისგან განსხვავებული კოდით სრულდება და აბეჭდავს შესრულებად HINT-ს.

## შედგენა და გაშვება

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

ასევე შესაძლებელია პირდაპირ გაშვება:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## გლობალური ვარიანტები

| ვარიანტი | აღწერა |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd მისამართი, ნაგულისხმევად `127.0.0.1` |
| `--port <PORT>` | პორტი, ნაგულისხმევად `5432` |
| `--user <USER>` | შესვლის როლი, შეიძლება ჩაიწეროს როგორც `role@tenant` |
| `--password <PASSWORD>` | პაროლი; თუ არ არის მითითებული, კითხულობს `PGPASSWORD`-ს |
| `--database <DATABASE>` | სამიზნე მონაცემთა ბაზა |
| `--tenant <TENANT>` | სესიის ტენანტი; უპირატესობა აქვს `role@tenant`-ში მითითებულ ტენანტთან შედარებით |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace-ის პრეფიქსი, ნაგულისხმევად `anydb` |
| `--pd <PD>` | PD HTTP მისამართი, ნაგულისხმევად `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | იძულებითი დაშიფრის გარეშე კავშირი, უგულებელყოფს `sslmode`-ს |
| `--format <FORMAT>` | `table`, `json`, `csv`, ნაგულისხმევად `table` |
| `--config <PATH>` | კითხულობს `.nt` კონფიგურაციის ფაილს |

განმარტებით მითითებული `--keyspace-prefix` anydbd-ს ეგზავნება საშვების პარამეტრად `keyspace` და ერთდროულად ხელმისაწვდომი ხდება `keyspace` / `doctor` ქვებრძანებებისთვის PD API v2-ზე წვდომისას.

შესვლის მარშრუტიზაცია შეესაბამება `pg/server`-ს:

1. `--tenant` გადაეცემა საშვების პარამეტრით `tenant` და `options=-c tenant=...`-ის მეშვეობით.
2. `--user role@tenant` კომპოზიტურ როლის სახელს პირდაპირ აბარებს სერვერს გასაანალიზებლად.
3. TLS SNI-სთვის `--host` გამოიყენება; სერტიფიკატის `<tenant>.domain` შეთანხმებით დაფარვისას სერვერი იჯარისმძღვრელს ყველაზე მარცხენა ლეიბლიდან განსაზღვრავს.

## კონფიგურაციის ფაილი

NestedText-ის კონფიგურაციის მაგალითი:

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

`default_tenant_timeout` მხოლოდ მაშინ მოქმედებს როგორც `statement_timeout`-ის სათადარიგო, როდესაც `tenant create` / `tenant set-timeout`-ში არცერთი დროის ზღვრის პარამეტრი ზეპირად არ არის მითითებული. CLI-მ არავითარი გლობალური მკაცრი ზღვარი არ აწესებს; საბოლოო შეზღუდვა იჯარისმძღვრელის, მონაცემთა ბაზის, როლისა და სესიის — ოთხი დონის — ნულისგან განსხვავებული მინიმალური მნიშვნელობით განისაზღვრება.

## ქვეკომანდები

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` მრავალჯერ გამოიყენება. ინტერაქტიულ რეჟიმში წინადადება `;`-ით სრულდება, ხოლო `\q`, `quit`, `exit` პროგრამას ატოვებს. `RowDescription` და `DataRow` პირდაპირ პროტოკოლის დონეზე იშლება; ცხრილის რეჟიმი სტრიქონებს აგროვებს სვეტების სიგანის გამოსათვლელად; CSV / JSON-იც მხარდაჭერილია.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` თავდაპირველად მხოლოდ ტვირთავს; არარსებობის შემთხვევაში დაამატეთ `--auto-create`, რათა `POST /pd/api/v2/keyspaces`-ის გზით მოხდეს. `state` ნულისგან განსხვავებულ გამოსვლის კოდს აბრუნებს, როდესაც მდგომარეობა `ENABLED` არ არის.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` მიმდინარე სესიაში `SET anydb.tenant`-ს ასრულებს; პროცესის დასრულების შემდეგ ცვლილება არ ინახება. შემდგომი ბრძანებებისთვის გულწირულად გადაცეთ `--tenant acme`.

დროის ზღვრის პარამეტრებს `ms`, `s`, `m`, `h`, `d` სუფიქსები მხარდაჭერილი აქვს; გარდაქმნილია `CREATE TENANT ... WITH (...)`-ად ან `ALTER TENANT ... SET (...)`-ად.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET`-ის დროს, თუ მიმდინარე იჯარისმძღვრელის ზედა ზღვარი გადაეწევა ან იჯარისმძღვრელის შიდა ზედა ზღვარი `0`-ად დაინიშნება, სერვერი `42501`-ს აბრუნებს; CLI მას უცვლელად აჩვენებს და გირჩევთ მნიშვნელობის შემცირებას ან `TenantAdmin`-თან დაკავშირებას. `RESET` ქვედონეს იჯარისმძღვრელის ზედა ზღვრის ხელახლა მიღებას აიძულებს.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

როლები `SYS_META_ROLE`-ში (ფიზიკური ცხრილი 14) ინახება და იჯარისმძღვრელების მიხედვით არის განცალკევებული; იმავე სახელის მქონე როლები სხვა იჯარისმძღვრელებში ხილული არ არის. `--conn-limit` და დროის ზღვრის მაქსიმუმიც იჯარისმძღვრელის ზედა ზღვრით არის შეზღუდული.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` ახორციელებს keyset-პაგინაციას `ORDER BY <pk>` მიხედვით (`WHERE (pk...) > (last_pk...)`), ხაზურად, სტრიმული რეჟიმით გამოითვლის 256-ბიტიან დეტერმინისტულ XOF ჰაშს (`ihash`), მეხსიერების მოხმარება O(1)-ია. თითოეულ ბლოკში შედარებულია სტრიქონების რაოდენობა და ჰაშები; პირველ განსხვავებაზე გამოიყვანება ვალიდებული სტრიქონების რაოდენობა და დაბრუნდება არანულოვანი გამოსვლის კოდი. `--sslmode` / `--no-tls` ორივე მხარეს ერთდროულად ამოქმედდება.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

მხოლოდ წაკითხვითი კითხვები `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` და `pg_billing_usage_daily` ცხრილების მიმართ. `export` გლობალური ფორმატის `table` შემთხვევაში ავტომატურად იყენებს CSV; JSON-ის ექსპორტისთვის გამოიყენება `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

თანმიმდევრობით შემოწმდება PD-ის ვერსია, API v2 keyspace-ის მდგომარეობა, Region-ების რაოდენობა, Store-ების სია (მათ შორის `slow_score`, თუ PD-ს აქვს) და PostgreSQL-ის პორტის cleartext კავშირის შესაძლებლობა და `SSLRequest` პასუხი. PD-ის, TiKV-ის (Region-ების რაოდენობის ან Store-ის მდგომარეობის) ან PostgreSQL-ის პრობის წარუმატებლობა, ასევე keyspace-ის არარსებობა, გაუაქტიურებლობა, Store-ის ოფლაინობა, tombstone მდგომარეობა ან `slow_score`-ის 1-ზე მეტი მნიშვნელობა — გამოიწვევს არანულოვან გამოსვლის კოდს, მაგრამ დიაგნოსტიკური შედეგები სრულად გამოიყვანება.

## TLS-ის განმარტება

- `disable`: მხოლოდ cleartext `StartupMessage` იგზავნება.
- `allow`: ჯერ იგზავნება cleartext `StartupMessage`; სერვერის უარყოფისას (მაგ., `28000`) ხდება ხელახლა დაკავშირება და `SSLRequest`-ით TLS-ზე განახლება. libpq-სთან ემთხვევა.
- `prefer`: ჯერ იგზავნება `SSLRequest`; სერვერის მიღებისას TLS-ზე იხორციელდება განახლება, უარყოფის ან handshake-ის ჩაშლისას — cleartext-ზე დაბრუნება.
- `require`: TLS-ზე განახლება აუცილებელია, მაგრამ სერტიფიკატი არ იშვება (libpq-ის სემანტიკას ემთხვევა).
- `verify-ca`: სერტიფიკატის ჯაჭვი იშვება, მაგრამ ჰოსტის სახელი არა; `verify-full`: სერტიფიკატის ჯაჭვი და ჰოსტის სახელი ერთდროულად იშვება. საბაზო სერტიფიკატი პრიორიტეტულად იკითხება `SSL_CERT_FILE`-დან; თუ ის არ არსებობს, თანმიმდევრობით იძებნება სისტემის სტანდარტული bundles (Debian, RHEL, Alpine და სხვა პატი) და ბოლოდ `SSL_CERT_DIR` კატალოგზე ხდება fallback.

## ცნობილი შეზღუდვები

- `repl slot-status` გამოაქვს `pg_replication_slots`-ის თავდაპირველი LSN; `pgoutput`-ის end-to-end დაყოვნებისა და TiKV `ResolvedTs`-ის შესამოწმებლად საჭიროა TiKV/CDC runtime-თან პირდაპირი კავშირი, რომელსაც ეს CLI არ ადგენს.
- `doctor` გვაძლევს PD-ის, keyspace-ის, Region-ების ჯამური რაოდენობის, Store-ების ჯანმრთელობის (მათ შორის PD-ის მიერ გამოვლენილ `slow_score`-ს) და PG პორტის ხელმისაწვდომობის შესახებ ინფორმაციას; ცხრილის ცალ-ცალთ Region-ებზე განაწილება და ცხელი წერტილები საჭიროებს დამატებით PD სტატისტიკურ ინტერფეისს.

## ტესტი

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

ტესტირების ფარგლი:

- `clap_args`-ის parsing, `serde_nt` კონფიგურაციის პრიორიტეტები, `--sslmode` / `--no-tls` და `role@tenant` მიზნის ფორმატირება.
- SQL გენერირება, დროის მნიშვნელობების parsing, JSON/CSV ფორმატირება და ჰაშის ბლოკებად დაყოფის ლოგიკა.
- `pg/net` ლისენერზე აგებული მსუბუქი mock PG Wire პასუხმისცემი: cleartext და SCRAM-SHA-256 ავთენტიფიკაცია, `shell -c`, `billing current`, `tenant create` DDL-ის უცვლელი შემოწმება, ასევე `42501`-ის პირდაპირი გატარება.
- `sslmode=allow` — cleartext-ის `28000`-ით უარყოფის შემდეგ ხელახლა დაკავშირება და TLS-ზე განახლება; `hash_page` შეცდომის შემდეგაც კავშირი ხელახლა გამოიყენება.
- PD და PG ენდპოინტების სიმულირება, `doctor`-ის არანულოვანი გამოსვლის კოდის გასამოწმებლად ოფლაინ ან ზედმეტად დატვირთული Store-ის, Region-ების რაოდენობის არარსებობის ან აუცილებელი TLS-ის უარყოფის შემთხვევაში.
