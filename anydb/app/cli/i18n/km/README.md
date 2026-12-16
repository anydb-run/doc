# anydb_cli

`anydb` គឺជាចំណុចចូល command-line រួមបញ្ចូលគ្នាសម្រាប់ anydb៖ វាជាទាំង interactive client សរសេរជា Rust សុទ្ធសម្រាប់ PostgreSQL v3 និងជាឧបករណ៍ប្រតិបត្តិការ one-stop សម្រាប់ orgs, databases, roles, replication និង billing។ Binary មានឈ្មោះ `anydb` ហើយ crate មានឈ្មោះ `anydb_cli` ហើយវាជៀសវាងការពឹងផ្អែមទៅ `app/embed` ដោយចេតនា ដើម្បីឱ្យអាច build បានក្នុងពេលដំណាលគ្នាជាមួយ embedded engine។

រចនាសម្ព័ន្ធ protocol layer ទទួលមកប្រើ framing និង TLS transport ដោយផ្ទាល់ពី [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) ហើយ startup packets, SCRAM-SHA-256, `RowDescription` និង `DataRow` encoding/decoding ពី [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)។ Keyspace និង health-check commands ត្រូវបានប្រើតាមរយៈ PD HTTP API v2 ហើយមិនត្រូវការ start TiKV client runtime ឡើយ។

## មុខងារ

- នៅលើ `hio` runtime មួយ core តែមួយ, connections, TLS និង PD HTTP requests ត្រូវបានគ្រប់គ្រងនៅលើ core បច្ចុប្បន្ន ដោយគ្មាន shared state រវាង threads ទេ។
- `clap_args` គ្រប់គ្រងការ parsing command-line និង support `--version` / `--help` ដោយស្វ័យប្រវេន៍; គ្រប់ subcommand មានទំព័រ help ផ្ទាល់ខ្លួន។
- `serde_nt` អានកំណត់ NestedText; អាទិភាពត្រូវបានកំណត់ថា command line > environment variables > `.nt` > តម្លៃលំនាំដើម។
- ការផ្តល់សិទ្ធិ (Authentication) គាំទ្រ cleartext, MD5 និង SCRAM-SHA-256 (RFC 5802 / 7677)។
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` និង `--no-tls` គ្រប់គ្រងសុវ័ថាភាពនៃ transport; `--no-tls` មានអាទិភាពខ្ពស់បំផុត។
- លទ្ធផលត្រូវបាន output ជាតារាងមានការ align, CSV ឬ JSON ជាដូចគ្នា; ក្នុង JSON, integers, floating-point numbers និង booleans រក្សាទម្រង់ native របស់វា ខណៈដែលតម្លៃផ្សេងទៀតទាំងអស់ត្រូវបាន emit ជា strings។
- ពេល server ត្រឡប់ `42501` វិ, ព្រំ (process) នឹង exit ជាមួយ non-zero code ហើយ print HINT ដែលអាចសម្រេចអំព្រឹន្ត៍បាន។

## ការ Build និង Run

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

អ្នកក៏អាច run វាដោយផ្ទាល់បានផងដែរ៖

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ជម្រើសសរីរាង្គ

| ជម្រើស | ការពណ៌នា |
| --- | --- |
| `--host <HOST>` | អាសយដ្ឋាន PostgreSQL / anydbd, លំនាំដើម `127.0.0.1` |
| `--port <PORT>` | Port, លំនាំដើម `5432` |
| `--user <USER>` | Role ចូលប្រើ, អាចសរសេរជា `role@org` |
| `--password <PASSWORD>` | Password; បើមិនផ្តល់ទេ នឹងអាន `PGPASSWORD` |
| `--database <DATABASE>` | ទំនោរ database |
| `--org <ORG>` | Org សម្រាប់ session; មានអាទិភាពលើ org ក្នុង `role@org` |
| `--keyspace-prefix <PREFIX>` | Keyspace prefix សម្រាប់ API v2, លំនាំដើម `anydb` |
| `--pd <PD>` | អាសយដ្ឋាន PD HTTP, លំនាំដើម `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | តម្រូវឱ្យប្រើទិន្នន័យចត់បែរ ដោយមិនគិតពី `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; តម្លៃលំនាំដើម `table` |
| `--config <PATH>` | អានឯកសារកំណត់រចនាសម្ព័ន្ធ `.nt` |

តម្លៃ `--keyspace-prefix` ដែលបានបញ្ជាក់ដោយច្បាស់លាស់ នឹងត្រូវបានបញ្ជូនទៅ anydbd ជាប៉ារ៉ាម៉ែត្រចាប់ផ្តើម `keyspace` ហើយក្នុងពេលជាមួយគ្នា វាក៏ត្រូវបានប្រើដោយបញ្ជាបន្ត `keyspace` / `doctor` ដើម្បីចូលទៅកាន់ PD API v2 ផងដែរ។

ការដាក់ទិសផ្លូវចូលប្រើត្រូវបានសម្របសម្រួលឱ្យស្របនឹង `pg/server`៖

1. `--org` ត្រូវបានបញ្ជូនតាមរយៈប៉ារ៉ាម៉ែត្រចាប់ផ្តើម `org` និង `options=-c org=...`។
2. `--user role@org` បញ្ជូនឈ្មោះតួនាទីរួមបញ្ចូលផ្ទាល់ទៅកាន់ម៉ាស៊ីនមេសម្រាប់ដោះស្រាយ។
3. TLS SNI ប្រើ `--host`៖ នៅពេលដែលវិញ្ញាបនបត្រជំនួសឱ្យទម្លាប់ `<org>.domain` ម៉ាស៊ីនមេនឹងដោះស្រាយ org ពីស្លាកនៅខាងឆ្វេងបំផុត។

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
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` ដើរតួជាតម្លៃជំនួសសម្រាប់ `statement_timeout` តែនៅពេលដែលគ្មានប៉ារ៉ាម៉ែត្រពេលវេលាណាមួយត្រូវបានកំណត់ជាច្បាស់លាស់ក្នុង `org create` / `org set-timeout` ប៉ុណ្ណោះ។ CLI មិនដាក់ដែនកំណត់ជាសកលទេ៖ ដែនកំណត់ដែលមានប្រសិទ្ធភាពគឺជាតម្លៃមិនសូន្យដែលតូចបំផុតក្នុងចំណោមស្រទាប់ org ឌាតាបេស តួនាទី និងសេសិន។

