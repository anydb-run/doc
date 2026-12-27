# anydb_cli

`anydb` ជាចំណុចចូលខ្សែបញ្ជាឯកភាពរបស់ anydb វាជាទាំងកម្មវិធីប្រាស្រ័យទាក់ទងសរសេរដោយ Rust សុទ្ធសម្រាប់ PostgreSQL v3 និងជាឧបករណ៍ប្រតិបត្តិការសម្រាប់អង្គភាព មូលដ្ឋានទិន្នន័យ តួអង្គ ការចម្លង និងការបង់ថ្លៃ ឯកសារប៊ីណារីនេះមានឈ្មោះ `anydb` crate មានឈ្មោះ `anydb_cli` ហើយចេតនាមិនពឹងផ្អែកលើ `app/embed` ដើម្បីអាចបង្កើតរួមគ្នាជាមួយម៉ាស៊ីនបញ្ចូល

ស្រទាប់ពិធីការប្រើឡើងវិញដោយផ្ទាល់នូវទម្រង់ហ្វ្រេម និងការផ្ទេរ TLS ក្នុង [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) ព្រមទាំងការកូដ/ដកកូដនៃកញ្ចប់ចាប់ផ្តើម SCRAM-SHA-256 `RowDescription` និង `DataRow` ក្នុង [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)

## លក្ខណៈពិសេស

