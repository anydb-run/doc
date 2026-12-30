# Lapis ng Relational Database

Sa ibabaw ng object storage layer, binubuo ang isang distributed relational database na natively compatible sa PostgreSQL, na pinagsasama ang lightweight operasyon sa isang machine at kakayahang mag-horizontal scale-out.

## Compatibility sa PostgreSQL

- Native protocol at ecosystem compatibility:

  Direkta ang compatibility sa PostgreSQL wire protocol; maaaring kumonekta nang walang putol gamit ang `psql` at ang mga existing driver ng iba't ibang wika, nang hindi kailangang i-rewrite ang business code.

  Sinusuportahan ang kumpletong transaction, query optimization, online table alteration, at logical replication; bukod sa pagpapatakbo bilang isang independent primary, maaari ring mag-subscribe sa existing PostgreSQL logical replication stream para sa backup, read-only traffic offloading, o smooth migration.

- Built-in plugins na handa nang gumana out of the box:

  Muling isinulat namin sa Rust ang mga sumusunod na karaniwang ginagamit na PostgreSQL plugin at direktang in-embed sa engine, kaya hindi na kailangan mag-install ng external dynamic library; i-execute lang ang `CREATE EXTENSION` para i-enable:

  - [pgvector](https://github.com/pgvector/pgvector): Vector storage at similarity search, para sa agent memory at semantic search.
  - [pg_cron](https://github.com/citusdata/pg_cron): Built-in scheduled task sa database, na gumagamit ng standard Cron syntax para regular na i-execute ang SQL.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Text fuzzy matching at similarity search batay sa trigram.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Mga karaniwang encryption at decryption function tulad ng hashing, encryption, at cryptographic digest.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Bumubuo ng global unique identifier (UUID) sa iba't ibang standard format.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Isang case-insensitive string type, na karaniwang ginagamit para sa email address at username.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Nag-aalis ng mga diacritic mark sa mga character ng iba't ibang wika para mapadali ang unified search.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Kinakalkula ang string edit distance at phonetic similarity.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Nag-iimbak ng lightweight na key-value pair collection sa loob ng isang column.

  Bukod dito, natively sinususuportahan ng engine ang full-text search para sa Chinese at iba pang wika, at nagbibigay din ito ng native C extension compatibility layer para i-load ang mga external na PostgreSQL plugin ayon sa pangangailangan.

## Key-Value Engine na Binuo sa Object Storage

- Distributed engine na nakatuon sa object storage (sumangguni sa [SlateDB](https://github.com/slatedb/slatedb)):

  Ang mga tradisyonal na database ay direktang nagsusulat ng mga table at index bilang mga lokal na file, kaya limitado sila ng capacity ng isang machine at bilang ng file handle.

  Binabatikos ng AnyDB ang approach ng [SlateDB](https://github.com/slatedb/slatedb) at direktang binubuo ang distributed LSM engine sa ibabaw ng object storage layer: ang mga write ay unang napupunta sa write-ahead log, at pagkatapos ma-flush ang data sa disk, bumubuo ito ng mga immutable at sorted na data file kasama ang version manifest, na lahat ay iniimbak sa object storage layer.

  Kumpara sa tradisyonal na three-replica distributed database (kung saan iniimbak ang data sa tatlong replica at ang bawat isa ay mag-isa nang nagco-merge), ang direktang paggamit ng object storage layer ay likas na nakakakuha ng mga bentahe ng erasure coding at transparent compression, na nakakabawas ng higit sa kalahati ng disk space at inaalis din ang additional write at compute overhead mula sa duplicate merging ng maraming replica.

  Ang background data file compaction at garbage collection ay kailangan lang isagawa nang isang beses, at maaari pa itong ihuwag sa isang independent na proseso na `anydb-compactd` na naka-deploy sa murang machine para makumpleto nang asynchronous, nang hindi inaagaw ang CPU at disk bandwidth ng mga online query.

- Pagsasama ng object storage at database engine para alisin ang remote call overhead:

  Sa mga karaniwang solusyon sa merkado na "database plus cloud object storage," ang bawat pag-flush ng log sa disk o pagkuha ng cold data mula sa source ay kailangang dumaan sa HTTPS call sa external na S3 service. Kasama rito ang DNS resolution, encryption handshake, signature authentication, at gateway forwarding; ang isang request ay karaniwang tumatagal ng 10 hanggang 50 millisecond, at ang tail latency ay madalas na umaabot sa 50 hanggang 150 millisecond o higit pa. Ang high-frequency write ay nagdudulot din ng malaking API call charges.

  Pinagsama ng AnyDB ang object storage at database engine sa iisang system, kaya tuluyan nitong inaalis ang external S3 gateway path:

  Sa isang single machine o sa mga node na pinagsasama ang storage at compute, direktang tinatawag ng database engine ang object storage layer sa loob ng parehong proseso, na may zero network serialization overhead at direktang gumagamit ng local na NVMe read/write; ang isang round trip ay nasa 0.1 hanggang 0.5 millisecond.

  Sa isang multi-node cluster, kahit na may cross-machine read/write, ang mga node ay gumagamit ng lightweight na QUIC binary long-lived connection para sa direct communication (sa internal network, default na unencrypted direct transfer na may CRC32C checksum; sa public network, binubuksan ang mutual TLS encryption at authentication kung kinakailangan). Ang LAN round trip ay karaniwang nasa 0.5 hanggang 2 millisecond.

  Ayon sa pangkalahatang estimate, kumpara sa arkitekturang gumagamit ng external na cloud object storage, ang latency sa dalawang core path—synchronous write ng transaction log sa disk at pagkuha ng cold data para sa query—ay karaniwang mababawasan ng 10 hanggang 50 beses (mula sa ilang sampung millisecond patungo sa sub-millisecond o 1 hanggang 2 millisecond), habang ganap ding inaalis ang per-request charges ng external object storage.

  Sa isang 8-core YCSB benchmark test, ang median end-to-end SQL point query latency ay humigit-kumulang 0.13 millisecond, habang ang median latency sa mixed read-write load ay humigit-kumulang 0.86 millisecond; ang pangkalahatang response ay malapit sa antas ng isang local database.

## Two-Level Hybrid Cache at On-Demand Cold Read

- Two-level hybrid cache na may memorya at local disk (sumangguni sa [foyer](https://github.com/foyer-rs/foyer)):

  Upang mapagsama ang mababang gastos at walang-hangganang capacity ng object storage sa mababang latency na katulad ng isang local database, ipinatupad ng engine ang isang per-core, lock-free two-level hybrid cache batay sa [foyer](https://github.com/foyer-rs/foyer).

  Ang unang level ay gumagamit ng `S3-FIFO` cache sa memorya, habang ang pangalawang level ay gumagamit ng local na NVMe zone disk cache. Sa pamamagitan ng frequency filter, tanging ang mga hot data block na paulit-ulit na ina-access ang pinapayagang mag-flush sa disk, upang maiwasan na ma-flush ang buong hot cache dahil sa paminsan-minsang large table scan.

  Ang concurrent back-to-source requests para sa parehong data block ay awtomatikong pinagsasama at inaalis ang duplicate, upang maiwasan ang cache stampede na dulot ng hot data invalidation.

- Fine-grained on-demand cold read:

  Kapag hindi tumama ang cold query sa cache, hindi na kailangang i-download ang buong data file.

  Para sa point query, eksaktong kinukuha ang data gamit ang default na 16 KB data block (maaaring i-adjust mula 4 KB hanggang 64 KB). Kapag unang binabasa ang tail ng isang cold file, isang beses na pinagsasama at hinihila pabalik ang index at filter sa 64 KB chunk.

  Para naman sa range scan, awtomatikong pinagsasama ang mga adjacent block para maging isang contiguous read na hanggang 1 MB, na nagbabalanse sa cold-start latency at sequential throughput.

## Stateless Computation at Persistence Guarantees

- Walang estado ang computation layer—maaaring mag-scale in at out anumang oras, walang alalahanin kahit mag-crash:

  Ang SQL gateway na responsable sa mga koneksyon at pag-execute ng query ay ganap na stateless; hindi niya inaantok ang anumang persistent data sa lokal, kaya maaaring magdagdag o magbawas ng node anumang oras ayon sa traffic.

  Ang mga key-value computation node na humahawak sa shard read at write ay hindi rin umaasa sa lokal na disk para sa authoritative data: ang memory write buffer at two-level cache ay acceleration layer lamang na maaaring itapon anumang oras; ang mga node ay humahawak lamang ng shard sa pamamagitan ng exclusive right service na may lease.

  Kahit biglang maputulan ng kuryente, mapatay, o direktang ma-offline ang anumang computation node, hindi na kailangan ng manual na pagsagip o pagkopya mula sa lokal na disk.

  Kapag nag-expire ang lease ng lumang node (15 segundo bilang default, ngunit maaaring i-configure ayon sa pangangailangan) o kung kusang itinigil nito at naisalin ang responsibilidad, awtomatikong sasalo ang ibang node sa cluster sa shard: una, i-increment nang atomic ang epoch number sa object storage layer para magtayo ng harang at direktang tanggungan ang anumang natirang delayed write mula sa lumang node upang maiwasan ang split-brain; pagkatapos, babasahin nito ang pinakabagong listahan mula sa object storage at i-replay ang mga log na hindi pa na-flush sa disk, at mabilis na maibalik ang serbisyo.

- Garantiya sa persistence (zero loss para sa mga na-commit na transaction):

  Lahat ng transaction commit sa relational database—iisang shard man o cross-shard—ay sapilitang dumadaan sa synchronous group commit path: pinagsasama sa batch ang mga pre-write log ng maraming concurrent na transaction, at kailangang hintayin ang persistent write sa object storage layer at ang kumpirmasyon bago ibalik sa client ang tagumpay ng commit.

  Sa multi-node cluster, dumadaan ang mga log sa multi-machine redundant disk write; hangga't natanggap na ng client ang matagumpay na `COMMIT`, hindi mawawala ang na-commit na data kahit maputulan ang computation node sa susunod na millisecond (zero data loss); awtomatikong ma-roll back naman ang mga hindi pa na-commit na transaction pagkatapos ng fault recovery.

  Nagbabantaas rin ang underlying key-value engine ng opsyonal na asynchronous batch disk-write mode para sa mga cache-type scenario na kayang tiisin ang data loss sa napakaikling window at naghahangad ng pinakamataas na throughput; para naman sa standard na SQL transaction, default na mahigpit na tinitiyak ang synchronous disk write.

## Implementasyon ng distributed transaction

- Walang sentral na time source at multi-version snapshot:

  Hindi umaasa ang AnyDB sa hiwalay na sentral na time service server, kaya naiiwasan ang single-point bottleneck sa sentro at ang karagdagang round trip para kumuha ng timestamp sa pagitan ng mga node.

  Gumagamit ang bawat node ng hybrid logical clock (HLC) para bumuo ng globally monotonic increasing version timestamp; lahat ng data ay iniimbak bilang multi-version gamit ang key + timestamp, at direktang binabasa ng mga read request ang kaukulang snapshot version, kaya hindi naghihilaan sa isa't isa ang read at write.

- Lokal na write buffer at magaan na savepoint:

  Ang mga pagbabago habang isinasagawa ang transaction ay unang ina-cache sa lokal na overlay layer at hindi nakakaapekto sa underlying storage bago ang commit.

  Ang nested `SAVEPOINT` at partial rollback ay nag-a-undo lamang ng mga key na binago ng sarili nitong subtransaction; ang overhead ay proporsyonal sa laki ng pagbabago ng subtransaction, kaya angkop para sa kumplikadong business logic at exception handling.

- Mabilis na path para sa single-shard na walang coordination:

  Karamihan sa mga single-database o single-shard na transaction ay hindi na kailangang magpatuloy ng kumplikadong two-phase commit.

  Kung sa commit, lahat ng pagbabago ay nasa iisang shard, direktang sinusuri ng engine nang sunud-sunod ang mga write conflict at prerequisite sa loob ng shard; sa pamamagitan ng isang synchronous group commit, isinusulat ito sa log at agad nang atomic na epektibo—walang karagdagang transaction state record, walang cross-node coordination overhead.

- Cross-shard two-phase commit ayon sa pangangailangan:

  Kapag binabago ng isang transaction ang maraming shard nang sabay-sabay, awtomatikong mag-a-upgrade ito sa two-phase commit kung saan ang primary key ang nagsisilbing iisang atomic commit point:

  Unang yugto (prepare): sabay-sabay na isinusulat sa lahat ng kalahok na shard ang persistent intent lock (na nagtatala ng posisyon ng primary key at expiration time) at pending record, at sabay-sabay na isinusulat sa disk; kapag may nakitang conflict ang anumang shard, agad itong titigil at lilinisin ang intent lock.

  Ikalawang yugto (atomic commit sa primary key): isinusulat sa shard kung nasaan ang primary key ang committed state at commit timestamp, at sabay-sabay na isinusulat sa disk. Kapag matagumpay na ang hakbang na ito, idinideklara nang atomic na epektibo ang buong distributed transaction; kahit mag-crash ang coordinating node sa oras na iyan, ang mga susunod na request na makakakita ng natirang intent lock ay awtomatikong titingnan ang estado ng primary key para ituloy ang commit o linisin ang expired na lock.

  Ikatlong yugto (pagiging epektibo sa mga subordinate shard): sabay-sabay na ginagawang pormal na data version ang mga intent lock sa ibang kalahok na shard at nililinis ang mga lock record.

- Kumpletong isolation level at pessimistic row lock:

  Natibay na sinusuportahan ang mga standard ng PostgreSQL: `READ COMMITTED` (default, binabasa ng bawat statement ang pinakabagong na-commit na snapshot), `REPEATABLE READ` (transaction-level snapshot isolation), at distributed `SERIALIZABLE` (sinusuri ang read set at predicate epoch sa commit para maiwasan ang write skew).

  Sinusuportahan din ang `SELECT ... FOR UPDATE` at `FOR SHARE` na pessimistic row lock; sa mga hot row na may mataas na competition, direktang pumipila para mag-lock, kaya naiiwasan ang walang kabuluhan na optimistic retry spin.

## Walang-hangganang database at walang-hangganang table

Sa native na PostgreSQL, sa bawat paggawa ng database o table, kailangang gumawa ng bagong directory, maraming physical file, at kopyahin ang system catalog sa file system; kumakain ito ng ilang MB na disk space at malaking resident memory at file handle, at kapag umabot na sa libu-libo, mapabagatan nito ang node.

Sa AnyDB, ang bawat organization, database, at table ay isa lamang magaan na numbered prefix sa isang pinag-isang ordered key space; lahat ng row data, index, at system catalog ay iniimbak gamit ang isang pinag-isang key-value encoding.

Ang paggawa ng database at table ay hindi lumilikha ng physical file, hindi nag-a-allocate ng hiwalay na proseso o fixed memory pool: ang bagong walang laman na organization o database ay nagdadagdag lamang ng humigit-kumulang 1 KB na metadata sa disk; ang bagong walang laman na table ay nagdadagdag lamang ng ilang daang byte na table-structure metadata.

Ang metadata at data block sa runtime ay ina-load ayon sa pangangailangan at awtomatikong ina-evict kapag idle. Kahit may milyun-milyong database at table sa cluster na matagal nang dormant matapos gawin ng mga agent, halos zero ang memory overhead kapag walang request; agad na tumutugon kapag may request, at kapag biglang dumami ang traffic, awtomatikong nagha-horizontal scale ang parehong underlying shard mechanism.

## Pangmatagalang plano

Sa hinaharap, palalawakin ang suporta para sa Valkey, MariaDB, at Oracle protocol gamit ang iisang pundasyon.

Hindi ito simpleng pagsasama ng maraming database sa iisang proseso, kundi nagmumula ito sa decoupled na disenyo ng underlying layer:

- Paghihiwalay ng protocol at storage execution:

  Ang object storage, distributed transaction key-value, index, full-text search, pati na ang pangkalahatang SQL query plan at executor, ay lahat hiwalay sa partikular na database wire protocol.

  Para magpasok ng bagong database protocol, kailangan lang i-implement ang kaukulang network protocol at syntax dialect adapter, at direktang gamitin ang napatunayang storage at execution core.

- Pinag-isang multi-tenancy at key-space isolation:

  Ang network listening, organization isolation, permission validation, at real-time usage metering ay na-abstract mula pa sa simula ayon sa uri ng engine; ang iba't ibang protocol ay nag-iimbak ng data gamit ang hiwalay na key-space prefix at hindi nakakaapekto sa isa't isa.

  Kapag nagamit na sa hinaharap ang maraming database protocol, kailangan pa ring i-maintain ang iisang storage cluster at operations system; hindi na kailangang mag-individual deploy at backup para sa bawat database.

## Susunod na hakbang

- [Function runtime at extension service](./runtime.md): Alamin ang tungkol sa in-process serverless function, scheduled task, at website backend infrastructure.
- [PostgreSQL provisioning at permission](../pg/provision.md): Gumawa ng organization, database, at role, at i-enable ang built-in extension.
- [Koneksyon at pang-araw-araw na paggamit](../pg/usage.md): Gumamit ng `psql`, language driver, vector search, scheduled task, at billing inquiry.
- [Production cluster](../deploy/cluster.md): I-deploy ang three-node high-availability o compute-storage separation cluster.
