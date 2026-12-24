# anydb

`anydb` ជា crate ម៉ាស៊ីនបញ្ចូលក្នុងរបស់ anydb៖ វាផ្គុំនៅក្នុងដំណើរការមួយនូវ «ខ្សែ Infra/CDC/GC មួយ + ខ្សែការងារ SQL N ខ្សែ» ហើយហៅប្រើផ្ទាល់ទៅកាន់ឌីរ៉ិចទូរី ឧបករណ៍ប្រតិបត្តិ និងក្រាអង់ត TiKV ដោយលោតការអ៊ិនគូដ/ដេកូដរបស់ PostgreSQL Wire។

វាដោះស្រាយបញ្ហាពីរប្រភេទ៖

- កម្មវិធី ឬការធ្វើតេស្តត្រូវការដំណើរការម៉ាស៊ីន SQL ពហុអ្នកជួលពិតប្រាកដនៅក្នុងដំណើរការតែមួយ ដោយមិនចាំបាច់ទទួលបន្ទុកបណ្ដាញ ឬពិធីការ។
- ដំណើរការផ្ដល់សេវា `anydbd` ត្រូវការមូលដ្ឋានរ៉ូតស៊ីដែលអាចយកមកប្រើឡើងវិញ៖ ការជ្រើសរើសខ្សែ ការភ្ជាប់ ការផ្សព្វផ្សាយការលុបចោលឆ្លងខ្សែ ការបូកសរុបការគិតថ្លៃ និងការបិទដំណើរការយ៉ាងរលូន សុទ្ធតែត្រូវបានរួមបញ្ចូលទៅក្នុងនេះ។