- ក្រោមការដំណើរការ `hio` មួយស្នូល ទាំងការភ្ជាប់ និងការឈរដៃ TLS ត្រូវបានដំណើរការលើស្នូលបច្ចុប្បន្ន ដោយមិនមានការចែករំលែកស្ថានភាពរវាងថ្នាំងនានា
- `clap_args` ទទួលបន្ទុកការវិភាគខ្សែបញ្ជា ហើយគាំទ្រការផ្តល់ `--version` / `--help` ដោយស្វ័យប្រវត្តិ; បញ្ជាឆ្លាតនីមួយៗមានទំព័រជំនួយដាច់ដោយឡែក។
- `serde_nt` ត្រូវបានប្រើសម្រាប់អានការកំណត់ NestedText; លំដាប់អាទិភាពត្រូវបានកំណត់ថា៖ ខ្សែបញ្ជា > បរិយាកាសប្រតិបត្តិការ > ឯកសារ `.nt` > តម្លៃលំនាំដើម។
- ការផ្ទៀងផ្ទាត់អត្តសញ្ញាណគាំទ្រអត្ថបទធម្មតា MD5 និង SCRAM-SHA-256 (RFC 5802 / 7677)។
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` និង `--no-tls` ត្រូវបានប្រើសម្រាប់គ្រប់គ្រងសុវត្ថិភាពការផ្ទេរ; ក្នុងនោះ `--no-tls` មានអាទិភាពខ្ពស់បំផុត។
- លទ្ធផលត្រូវបានបញ្ចេញជាទម្រង់តារាងដែលរៀបស្រប CSV ឬ JSON ដោយស្តង់ដារ; ក្នុង JSON ចំនួនគូរ ចំនួនទសភាគ និងតម្លៃបូលែនត្រូវបានរក្សាទុកជាប្រភេដដើមរបស់វា ខណៈដែលតម្លៃផ្សេងទៀតទាំងអស់ត្រូវបានបញ្ចេញជាអត្ថបទ។
- នៅពេលម៉ាស៊ីនមេបញ្ចេញកូដ `42501` ដំណើរការនឹងបញ្ចប់ដោយ exit code មិនសូន្យ ហើយបោះពុម្ពសារ HINT ដែលអាចប្រតិបត្តិការបានមួយ។

## ការ Build និង Run

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

ក៏អាចដំណើរការដោយផ្ទាល់៖

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ជម្រើសសរីរាង្គ

- `--host <HOST>`៖ អាសយដ្ឋាន PostgreSQL / anydbd តម្លៃលំនាំដើមគឺ `127.0.0.1`
- `--port <PORT>`៖ ច្រក តម្លៃលំនាំដើមគឺ `5432`
- `--user <USER>`៖ តួអង្គចូលប្រើ អាចសរសេរក្នុងទម្រង់ `role@org`
- `--password <PASSWORD>`៖ ពាក្យសម្ងាត់ ប្រសិនបើមិនបានផ្តល់ នឹងអានពី `PGPASSWORD`
- `--database <DATABASE>`៖ មូលដ្ឋានទិន្នន័យគោលដៅ
- `--org <ORG>`៖ អង្គភាពនៃសេសន អាទិភាពខ្ពស់ជាងអង្គភាពក្នុង `role@org`
- `--keyspace-prefix <PREFIX>`៖ បុព្វបទលំហគន្លងដែលម៉ាស៊ីននីមួយៗប្រើរួមគ្នា តម្លៃលំនាំដើមគឺ `anydb`
- `--sslmode <MODE>`៖ `disable` `allow` `prefer` `require` `verify-ca` `verify-full`
- `--no-tls`៖ បង្ខំឱ្យប្រើការផ្ទេរអត្ថបទធម្មតា មិនចាត់ទុក `sslmode`
- `--format <FORMAT>`៖ `table` `json` `csv` តម្លៃលំនាំដើមគឺ `table`
- `--config <PATH>`៖ អានឯកសារកំណត់ `.nt`

`--keyspace-prefix` ដែលបានផ្តល់ជាក់លាក់ នឹងត្រូវបានបញ្ជូនទៅ anydbd ជាប៉ារ៉ាម៉ែត្រចាប់ផ្តើម `keyspace`

ការបញ្ជូនចូលប្រើតួនាទីត្រូវបានរក្សាឱ្យស្របគ្នានឹង `pg/server`៖

1. `--org` ត្រូវបានបញ្ជូនតាមរយៈប៉ារ៉ាម៉ែត្រចាប់ផ្តើម `org` និង `options=-c org=...`។
2. `--user role@org` នឹងបញ្ជូនឈ្មោះតួនាទីសំបុរ្កទៅកាន់ម៉ាស៊ីនមេដោយផ្ទាល់ដើម្បីវិភាគ។
3. TLS SNI ប្រើ `--host`; នៅពេលវិញ្ញាបនបត្រគ្របដណ្តប់លើកិច្ចព្រមព្រៀង `<org>.domain` ម៉ាស៊ីនមេនឹងវិភាគ org ចេញពី label នៅខាងឆ្វេងបំផុត។

## ឯកសារកំណត់រចនាសម្ព័ន្ធ

ឧទាហរណ៍កំណត់រចនាសម្ព័ន្ធ NestedText៖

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

`default_org_timeout` ត្រូវបានប្រើជាតម្លៃជំនួសសម្រាប់ `statement_timeout` តែនៅពេលដែលមិនបានបញ្ជាក់ប៉ារ៉ាម៉ែត្រពេលវេលាផុតកំណត់យ៉ាងច្បាស់ក្នុង `org create` / `org set-timeout` ប៉ុណ្ណោះ។ CLI មិនបានកំណត់ដែនកំពូលតឹងរឹងសកលទេ; ដែនកំពូលដែលមានប្រសិទ្ធភាពជាក់ស្តែងគឺតម្លៃមិនសូន្យដែលតូចបំផុតក្នុងចំណោមកម្រិត org មូលដ្ឋានទិន្នន័យ តួនាទី និងសេសន។

## បញ្ជាបន្ត

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` អាចប្រើបានច្រើនដង។ នៅក្នុងរបៀបអ៊ិនទិទ ប្ដជារប្បាយវាយនឹងបញ្ចប់ដោយ `;` ហើយ `\q`、`quit` ឬ `exit` អាចបញ្ចប់សេសនបាន។ `RowDescription` និង `DataRow` ត្រូវបានវិភាគដោយផ្ទាល់ដោយថ្នេរ protocol; របៀបតារាងនឹងប្រមូលជួរដើម្បីគណនាទំហំជួរ; ទម្រង់ CSV / JSON ក៏ត្រូវបានគាំទ្រផងដែរ។

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` នឹងអនុវត្ត `SET anydb.org` នៅក្នុងសេសនបច្ចុប្បន្ន ប៉ុន្តែការកំណត់នេះមិនត្រូវបានរក្សាទុកក្រោយពេលដំណើរការចេញទេ; បញ្ជាបន្ទាប់គួរផ្តល់ `--org acme` យ៉ាងច្បាស់។

ប៉ារ៉ាម៉ែត្រពេលវេលាផុតកំណត់គាំទ្រកន្សោម `ms`、`s`、`m`、`h` និង `d` ដើម្បីបង្កើត `CREATE ORG ... WITH (...)` ឬ `ALTER ORG ... SET (...)`។

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

នៅពេល `SET` លើសដែនកំពូលបច្ចុប្បន្នរបស់អង្គភាព ឬកំណត់ដែនកំពូលខាងក្នុងរបស់អង្គភាពជា `0` ម៉ាស៊ីនមេនឹងបញ្ចេញកូដ `42501`; CLI នឹងបង្ហាញកំហុសនោះដោយដូចដើម និងណែនាំឱ្យកាត់បន្ថយតម្លៃ ឬទាក់ទង `OrgAdmin`។ `RESET` នឹងធ្វើឱ្យថ្នេរក្រោមបន្តទទួលយកដែនកំពូលរបស់អង្គភាពឡើងវិញ។

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

តួនាទីត្រូវបានរក្សាទុកក្នុង `SYS_META_ROLE` (តារាងរូបវន្តលេខ 14) ហើយត្រូវបានបំបែកតាមអង្គភាព; តួនាទីដែលមានឈ្មោះដូចគ្នានៅក្នុងអង្គភាពផ្សេងទៀតនឹងមិនអាចមើលឃើញបានឡើយ។ `--conn-limit` និងដែនកំពូលពេលវេលាផុតកំណត់ក៏រងការរឹតត្បិតដោយដែនកំពូលរបស់អង្គភាពផងដែរ។

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` អនុវត្តការបែងចែកទំព័រ keyset តាមរយៈ `ORDER BY <pk>` (ពោលគឺ `WHERE (pk...) > (last_pk...)`) ដើម្បីគណនា hash XOF កំណត់ច្បាស់ 256 ប៊ីត (`ihash`) ជាបន្តបន្ទាប់តាមជួរ ដោយប្រើអង្គចងចាំ O(1)។ វាប្រៀបធៀបចំនួនជួរ និងតម្លៃ hash សម្រាប់រាល់ប្លុក; នៅពេលរកឃើញភាពខុសគ្នាជាលើកដំបូង វានឹងបញ្ចេញចំនួនជួរដែលបានផ្ទៀងផ្ទាត់រួចហើយបញ្ចេញ exit code មិនសូន្យ។ `--sslmode` / `--no-tls` នឹងត្រូវបានអនុវត្តទៅទាំងសងខាងផងដែរ។

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

