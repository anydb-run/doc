# anydb

`anydb` គឺជា crate ម៉ាស៊ីនបញ្ចូលក្នុងរបស់ anydb៖ វាផ្គុំនៅក្នុងដំណើរការមួយនូវ «ស្នូល Infra/CDC/GC មួយ + ស្នូលការងារ SQL N ស្នូល» ហើយហៅប្រើផ្ទាល់ catalog មេកានិចប្រតិបត្តិ និង TiKV client ដោយលោតការកូដ/ដេកូដ PostgreSQL Wire។

វាដោះស្រាយបញ្ហាពីរប្រភេទ៖

- កម្មវិធីឬការធ្វើតេស្តត្រូវការដំណើរការម៉ាស៊ីន SQL ពហុអ្នកជួលពិតប្រាកដនៅក្នុងដំណើរការតែមួយ ដោយមិនបន្ថែមចំណាយបណ្ដាញនិងពិធីការ៖
- ដំណើរការបម្រើ `anydbd` ត្រូវការមូលដ្ឋាន runtime ដែលអាចយកមកប្រើឡើងវិញ៖ ការជ្រើសរើសស្នូល ការភ្ជាប់ ការផ្សព្វផ្សាយការខូចខាតឆ្លងស្នូល ការបូកសរុបការគិតថ្លៃ និងការបិទដោយរលូន សុទ្ធតែប្រមូលផ្ដុំនៅទីនេះ។

