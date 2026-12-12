# anydb_cli

`anydb` គឺជាចំណុចចូល command line តែមួយគត់របស់ anydb៖ ជាទាំង client PostgreSQL v3 ប្រភេទ interactive ដែលសរសេរដោយ Rust សុទ្ធ និងជាឧបករណ៍រក្សាមើលថែប្រព័ន្ធ មួយឈុតសម្រាប់ tenant ឃ្លាំងទិន្នន័យ តួអង្គ ការចម្លង និងការគិតថ្លៃ។ ឈ្មោះ binary គឺ `anydb` ឈ្មោះ crate គឺ `anydb_cli` ចេតនាមិនពឹងផ្អែកលើ `app/embed` ដូច្នេះអាច build រួមជាមួយ embedded engine បាន។

ស្រទាប់ protocol ប្រើវិញដោយផ្ទាល់ពី [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) សម្រាប់ framing និង TLS transport ព្រមទាំង startup packet SCRAM-SHA-256 ការ encode/decode របស់ `RowDescription` និង `DataRow` ពី [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)។ បញ្ជា keyspace និង health check ចូលប្រើតាម PD HTTP API v2 ដោយមិនចាំបាច់ boot TiKV client runtime ទេ។

## លក្ខណៈពិសេស

- Runtime `hio` ប្រើ core តែមួយ ការ connect TLS និងសំណើ PD HTTP សុទ្ធតែដំណើរការលើ core បច្ចុប្បន្ន គ្មាន shared state ឆ្លង thread។
- `clap_args` ទទួលបន្ទុក parsing command line គាំទ្រ `--version` / `--help` ដោយស្វ័យប្រវត្តិ។ Sub-command នីមួយៗមាន help page ផ្តាច់មុខ។
- `serde_nt` អានការកំណត់ NestedText។ អាទិភាពថេរ៖ command line > បរិយាកាស variable > `.nt` > តម្លៃលំនាំ។
- ការផ្ទៀងផ្ទាត់ identity គាំទ្រ cleartext MD5 និង SCRAM-SHA-256 (RFC 5802 / 7677)។
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` និង `--no-tls` គ្រប់គ្រងសុវត្ថិភាព transport។ `--no-tls` មានអាទិភាពខ្ពស់បំផុត។
- លទ្ធផលត្រូវបាន output ជា aligned table CSV ឬ JSON ដោយឯកច្កាម។ ក្នុង JSON តម្លៃ integer float និង boolean រក្សា native type ខណៈដែលតម្លៃផ្សេងទៀត output ជា string។
- ពេល `42501` ត្រូវបាន server បញ្ជូនត្រឡប់ ដំណើរការនឹង exit ដោយ non-zero code ហើយ print HINT ដែលអាច actionable បាន។

## ការ build និង run

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

ក៏អាច run ដោយផ្ទាល់បាន៖

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ជម្រើស global

| ជម្រើស | ការពិពណ៌នា |
| --- | --- |
| `--host <HOST>` | អាសយដ្ឋាន PostgreSQL / anydbd តម្លៃលំនាំ `127.0.0.1` |
| `--port <PORT>` | port តម្លៃលំនាំ `5432` |
| `--user <USER>` | តួអង្គ login អាចសរសេរជា `role@tenant` |
| `--password <PASSWORD>` | ពាក្យសម្ងាត់។ បើមិនបានផ្តល់ នឹង read ពី `PGPASSWORD` |
| `--database <DATABASE>` | ឃ្លាំងទិន្នន័យគោលដៅ |
| `--tenant <TENANT>` | tenant សម្រាប់ session។ មានអាទិភាពលើ tenant នៅក្នុង `role@tenant` |
| `--keyspace-prefix <PREFIX>` | ផ្នែកមុខ keyspace សម្រាប់ API v2 តម្លៃលំនាំ `anydb` |
| `--pd <PD>` | អាសយដ្ឋាន PD HTTP តម្លៃលំនាំ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable` `allow` `prefer` `require` `verify-ca` `verify-full` |
| `--no-tls` | បង្ខំ clear text មិនគិត `sslmode` |
| `--format <FORMAT>` | `table` `json` `csv` តម្លៃលំនាំ `table` |
| `--config <PATH>` | អានឯកសារកំណត់ `.nt` |

`--keyspace-prefix` ដែលបានផ្តល់យ៉ាងច្បាស់ នឹងត្រូវបាន send ទៅ anydbd ជា startup parameter `keyspace` ហើយក៏ត្រូវបានប្រើដោយ sub-command `keyspace` / `doctor` ដើម្បី access PD API v2 ផងដែរ។

Login routing ត្រូវបានស្របគ្នានឹង `pg/server`៖

1. `--tenant` ត្រូវបាន pass តាម startup parameter `tenant` និង `options=-c tenant=...`។
2. `--user role@tenant` ផ្តល់ composite role name ទៅ server ដើម្បី parse ដោយផ្ទាល់។
3. TLS SNI ប្រើ `--host`។ ពេល certificate ត្រូវបាន cover តាមកិច្ចព្រមព្រៀង `<tenant>.domain` server នឹងយក tenant តាម leftmost label។