ការសាកសួរអាន ចំពោះ `pg_stat_org_usage`、`pg_stat_database_usage`、`pg_billing_current`、`pg_billing_usage_hourly` និង `pg_billing_usage_daily`។ នៅពេលទម្រង់សកលជា `table` កម្មវិធី `export` នឹងបត់ត្រឡប់ទៅជា CSV ដោយស្វ័យប្រវត្តិ; ប្រើ `--format json` ដើម្បីនាំចេញជា JSON។

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

រាយការណ៍ពីបុព្វបទលំហគន្លងដែលបានកំណត់ និងម៉ាស៊ីនដែលបានជ្រើសរើស (`--engine`) ហើយនៅពេលបើក `pg` នឹងពិនិត្យមើលភាពអាចទាក់ទងបានតាមអត្ថបទធម្មតានិងឆ្លើយតប `SSLRequest` នៃច្រក PostgreSQL ប្រសិនបើ `--engine` មានតម្លៃមិនត្រឹមត្រូវ ការស្វែងរក PostgreSQL បរាជ័យ ឬហួសពេលកំណត់ ឬ TLS ដែលត្រូវការត្រូវបានបដិសេធ នឹងប្រគល់លេខចេញមិនសូន្យ ប៉ុន្តែការផ្តល់ព័ត៌មានរួមទាំងមូលនៅតែត្រូវបានបង្កើត

## ការពន្យល់ពាក់ព័ន្ធនឹង TLS

