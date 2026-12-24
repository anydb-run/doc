# anydb_fts

សមត្ថភាពកម្រិតទីពីរចំនួនបីរបស់ anydb៖ ស្វែងរកពេញអត្ថបទ សុវត្ថិភាពកម្រិតរយៈ និងការជូនដំណឹងព្រឹត្តិការណ៍ក្រុម។

ប្រព័ន្ធទ្រូទាំងបីឯករាជ្យពីគ្នា ហើយរាល់សុក្ររចនាតាមគោលការណ៍កម្មាធិភាពមួយកណ្តាល៖ សេហៈ កាសរផែនទី និងស្មារគីរក្សាទុកមិនចែករំលែកឆ្លងជួរ ការផ្ទេរសារឆ្លងកណ្តាលតាម `hio_mesh` ប៉ុណ្ណោះ។

## ស្វែងរកពេញអត្ថបទ

`TsVector` រក្សាទុក token ទីតាំង និងទម្ងន់តាមលំដាប់ពាក្យវគ្គ ឯ `TsQuery` គាំទ្រ `&` `|` `!` និង `<->` សម្រាប់ឫស្សីទីតាំង។

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

ការកំណត់ភាសាអង់គ្លេសបោះបង់ stop word ប៉ុន្តែការរាប់ទីតាំងនៅតែដំណើរការដូចឯង ដូច្នេះគម្លាតឫស្សីដែលឆ្លង stop word ត្រូវនឹង PostgreSQL។ ការបំបែកពាក្យធ្វើត្រឹមតែ ASCII lowercase folding ប៉ុណ្ណោះ៖ អក្សរពហុបៃតរក្សាតាមបៃតដើម។

គណនករណ៍ចតុកម្រាមមិនដាក់ posting list មួយទាំងមូលទៅក្នុង key មួយទេ។ រាល់ខ្សែចែករំលែកដាក់ដើម `t{phys}_i{idx}{scope}` ហើយ `ShardedGin::with_prefix` អនុញ្ញាតឱ្យ engine ដែលមិនមែន SQL ប្តូរទៅដាក់ដើម logic `v{org}{db}V{ver}`៖

- `\x00 || token || \x01 || u48 shard`៖ shard បង្រួម មានតម្លៃ `roaring::RoaringBitmap` រាល់ shard មាន document offset ច្រើនបំផុត `2^16`។
- `\x02 || doc_id` ជាជួរតឹងពីឯកសារទៅកន្សោម ។ `\x03 || ប្រភេទ || កន្សោម` ជាកន្សោមទៅលេខឯកសារ ។
- `\x04 || តូកែន || \x01 || doc_id` ជាអ៊ីនក្រេម៉ង់ `+1` / `-1` ពីការសរសេរតាមបន្តផ្ទាល់ ។
- `\x06 || doc_id` ជា `tsvector` ពេញលេញ អានតែនៅពេលផ្ទៀងផ្ទាត់ឃ្លាឬតម្រៀបលំដាប់ត្រឹមត្រូវ ។
- `\x07 || doc_id` ជាជួរស្ថិតិ BM25 ប្រអប់ប្រវែងឯកសារនិងប្រេកង់តូកែននីមួយៗ ការតម្រៀបលំដាប់មិនចាំបាច់អានវ៉ិចតូរពេញលេញម្តងទៀតទេ ។

លេខឯកសារត្រូវបានកំណត់ដោយស៊ើរ `GinDoc` របស់ `anydb_autoid` ការបើកឡើងវិញ ការលុប និងការសង្កត់ មិនធ្វើឱ្យលេខថយក្រោយទេ ។

ការគណនា Boolean បកប្រែសំណួរទៅជាកម្មវិធីស៊ុយភិសជាមុនសិន រួចប្រតិបត្តិដោយវិធីប្រែប្រួល មិនបង្កើត boxed future សម្រាប់រាល់ឈុកទេ ។ `Not` ស្កែនបំណែកពេញតាមបន្តលើជួរឯកសារ មិនបង្កើតជាជួរជាក់លាក់ឯកសារទាំងអស់ជាមុនទេ ចំណែកផ្នែកអវិជ្ជមានរបស់ `And` លុបផ្ទាល់ពីលទ្ធផលមុន ។ ការម្ចាស់ឃ្លានិងការម្ចាស់មានទម្ងន់ ត្រូវការផ្ទៀងផ្ទាត់ត្រឹមត្រូវតាមទីតាំងឬទម្ងន់ ដូច្នេះរក្សាគោលជម្រើសសំណុំពេញ ហើយឱ្យការផ្ទៀងផ្ទាត់តាមជួរបង្រួម ។ ការផ្ទៀងផ្ទាត់តាមជួរអានវ៉ិចតូរនិងកន្សោមជាទំព័រតាម `SCAN_PAGE` សំណួរធំមិនរក្សាវ៉ិចតូរទាំងអស់ក្នុងអត្តបទស្របពេលដំណើរការទេ ។

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