## បញ្ជាបន្ត

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` អាចប្រើបានច្រើនដង។ ក្នុងរបៀបអន្តរកម្ម បញ្ជាបញ្ចប់នៅពេលជួប `;` ហើយ `\q`, `quit` ឬ `exit` នឹងបិទសេសិន។ `RowDescription` និង `DataRow` ត្រូវបានវិភាគដោយផ្ទាល់ដោយស្រទាប់ពិធីការ៍៖ របៀបតារាងប្រមូលជួរដើម្បីគណនាទទឹងជួរឈរ ហើយ CSV / JSON ក៏ត្រូវបានគាំទ្រផងដែរ។

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ធ្វើតែការផ្ទុកជាលំនាំដើម៖ ប្រសិនបើ keyspace ខ្វះ ត្រូវបន្ថែម `--auto-create` ដើម្បីផ្ញើសំណើ `POST /pd/api/v2/keyspaces`។ `state` នឹងប្រគល់ exit code មិនសូន្យ នៅពេលដែលស្ថានភាពមិនមែនជា `ENABLED`។

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` ដំណើរការ `SET anydb.org` ក្នុងសេសិនបច្ចុប្បន្ន ហើយការកំណត់នេះមិនត្រូវបានរក្សាទុកបន្តបន្ទាប់ពីដំណើរការចប់ទេ៖ បញ្ជាបន្ទាប់ត្រូវបញ្ជូន `--org acme` ជាច្បាស់លាស់។