- `disable`៖ ផ្ញើតែ `StartupMessage` ជាអត្ថបទធម្មតា។
- `allow`៖ ផ្ញើ `StartupMessage` ជាអត្ថបទធម្មតាសិន; ប្រសិនបើម៉ាស៊ីនមេបដិសេធដូចជាប្រគល់ `28000` ត្រឡប់មកវិញ តភ្ជាប់ឡើងវិញហើយអាប់ក្រេដទៅ TLS តាមរយៈ `SSLRequest`។ ស្របតាមប្រព្ឆឹនរបស់ libpq។
- `prefer`៖ ផ្ញើ `SSLRequest` ជាមុន; ប្រសិនបើម៉ាស៊ីនមេទទួលយក អាប់ក្រេដទៅ TLS ប្រសិនបើត្រូវបានបដិសេធឬការចាប់ដៃបរាជ័យ បត់ត្រឡប់ទៅការតភ្ជាប់អត្ថបទធម្មតា។
- `require`៖ ត្រូវតែអាប់ក្រេដទៅ TLS ប៉ុន្តែមិនផ្ទៀងផ្ទាត់វិញ្ញាបនបត្រទេ (ស្របតាមអត្ថន័យរបស់ libpq)។
- `verify-ca`៖ ផ្ទៀងផ្ទាត់ខ្សែវិញ្ញាបនបត្រ ប៉ុន្តែមិនផ្ទៀងផ្ទាត់ឈ្មោះម៉ាស៊ីនទេ; `verify-full`៖ ផ្ទៀងផ្ទាត់ទាំងខ្សែវិញ្ញាបនបត្រ និងឈ្មោះម៉ាស៊ីន។ ដំបូងអានវិញ្ញាបនបត្រឫសពី `SSL_CERT_FILE`; ប្រសិនបើមិនរកឃើញទេ សាកល្បងតាមលំដាប់នូវកញ្ចប់វិញ្ញាបនបត្រប្រព័ន្ធដែលគេស្គាល់ជាទូទៅ (Debian RHEL Alpine និងផ្លូវផ្សេងទៀត) ហើយទីបំផុតបត់ត្រឡប់ទៅថត `SSL_CERT_DIR`។

## កម្រិតដែលបានស្គាល់

- `repl slot-status` ផ្តល់ LSN ដើមពី `pg_replication_slots` ចំណែកពេលយឺតពីចុងមួយទៅចុងមួយរបស់ `pgoutput` និងកម្រិតទឹកចម្លង ត្រូវសួរដោយផ្ទាល់ពីស្ថានភាពប្រតិបត្តិការចម្លងរបស់ម៉ាស៊ីនមេ
- `doctor` ពិនិត្យមើលភាពអាចទាក់ទងបានរបស់ថ្នាំង ការឈរដៃ TLS និងការកំណត់បើក/បិទម៉ាស៊ីន ប៉ុន្តែមិនផ្តល់ព័ត៌មានអំពីការចែកចាយស្រទាប់តារាងទេ

## ការធ្វើតេស្ត

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

វិសាលភាពតេស្ត៖

- ការវិភាគ `clap_args` អាទិភាពការកំណត់ `serde_nt` `--sslmode` / `--no-tls` និងទម្រង់គោលដៅ `role@org`។
- ការបង្កើត SQL ការវិភាគរយៈពេល ការកំណត់ទម្រង់ JSON/CSV និងតក្កវិជ្ជាបំបែកជាបំណែកតាមហាស។
- ម៉ាស៊ីនឆ្លើយតបក្លែងធ្វើ PG Wire ប្រភេទស្រាលដែលស្ថាបនាដោយផ្អែកលើ `pg/net` listener៖ គាំទ្រការផ្ទៀងផ្ទាត់អត្ថបទធម្មតា និង SCRAM-SHA-256 `shell -c` `billing current` ការផ្ទៀងផ្ទាត់ផ្ទេរ DDL `org create` និងការផ្ទេរ `42501`។
- `sslmode=allow` នឹងតភ្ជាប់ឡើងវិញ និងអាប់ក្រេដទៅ TLS បន្ទាប់ពីការតភ្ជាប់អត្ថបទធម្មតាត្រូវបានបដិសេធទាំង `28000`; ទោះបីជាមានកំហុស `hash_page` ក៏ដោយ ការតភ្ជាប់នៅតែអាចប្រើឡើងវិញបាន។
- ក្លែងធ្វើចំណុចចូល TCP និង `SSLRequest` របស់ PostgreSQL ដើម្បីផ្ទៀងផ្ទាត់ថា នៅពេលច្រកមិនអាចទាក់ទងបាន ឬ TLS ដែលត្រូវការត្រូវបានបដិសេធ `doctor` ប្រគល់លេខចេញមិនសូន្យឬអត់