## ការចាប់ផ្ដើមលឿន

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // បន្ថែមខ្សែ Infra ១ ខ្សែ សរុបមានខ្សែ ៣ ខ្សែ
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` មានតែស្លត់ឧបករណ៍មួយសម្រាប់ខ្សែប្រតិបត្តិករនីមួយៗប៉ុណ្ណោះ។ ការបង្កើតឡើងវិញនឹងប្រគល់ `Error::DuplicateInstance` ត្រឡប់មកវិញ ហើយអាចបង្កើតឡើងវិញបានតែក្រោយពេលឧបករណ៍ដំបូងត្រូវបានដោះស្រាយប៉ុណ្ណោះ។

## ប្រភេទស្នូល

- `AnyDbInstance`៖ មានខ្សែ Infra និងខ្សែការងារចំនួន `worker_core_cnt` ខ្សែ ហើយទទួលខុសត្រូវលើការជ្រើសរើសខ្សែ ការផ្សព្វផ្សាយការលុបចោល CDC តាមលំដាប់ ការគិតថ្លៃ និងជួរគ្រប់គ្រង។
- `SessionHandle`៖ ជាដៃចាប់ SQL បញ្ចូលក្នុងដែលមិនអាចផ្ទេរ (`!Send`) ហើយភ្ជាប់ទៅ Reactor បច្ចុប្បន្ន។ បញ្ជាត្រូវបានប្រតិបត្តិតាម `anydb_parser -> anydb_plan -> anydb_exec` តារាងនិម្មិតត្រូវបានបង្កើតឡើងដោយ `anydb_sysview` ហើយ `EXPLAIN` ត្រូវបានបង្ហាញដោយ `anydb_gen`។ គាំទ្រ JOIN តារាងច្រើន `WHERE` ការបូកសរុប អនុគមន៍វីនដូ `ORDER BY` `MERGE` `COPY ... TO` `UPDATE` `DELETE` `ON CONFLICT` ប្រតិបត្តិការជាក់លាក់ និងប៉ារ៉ាម៉ែត្រពិធីការពង្រីក។
- `PgOrgAuth`៖ ការវិភាគការចូលប្រើ និងការអនុញ្ញាតតភ្ជាប់ផ្អែកលើ `OrgPlane` បញ្ជូនតាមលំដាប់ TLS SNI ប៉ារ៉ាម៉ែត្រ `org` `user@org` និងអ្នកជួលស្តង់ដារ ហើយបង្ខំអនុវត្តការដាក់កម្រិតតភ្ជាប់នៅកម្រិតអ្នកជួល/មូលដ្ឋានទិន្នន័យ/តួនាទីតាមរយៈ `SYS_CONN_LEASE`។
- `EmbedSqlSession`៖ អនុវត្ត `SqlSessionSpi` ដើម្បីឱ្យ `pg/server` អាចតភ្ជាប់ និងបើកបរដោយផ្ទាល់តាមរយៈ PG Wire។
- `EmbedReplBackend`៖ អនុវត្ត `ReplBackend` នៅក្នុង `pg/repl` ដោយប្រើប្រតិបត្តិការ Percolator បែបសុទ្ធិជំនឿសម្រាប់ធ្វើការប្រៀបធៀប និងដាក់ស្លត់ពេលវេលាជាប់ជាមួយគ្នាដោយអាតូមិក (CAS) ហើយលំហូរការផ្លាស់ប្ដូរមកពី CDC នៃលំហគន្លងតែមួយ។
- `UsageFlushMsg`៖ ជាផ្នែកគិតថ្លៃ `Copy` ដែលខ្សែការងារផ្ញើទៅខ្សែ Infra តាមរយៈ `hio::chan`។

## ប៊ូឡានសម្រាប់មុខងារ

មុខងារ `pg` អាចបើកប្រើខ្សែសង្វាក់ប្រតិបត្តិ SQL ពេញលេញ Tier-2 ការស្វែងរកអក្សរពេញ និងមុខងារបែងចែក ព្រមទាំងនាំមកនូវអាស្រ័យផ្សេងៗដូចជា `sql/*` `anydb_fts` និង `anydb_partition` ខណៈដែល `mariadb` `oracle` និង `valkey` បច្ចុប្បន្នត្រឹមតែចុះឈ្មោះពិពណ៌នា `EngineModuleSpi` របស់ខ្លួនប៉ុណ្ណោះ ដោយមិននាំមកនូវស្តេក SQL ទេ។

ប្រសិនបើត្រូវការតែម៉ាស៊ីនក្រៅ PostgreSQL ប៉ុណ្ណោះ សូមប្រើ `--no-default-features --features valkey` (ឬ `mariadb` ឬ `oracle`) ក្នុងករណីនេះ ស្រទាប់បញ្ចូលក្នុងនឹងបង្ហាញតែការកំណត់ ពិពណ៌នាម៉ូឌុល សូចនាកររ៉ូតស៊ី និងផ្នែកគិតថ្លៃប៉ុណ្ណោះ ខណៈដែលប្រភេទ SQL ដូចជា `AnyDbInstance` និង `EmbedSqlSession` នឹងមិនត្រូវបានកុំប៊ីលទេ។

## ការកំណត់

`AnyDbConfig` គ្របដណ្ដប់លើលំហគន្លង ការជ្រើសរើសខ្សែ អង្គចងចាំការងារ ការកែលម្អ TiKV 9 ការបង្ហាប់ gRPC កាស្ស AutoID ការសរសេរទិន្នន័យគិតថ្លៃ និងស្លត់សម្រាប់ទំនិញផ្ទុកត្រជាក់។ ប្រសិនបើ `pd_endpoint_li` ទទេ វានឹងប្រើក្លាស្ទ័រក្លែងធ្វើដែលកំណត់ជាក់លាក់នៅក្នុងដំណើរការ។ ប្រសិនបើមិនទទេវិញ វានឹងតភ្ជាប់ទៅ PD វិភាគ ឬបង្កើតលំហគន្លង ស្វែងរកថ្នាំងផ្ទុក និងបង្កើតក្រាអង់ត TiKV ពិតប្រាកដ។

`tls_mode_explicit` ត្រូវបានប្រើដើម្បីកត់ត្រាថាតើរបៀបនេះត្រូវបានកំណត់យ៉ាងជាក់លាក់ដោយប្រតិបត្តិករឬអត់៖ នៅពេលមានវិញ្ញាបនបត្រ មានតែរបៀបដែលបានសន្និដ្ឋានប៉ុណ្ណោះដែលត្រូវបានពង្រឹងទៅជា `allow` ខណៈដែល `disabled` ដែលត្រូវបានកំណត់យ៉ាងជាក់លាក់នៅតែមិនប្រែប្រួល។ `auto_create_keyspace` ត្រូវបានប្រើដើម្បីគ្រប់គ្រងថាតើត្រូវបង្កើតលំហគន្លងដោយស្វ័យប្រវត្តិនៅពេលវាខ្វះឬអត់។

លក្ខខណ្ឌលំហគន្លង៖

- `default_org_timeout` មានតួនាទីជាគំរូតែប៉ុណ្ណោះនៅពេលបង្កើត `CREATE ORG` តម្លៃស្តង់ដារ `0` មានន័យថាគ្មានការដាក់កម្រិត។ នៅពេលដំណើរការ មិនមានដែនកំណត់តឹងរឹងសម្រាប់ពេលវេលារង់ចាំសកលទេ។
- ពេលវេលារង់ចាំសម្រាប់ស្ថានភាពត្រូវបានកំណត់ដោយតម្លៃមិនសូន្យដែលតូចបំផុតនៅកម្រិតអង្គការ មូលដ្ឋានទិន្នន័យ តួនាទី និងស្ថានភាព។ `SET ... = 0` ឬតម្លៃធំពេកមិនអាចជំនួសដែនកំណត់នៃកម្រិតខាងលើដែលមិនសូន្យបានទេ។
- តម្លៃស្តង់ដារ `autoid`៖ `max_entry = 65536`、`ttl_ms = 60000`、`min_step = 8`、`max_step = 32768`、`max_step_i32 = 4096`។
- `cold_store` ស្តង់ដារគឺ `None`។

## សេម៉ង់ទិកនៃការអនុវត្តបញ្ជា

- `SimpleQuery` អាចមានបញ្ជាច្រើន៖ `execute_simple` ប្រតិបត្តិបញ្ជាទាំងនេះមួយៗតាមព្រំដែនដែលអ្នកវិភាគផ្ដល់ឱ្យ ប្រគល់លទ្ធផលរបស់បញ្ជានីមួយៗត្រឡប់មកវិញ និងឈប់នៅពេលបញ្ជាដំបូងបរាជ័យ។ ការបរាជ័យក្នុងប្រតិបត្តិការជាក់លាក់នឹងដកស្រង់ប្រតិបត្តិការបច្ចុប្បន្ន ហើយចូលទៅក្នុងស្ថានភាព `Failed`។ `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` រក្សាជម្រៅនៃចំណុចរក្សាទុកក្នុងប្រតិបត្តិការបច្ចុប្បន្ន ហើយការប្រើវាខាងក្រៅប្រតិបត្តិការនឹងប្រគល់ `25P01` ត្រឡប់មកវិញ។ `BEGIN ISOLATION LEVEL ...` បើកប្រតិបត្តិការដោយប្រើកម្រិតដាច់ដោយឡែកដែលបានស្នើសុំ។ ការខុសគ្នានៃការសរសេរក្នុងប្រតិបត្តិការដែលអាចរៀបចំជាស៊េរីនឹងត្រូវបានបដិសេធនៅពេលបញ្ជូន តាមរយៈការផ្ទៀងផ្ទាត់លក្ខណៈវិនិច្ឆ័យ ហើយប្រគល់ `40001` ត្រឡប់មកវិញ។
- Portal ដែលនៅរង់ចាំត្រូវបានបង្កើតជារូបរាង និងរក្សាទុកជាចងចាំនូវជួរលទ្ធផលទាំងអស់នៅពេល `Execute` លើកដំបូង។ ការហៅ `Execute` លើកក្រោយៗនឹងត្រឹមតែកាត់លទ្ធផលតាមអូហ្វសេត ដោយមិនប្រតិបត្តិ DML ឡើងវិញទេ។ ការផុតកំណត់ពេលត្រូវបានពិនិត្យមើលមុនពេលភ្ជាប់។
- CTE ដែលកែប្រែទិន្នន័យត្រូវប្រតិបត្តិ `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` ជាមុនសិន ដោយបំលែងជួរត្រឡប់មកជាទំនាក់ទំនង `VALUES` រួចប្រតិបត្តិបញ្ជាចម្បង។ CTE ប្រភេទកែប្រែដែលមិនមាន `RETURNING` មិនត្រូវបានគាំទ្រទេ។ ក្រោមប្រតិបត្តិការលាក់កំបាំង បញ្ជាទាំងមូលត្រូវបានបញ្ជូនក្នុងប្រតិបត្តិការតែមួយ។
- គោលដៅ SQL ត្រូវបានបង្កើតជារូបវត្ថុក្នុងវិក្កយតាមរយៈ `DECLARE ... CURSOR FOR`។ `FETCH`/`MOVE` គាំទ្រ `NEXT`、`PRIOR`、`FIRST`、`LAST`、`ALL`、`FORWARD` និង `BACKWARD`។ `CLOSE` បិទគោលដៅមួយ ឬគោលដៅទាំងអស់។ គោលដៅដែលមិនត្រូវបានកាន់កាប់នឹងត្រូវបិទនៅពេល commit ឬ rollback។ `WITH HOLD` ប្រគល់ត្រឡប់ `0A000`។
- ស្លាកពេលវេលានៃ statement (ដូចជា `now()` និង `current_timestamp`) រក្សាភាពស្របគ្នាចំពោះគ្រប់តួ និង expression ទាំងអស់នៅក្នុង statement ដូចគ្នា។
- DML ដែលមិនមាន `RETURNING` នៅតែបង្កើត `INSERT 0 N`、`UPDATE N` និង `DELETE N` ដោយផ្អែកលើចំនួនតួដែលត្រូវបានប៉ះពាល់ជាក់ស្តែង។
- `ON CONFLICT DO UPDATE` ត្រឹមតែជំនួសតួក្នុង `SET` clause ដោយតម្លៃរបស់តួដែលប៉ះទង្គិចប៉ុណ្ណោះ។ ទាំង `EXCLUDED` និងតួរបស់តារាងគោលដៅអាចចូលរួមក្នុងការគណនា expression។ នៅពេលបើក `anydb.on_conflict_defer_autoid` វានឹងពិនិត្យប៉ះទង្គិចនៃ primary key និង unique index ជាមុន រួចទើបបំណែងចែក AutoID។ បើការសរសេរបរាជ័យ ការបំណែងចែក AutoID ថ្មីៗនឹងត្រូវ rollback។ ការប៉ះគោលដៅប៉ះទង្គិចដូចគ្នាលើកទីពីរក្នុង command ដូចគ្នានឹងប្រគល់ត្រឡប់ `21000`។ `DO UPDATE`、`DO SELECT` និង `MERGE` មានសារកំហុសដើមរបស់ PostgreSQL រៀងៗខ្លួន។

## សមត្ថភាពកម្រិតទីពីរ

`SessionHandle` ដំណើរការសំណើពង្រីកមួយចំនួនមុនពេល planner៖

- `DO $$ ... $$`、`CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`、`DROP [FUNCTION|PROCEDURE] [IF EXISTS]`、`CALL` និង `SELECT func()` ដែលគ្មាន parameter ត្រូវបាន compile និង execute ដោយ `anydb_plpgsql`។ Host បច្ចុប្បន្នត្រឹមតែ execute control flow、assignment、`RAISE` និង expression ប៉ុណ្ណោះ។ SQL ដែលបញ្ចូលនៅក្នុង function body នឹងប្រគល់ត្រឡប់ `0A000`។
- `CREATE TRIGGER`/`DROP TRIGGER` ចុះឈ្មោះ descriptor ជា `anydb_trigger`។ មុន និងក្រោយ `INSERT`/`UPDATE`/`DELETE` trigger កម្រិត statement ប្រភេទ `BEFORE`/`AFTER` នឹងត្រូវ fire ម្តងសម្រាប់ event ម្តង។ ពិធីការសំណើសាមញ្ញ និងពិធីការសំណើពង្រីកចែករំលែកផ្លូវ trigger ដូចគ្នា។ Trigger កម្រិតតួ និង trigger តារាង transition នៅតែត្រូវការការគាំទ្រ row pipeline ពី executor។
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` នឹងបង្កើត directory `anydb_partition`។ `partition_for(table, key)` ប្រគល់ត្រឡប់ physical partition ដែលត្រូវគ្នា។
- `to_tsvector(...) @@ to_tsquery(...)` ត្រូវបាន evaluate ដោយផ្ទាល់ដោយ `anydb_fts`។ Parameter ត្រូវបានបំបែកតាម comma នៅកម្រិតលើសុំ ហើយ comma ដែលនៅក្នុង string មិនត្រូវបានបំបែកទេ។ `LISTEN`/`UNLISTEN`/`NOTIFY` ត្រូវបានចែកចាយតាមរយៈបន្ទះស្តាប់ session របស់ engine។ `take_notification_li()` រុករក និងបញ្ជូន notification។ `NOTIFY` ត្រូវបានបញ្ជូនតែនៅពេល commit ប៉ុណ្ណោះ។ បើ rollback ឬ statement បរាជ័យ item ដែលកំពុងរង់ចាំនឹងត្រូវបោះបង់។ `rls_visible(table, cmd, ...)` ប្រើ `RlsPolicy`/`RlsPlan` ដើម្បីកំណត់ភាពអាចមើលឃើញរបស់តួ។

## តូប៉ូឡូស៊ី និងការបិទ

`new()` ជ្រើសរើស core តាមរយៈ `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`។ នៅពេល `pin_cpu_li` មិនទទេ វានឹងប្រើ `Placement::PinList`។ បើការ pin CPU ត្រូវបានបដិសេធនៅក្នុង container ដែលមានការរឹតត្បិត វានឹងរក្សា core ដែលបានជ្រើសរើស និងកត់ត្រាសារព្រមានច្បាស់លាស់មួយ។

`run_topology()` ប្រើ `hio::run_each` ដើម្បីចាប់ផ្តើម thread pin ចំនួន `N + 1` ជាក់ស្តែង។ នៅក្នុង thread រៀងៗខ្លួន វាហៅ `pin_verify`។ Infra core ប្រមូល `CoreState` ពី work core ទាំងអស់ ប្រគល់ endpoint ទទួលដែលបំបែកចេញពី `ChangeWatcher` ទៅ work core ដែលត្រូវគ្នា បញ្ចប់ការបំបែក slice គិតថ្លៃ និងជំរុញ GC safety point នៅលើ cluster ពិត។ Work core រៀងៗខ្លួនបង្កើត engine របស់ខ្លួន និងដំណើរការ work loop ដែល caller ផ្តល់ឱ្យ។

Infra core កាន់កាប់ដោយឯកឯង CDC pipeline របស់ directory ដែលមានលំដាប់ ការសម្របសម្រួល GC និងការបិទបញ្ចប់គណនី។ Work core មិនចែករំលែក business state ដែលអាចសរសេរបាននោះទេ។ `CdcPipeline` បង្ហាញការផ្លាស់ប្តូរដែលបាន commit ជា `InvalidationKey` entry ដែលបង្រួម។ `ChangeWatcher` ចែកចាយ entry ទៅកាន់ processor ដែលដំណើរការ directory、organization、AutoID និង partition invalidation របស់ work core នីមួយៗ តាមលំដាប់ commit។ នៅពេល ring queue របស់ work core មួយពេញ update នឹងត្រូវបានរួមបញ្ចូលជា notification invalidation ពេញលេញមួយ ហើយបញ្ជូនក្រោយពេលស្តារឡើងវិញ ដោយមិនបាត់បង់យ៉ាងស្ងប់ស្ងាត់ឡើយ។ ការដំណើរការ embedded single-thread ចែករំលែក endpoint `ChangeWatcher` ដូចគ្នាជាមួយ `run_topology`។

Slot ប្រភេទ singleton គឺជា flag ប្រកបដោយភាព atomic នៅកម្រិត process។ បើបង្កើត instance ទីពីរក្នុង process ដូចគ្នា វានឹងប្រគល់ត្រឡប់ `Error::DuplicateInstance`។ ក្រោយពេល instance ទីមួយត្រូវបានដោះលែង flag នេះនឹងត្រូវបានដោះលែងតាម។ `shutdown()` បញ្ឈប់ការទទួល task និងដោះលែង flag នេះ ដោយមិនបន្សល់ទុក handle ណាមួយឡើយ។
