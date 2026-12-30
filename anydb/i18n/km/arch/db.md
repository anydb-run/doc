# ស្រទាប់មាតិកាទិន្នន័យទំនាក់ទំនង

លើស្រទាប់ការរក្សាទុកធាតុ បង្កើតមាតិកាទិន្នន័យទំនាក់ទំនងចែករំដោះដែលគាំទ្រ PostgreSQL ដោយដើម រួមទាំងភាពស្រាលលើម៉ាស៊ីនតែមួយ និងសមត្ថភាពពង្រីកទទឹង។

## គាំទ្រ PostgreSQL

- ភាពគាំទ្រប្រតិកម្មដើម និងបរិវេណបច្ចេកវិទ្យា៖

  គាំទ្រប្រតិកម្មខ្សែ PostgreSQL ដោយផ្ទាល់ អាចប្រើ `psql` និងឌ្រាយវឺរដែលមានស្រាប់ក្នុងភាសាផ្សេងៗ ដើម្បីតភ្ជាក់ភ្ជាប់ដោយរលូន ដោយមិនចាំបាច់បង្វ៌មកូដអាជីវកម្មទេ។

  គាំទ្រទីលាច់ពេញលេញ ការបង្រួបង្រួមការស្វែងរក ការប្តូរតារាងពេលប្រតិបត្តិ និងការចម្លងតាមហេតុផល ក្រៅពីដំណើរការជាម្ចាស់ដើមដោយឯករាជ្យ ក៏អាចជាវសារសំបែងចម្លងតាមហេតុផល PostgreSQL ដែលមានស្រាប់ សម្រាប់បម្រុងទុក បំបែកចរន្តអានតែបង្អែង ឬការផ្លាស់ប្តូរដោយរលូន។