បរិយាកាសផលិតកម្មប្រើ `TiKvGinStore` ភ្ជាប់ `GinStore` ទៅ `SqlTxn` បច្ចុប្បន្ន វិធីសាស្ត្រអានសរសេររាល់មួយពិនិត្យនិងអនុវត្ត `TimeoutBudget` របស់អ្នកហៅជាមុនសិន ថវិកាពេលដែលផុតត្រឡប់ `Error::Timeout` មុនផ្ញើសំណើជាសម្រុះ ។ ការអនុវត្ត `GinStore` ផ្សេងៗទៀតអាចប្រើសម្រាប់ការដាក់ចូលនិងតេស្ត ។

## សុវត្ថិភាពកម្រិតជួរ

`RlsPolicy` ត្រូវនឹងជួរ `pg_policy` មួយ។ `RlsPlanner::compile` បកប្រែ `RlsRequest` មួយទៅជា `using`  `check`  របាំងសុវត្ថិភាព និង key ឃ្លាំងផែនទី។

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

ច្បាប់រួបរួមដូច PostgreSQL៖ គោលនីតិវិធី `PERMISSIVE` ធ្វើ `OR` មុន  គោលនីតិវិធី `RESTRICTIVE` ធ្វើ `AND` បន្ទាប់  រវាងក្រុមទាំងពីរធ្វើ `AND`។ បើគ្មានគោលនីតិវិធី `PERMISSIVE` ដែល applicable នោះបដិសេធក្នាត។ `role_li` ទទេមានន័យថា `PUBLIC`។

`WITH CHECK` គ្របដណ្តប់លើ `INSERT`  `UPDATE`  `INSERT ... ON CONFLICT DO UPDATE`  `MERGE` និង `COPY FROM`។ សេន្តង់ស UPDATE មិនបានសរសេរ `WITH CHECK` នោះត្រឡប់ទៅ `USING`។ ការពិនិត្យបរាជ័យត្រឡប់ `Error::RlsViolation`  SQLSTATE គឺ `42501`។ រាយការណ៍កំហុសបង្ហាញគោលនីតិវិធីដំបូងដែលបានផ្តល់ពាក្យសេសប្បវេណី `WITH CHECK` ពិតប្រាកដ  មិនមែនគោលនីតិវិធីដែលតែចូលរួម `USING` ឬតែប្រើសម្រាប់ `SELECT` ទេ។

របាំង `LEAKPROOF` បំបែកព្យាករណ៍គោលនីតិវិធីជាពីរផ្នែក៖

- `barrier.pushdown` រួមមានតែពាក្យសេសប្បវេណី leakproof  អាច pushdown ទៅ storage ឬ index ដោយសុវត្ថិភាព។
- `barrier.local` រួមមានពាក្យសេសប្បវេណីផ្សេងៗ  ត្រូវវាយតម្លើងនៅលើរបាំង។

លក្ខខណ្ឌដែលមិនមែន leakproof ដែលអ្នកប្រើប្រាស់ផ្តល់មិនដែល execution នៅមុនព្យាករណ៍គោលនីតិវិធីទេ  `1 / (secret - 10)` មើលមិនឃើញជួរដែលគោលនីតិវិធីបានលាក់។ `AND` បំបែកជាមួយមួយ  បើ `OR` មានសាខាមួយដែលមិនមែន leakproof នោះ `OR` ទាំងមូលនៅ local។


Key ឃ្លាំងផែនទី `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` រួមមាន role មានប្រសិទ្ធភាពបន្ទាប់ពីបានដោះស្រាយ security context របស់ view  ដូចគ្នាទៅនឹង scope របស់ Mode A ដែលបានរឹងតឹងក្នុងព្យាករណ៍។ View `SECURITY DEFINER` ត្រឹមត្រូវគោលនីតិវិធីតាម role ម្ចាស់  ហើយផ្តល់ `bypass_rls`/`is_owner` របស់ម្ចាស់តាមរយៈ `SecurityMode::definer` ដោយច្បាស់  ដូច្នេះ caller ដែលមាន `BYPASSRLS` ឬ status ម្ចាស់តារាងក៏មិនអាចលើកសមត្ថភាព function បានទេ។ `SECURITY INVOKER` ប្រើ flag របស់ caller ខ្លួនឯង។