## ការចាប់ផ្ដើមលឿន

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // បន្ថែមស្នូល Infra មួយទៀត សរុប 3 ស្នូល
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` មានតែ slot តែមួយសម្រាប់ instance នៅលើ thread បច្ចុប្បន្ន។ ការបង្កើតឡើងវិញនឹងប្រគល់ `Error::DuplicateInstance` ហើយអាចបង្កើតឡើងវិញបានក្រោយពេល instance ដំបូងត្រូវបានបំផ្លាញ។

## ប្រភេទស្នូល

- `AnyDbInstance`៖ មានស្នូល Infra និងស្នូលការងារចំនួន `worker_core_cnt` ស្នូល៖ ទទួលខុសត្រូវលើការជ្រើសរើសស្នូល ការផ្សព្វផ្សាយការខូចខាត CDC តាមលំដាប់ ការគិតថ្លៃ និងឈុតបញ្ជា។
- `SessionHandle`៖ handle SQL បញ្ចូលក្នុងដែល `!Send` ហើយភ្ជាប់នឹង reactor បច្ចុប្បន្ន។ បញ្ជាត្រូវបានប្រតិបត្តិតាម `anydb_parser -> anydb_plan -> anydb_exec` តារាងនិម្មិតត្រូវបានបង្កើតដោយ `anydb_sysview` ហើយ `EXPLAIN` ត្រូវបានរ៉េនឌឺដោយ `anydb_gen`៖ គាំទ្រ JOIN តារាងច្រើន `WHERE` ការបូកសរុប អនុគមន៍ window `ORDER BY` `MERGE` `COPY ... TO` `UPDATE` `DELETE` `ON CONFLICT` ប្រតិបត្តិការជាក់លាក់ និងប៉ារ៉ាម៉ែត្រពិធីការពង្រីក។
- `PgTenantAuth`៖ ការវិភាគចូលប្រើនិងការអនុញ្ញាតតភ្ជាប់ដោយផ្អែកលើ `TenantPlane` ដោយបញ្ជូនតាមលំដាប់ TLS SNI ប៉ារ៉ាម៉ែត្រ `tenant` `user@tenant` និង tenant លំនាំដើម ហើយប្រើ `SYS_CONN_LEASE` ដើម្បីអនុវត្តដែនកំណត់ចំនួនតភ្ជាប់នៅកម្រិត tenant/ឃ្លាំងទិន្នន័យ/តួនាទីទាំងបី។
- `EmbedSqlSession`៖ អនុវត្ត `SqlSessionSpi` ដើម្បីឱ្យ `pg/server` អាចបើកដំណើរការដោយផ្ទាល់លើតភ្ជាប់ PG Wire។
- `EmbedReplBackend`៖ អនុវត្ត `ReplBackend` របស់ `pg/repl`៖ slot និងកម្រិតជំរុញ snapshot ត្រូវបានធ្វើ compare-and-put ដោយអាតូមិកតាមប្រតិបត្តិការ Percolator បែប optimistic ហើយលំហូរការផ្លាស់ប្ដូរមកពី CDC របស់ keyspace តែមួយ។
- `UsageFlushMsg`៖ ផ្នែកគិតថ្លៃរបស់ `Copy` ដែលត្រូវបានផ្ញើពីស្នូលការងារទៅស្នូល Infra តាម `hio::chan`។

## ការគ្របដណ្ដប់លក្ខណៈពិសេស

លក្ខណៈពិសេស `pg` បើកប្រើខ្សែសង្វាក់ប្រតិបត្តិ SQL ពេញលេញ Tier-2 ការស្វែងរកអក្សរពេញ និងសមត្ថភាពបែងចែក ព្រមទាំងទាញយកអាស្រ័យដូចជា `sql/*` `anydb_fts` និង `anydb_partition` ជាដើម៖ `mariadb` `oracle` និង `valkey` បច្ចុប្បន្នត្រឹមតែចុះឈ្មោះ descriptor `EngineModuleSpi` របស់ខ្លួន ដោយមិនបញ្ចូលស្តេក SQL ទេ។

ប្រសិនបើត្រូវការតែម៉ាស៊ីនក្រៅ PostgreSQL អាចប្រើ `--no-default-features --features valkey` (ឬ `mariadb` ឬ `oracle`)៖ ស្រទាប់បញ្ចូលនឹងបង្ហាញតែការកំណត់ descriptor ម៉ូឌុល សូចនាក់ runtime និងផ្នែកគិតថ្លៃប៉ុណ្ណោះ ខណៈដែលប្រភេទ SQL ដូចជា `AnyDbInstance` និង `EmbedSqlSession` មិនត្រូវបានកុំប៊ីលទេ។

## ការកំណត់

`AnyDbConfig` គ្របដណ្ដប់លើ keyspace ការជ្រើសរើសស្នូល work_mem ការកែលម្អ TiKV 9 ការបង្ហាប់ gRPC កាស្ស៍ AutoID TLS ការសរសេរទិន្នន័យគិតថ្លៃ និង placeholder ស្រទាប់ត្រជាក់។ ប្រសិនបើ `pd_endpoint_li` ទទេ វានឹងប្រើក្លាស្ទឺ mock កំណត់ដោយផ្ទៃក្នុងដំណើរការ៖ ប្រសិនបើមិនទទេ វានឹងតភ្ជាប់ទៅ PD វិភាគឬបង្កើត keyspace រកឃើញ store និងបង្កើត TiKV client ពិតប្រាកដ។

`tls_mode_explicit` កត់ត្រាថាតើម៉ូដត្រូវបានបញ្ជាក់ដោយអ្នកប្រើប្រាស់ជាក់លាក់ឬអត់៖ មានតែម៉ូដដែលទាយតាមស្វ័យប្រវត្តិប៉ុណ្ណោះដែលនឹងត្រូវបានកែលម្អទៅជា `allow` នៅពេលមានវិញ្ញាបនបត្រគ្រប់ ខណៈ `disabled` ដែលបញ្ជាក់ជាក់លាក់នឹងត្រូវបានរក្សាដដែល។ `auto_create_keyspace` កំណត់ថាតើ keyspace ត្រូវបានបង្កើតឡើងឬអត់នៅពេលវាខ្វះ។

កំហិតសំខាន់ៗ៖

- `default_tenant_timeout` គ្រាន់តែជាគំរូសម្រាប់រយៈពេលបង្កើតរបស់ `CREATE TENANT` ប៉ុណ្ណោះ ហើយតម្លៃលំនាំដើម `0` មានន័យថាមិនមានដែនកំណត់៖ នៅពេលដំណើរការ គ្មានដែនកំណត់រឹងនៃពេលវេលាផុតកំណត់ក្នុងកម្រិត global ទេ។
- ពេលវេលាផុតកំណត់របស់ session ត្រូវបានកំណត់ដោយយកតម្លៃមិនសូន្យដែលតូចបំផុតក្នុងចំណោមកម្រិត tenant ឃ្លាំងទិន្នន័យ តួនាទី និង session ហើយ `SET ... = 0` ឬតម្លៃធំខ្លាំងមិនអាចលើសដែនកំណត់មិនសូន្យនៅស្រទាប់ខាងលើបានទេ។
- `autoid` មានតម្លៃលំនាំដើម `max_entry = 65536` `ttl_ms = 60000` `min_step = 8` `max_step = 32768` និង `max_step_i32 = 4096`។
- `cold_store` មានតម្លៃលំនាំដើមជា `None`។

## សេម៉ង់ទិកនៃការប្រតិបត្តិបញ្ជា

- `SimpleQuery` មួយអាចមានបញ្ជាច្រើន៖ `execute_simple` ប្រតិបត្តិបញ្ជាម្ដងមួយៗតាមព្រំដែនបញ្ជាដែល parser ផ្ដល់ឱ្យ ប្រគល់លទ្ធផលរបស់បញ្ជាទីមួយៗ ហើយឈប់នៅពេលបញ្ជាដំបូងបរាជ័យ។ ការបរាជ័យក្នុងប្រតិបត្តិការជាក់លាក់នឹង rollback ប្រតិបត្តិការបច្ចុប្បន្ន និងបញ្ចូលទៅក្នុងស្ថានភាព `Failed`។ `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` រក្សាជម្រៅរបស់ savepoint ក្នុងប្រតិបត្តិការបច្ចុប្បន្ន ខណៈដែលការប្រើក្រៅប្រតិបត្តិការនឹងប្រគល់ `25P01`៖ `BEGIN ISOLATION LEVEL ...` បើកប្រតិបត្តិការតាមកម្រិត isolation ដែលស្នើសុំ ហើយការប្រកួតសរសេររបស់ប្រតិបត្តិការ serializable ត្រូវបានបដិសេធនៅពេល commit ដោយការផ្ទៀងផ្ទាត់ predicate ហើយប្រគល់ `40001`។
- Portal ដែលកំពុងផ្អាកនឹងបង្កើតជារូបរាងនៃតារាងទាំងអស់ និងកាស្សវានៅពេល `Execute` លើកដំបូង៖ `Execute` លើកបន្ទាប់នឹងត្រឹមតែកាត់យកតាម offset ដោយមិនប្រតិបត្តិ DML ឡើងវិញទេ។ ការផុតកំណត់ត្រូវបានពិនិត្យមើលមុនពេល binding។
- CTE ប្រភេទកែប្រែទិន្នន័យនឹងប្រតិបត្តិ `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` ជាមុន ហើយបង្កើតតារាងលទ្ធផលជា `VALUES` រួចទើបប្រតិបត្តិបញ្ជាចម្បង៖ វាមិនគាំទ្រ CTE ប្រភេទកែប្រែដែលគ្មាន `RETURNING` ទេ។ ក្រោមប្រតិបត្តិការ implicit បញ្ជាទាំងមូលត្រូវបាន commit ក្នុងប្រតិបត្តិការតែមួយ។
- Cursor SQL ត្រូវបានបង្កើតជារូបវត្ថុដោយ `DECLARE ... CURSOR FOR` នៅក្នុង transaction ហើយ `FETCH`/`MOVE` គាំទ្រ `NEXT`、`PRIOR`、`FIRST`、`LAST`、`ALL`、`FORWARD` និង `BACKWARD` ខណៈដែល `CLOSE` បិទ cursor មួយ ឬទាំងអស់។ នៅពេល commit ឬ rollback cursor ដែលមិនត្រូវបានកាន់កាប់នឹងត្រូវបានបិទ ហើយ `WITH HOLD` បង្ហាញ `0A000`។
- ពេលវេលានៃការបញ្ជាដូចជា `now()`、`current_timestamp` ត្រូវបានរក្សាឱ្យស្របគ្នារវាងគ្រប់តាង និងកន្សោយទាំងអស់ក្នុងការបញ្ជាតែមួយ។
- DML ដែលមិនមែនជា `RETURNING` នៅតែបង្កើត `INSERT 0 N`、`UPDATE N`、`DELETE N` តាមចំនួនតាងដែលរងផលប៉ះពាល់ជាក់ស្តែង។
- `ON CONFLICT DO UPDATE` ចាប់ផ្តើមពីតាងដែលប៉ះទង្គិច ហើយគ្របបាំងតែឈ្មោះកូឡុមក្នុង `SET` ប៉ុណ្ណោះ ខណៈដែល `EXCLUDED` និងឈ្មោះកូឡុមនៃតារាងគោលដៅអាចចូលរួមក្នុងកន្សោយក្នុងពេលតែមួយ។ នៅពេលបើក `anydb.on_conflict_defer_autoid` ប្រព័ន្ធនឹងពិនិត្យរកការប៉ះទង្គិច primary key និង unique index ជាមុន រួចទើបបែងចែក AutoID ហើយប្រសិនបើការសរសេរបរាជ័យ វានឹងដកថយការបែងចែកចុងក្រោយ។ ក្នុង command តែមួយ ការប៉ះគោលដៅប៉ះទង្គិចដដែលជាលើកទីពីរ នឹងបង្ហាញ `21000` ហើយ `DO UPDATE`、`DO SELECT` និង `MERGE` ម្នាក់ៗផ្ទុកសារណែនាំដើមរបស់ PostgreSQL រៀងៗខ្លួន។

## សមត្ថភាព Tier-2

`SessionHandle` ដំណើរការក្រុមការបញ្ជាពង្រីកមួយ មុន planner៖

- `DO $$ ... $$`、`CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`、`DROP [FUNCTION|PROCEDURE] [IF EXISTS]`、`CALL` និង `SELECT func()` ដែលគ្មាន parameter ត្រូវបាន compile និងដំណើរការដោយ `anydb_plpgsql`។ បច្ចុប្បន្ន host គ្រាន់តែដំណើរការ control flow、assignment、`RAISE` និងកន្សោយប៉ុណ្ណោះ ហើយ SQL ដែលបញ្ចូលក្នុង function body នឹងបង្ហាញ `0A000`។
- `CREATE TRIGGER` / `DROP TRIGGER` ចុះឈ្មោះ descriptor របស់ `anydb_trigger` ហើយមុន និងក្រោយ `INSERT`/`UPDATE`/`DELETE` ត្រូវរុញ trigger កម្រិត statement ប្រភេទ `BEFORE`/`AFTER` ម្តងសម្រាប់ event នីមួយៗ។ ការស្វែងរកសាមញ្ញ និង extended query protocol ដើរតាមផ្លូវ trigger តែមួយ ខណៈ trigger កម្រិតតាង និង transition table នៅតែត្រូវការ row pipeline របស់ executor។
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` បង្កើត catalog `anydb_partition` ហើយ `partition_for(table, key)` បង្ហាញ physical partition ដែលត្រូវនឹង key។
- `to_tsvector(...) @@ to_tsquery(...)` ត្រូវបានវាយតម្លៃដោយផ្ទាល់ដោយ `anydb_fts` ដោយបំបែក parameter តាម comma កម្រិតលើ ហើយ comma នៅក្នុង string មិនត្រូវបានបំបែកទេ។ `LISTEN`/`UNLISTEN`/`NOTIFY` ត្រូវបានចែកចាយតាមរយៈតារាងស្តាប់ session នៅក្នុង engine ហើយ `take_notification_li()` ទាញយកការបញ្ជូន។ `NOTIFY` បញ្ជូនតែនៅពេល transaction commit ប៉ុណ្ណោះ ហើយ rollback ឬការបញ្ជាបរាជ័យនឹងបោះបង់ធាតុដែលបានផ្ទុកបណ្តោះអាសន្ន។ `rls_visible(table, cmd, ...)` ប្រើ `RlsPolicy`/`RlsPlan` ដើម្បីកំណត់ភាពមើលឃើញនៃតាង។

## តូប៉ូឡូស៊ី និងការបិទប្រព័ន្ធ

`new()` ជ្រើសរើស core តាមរយៈ `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`។ នៅពេល `pin_cpu_li` មិនទទេ វាប្រើ `Placement::PinList`។ នៅពេល container ដែលមានកំណត់បដិសេធការភ្ជាប់ CPU វារក្សា core ដែលបានជ្រើសរើស ហើយកត់ត្រាការជូនដំណឹងច្បាស់លាស់មួយដង។

`run_topology()` ប្រើ `hio::run_each` ដើម្បីចាប់ផ្តើម thread ភ្ជាប់ជាក់ស្តែងចំនួន `N + 1`៖ thread នីមួយៗហៅ `pin_verify` នៅខាងក្នុង Infra core ប្រមូល `CoreState` ពី worker core នីមួយៗ ប្រគល់ receive endpoint ដែលបំបែកចេញពី `ChangeWatcher` ទៅ worker core ដែលត្រូវគ្នា បង្រួម billing slice ហើយរុញ GC safety point នៅលើ cluster ជាក់ស្តែង។ worker core នីមួយៗបង្កើត engine របស់ខ្លួន និងដំណើរការ work loop ដែល caller ផ្តល់ឱ្យ។

Infra core កាន់កាប់ផ្តាច់មុខលើ pipeline CDC របស់ catalog ដែលមានលំដាប់、ការសម្របសម្រួល GC និងការបង្រួម billing។ worker core មិនចែករំលែក business state ដែលអាចសរសេរបានរវាងគ្នាទេ។ `CdcPipeline` បញ្ចាំងការផ្លាស់ប្តូរដែលបាន commit ទៅជា `InvalidationKey` បែបបង្រួម ហើយ `ChangeWatcher` បញ្ជូនតាមលំដាប់ commit ទៅកាន់ catalog、tenant、AutoID និង partition invalidation handler របស់ worker core នីមួយៗ។ នៅពេល queue រាងវង់របស់ worker core ពេញ វាបញ្ចូលគ្នាទៅជាការ invalidate ពេញលេញមួយដង ហើយបន្តបញ្ជូនវិញបន្ទាប់ពីស្តារឡើងវិញ ដោយមិនបាត់បង់ packet ដោយស្ងាត់ៗឡើយ។ ការដំឡើង single-thread បែប embedded និង `run_topology` ប្រើ endpoint `ChangeWatcher` ឈុតតែមួយ។

slot ប្រភេទ single-instance គឺជាសញ្ញាសម្គាល់ atomic កម្រិត process៖ instance ទីពីរក្នុង process តែមួយនឹងបង្ហាញ `Error::DuplicateInstance` ហើយ slot ត្រូវបានដោះលែងបន្ទាប់ពី instance ដំបូងត្រូវបានបំផ្លាញ។ `shutdown()` បញ្ឈប់ការទទួលការងារ និងដោះលែងសញ្ញាសម្គាល់នេះ ដោយមិនបង្កើត handle សល់ឡើយ។