ប៉ារ៉ាម៉ែត្រ Timeout គាំទ្រ suffix គឺ `ms`, `s`, `m`, `h`, និង `d` ដោយបង្កើត `CREATE ORG ... WITH (...)` ឬ `ALTER ORG ... SET (...)`។

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

ពេល `SET` លើសពីកម្រិត (cap) បច្ចុប្បន្នរបស់ org ឬកំណត់ cap ក្នុង org ទៅ `0` សេវាកម្មត្រឡប់ `42501`; CLI បង្ហាញតាមដើម និងណែនាំឱ្យបន្ថយតម្លៃ ឬទាក់ទង `OrgAdmin`។ `RESET` ធ្វើឱ្យ child layer ទទួលកម្រិត org ឡើងវិញ។

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Role ត្រូវបានស្តុកទុកនៅក្នុង `SYS_META_ROLE` (តារាងរូបវន្តទី 14) និងកំណត់ដោយ org; role ដែលមានឈ្មោះដូចគ្នាមើលមិនឃើញក្នុង org ផ្សេង។ `--conn-limit` និងកម្រិត timeout ក៏ត្រូវបានកំណត់ដោយព្រំដែន org ផងដែរ។

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` ចាប់ផ្តើម keyset pagination តាមរយៈ `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) ដោយគណនា 256-bit deterministic XOF hash (`ihash`) ជាប្រឡាក់ row ម្តងមួយជាមួយអង្គឯករាជ្យ O(1)។ ប្លុកនីមួយៗប្រៀបធៀបចំនួន row និង hash; ភាពខុសគ្នាដំបូងបង្ហាញចំនួន row ដែលបានផ្ទៀងផ្ទាត់ និងត្រឡប់ exit code មិនមែនសូន្យ។ `--sslmode` / `--no-tls` អនុវត្តលើចុងទាំងពីរក្នុងពេលតែមួយ។

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