- ព្យុះក្នុងរួចរាល់ប្រើភ្លាមៗ៖

  យើងបានសរសេរឡើងវិញដោយប្រើ Rust ទៅលើព្យុះ PostgreSQL ដែលប្រើច្រើនដូចខាងក្រោម ដែលរួមបញ្ចូលផ្ទាល់ក្នុងម៉ាស៊ីន មិនចាំបាច់ដំឡើងវិទ្យុស្ថេររត់ខាងក្រៅទេ គ្រាន់តែដំណើរការ `CREATE EXTENSION` គឺអាចបើកប្រើបាន៖

  - [pgvector](https://github.com/pgvector/pgvector)៖ ការរក្សាទុកវ៉ិកទ័រ និងការស្វែងរកតាមកម្រិតស្រដៀងគ្នា សម្រាប់ការចងចាំរបស់ភាវុកម្ម និងការស្វែងរកតាមអត្ថន័យ។
  - [pg_cron](https://github.com/citusdata/pg_cron)៖ ប្រតិបត្តិការប្រចាំពេលរួមបញ្ចូលក្នុងមាតិកាទិន្នន័យ ដំណើរការ SQL ជាទៀងទេដោយប្រើវេណាត់ក្រុមស្តង់ដារ Cron។
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html)៖ បច្ចេកទេស fuzzy matching និង similarity search ផ្អែកលើ trigram សម្រាប់អត្ថបទ។
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html)៖ អនុគមន៍សុវត្ថិភាពទូទៅ រួមមាន hash, encryption និង cryptographic digest។
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html)៖ បង្កើត UUID ក្នុងទម្រង់ស្តង់ដារចម្អក។
  - [citext](https://www.postgresql.org/docs/current/citext.html)៖ ប្រភេទ string case-insensitive ប្រើជាទូទៅសម្រាប់ email និង username។
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html)៖ ដកសញ្ញា accent ពីតួអក្សរក្នុងភាសាចម្អក ដើម្បីងាយស្រួលស្វែងរកជាស្នូល។
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html)៖ គណនា edit distance និងសេចក្តីស្រដៀងគ្នាតាមសម្លេងរវាង string។
  - [hstore](https://www.postgresql.org/docs/current/hstore.html)៖ ទុកសំណុំ key-value ប្រភេទស្រាល ក្នុងមួយ column។

  បន្ថែមពីនេះ engine គាំទ្រ full-text search ភាសាចិន និងភាសាចម្អក ដោយស្នូល ហើយផ្តល់ native C extension compatibility layer ដើម្បីផ្ទុក PostgreSQL plugin ខាងក្រៅ តាមតម្រូវការ។

## ម៉ាស៊ីន key-value ដែលសាងលើ object storage

- ម៉ាស៊ីន distributed សម្រាប់ object storage (យោង [SlateDB](https://github.com/slatedb/slatedb))៖

  ប្រព័ន្ធគ្រុមទិន្នន័យបែបប្រពៃណី សរសេរតារាង និង index ជាឯកសារក្នុងមូលដ្ឋានច្រើន ដែលរឹតគ្នាដោយសមត្ថភាពឧបករណ៍តែមួយ និងចំនួន file handle។

  AnyDB សិក្សាតាមគោលការណ៍របស់ [SlateDB](https://github.com/slatedb/slatedb) ដោយសាងសង់ distributed LSM engine ដាក់ម្ខាងលើ object storage layer ដោយផ្ទាល់៖ ការសរសេរធ្វើជា write-ahead log ជាដំបូង បន្ទាប់ពី data ត្រូវបាន flush ចុះ disk វាបង្កើតជាឯកសារទិន្នន័យមិនអាចប្តូរ មានលំដាប់ ព្រមទាំង version manifest ដែលទាំងអស់ត្រូវបានរក្សាទុកក្នុង object storage layer។

  ប្រៀបធៀបនឹង distributed database បែបប្រពៃណីប្រើ replica បី (រក្សាទុក data បីចំណុច ហើយ replica ម្ខាងម្គារធ្វើ compaction ដាច់ដោយឡែកគ្នា) ការរក្សាទុកដោយផ្ទាល់លើ object storage layer ទទួលបានអត្ថប្រយោជន៍ erasure coding និង transparent compression ដោយស្វ័យប្រវត្តិ កាត់បន្ថយការប្រើ disk មួយពាក់កណ្តាលឡើង ហើយក៏ដកចំណាយនៃការសរសេរបន្ថែម និងកម្លាំងគណនាពី compaction របស់ replica ច្រើនផងដែរ។

  ការ compaction ឯកសារ data និង garbage collection ក្នុង background គ្រាន់តែត្រូវធ្វើតែម្តង ហើយអាចបំបែកឱ្យ independent process `anydb-compactd` ដាក់ដំណើរការលើម៉ាស៊ីនតម្លៃថ្លៃដោយ async ដោយមិនប្រកាន់ CPU និង disk bandwidth នៃ online query។

- Object storage និង database engine ត្រូវបានផ្សំគ្នា កាត់បន្ថយការប្រើ remote call៖

  ដំណោះស្រាយ "database បូក cloud object storage" ដែលឃើញច្រើននៅលើទីផ្សារ គ្រាប់ log flush ម្តងម្កាល ឬ cold data read-back ត្រូវឆ្លង HTTPS ទៅ S3 service ខាងក្រៅ ឆ្លង domain resolution  encryption handshake  signature authentication និង gateway forwarding ដែលកំណើត request មួយត្រូវការប្រហែល 10 ទៅ 50 ms ចំណែក long-tail កម្រង់ទៅ 50 ទៅ 150 ms ឬច្រើនជាងនេះ ហើយការសរសេរខ្ពស់ប្រេមិត្រនៅបង្ក fact bill ពី API call បានផងដែរ។

  AnyDB បានរួម object storage ជាមួយ database engine ដាក់ក្នុងប្រព័ន្ធទម្បង កាត់ផ្លូវ S3 gateway ខាងក្រៅទាំងស្រុង៖

  លើ node តែមួយ ឬ node ដែល combine storage និង compute database engine ប្រើ object storage layer ក្នុង process ដូចគ្នា ដោយ zero network serialization overhead ប្រើ local NVMe read/write ដោយផ្ទាល់ round-trip ម្តងមួយ នៅក្នុង range 0.1 ទៅ 0.5 ms។

  ក្នុង multi-node cluster បើទោះជា cross-machine read/write ក៏ nodes ឆ្លើយវា lightweight QUIC binary long-connection direct communication (LAN ដោយ default គ្មាន encryption ដឹកជញ្ជូន direct រួមផ្សំ CRC32C checksum រំលង public network បើ two-way TLS encryption authentication តាមតម្រូវការ) LAN round-trip ជាទូទៅនៅ range 0.5 ទៅ 2 ms។

  តាមការប៉ាន់ស្មានទូទៅ ប្រៀបធៀបនឹង architecture ប្រើ cloud object storage ខាងក្រៅ AnyDB ក្នុង core path ទាំងពីរនៃ transaction log sync flush និង cold query read-back latency អាចកាត់បន្ថយបាន 10 ទៅ 50 ដង (ពី tens of ms ចុះទៅ sub-ms ឬ 1 ទៅ 2 ms) ក្រៅពីកាត់ចំណាយ request-based របស់ external object storage ទាំងស្រុង។

  នៅក្នុង YCSB benchmark ជាក់ស្តែងលើ 8 កណ្តុរ end-to-end SQL point query median latency ប្រហែល 0.13 ms រំលង read-write mixed workload median latency ប្រហែល 0.86 ms ការឆ្លើយតបសរុបប្រហាក់ប្រហែលកម្រិត local database។

## រក្សាទុក cache កម្រិតពីរ និង cold read on-demand

- Memory បូក local disk រក្សាទុក cache កម្រិតពីរ (សិក្សាពី [foyer](https://github.com/foyer-rs/foyer))៖

  ដើម្បីទទួលបាន ទាំង cost ទាប និង capacity មិនមានដែនកំណត់ របស់ object storage និង latency ទាប ដូច local database engine សិក្សាតាម [foyer](https://github.com/foyer-rs/foyer) បាន implement lock-free រក្សាទុក cache កម្រិតពីរ per-core។

  កម្រិតទី ១ ប្រើ `S3-FIFO` cache នៅក្នុង memory កម្រិតទី ២ ប្រើ local NVMe zone disk cache ហើយតាមរយៈ frequency filter អនុញ្ញាតឱ្យ hot data block ដែលត្រូវបាន access ឡើងវិញ ចូល disk តែមួយក្នុងការជៀសវាង large table scan សporadic ដែលធ្វើឱ្យ hot cache ទាប។

  Concurrent read-back requests របស់ data block ដូចគ្នា ក៏ត្រូវបាន merge និង deduplicate ដោយស្វ័យប្រវត្តិ ជៀសវាង cache breakdown ដោយ hot miss។

- អាន cold fine-grained on-demand៖

  ពេល cold query miss cache មិនចាំបាច់ download ទាំងឯកសារ data។

  Point query ប្រើ data block 16 KB ដោយ default (adjustable 4 KB ទៅ 64 KB) ដើម្បី precise range fetch ពេលទាញ cold file ចុងដំបូង ប្រើ 64 KB ម្តងមួយ merge fetch index និង filter។

  Range scan ប្រើ adjacent block ដោយ auto merge ជា sequential read រហូតដល់ 1 MB គិតទាំង cold start latency និង sequential throughput។

## Stateless compute និង persistence guarantee

- ជាន់គណនាគ្មានស្ថានភាព អាច scale បានគ្រប់ពេល ទោះបី node ដួលរត់ក៏មិនបង្កបន្ទុក៖

  ឧបករណ៍ច្រក SQL ដែលទទួលខុសត្រូវក្នុងការតភ្ជាប់ និងអនុវត្ត query គ្មានស្ថានភាពទាំងស្រុង មិនរក្សាទុក persistent data ណាតាំងនៅក្នុងកន្លែង អាចបន្ថែម-បន្ថយ node តាមចរន្តទិន្នន័យបានគ្រប់ពេល។

  node គណនា key-value ដែលផ្ទុកការអាន-សរសេរ shard ក៏មិនទាមទារឱ្យរក្សាទុកទិន្នន័យសំណុំនៅថាមរដ្ឋក្នុងកន្លែងដែរ៖ ខ្សែកាត់សរសេរក្នុង memory ក៏ដូចជា cache ពីរជាន់ សុទ្ធតែជាស្រទាប់ speed-up ដែលអាចបោះបង់បានគ្រប់ពេល node មើលគ្រាន់តែសេវាកម្ម shard តាមសិទ្ធិឯកជនដែលមាន lease។

  node គណនាណាមួយក្នុងករណីអគ្គិសនីផ្ដាច់ដោយមិនមានការរៀបចំ ត្រូវបាន kill ឬដក offline ដោយផ្ទាល់ សុទ្ធតែមិនត្រូវការការជួយសង្គ្រោះដោយដៃ ឬ copy ថាមរដ្ឋក្នុងកន្លែងទេ។

  បន្ទាប់ពី lease របស់ node ចាស់ផុត (ទិន្ទន្សា 15 វិទ្យុស អាចកំណត់តាមតម្រូវការ) ឬបិទដោយចេតនាបង្ហាញ បន្ទាប់ពីការប្ដូរទី node ផ្សេងៗនៅក្នុង cluster ទទួលខុសត្រូវ shard ដោយស្វ័យប្រវត្តិ៖ ដំបូង បង្កើន epoch តាមអាតូមនៅជាន់ object storage ដើម្បីបង្កើត fence បដិសេធការសរសេរពន្យឺដែល node ចាស់អាចនៅសល់ ដើម្បីការពារ brain split; បន្ទាប់មក អាន manifest ថ្មីបំផុតពី object storage និង replay log ដែលមិនទាន់សរសេរទៅថាមរដ្ឋ ក៏អាចស្តារសេវាកម្មបានរហ័ស។

- ការធានាកំណត់ឈឺ (transaction ដែលបាន commit មិនបាត់ទិន្នន័យសោះ)៖

  ការ commit transaction ទាំងអស់នៃធនាគារទិន្នន័យសន្តិភាព—ទោះជា single-shard ឬ cross-shard—ត្រូវបានបង្ខំឱ្យដើរតាមផ្លូវ group commit សំរេទ៖ WAL របស់ transaction ពហុ concurrent ត្រូវបញ្ចូលជាកំណាត់ ត្រូវរង់ចាំរហូតឱ្យ persistent write ទៅ object storage ហើយបាន confirmation ទើបទើបត្រឡប់ commit ជោគជ័យទៅ client។

  នៅក្នុង cluster ពហុ-node log ឆ្លងកាត់ multi-replica ជាន់ក្រោម ដើម្បីសរសេរទៅថាមរដ្ឋ; រាល់ពេលដែល client ទទួលបាន `COMMIT` ជោគជ័យ ទោះបី node គណនាបាត់អគ្គិសនីនៅ millisecond បន្ទាប់ ទិន្នន័យដែលបាន commit ក៏មិនបាត់សោះ (zero data loss) ចំណែកឯ transaction ដែលមិនទាន់ commit នឹង auto-rollback បន្ទាប់ពីការស្តារ។

  ម៉ាស៊ីន key-value ជាន់ក្រោមក៏រក្សាទុក mode សរសេរទៅថាមរដ្ឋជា asynchronous batch ដែលអាចជ្រើសរើស ដើម្បីផ្ដល់ជូនប្រភេទ cache ដែលអាច tolerate រយៈពេលខ្លីបាត់ទិន្នន័យ ប្រកបដោយ throughput ខ្ពស់បំផុត អាចកំណត់តាមតម្រូវការ ខណៈដែល SQL transaction ស្តង់ដារ ទើបជាទំនងធានា strict សរសេរទៅថាមរដ្ឋតាមសំរេទ។

## ការអនុវត្ត transaction ចែកចាយ

- គ្មានម៉ោងកណ្ដាល និង multi-version snapshot៖

  AnyDB មិនទាមទារម៉ោងកណ្ដាលឯករាជ្យ កុំប៉ុន តម្បាងត្របកតែមួយនៅកណ្ដាល និងការធ្វើដំណើររង្វិលបន្ថែមដើម្បីទទួល timestamp កាត់-node។

  រាល់ node ប្រើ HLC ដើម្បីបង្កើត timestamp ដែលកើនឡើងតាមលំដាប់ទូទាំង ទិន្នន័យទាំងអស់រក្សាទុកជា multi-version តាម key បូក timestamp ការស្នើអានទទួល snapshot version ត្រូវការផ្ទាល់ ការអាន-សរសេរមិនខំបាំងគ្នា។

- ខ្សែកាត់សរសេរក្នុងកន្លែង និង checkpoint ស្រាល៖

  ការកែប្រែអំឡុងពេល transaction ដំណើរការ ត្រូវបាន cache ជាមុនក្នុង overlay layer ក្នុងកន្លែង មិនប៉ះពាល់ storage ជាន់ក្រោមមុន commit។

  `SAVEPOINT` វាយ និង partial rollback លុបតែ key ដែល sub-transaction ខ្លួនប៉ះពាល់ តម្លៃសមាមាត្រនឹងកម្រិត sub-transaction ត្រូវបានកែប្រែ កម្រិតស្មុគស្មាញក្នុង business logic និង exception handling។

- ផ្លូវរហ័ស zero coordination សម្រាប់ single-shard៖

  transaction ភាគច្រើននៃ single-database ឬ single-shard មិនចាំបាច់បើក two-phase commit ស្មុគស្មាញ។

  នៅពេល commit ប្រសិនបើការកែប្រែទាំងអស់ស្ថិតក្នុង shard តែមួយ ម៉ាស៊ីនពិនិត្យ write conflict និង precondition ដោយ serial នៅក្នុង shard រួចសរសេរ log តាម group commit សំរេទមួយ ក៏ atomic មានប្រសិទ្ធភាព គ្មាន transaction state បន្ថែម គ្មាន cross-node coordination overhead ទេ។

- Two-phase commit តាមតម្រូវការសម្រាប់ cross-shard៖

  នៅពេល transaction មួយកែប្រែ shard ច្រើនព្រមពេល ដោយស្វ័យប្រវត្តិ upgrade ទៅ two-phase commit ដែលប្រើ primary key ជា single atomic commit point៖

  ជំហានទី ១ (prepare)៖ បញ្ជី intent lock ដែលរក្សាទុកជានិច្ច (កំណត់ទីតាំង primary key និង expiration time) និង pending record ទៅ shard ទាំងអស់ដែលពាក់ព័ន្ធដោយ concurrent រួចសរសេរទៅថាមរដ្ឋតាមសំរេទ; shard ណាមួយរកឃើញ conflict នឹង abort ភ្លាម និងសម្អាត intent lock។

  ជំហានទី ២ (atomic commit នៅ primary key)៖ សរសេរ committed state និង commit timestamp ទៅ shard ដែលមាន primary key រួចសរសេរទៅថាមរដ្ឋតាមសំរេទ។ ជំហាននេះម្ដងបានជោគជ័យ ចំណុច distributed transaction ទាំងមូលត្រូវបាន atomic; ទោះបី coordinator node crash ពេលនោះ ការស្នើដែលឆ្លងតាម intent lock នៅសល់ ក៏នឹង auto-lookup primary key state រួច push commit ឬសម្អាត lock ដែលផុតកាល។

  ជំហានទី ៣ (follower shard មានអានុប្បា)៖ បញ្ជី intent lock នៃ shard ផ្សេងៗដែលពាក់ព័ន្ធដោយ concurrent ទៅជា data version ផ្លូវការ និងសម្អាត lock record។

- Isolation កម្រិតពេញ និង pessimistic row lock៖

  គាំទ្រដើម PostgreSQL ស្តង់ដារ `READ COMMITTED` (ទិន្ទន្សា រាល់ statement អាន snapshot committed ថ្មីបំផុត), `REPEATABLE READ` (transaction-level snapshot ឯករាជ្យ) និង distributed `SERIALIZABLE` (ពិនិត្យ read set និង predicate epoch នៅពេល commit កុំប៉ុន write skew)។

  រួមទាំងគាំទ្រ `SELECT ... FOR UPDATE` និង `FOR SHARE` pessimistic row lock; ការ update បន្ទាប់ hotspot row កម្រិតខ្ពស់ ត្រូវរង់ចាំក្នុង queue ដើម្បី lock កុំប៉ុន optimistic retry ដំណើរការគ្មានផល។

## ធនាគារទិន្នន័យគ្មានដែនកំណត់ និង table គ្មានដែនកំណត់

PostgreSQL ដើម រាល់ពេល build database មួយ ឬ table មួយ ត្រូវបង្កើតថតថ្មី ក៏ដូចជា file រូបវន្តច្រើនក្នុង filesystem រួច copy system catalog កាន់កាប់ disk រាប់ MB និង memory ដែលស្ថិតជានិច្ច និង file handle ច្រើន បើ build ឱ្យមាន 10,000 កាន់តែច្រើន នឹងនាំ node ដួល។

នៅក្នុង AnyDB រាល់ organization  database និង table គ្រាន់ជា prefix អត្តសញ្ញាណស្រាលក្នុង ordered key space រួម ទិន្នន័យ  index និង system catalog ទាំងអស់រក្សាទុកជា key-value encoding រួម។

Build database និង build table មិនបង្កើត file រូបវន្ត មិនសរសេរ process ឯករាជ្យ ឬ memory pool ថេរ៖ បង្កើត organization ទទេ ឬ database ទទេមួយ ថាមរដ្ឋក្នុងកន្លែងកើនតែ metadata ប្រហែល 1 KB; បង្កើត table ទទេមួយ កើនតែ table schema metadata រាប់រយ byte។

Metadata និង data block នៅពេលដំណើរការ load តាមតម្រូវការ បើអត់ ក៏ auto-evict។ ទោះបីក្នុង cluster មាន database និង table រាប់លានដែល agent បានបង្កើតរួចបោះចោលយូរ បើគ្មាន request memory overhead មិនចម្បាងសូន្យ; ពេលមាន request ឆ្លើយស្របច្បាប់; ពេល request កើនឡើងខ្លាំង shard ជាន់ក្រោមកែម្លែង auto scale កម្រិតទី។

## ផែនការវែងឆ្ងាយ

មាសនឹងពង្រីក Valkey, MariaDB និង Oracle protocol គាំទ្រនៅលើមូលដ្ឋានតែមួយ។

នេះមិនមែនជាការយក database ច្រើនស្ទួរក្នុង process តែមួយនោះទេ ប៉ុន្តែជាផលបណ្ដាលពីការរចនាបំបែកជាន់ក្រោម៖

- Protocol បំបែកពី storage អនុវត្ត៖

  Object storage  distributed transaction key-value  index  full-text search និង SQL query planner អនុវត្តក្នុងទូទៅ សុទ្ធតែបំបែកពី database ខ្សែ protocol ជាក់លាក់។

  ដើម្បីតភ្ជាប់ database protocol ថ្មី គ្រាន់តែ implement បណ្ដាញ protocol និង syntax dialect ត្រូវគ្នា រួចប្រើវិញ storage និង execution kernel ដែលបានពិនិត្យរួច។

- ការចែកចាយ multi-tenant និង key space ឯករាជ្យ រួម៖

  Network listen  organization ឯករាជ្យ  permission check និង real-time metering តាំងតែពេលរចនា រៀបចំជា engine ប្រភេទ  abstract  protocol ផ្សេងៗរក្សាទុកទិន្នន័យតាម key space prefix ឯករាជ្យ មិនខំបាត់ប៉ះពាល់គ្នា។

  មាសពេលបើក protocol database ច្រើន គ្រាន់តែគ្រប់គ្រង storage cluster និង ប្រព័ន្ធប្រតិបត្តិការតែមួយ មិនចាំបាច់ deploy និង backup ឯករាជ្យសម្រាប់ database ប្រភេទនីមួយៗ។

## ជំហានបន្ទាប់

- [អនុគមន៍ runtime និង service ពង្រីក](./runtime.md)៖ ស្គាល់ serverless អនុគមន៍ក្នុង process តែមួយ កំណត់ task និង infrastructure ផ្នែកក្រោមវេបសាយ។
- [PostgreSQL បើក និង កម្រិតត្រឹម](../pg/provision.md)៖ បង្កើត organization  ធនាគារទិន្នន័យ  តួ និង បើក extension ក្នុង។
- [តភ្ជាប់ និង ប្រើប្រាស់ប្រចាំថ្ងៃ](../pg/usage.md)៖ ប្រើ `psql` ភាសា driver  vector search  កំណត់ task និង ស្វែងរក bill។
- [Cluster លើអ៊ីនធឺណិត](../deploy/cluster.md)៖ ដាក់ 3-node high availability ឬ storage-compute បំបែក cluster។