`INSERT ... ON CONFLICT DO UPDATE` និង `MERGE` សេន្តង់សមួយអាចរត់បានជាងមួយ branch។ `RlsPlan::branch_check_li` និង `branch_using_li` រក្សាព្យាករណ៍ដាច់ដោយឡែកសម្រាប់ action foreach ។ `enforce_branch` និង `visible_branch` ពិនិត្យតែ branch ដែលបាន execution ពិតប្រាកដ  រីឯ `enforce` រក្សា `AND` រក្សាទំព័រសម្រាប់ branch ទាំងអស់។

`FilterPlan::barrier` បង្ហាញថាបន្ទាប់ពីផ្សំព្យាករណ៍គោលនីតិវិធីជាមួយលក្ខខណ្ឌអ្នកប្រើ  ត្រូវការរបាំងទៀតឬទេ។ បើគោលនីតិវិធីទាំងអស់ leakproof តែលក្ខខណ្ឌអ្នកប្រើមិន leakproof នោះ flag នេះនៅតែពិត។

## ការជូនដំណឹង Cluster

`NotifyBuffer` រក្សាទុក `NOTIFY` បណ្តោះប្រសារ់នៅក្នុង transaction៖

- Payload អតិបរិមា 8000 bytes  ឈ្មោះ channel អតិបរិមា 63 bytes។
- នៅក្នុង transaction ដូចគ្នា  `(channel, payload)` លុបការឯក។
- `SAVEPOINT` កត់ត្រាជម្រៅ  `RELEASE` ផ្សំការជូនដំណឹងខាងក្នុងទៅ layer ម្តាយ  `ROLLBACK TO` លុបតែខាងក្នុង។
- តែពេលភាគីកម្មហៅបញ្ជា `COMMIT` សោះ `commit_buffer` ទើបសរសេរការជូនដំណឹងភាពរស់ទៅក្នុង `MutationOverlay` នៃប្រតិបត្តិការដដែល។

គន្លងនៃ `SYS_NOTIFY_LOG` គឺ៖

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