ការសួរស្វែងរកអានគត់ (read-only) ចំពោះ `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, និង `pg_billing_usage_daily`។ `export` ដោយស្វ័យប្រវត្តិវិលត្រឡប់ទៅ CSV ពេលទម្រង់ទូទៅគឺ `table`; ប្រើ `--format json` ដើម្បី export ជា JSON។

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

ផ្ទៀងផ្ទាត់ជាបន្តបន្ទាប់នូវកំណែ PD, ស្ថានភាព keyspace នៃ API v2, ចំនួន Region, បញ្ជី Store (រួមទាំង `slow_score` ប្រសិនបើ PD ផ្តល់ជូន) និងភាពតភ្ជាប់ plaintext ព្រមទាំងឆ្លើយតប `SSLRequest` នៅលើព័រ PostgreSQL។ កូដចេញដែលមិនមែនសូន្យនឹងត្រូវបានបង្ហាញ នៅពេលការផ្ទៀងផ្ទាត់ PD, TiKV (ចំនួន Region ឬស្ថានភាព Store) ឬ PostgreSQL បរាជ័យ ឬនៅពេល keyspace ខ្វះ ឬត្រូវបានបិទ ដោយ Store មិនកំណត់ ឬត្រូវបានលុបចោល ឬ `slow_score` លើស 1; ទោះយ៉ាងណា លទ្ធផលវិភាគពេញលេញនៅតែត្រូវបានបង្កើតឡើង។

## កំណត់សម្គាល់ TLS

- `disable`: ផ្ញើតែ `StartupMessage` ជា plaintext ប៉ុណ្ណោះ។
- `allow`: ផ្ញើ `StartupMessage` ជា plaintext ជាមុនសិន; ប្រសិនបើម៉ាស៊ីនមេបដិសេធថា (ឧទាហរណ៍ `28000`) វានឹងតភ្ជាប់ឡើងវិញ និងអាប់ក្រេដទៅ TLS តាមរយៈ `SSLRequest`។ ស្របតាម libpq។
- `prefer`: ផ្ញើ `SSLRequest` ជាមុនសិន; អាប់ក្រេដទៅ TLS ប្រសិនបើម៉ាស៊ីនមេទទួលយក ហើយត្រឡប់ទៅ plaintext ប្រសិនបើត្រូវបានបដិសេធឬការ handshake បរាជ័យ។
- `require`: ការអាប់ក្រេដ TLS គឺចាំបាច់ ប៉ុន្តែវិញ្ញាបនបត្រមិនត្រូវបានផ្ទៀងផ្ទាត់ទេ (ស្របតាមន័យរបស់ libpq)។
- `verify-ca`: ផ្ទៀងផ្ទាត់ខ្សែវិញ្ញាបនបត្រ ប៉ុន្តែមិនផ្ទៀងផ្ទាត់ hostname ទេ; `verify-full`: ផ្ទៀងផ្ទាត់ទាំងខ្សែវិញ្ញាបនបត្រ និង hostname។ វិញ្ញាបនបត្រឫសត្រូវបានអានពី `SSL_CERT_FILE` ជាមុនសិន; បើមិនដូច្នោះទេ កញ្ចប់ប្រព័ន្ធដែលគេស្គាល់ (Debian, RHEL, Alpine និងផ្លូវផ្សេងទៀត) នឹងត្រូវបានស្វែងរកជាបន្តបន្ទាប់ ហើយចុងក្រោយត្រឡប់ទៅទិរ៉ិចទ័រ `SSL_CERT_DIR`។

## កម្រិតដែលត្រូវបានដឹង

- `repl slot-status` បង្ហាញ LSN ដើមពី `pg_replication_slots`; ពេលវេលាពន្យារពេលពេញលេញសម្រាប់ `pgoutput` និង `ResolvedTs` របស់ TiKV តម្រូវឱ្យមានការតភ្ជាប់ផ្ទាល់ទៅកាន់ TiKV/CDC runtime ដែល CLI នេះមិនបានបង្កើតឡើងទេ។
- `doctor` រាយការណ៍អំពី PD, keyspace, ចំនួន Region សរុប, សុខភាព Store (រួមទាំង `slow_score` ដែល PD បង្ហាញ) និងភាពអាចតភ្ជាប់បាននៃព័រ PG; ការចែកចាយ Region តាមតារាង និងការរកឃើញ hotspot តម្រូវឱ្យមានអ៊ីនធឺណិតស្ថិតិ PD បន្ថែមទៀត។

## ការធ្វើតេស្ត

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

ការគ្របដណ្ដប់តេស្ត:

- ការបកស្រាយ `clap_args`, អាទិភាពការកំណត់ `serde_nt`, `--sslmode` / `--no-tls`, និងការរៀបចំទម្រង់ target `role@org`។
- ការបង្កើត SQL, ការបកស្រាយ duration, ការរៀបចំទម្រង់ JSON/CSV, និងរូបិយប័ន hash chunking។
- ម៉ាស៊ីនឆ្លើយតប PG Wire ប្រភេទស្រាលមួយដែលត្រូវបានសង់ឡើងលើ `pg/net` listener: ការផ្ទៀងផ្ទាត់ cleartext និង SCRAM-SHA-256, `shell -c`, `billing current`, `org create` DDL pass-through validation, និង `42501` passthrough។
- `sslmode=allow` តភ្ជាប់ឡើងវិញ និងអាប់ក្រេដទៅ TLS បន្ទាប់ពី plaintext ត្រូវបានបដិសេធដោយ `28000`; ការតភ្ជាប់នៅតែអាចប្រើឡើងវិញបានបន្ទាប់ពីកំហុស `hash_page`។
- ធ្វើការ仿照 ចំណុចប្របាទ PD និង PG ដើម្បីផ្ទៀងផ្ទាត់ថា `doctor` ត្រឡប់ exit code មិនស្មើសូន្យ នៅពេល Store កាត់ផ្តាច់ ឬកើតមានការផ្ទុកលើ, ចំនួន Region ខ្វះ, ឬ TLS ដែលត្រូវការត្រូវបានបដិសេធឱ