## ឯកសារកំណត់

ឧទាហរណ៍ការកំណត់ NestedText៖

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

`default_tenant_timeout` ត្រូវបានប្រើជា fallback សម្រាប់ `statement_timeout` តែពេល `tenant create` / `tenant set-timeout` មិនបានផ្តល់ timeout parameter ណាមួយយ៉ាងច្បាស់ទេ។ CLI មិនដាក់ global hard limit ណាមួយទេ ដោយ limit ចុងក្រោយត្រូវបានកំណត់ដោយយក non-zero minimum ក្នុងចំណោម 4 ជាន់៖ tenant ឃ្លាំងទិន្នន័យ តួអង្គ និង session។

## បញ្ជា sub-command

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` អាចប្រើបានច្រើនដង។ ក្នុង interactive mode បញ្ជាបញ្ចប់ដោយ `;` ហើយ `\q` `quit` `exit` សម្រាប់ចេញ។ `RowDescription` និង `DataRow` ត្រូវបាន parse ដោយផ្ទាល់ដោយស្រទាប់ protocol។ Table mode នឹង collect rows ដើម្បី compute column width។ CSV / JSON ក៏ support ដូចគ្នា។

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` តាមលំនាំ load ប៉ុណ្ណោះ។ បើមិនមាន បន្ថែម `--auto-create` នឹង go through `POST /pd/api/v2/keyspaces`។ `state` នឹង return non-zero exit code ពេល status មិនមែន `ENABLED`។

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` ដំណើរការ `SET anydb.tenant` ក្នុង session បច្ចុប្បន្ន ប៉ុន្តែ process exit ក្រោយមិន preserve ទេ។ សម្រាប់បញ្ជាបន្ទាប់ សូម pass `--tenant acme` យ៉ាងច្បាស់។

Timeout parameter គាំទ្រ suffix `ms` `s` `m` `h` `d` ដើម្បី generate `CREATE TENANT ... WITH (...)` ឬ `ALTER TENANT ... SET (...)`។

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

ពេល `SET` លើស tenant cap បច្ចុប្បន្ន ឬកំណត់ cap ក្នុង tenant ជា `0` server នឹង return `42501`។ CLI នឹង display ដូចដើម ហើយ prompt ឱ្យបង្រួបង្រួមតម្លៃ ឬទាក់ទង `TenantAdmin`។ `RESET` នឹងឱ្យ sub-layer inherit tenant cap ម្តងទៀត។

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

តួអង្គត្រូវបាន store ក្នុង `SYS_META_ROLE` (physical table 14) ដោយ isolate តាម tenant។ តួអង្គដែលមានឈ្មោះដូចគ្នានៅ tenant ផ្សេងមិនអាច visible បានទេ។ `--conn-limit` និង timeout cap ក៏ constrained ដោយ tenant ceiling ដែរ។

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` ធ្វើបំបែកទំព័រ keyset តាម `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) គណនាហាស XOF ប្រកបដោយភាពប្រាកដប្រជា 256 ប៊ីត (`ihash`) ជាបន្តបន្ទាប់តាមត្រង់ ដោយប្រើអង្គចងចាំ O(1)។ ក្នុងមួយប្លុក វាប្រៀបធៀបចំនួនត្រង់និងហាស ដំបូងឃើញខុសគ្នា នឹងបង្ហាញចំនួនត្រង់ដែលបានផ្ទៀងផ្ទាត់រួច ហើយបញ្ចេញរหัสចេញមិនសូន្យ។ `--sslmode` / `--no-tls` មានប្រសិទ្ធភាពចំពោះទាំងពីរជ្រុងក្នុងពេលតែមួយ។

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

សាកសួរតែអានចំពោះ `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` និង `pg_billing_usage_daily`។ នៅពេល `export` ប្រើទម្រង់សកលជា `table` វានឹងប្ដូរទៅ CSV ដោយស្វ័យប្រវត្តិ ហើយអាចប្រើ `--format json` ដើម្បីនាំចេញជា JSON។

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

ពិនិត្យតាមលំដាប់នូវកំណែ PD, ស្ថានភាព keyspace នៃ API v2, ចំនួន Region, បញ្ជី Store (រួមទាំង `slow_score` ប្រសិនបើ PD ផ្ដល់ជូន) ព្រមទាំងភាពអាចតភ្ជាប់បានជាអត្ថបទធម្មតានិងឆ្លើយតប `SSLRequest` នៅចុង PostgreSQL។ ប្រសិនបើការស្ទង់មតិ PD, TiKV (ចំនួន Region ឬស្ថានភាព Store) ឬ PostgreSQL បរាជ័យ ឬ keyspace ខ្វះ, មិនបានបើក, Store មិនអនឡាញ, មានស្លាកស្លាប់ ឬ `slow_score` ខ្ពស់ជាង 1 វានឹងបញ្ចេញរหัสចេញមិនសូន្យ ប៉ុន្តែលទ្ធផលរកឃើញនឹងត្រូវបានបង្ហាញពេញលេញដដែល។

## ការពន្យល់ TLS

- `disable`: ផ្ញើតែ `StartupMessage` ជាអត្ថបទធម្មតា។
- `allow`: ផ្ញើ `StartupMessage` ជាអត្ថបទធម្មតាសិន; ប្រសិនបើម៉ាស៊ីនមេបដិសេធ (ដូចជា `28000`) វានឹងតភ្ជាប់ឡើងវិញ ហើយអាប់ក្រេដ TLS តាម `SSLRequest`។ ស្របតាម libpq។
- `prefer`: ផ្ញើ `SSLRequest` ជាមុន; ប្រសិនបើម៉ាស៊ីនមេទទួលយក វានឹងអាប់ក្រេដ TLS ប៉ុន្តែប្រសិនបើបដិសេធ ឬការចងក្រងបរាជ័យ វានឹងត្រឡប់ទៅអត្ថបទធម្មតាវិញ។
- `require`: ត្រូវតែអាប់ក្រេដ TLS ប៉ុន្តែមិនផ្ទៀងផ្ទាត់វិញ្ញាបនបត្រទេ (សម្រួលស្របតាម libpq)។
- `verify-ca`: ផ្ទៀងផ្ទាត់ខ្សែវិញ្ញាបនបត្រ ប៉ុន្តែមិនផ្ទៀងផ្ទាត់ឈ្មោះម៉ាស៊ីនទេ; `verify-full`: ផ្ទៀងផ្ទាត់ទាំងខ្សែវិញ្ញាបនបត្រនិងឈ្មោះម៉ាស៊ីន។ វិញ្ញាបនបត្រឫសត្រូវបានអានពី `SSL_CERT_FILE` ជាមុន បើគ្មាន វានឹងស្វែងរកតាមលំដាប់នៅក្នុង bundle ប្រព័ន្ធដែលគេស្គាល់ (ដូចជា Debian, RHEL, Alpine ជាដើម) ហើយចុងក្រោយត្រឡប់ទៅទិរ៉ិចត័រ `SSL_CERT_DIR`។

## ដែនកំណត់ដែលបានដឹង

- `repl slot-status` បង្ហាញ LSN ដើមរបស់ `pg_replication_slots`; ចំពោះពេលយឺតពេញមួយខ្សែរបស់ `pgoutput` និង `ResolvedTs` របស់ TiKV វាត្រូវការតភ្ជាប់ផ្ទាល់ទៅ TiKV/CDC ដែលកំពុងដំណើរការ ហើយ CLI នេះមិនបង្កើតតភ្ជាប់បែបនោះទេ។
- `doctor` ផ្ដល់ព័ត៌មានអំពីសុខភាពរបស់ PD, keyspace, ចំនួន Region ទាំងមូល, Store (រួមទាំង `slow_score` ដែល PD បង្ហាញ) និងភាពអាចតភ្ជាប់បាននៃចុង PG; ចំពោះការចែកចាយ Region និងចំណុចក្ដៅរបស់តែមួយៗ វាត្រូវការចំណុចប្រទាក់ស្ថិតិ PD បន្ថែម។

## ការធ្វើតេស្ត

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

វិសាលភាពតេស្ត៖

- ការវិភាគ `clap_args`, អាទិភាពការកំណត់ `serde_nt`, ការបង្កប់ទិសដៅរបស់ `--sslmode` / `--no-tls` និង `role@tenant`។
- ការបង្កើត SQL, ការវិភាគរយៈពេល, ការបង្កប់ JSON/CSV និងតក្កវិជ្ជាបំបែកហាសជាប្លុក។
- ប្រើ listener `pg/net` ដើម្បីបង្កើតម៉ាស៊ីនឆ្លើយតប mock PG Wire ទំហំតូច៖ ការផ្ទៀងផ្ទាត់ cleartext និង SCRAM-SHA-256, `shell -c`, `billing current`, DDL `tenant create` តាមអក្សរដើម ព្រមទាំងការបញ្ជូនតាមផ្ទាល់ `42501`។
- នៅពេល `sslmode=allow` ត្រូវបានបដិសេធដោយ `28000` ក្នុងអត្ថបទធម្មតា វានឹងតភ្ជាប់ឡើងវិញ ហើយអាប់ក្រេដ TLS; ប្រសិនបើ `hash_page` កើតកំហុស តភ្ជាប់នៅតែអាចយកមកប្រើឡើងវិញបាន។
- ក្លែងធ្វើចុង PD និង PG ដើម្បីផ្ទៀងផ្ទាត់ថា នៅពេល Store មិនអនឡាញ ឬមានបន្ទុកខ្ពស់, ចំនួន Region ខ្វះ, ឬ TLS ដែលចាំបាច់ត្រូវបានបដិសេធ `doctor` នឹងបញ្ចេញរหัสចេញមិនសូន្យ។