ការស្កេន និង GC ទាំងអស់ចាប់ផ្តើមពីបង្អាប់ `(org_id, database_id)` ហើយមិនមើលឃើញរវាងអង្គភាពផ្សេងទេ។ មូសពេលវេលាចែកជាចន្លោះ 60 វិនាទីតាមមីលិទុនទឹកខ្លីរូបវន្ត TSO ចំណែយ GC លុបតែមូសពេញ មិនប៉ះមូសបច្ចុប្បន្នទេ។

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` ទទួល `now_tso` ពេលរច្ចាពេលបង្កើត ហើយចាប់ផ្តើមជាប់ពីសញ្ញាពេលនោះ ដោយមិនលេងប្រវត្តិមុននេះឡើងវិញ។ `poll` ស្កេនឡើងវិញពីកម្រិតទឹកនោះរាល់ដង ហើយកាត់វិការតាមគន្លងរក្សាទុក៖ គន្លងរៀបតាម `start_ts` ប៉ុន្តែប្រតិបត្តិការមើលឃើញតាមលំដាប់ដាក់ បើប្រើលំដាប់គន្លងជាកម្រិតទឹក នោះប្រតិបត្តិការវែងដែលដាក់យឺតនឹងត្រូវរំលងរហូត។ កំណត់កាត់វិការគឺជាមាឌនៃភាពត្រឹមត្រូវនេះ; `advance_since_ts` រុញកម្រិតទឹកទៅដល់ព្រំដាក់ដែលមានសុវត្ថិភាពសម្រាប់ GC ហើយប្រមូលគន្លងទាំងអស់ក្រោមព្រំនោះ ធ្វើឱ្យទំហំកំណត់នៅស្ថិតក្នុងដែនកំណត់ក្រោមការជាប់យូរអង្វែង។

`poll` ដាក់ក្រឡា `'A'` ទៅជួរសំណួរគោលដៅ រួចពេច Worker Core ដែលត្រូវគ្នាតាម `CoreWakeGate` នៃ `WakeMatrix`៖ កន្ត្រកដែលកំពុងដំណើរការមិនបង្កើតការហៅប្រព័ន្ធពិ គឺតែព្រំគេងទេដែលពេចពិត។ `drain_core_frame_li` ប្រគានក្រឡារង់សម្រាប់ផ្ញើទាំងអស់នៃកន្ត្រកមួយទៅ Infra Core ដែលផ្ញើតាម mesh; ទីបំផុត `SessionNotifyQueue` ត្រូវបាន Worker Core ខ្លួនឯកាន់ ហើយហៅ `ready_for_query` ដើម្បីរំដោះ។

ក្រឡានៃសំណួរនីមួយៗត្រូវបានផ្ញើតែនៅព្រំ `ReadyForQuery('I')` ប៉ុណ្ណោះ។ ព្រំ `T` ឬ `E` បន្តរក្សាទុក ដូច្នេះការជូនដំណឹងមិនត្រូវបានចូលកណ្តាល `DataRow` ច្រើនជួរទេ។

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## មក្តុបប្រើ

- បន្ទាសមួយ កំណត់ជាប់សែនណែលមួយ ត្រូវបានកាន់ដោយកន្ត្រកមួយ; អ្នកសរសេរមិនចែករំលែកមាស ការផ្តល់រវាងកន្ត្រកធ្វើតាម `hio_mesh`។
- ទីតាំងឯកសារប្រើ `u16` ឯកសារមួយអាចបង្ហាញទីតាំងតូកែន 16383 ។
- ការកន្សោមបត់តែឃ្លា ASCII ខ្ពស់/ទាប; ក្បាលកន្សោមមិនកំណាត់ឯងទេ ការរៀបចំ `english` តែព្យាមពាក្យផ្តេក។
- អាវិសនៃខ្លាចទីតាំងត្រូវតែជាតូកែន ឬខ្សែភាសា; កន្សោមរដ្ឋនិយមក្រោមដែលចូលរួមក្នុង `<->` មិនអាចផ្តល់ចន្លោះទីតាំងបានទេ។
- `NotifyHub` ជាប់នៅកម្រិតទឹកកម្រិត Hub ហើយពឹងផ្អែកលើកាត់វិការតាមគន្លងដើម្បីធានានៅថាប្រតិបត្តិការដាក់យឺតមិនបាត់; បញ្ជីរក្សាទុកខ្លួនឯងមិនមែនជាជួរលំដាប់ដាក់ទេ។
- `drain_core_frame_li` ជាចំណុចប្តូររវាងកន្ត្រក៖ ក្រឡាចេញពីផែនទី Hub ហើយមកដល់ Worker ដែលកាន់សំណួរនោះតាម mesh។
- GC ធ្វើជាឯកតាមូសពេលវេលាពេញ មូសបច្ចុប្បន្នមិនត្រូវបានប្រមូលមុនពេលទេ។

## តេស្ត

`engine/fts/tests/` បណ្តល៖

- ផ្នែករួមពាក្យខ្ពស់រវាងផ្នែក និងរួមបញ្ចូលធូល។ តេស្តចែកលេខឯកសារចាប់ពីមុនព្រំផ្នែក ផ្ទៀងផ្ទាត់រួមស្វ័យប្រវត្តិ ប្រមូលផ្នែកបន្ថែមដោយដៃ និងភាពដូចគ្នានៃកំណត់រកឃើញមុន និងក្រោយរួមបញ្ចូល;
- ខ្លាច `<->` និងចម្ងាយ `<N>` ក្រុមពិល និងកសាងឡើងវិញ;
- កំប៉ុលរាល់/កម្រិត RLS ការបិទដោយខ្លួន `42501` សម្រាប់ `WITH CHECK` ផ្លាកស្នេកាស ON CONFLICT/`MERGE` របង `LEAKPROOF` តំបន់របៀប A និងគន្លងថាមទ្រព្យរក្សាផែនការ;
- កាត់វិការការជូនដំណឹង ត្រឡប់ `SAVEPOINT` សរសេរបញ្ជីដាក់/ត្រឡប់ ការចែកដាច់អង្គភាពនិងមូលដ្ឋាន ប្រវត្តិរច្ចាមិនលេងឡើងវិញ ប្រតិបត្តិការដាក់យឺត ការប្តូរក្រឡារវាងកន្ត្រក ការពេចកន្ត្រកគេង និងព្រំក្រឡា `ReadyForQuery('I')`។
