<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="I-click upang subukan ang AnyDB Distributed Database" />
    </picture>
  </a>
</p>

# AnyDB

Sa panahon ng AI, ang pangunahing gumagamit ng database ay pumapalit mula sa tao papunta sa mga AI agent.

Isang usapan, isang gawain, isang pag-likha ng app — ang database ay maaaring makapaglikha anumang oras, at paulitilit na lumalaki.

Ang bagong modelo ng walang-hanggang database na ito ay tuwid na tinatapos ang tradisyonal na arkitektura ng database:

- Walang kakayahang tanggapin ang maraming micro-database:

  Ang tradisyonal na database ay nag-aalloc ng proseso, shared memory, at connection pool bawat instance; kahit walang ginagawa, malaking memorya rin ang kinakain.

  Laban sa walang-hanggang micro-database na maaaring gumawa anumang oras at matagal na natutulog, ang hardware at bayarin ay hindi na nakakaadd.

- Mataas ang kumplikasyon ng operasyon:

  Habang lumulubog ang gastos sa development, ang "isang pangungusapan para gumawa ng website" ay naging normal na.

  Ang paghahanda ng kapaligiran at pagse-configure ng mga susi para sa mga AI agent ay naging bagong gastusan sa operasyon.

  Database, object storage, domain, certificate, email, scheduled tasks, atbp.

  Ang maraming serbisyo ay nag-iisahan, mataas ang maintenance cost.

- Limitado ang scalability:

  Ang mga solusyon tulad ng [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) ay nakabatay sa SQLite at object storage; bagama't magaan sa simula, ang hangganan ng capacity ng isang database ay 10 GB lamang, at ang pag-write ay pinapansin ng single-point serial.

  Kapag tumibok ang traffic ng isang mabilis na likhain na app at tumalon ang data, mabilis na bumabanggit sa arkitekturang hangganan ng capacity at throughput.

Bagong panahon, kailangan ng bagong arkitektura.

Ang AnyDB ay dito tumubo, nakabatay sa Rust at itinayo mula zero.

## Arkitekturang Teknikal

AnyDB = Object Storage + Database + Serverless Function Runtime + Scheduled Tasks + Email Server + Awtomatikong Paggamit ng Certificate + Domain Resolution + …

### Katubig ng Object Storage

Ang katubig ng object storage ay pundasyon ng persistence ng buong sistema; peer-to-peer node design ang ginagamit, maaaring mag-establish ng consensus nang walang external service, nag-iimbak ng data gamit ang erasure coding at multi-layer transparent compression, at suportado ang online hot expansion nang walang downtime.

#### Kumportable sa S3 Protocol

- Standard na interface, handa nang gamitin agad:

  Natively compliant sa S3 protocol palabas, suportado ang signed authentication, multipart upload, version control, server-side encryption, access policy, CORS configuration, at auto-expiry cleanup ng lifecycle.

  Ang mga existing na S3 client at tools sa iba't ibang wika ay maaaring kumonekta direkta nang walang pagbabago.

- Integrated na optimization para sa malaki at maliit na objects:

  Ang maliit na objects ay awtomatikong nabubundling bago i-write, upang maiwasang mapagulo ang index ng maraming maliliit na files; ang malaking objects ay gumagamit ng streaming read/write, hindi nagsisimula ng buong file sa memory.

  Ang metadata ng storage bucket at objects ay nirerereuse ang distributed key-value layer, ang aktwal na data blocks ay diretso sa object storage layer.

#### Erasure Coding Storage

- Flexible na configuration ayon sa laki ng cluster:

  Ang erasure coding ay hinahati ang isang data sa `K` na data blocks, pagkatapos ay nagkalkula ng `M` na parity blocks, kabihang `K+M` na shards, nakasimbily sa magkakaibang nodes o hard drives.

  Anuman ang nasira—data block o parity block—hangga't hindi lumalampas sa `M` ang sagka-nasira, ang sinumanang `K` na natitirang shards ay sapat upang ma-recover ang orihinal na data.

  Halimbawa, `2+1` kabihang 3, nasira ang sinumanang 1, ang natitirang 2 ay sapat; `4+2` kabihang 6, kahit nasira ang sinumanang 2 sabay, maramdama pa rin ang buong data.

  Sa single node, default na direct write (`1+0`), walang karagdagang redundancy.

  Sobrang marami ang node sa cluster, mas maraming data blocks ang maaaring tahanan ng parity blocks, mas mababa ang unit na effective storage cost.

  3-node na maliit na cluster: `2+1`, 1.5x space lamang, 50% mas mababa kaysa three-replica; 6+ drives: `4+2`, parehong 1.5x space, tumatanggap ng 2 drive failures; 10+ drives na malaking cluster: `8+2` o `16+4`, 1.25x space lamang, 58%+ mas mababa kaysa three-replica.

- Pag-alis ng mabagal na drive at concurrent na pagbasa:

  Ang sistema ay real-time na nagsusumite ng health status ng bawat hard drive; kapag na-encounter ang mabagal o naibsanag na drive, awtomatikong iniaabag.

  Sa pagbasa, concurrent na paghahatol ng maraming drive; hangga't kumpleto na ang `K` shards, agad na naiuugnay ang buong data, walang paglaa dahil sa isang mabagal na drive.

- Background self-healing at awtomatikong pagbibigay-daan:

  Ang background ay regular na nagsusuri at nag-aayos ng nasira o kulang na data shards.

  Kapag na-detect na busy ang online read/write, awtomatikong bumababa ang speed ng self-healing task, hindi kinakapalan ang business bandwidth.

#### Multi-layer Transparent Compression

- Cold/hot tiered compression:

  Ang pundasyon ay naka-integrate ng pure Rust na `mzstd` (Zstandard) at LZ4.

  Hot data: super fast compression para sa mababang latency; warm/cold data: high ratio `mzstd` na may shared dictionary support; sa karaniwang data tulad ng database records, JSON, logs, at text, karaniwang 50% hanggang 75% pang-ibaba pa rin ang space.

- Awtomatikong pag-iwas sa hindi ma-compress na data:

  Awtomatikong nagsasakto ng compressed formats tulad ng JPEG, PNG, WebP, MP4, GZIP at encrypted high-entropy data; kung hindi ma-compress, direktang isasa-save nang ganoon, walang pagkaupok ng CPU; kapag napakaliliit ang compression benefit, awtomatikong isinasave ang original.

- Kumpleto na pag-baba ng gastos:

  Erasure coding kasama ang transparent compression, kumpara sa tradisyonal na uncompressed three-replica, ang disk usage ng karaniwang text at structured data ay karaniwang bumaba sa quarter hanggang one-eighth ng orihinal.

#### Online Hot Expansion at Graceful Decommission

- Online upgrade ng bagong pool (hal. `2+1` pumapagtaas sa `8+2`):

  Ang `K+M` ng existing na storage pool ay naka-lock sa disk; hindi kailangang muling i-recompute ang data ng lumang drives kapag nag-e-expand.

  Pagkatapos i-scale up ang cluster mula maliit, sapat na ang pag-encode ng mga bagong machine sa mas-space-efficient na ratio (hal. `8+2`) bilang bagong pool; pagkatapos ng pre-check na lahat ng bagong node ay online, ang bilang ng drive ay tumutugma, at walang address conflict, atomikong i-online, walang downtime sa buong proseso.

  Bawat node ay patuloy na nanginginig ng cluster topology sa background; kapag may dagdag o bawas ng node o pagpalit ng address, awtomatikong hot-refresh ang connection, walang kailangang i-restart ang service.

- Weight-based na pag-redirect ng bagong data:

  Bawat pool ay maaaring i-adjust ang write weight. Pagkatapos i-online ang bagong pool, i-increase ang weight; ang bagong data ay awtomatikong papunta sa mas-space-efficient na bagong pool, ang lumang data ay mananatili sa orihinal na pool para sa normal na pagbasa.

- Rate-limited na pag-ebacuation at ligtas na pagretiro ng lumang pool:

  Kung kailangang i-retiro ang lumang `2+1` pool o i-eliminate ang lumang machine, i-set sa 0 ang weight ng lumang pool para sa evacuation mode.

  Ang background ay rate-limited na nag-aayos ng lumang data papunta sa bagong pool, may support ng resume at content verification; pagkatapos ng pagpalit ng index, inaalis ang lumang data; kapag may concurrent writes, awtomatikong nag-aavoid; pagkatapos ng full migration, ligtas nang i-retiro ang lumang pool o i-reclaim ang lumang machine.

#### Consensus Protocol at Consistent Hash Routing

- QuePaxa Witness Consensus:

  Nakabatay sa sariling [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) para sa pagmamaneho ng cluster membership, shard ownership, at primary/replica switch, walang dependency sa independent na metadata cluster.

  Sa normal na kondisyon, isang round-trip na sapat upang ma-confirm ang commit; kapag may network jitter o node failure, awtomatikong convergence, maiiwasan ang split-brain.

- MementoHash Consistent Hash Routing:

  Nakabatay sa [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) na nag-um-uniform mapping ng shards sa bawat node, walang kailangang maitenyo ang mabigat na virtual node ring.

  Kapag may dagdag o bawas ng node, sapat na i-migrate ang affected na bahagi ng data lamang, maiiwasan ang full-network na data migration dahil sa scaling.

#### Local Directory at Linux Raw Disk Direct Write

Para sa development at light deployment, direct read/write sa local directory, handa nang gamitin agad.

Ang Linux production cluster ay maaaring direktang mag-take over ng bare disk, na i-lampas ang file system upang bawasan ang extra overhead.

### Yugto ng Relasyonal na Database

Sa itaas ng object storage layer, isang distributed relational database na native-compatible sa PostgreSQL, na pinagkasagawa ang single-node lightweight at horizontal scaling.

#### Pagka-compatible sa PostgreSQL

- Native protocol at ecosystem compatibility:

  Directong compatibility sa PostgreSQL wire protocol; gamit ang `psql` at mga existing driver ng iba't ibang programming language para sa seamless connection, walang kailangang i-rewrite ang business code.

  Suportado ang complete transactions, query optimization, online schema changes, at logical replication; buhat sa pag-serve bilang standalone primary, maaari ring mag-subscribe sa existing PostgreSQL logical replication stream para sa backup, read-only offloading, o smooth migration.

- Mga built-in plugins na handa agad:

  Nlikha namin gamit ang Rust ang mga sumusunang common PostgreSQL plugins, na direktang nakabitin sa engine—walang kailangang i-install ang external dynamic libraries; i-eecute lamang ang `CREATE EXTENSION` para i-enable:

  - [pgvector](https://github.com/pgvector/pgvector): vector storage at similarity search, para sa agent memory at semantic search.
  - [pg_cron](https://github.com/citusdata/pg_cron): built-in na scheduled tasks ng database, gumagamit ng standard Cron syntax para sa periodic na SQL execution.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): trigram-based na fuzzy text matching at similarity search.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): mga common encryption at decryption functions kabilang ang hash, encryption, at password digest.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): pag-generate ng mga standard-format na globally unique identifiers (UUID).
  - [citext](https://www.postgresql.org/docs/current/citext.html): case-insensitive na string type, karaniwang ginagamit sa email addresses at usernames.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): pag-alis ng diacritical marks sa multilingual characters, para sa unified search.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): pag-compute ng string edit distance at phonetic similarity.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): pag-i-store ng lightweight na key-value sets sa isang column.

  Bukod dito, ang engine ay natively nagsusuporta sa Chinese at multilingual full-text search, at may native C extension compatibility layer din na maaaring i-load ang external PostgreSQL plugins ayon sa pangangailangan.

#### Key-Value Engine na Nakatayo sa Object Storage

- Distributed engine na nakatuon sa object storage (ginagabayan ang [SlateDB](https://github.com/slatedb/slatedb)):

  Ang tradisyonal na database ay direktang naglilipat ng tables at indices sa maraming local files, na limitado ng single-node capacity at bilang ng file handles.

  Ginagabayan ng AnyDB ang approach ng [SlateDB](https://github.com/slatedb/slatedb), na direktang nagtayo ng distributed LSM engine sa itaas ng object storage layer: ang writes ay una sa write-ahead log, pag-flush ng data ay bumubuo ng immutable sorted data files at version manifests, at lahat ay nakalatag sa object storage layer.

  Kumpara sa tradisyonal na three-replica distributed database (tatlumpang kopya, bawat isa ay mag-merge), ang paglalayog sa object storage layer ay natively nagsasalikha ng mga benepisyo ng erasure coding at transparent compression—ang disk usage ay napabawasan nang higit sa kalahati, at naubos ang extra write at compute waste mula sa multi-replica compaction.

  Ang background compaction at garbage collection ay i-eecute lamang isang beses; maaari ring i-offload sa independent process na `anydb-compactd` na naka-deploy sa mura na makina para sa async execution, na hindi nag-aabot sa CPU at disk bandwidth ng online queries.

- Pagkakaisa ng object storage at database engine, na inubos ang remote call overhead:

  Ang karaniwang "database plus cloud object storage" sa market, bawat pag-write ng log o pag-fetch ng cold data ay nagdadala sa HTTPS call sa external S3 service—dumadaan sa DNS resolution, TLS handshake, signature authentication, at gateway forwarding. Bawat request ay karaniwang 10 hanggang 50 ms, ang tail latency ay madalas na 50 hanggang 150 ms pataas, at ang high-frequency writes ay gumagawa ng makabuluhang API call charges.

  Inuubos ng AnyDB ang external S3 gateway chain gamit ang isang na system para sa object storage at database engine:

  Sa single-node o storage-compute co-located nodes, ang database engine ay direktang tumatawag sa object storage layer sa loob ng parehong process—zero network serialization overhead, direktang access sa local NVMe, bawat round-trip ay 0.1 hanggang 0.5 ms.

  Sa multi-node cluster, kahit cross-machine I/O, ang mga node ay gumagamit ng lightweight QUIC binary long-lived connections (intranet: default na unencrypted direct transfer na may CRC32C checksum; public network: optional mutual TLS authentication). Ang LAN round-trip ay karaniwang 0.5 hanggang 2 ms.

  Sa pangkalahatang estimate, kumpara sa external cloud object storage architecture, ang AnyDB sa transaction log sync write at cold query retrieval na dalawang core paths ay may 10x hanggang 50x reduction sa latency (mula tens of ms down sa sub-ms o 1 hanggang 2 ms), at ganap na inubos ang per-request charges ng external object storage.

  Sa 8-core YCSB benchmark na actual measurement, ang end-to-end SQL point query median latency ay humihigit sa 0.13 ms, ang read-write mixed workload median latency ay humihigit sa 0.86 ms—ang overall response ay malapit sa local database level.

#### Dalawang-Tahapan na Hybrid Cache at On-Demand Cold Read

- Memory-plus-local-disk dalawang-tahapan hybrid cache (ginagabayan ang [foyer](https://github.com/foyer-rs/foyer)):

  Upang makuha ang low cost at unlimited capacity ng object storage, pati ang low latency ng local database, ginagabayan ng engine ang [foyer](https://github.com/foyer-rs/foyer) para sa per-core lock-free dalawang-tahapan hybrid cache.

  Ang unang antas: in-memory `S3-FIFO` cache. Ang pangalawang antas: local NVMe region disk cache. Gamit ang frequency filter, ang madalas na na-access na hot data blocks lang ang naiiwan sa disk, upang maiwasan ang occasional na big table scan na magpupuwal sa hot cache.

  Ang concurrent fetch requests ng parehong data block ay awtomatikong pinag-merge at deduplicated, upang maiwasan ang hot miss na mag-trigger ng cache breakdown.

- Fine-grained on-demand cold read:

  Kapag hindi naka-cache ang cold query, walang kailangang i-download ang buong data file.

  Ang point query ay gumagamit ng default na 16 KB data block (configurable: 4 KB hanggang 64 KB) para sa exact range fetch; sa unang pagbasa ng cold file tail, 64 KB ang isang batch na pinag-merge na fetch ng index at filter.

  Ang range scan naman ay awtomatikong pinagsasama ang mga magkakapatag-patag na block para sa isang tuloy-tuloy na pagbasa na hanggang 1 MB, na nagbabalanse sa latency ng cold start at sa sequential throughput.

#### Stateless na komputasyon at garantiya ng persistence

- Stateless ang compute layer, kaya anumang oras maaaring palawakin o bawasan, at kahit mag-crash ay walang abala:

  Ang SQL gateway na may tungkulin sa koneksyon at pag-execute ng query ay ganap na stateless; walang persistent na data ang inuimbak nito nang lokal, kaya maaaring dagdagan o bawasan ang mga node anumang oras ayon sa traffic.

  Ang key-value compute node na humahawak sa pagbasa at pagsulat ng shard ay hindi rin umaasa sa lokal na disk para sa authoritative data: ang memory write buffer at two-level cache ay mga acceleration layer lamang na maaaring itapon anumang oras; sa pamamagitan lamang ng lease-based exclusive right ay kinakalayaan ang serbisyo ng shard.

  Anumang compute node na biglang maputulan ng kuryente, mapatay, o ma-offline, ay hindi nangangailangan ng manual na pagsagip o pagkopya ng lokal na disk.

  Kapag nag-expire na ang lease ng lumang node (15 segundo ang default, ngunit maaaring i-configure ayon sa pangangailangan) o matapos nitong kusang isuko ang operasyon, awtomatikong sasalo ang ibang node sa cluster ang shard: una, mag-atomic increment sila ng epoch number sa object storage layer para magtayo ng harang at tanggihan ang anumang natirang delayed write mula sa lumang node upang maiwasan ang split-brain; pagkatapos, bibasahin nila ang pinakabagong manifest mula sa object storage at i-replay ang mga log na hindi pa na-flush sa disk, para mabilis na maibalik ang serbisyo.

- Garantiya ng persistence (walang nawawala sa na-commit na transaction):

  Lahat ng transaction commit sa relational database—iisang shard man o cross-shard—ay sapilitang dumadaan sa synchronous group commit path: pinagsasama sa batch ang pre-write log ng maraming concurrent na transaction, at hihintain muna ang persistent write sa object storage layer at ang kumpirmasyon bago ibalik sa client ang tagumpay ng commit.

  Sa isang multi-node cluster, dadaan ang log sa multi-machine redundant disk write sa lower layer; hangga't natanggap na ng client ang matagumpay na `COMMIT`, kahit maputulan pa ng kuryente ang compute node sa susunod na millisecond, hindi mawawala ang na-commit na data (zero data loss), habang ang mga hindi pa na-commit na transaction ay awtomatikong iro-rollback pagkatapos ng fault recovery.

  Pinapanatili rin ng underlying key-value engine ang opsyonal na asynchronous batch disk-write mode para sa mga caching scenario na kayang tiisin ang data loss sa napakaliit na window at naghahanap ng pinakamataas na throughput; samantala, mahigpit na tinitiyak ng standard SQL transaction ang synchronous disk write bilang default.

#### Implementasyon ng distributed transaction

- Walang sentral na time service at multi-version snapshot:

  Hindi umaasa ang AnyDB sa isang hiwalay na sentral na time server, kaya naiiwasan ang single point of bottleneck at ang karagdagang round trip para kumuha ng timestamp sa pagitan ng mga node.

  Gumagamit ang bawat node ng hybrid logical clock (HLC) para bumuo ng globally monotonically increasing version timestamp; lahat ng data ay iniimbak bilang multi-version gamit ang key plus timestamp, at direktang binabasa ng read request ang kaukulang snapshot version, kaya hindi naghihigpitan ang read at write.

- Lokal na write buffer at magaan na savepoint:

  Ang mga pagbabago habang isinasagawa ang transaction ay unang ini-cache sa lokal na overlay layer at hindi nakakapag-iba sa underlying storage bago ang commit.

  Ang nested `SAVEPOINT` at partial rollback ay nag-a-undo lamang ng mga key na binago ng sarili nitong sub-transaction; ang overhead ay proporsyonal sa dami ng pagbabago ng sub-transaction, kaya angkop para sa kumplikadong business logic at exception handling.

- Mabilis na zero-coordination path para sa iisang shard:

  Karamihan sa mga single-database o single-shard transaction ay hindi na kailangang magsimula ng kumplikadong two-phase commit.

  Kapag nasa iisang shard ang lahat ng pagbabago sa oras ng commit, direktang sinusuri ng engine sa loob ng shard ang mga write conflict at prerequisite nang sunud-sunod; sa isang synchronous group commit, isinusulat ang log at nagiging atomic na epektibo, nang walang karagdagang transaction state record o cross-node coordination overhead.

- Cross-shard two-phase commit ayon sa pangangailangan:

  Kapag binabago ng isang transaction ang maraming shard nang sabay-sabay, awtomatiko itong mag-a-upgrade sa two-phase commit kung saan ang primary key ang nagsisilbing iisang atomic commit point:

  Unang yugto (prepare): sabay-sabay na isinusulat sa lahat ng kalahok na shard ang persistent intent lock (na nagtatala ng posisyon ng primary key at expiration time) at mga pending record, at sabay-sabay itong isinusulat sa disk; kapag may nakitang conflict ang anumang shard, agad itong ititigil at lilinisan ang intent lock.

  Ikalawang yugto (atomic commit sa primary key): isinusulat sa shard kung nasaan ang primary key ang committed status at commit timestamp, at sabay-sabay itong isinusulat sa disk. Kapag matagumpay na ang hakbang na ito, idineklara nang atomic na epektibo ang buong distributed transaction; kahit mag-crash ang coordinating node sa oras na iyon, awtomatikong titingnan ng mga susunod na request na makakita ng natirang intent lock ang estado ng primary key para ituloy ang commit o linisan ang expired na lock.

  Ikatlong yugto (pagiging epektibo sa mga subordinate shard): sabay-sabay na kino-convert ang intent lock sa ibang kalahok na shard tungo sa pormal na data version at nililinis ang mga lock record.

- Kumpletong isolation level at pessimistic row lock:

  Native nitong sinusuportahan ang mga standard ng PostgreSQL na `READ COMMITTED` (default, kung saan binabasa ng bawat statement ang pinakabagong committed snapshot), `REPEATABLE READ` (transaction-level snapshot isolation), at distributed `SERIALIZABLE` (na nagve-verify ng read set at predicate epoch sa oras ng commit upang maiwasan ang write skew).

  Sinusuportahan din nito ang `SELECT ... FOR UPDATE` at `FOR SHARE` na pessimistic row lock; para sa mga hot-row update na may mataas na contention, direktang pumipila para mag-lock, upang maiwasan ang walang kabuluhang pag-retry sa optimistic model.

#### Walang-hanggang database at walang-hanggang table

Sa native PostgreSQL, sa bawat paggawa ng database o table, kailangang lumikha ng bagong directory at maraming physical file sa file system, at kopyahin ang system catalog; kumakain ito ng ilang MB na disk space at malaking resident memory at file handle, at kapag umabot na sa libu-libo, mapababagal nito ang node.

Sa AnyDB, ang bawat organization, database, at table ay isang magaan na numbered prefix lamang sa loob ng isang pinag-isang ordered key space; lahat ng row data, index, at system catalog ay iniimbak gamit ang isang pinag-isang key-value encoding.

Ang paggawa ng database at table ay hindi lumilikha ng physical file, hindi nag-a-allocate ng hiwalay na proseso o fixed memory pool: ang paglikha ng isang walang laman na organization o database ay nagdadagdag lamang ng humigit-kumulang 1 KB na metadata sa disk; ang paglikha ng isang walang laman na table ay nagdadagdag lamang ng ilang daang byte na table-structure metadata.

Ang runtime metadata at data block ay kino-load ayon sa pangangailangan at awtomatikong inaalis kapag idle. Kahit na may daan-daang libo o milyon na database at table na matagal nang nakahiga pagkatapos nilikha ng mga agent sa cluster, halos zero ang memory overhead kapag walang request, at agad na tumutugon kapag may request; kapag biglang tumaas ang load, awtomatikong mag-a-scale out ang iisang underlying shard mechanism.

#### Pangmatitagalang plano

Sa hinaharap, palalawin ang suporta sa Valkey, MariaDB, at Oracle protocol gamit ang iisang pundasyon.

Hindi ito simpleng pagsasama ng maraming database sa iisang proseso, kundi nagmumula ito sa decoupled na disenyo ng underlying layer:

- Decoupling ng protocol at storage execution:

  Ang object storage, distributed transaction key-value, index, full-text search, at ang generic SQL query plan at executor, ay lahat decoupled sa partikular na database wire protocol.

  Upang i-integrate ang bagong database protocol, sapat na i-implement ang katunggang network protocol at syntax dialect adaptation, at direktang i-reuse ang napatunayang storage at execution core.

- Pinag-isang multi-tenant at key-space isolation:

  Ang network listening, organization isolation, permission validation, at real-time usage metering ay na-abstract mula pa sa simula ayon sa uri ng engine; ang iba't ibang protocol ay nag-iimbak ng data gamit ang hiwalay na key-space prefix at hindi nakakaapekto sa isa't isa.

  Kapag pinagamitan na ng iba't ibang database protocol sa hinaharap, kailangan pa ring i-maintain ang iisang storage cluster at operations system, at hindi na kailangang hiwalay na pag-deploy at pag-backup para sa bawat database.

### Serverless function runtime layer

Isinasama nito ang open-source engine ng Cloudflare na [workerd](https://github.com/cloudflare/workerd) bilang serverless function runtime, na sumusuporta sa direktang pagpapatakbo ng JavaScript at WebAssembly code, para ma-deploy ng mga agent at developer ang business logic nang direkta sa tabi ng data.

- Direktang koneksyon sa database, object storage, at email sa iisang proseso:

  Tumatakbo ang function sa loob ng iisang service system ng AnyDB; sa pamamagitan ng built-in binding, direkta nitong maa-access ang database ng sariling organization (read-only o read-write), object storage bucket, at email-sending capability.

  Hindi na kailangang buuin ng business code ang mga external connection string at maraming third-party API key, at naiiwasan din nito ang karagdagang latency mula sa pagdaan sa external network gateway.

  Nagbibigay din nito ang encrypted key management, standard `fetch` request, at outbound network policy control.

- Atomic na release at transaction-based event trigger:

  Ang code package ay inilalabas at pinalilipat nang atomic gamit ang version manifest; sa oras ng deployment, awtomatikong sinasabay ang kaugnay na scheduled-task configuration.

  May built-in na event-trigger mechanism na nakabase sa database transaction outbox: habang nagsusulat ang business sa database, nagtatala rin ito ng trigger event sa loob ng iisang transaction, na tinitiyak ang mahigpit na kaisa ng data commit at function trigger; kung mabigo ang pag-deliver, awtomatikong susubuking muling ipadala gamit ang exponential backoff.

- Multi-tenant isolation at resource guardrail:

  Gumagamit ng V8 isolation sandbox; kinokontrol ang bilang ng concurrent instance bawat core; nililimitahan ang memorya ng isang instance (default 64 MB) at ang timeout sa isang execution (default 30 segundo) upang maiwasang pabagsakin ng mga abnormal na script ang node.

### Lapis ng mga Scheduled Task

Isang pinagsamang scheduling layer na nakabatay sa distributed key-value foundation; isang engine lang ang sumasaklaw sa mga periodic database task at scheduled wake-up ng mga serverless function, kaya hindi na kailangang mag-deploy ng hiwalay na external scheduling system.

- Compatible sa `pg_cron` at sa cross-service scheduling:

  May native compatibility sa `pg_cron` 1.6 sa loob ng database; gamit lang ang standard SQL para pamahalaan ang mga periodic at one-time scheduled task, at maaaring tingnan ang execution history.

  Ang parehong scheduling engine ay maaari ring direktang mag-trigger ng mga serverless function o event stream ayon sa iskedyul, na angkop sa regular na paglilinis ng data, scheduled na pagbuo ng report, at periodic na wake-up ng mga agent.

- Distributed na proteksyon laban sa duplicate execution at self-healing sa failure:

  Naka-persist ang estado ng scheduling sa mga distributed key-value shard, gamit ang shard epoch fence at task lease (default 30 segundo) para kumuha at mag-execute nito.

  Sa bawat expiration time, isang lehitimong primary node lamang ang kukuha ng bawat task sa isang pagkakataon; kung mag-down ang node na nag-e-execute, awtomatikong kukuhan ng ibang node pagkatapos mag-expire ang lease — hindi ito malalaktawan, hindi rin uulitin.

- Event-driven na wake-up at concurrency control:

  Ang scheduling loop ay eksaktong nag-sleep at nagwa-wake-up ayon sa pinakamaagang expiration time; agad itong tumutugon kapag may bagong task na naisulat o may shard failover, kaya maiiwasan ang CPU consumption mula sa high-frequency empty polling; nililimitahan din nito ang maximum concurrency bawat machine para maiwasang pabagsakin ng mass trigger ang downstream.

### Email, Certificate, at Domain Name Resolution

Para sa senaryong 「isang utos lang ang kailangan para ma-launch ang buong website」, i-enable lang ayon sa kailangan para makumpleto ang karaniwang network at communication infrastructure sa website backend, na nagbabahagi ng iisang storage at multi-tenant permission system:

- Email service: I-enable ayon sa kailangan ang inbound reception at outbound sending, at suportado ang pakikipag-ugnayan sa mga serverless function para sa email processing.
- Awtomatikong certificate application: Sentralisadong binibigyan ng verification, storage, at distribution ang mga domain TLS certificate, na nagpapadali sa multi-domain HTTPS operations.
- Authoritative domain resolution: May built-in na UDP/TCP authoritative DNS resolution service; kasama ang database at object storage, iisang lugar lang ang kailangan para sa complete site hosting.

### Lapis ng Multi-Tenant Governance

Ang pinagsamang multi-tenant mechanism ay sumasaklaw sa lahat ng protocol, na nagpapahintulot sa napakaraming organisasyon na ligtas na magbahagi ng iisang cluster.

- Magaan na isolation:

  Inihihiwalay ang data space at permissions ayon sa organisasyon at database; halos walang resident thread o memory na tinatapang ng mga idle na organisasyon.

- Timeout at quota:

  Sinusuportahan ang apat na antas ng timeout — organisasyon, database, role, at session — na nag-uunify sa resource quota ng PostgreSQL at S3.

- Real-time na metering:

  Patuloy na inuslap ang compute, read/write, at storage usage bawat organisasyon, para madaling i-connect sa billing at cost allocation.

### Paano Pinagsama ang Bawat Lapis

Ang pagkakaroon ng maraming lapis ay hindi nangangahulugang kailangang magpasa-pasa ng data sa maraming microservice. Pinagsasama ng AnyDB ang lahat ng capability sa isang buo gamit ang dalawang mechanism.

- Direct call sa loob ng iisang proseso at transparent na paglipat sa pagitan ng mga node:

  Kapag single-machine deployment, direktang nagtatawag ang bawat lapis sa loob ng iisang proseso, walang network serialization overhead.

  Kapag na-split sa maraming machine, awtomatikong lumilipat ang iisang interface set sa inter-node QUIC network call (default na walang encryption + CRC32C check para sa internal network, habang ginagamit ang mutual TLS encryption at authentication kapag tumatawid sa public network), habang hindi nagbabago ang upper-layer logic.

- On-demand na module trimming at directory-based na role orchestration:

  Sinusuportahan ng server-side ang compilation-time na on-demand module trimming; sa runtime, ilagay lang ang kaukulang `.nt` file sa configuration directory para tukuyin ang role ng machine.

  Ang iisang image ay maaaring mag-launch ng all-in-one single node, o mahati sa pure storage node, consensus witness node, background merge node, o stateless protocol gateway.

## Mga Bentahe ng Arkitektura

### Mataas na Density ng Micro-Database at Napakababang Idle Overhead

- Napakababang base noise bawat core:

  Ang underlying layer ay nakabatay sa in-house na per-core single-thread runtime na [hio](https://atomgit.com/anydb/hio); ang resident memory bawat core ay mas mababa sa 64 KB, at gumagamit ng lock-free scheduling sa loob ng core.

  Sa paghahambing sa 11 na totoong machine sa iba't ibang platform at 103 benchmark scenario, ang average speedup nito ay ×1.4 kumpara sa mga pangunahing Rust async runtime.

- Halos hindi kumukonsumo ng memorya ang napakaraming idle connection:

  Sa Linux, ang 20,000 idle TCP connection ay kumukonsumo lang ng 311.2 KiB na heap memory, o katumbas ng 15 bytes bawat connection (tingnan ang [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Ang mga session na matagal nang idle ay awtomatikong nagde-dry at nag-sleep, at ibinabalik ang idle physical memory sa operating system.

- Walang resident process ang mga idle na micro-database:

  Magaan na inihihiwalay ang mga organisasyon at database sa loob ng iisang key space; hindi naglalaan ng hiwalay na process o fixed memory pool para sa mga idle na database, kaya kayang suportahan ng isang machine ang napakaraming dormant database.

### Malaking Pagbaba sa Storage Cost

- Erasure code na may kasamang transparent compression:

  Ang erasure code ay nakakatipid na ng 50% hanggang 58% o higit sa hard disk space kumpara sa tradisyonal na three-replica setup; kapag dinagdag pa ang layered transparent compression gamit ang `mzstd` at LZ4, ang aktwal na espasyo sa hard disk para sa structured at text data ay maaaring bumaba sa 1/4 hanggang 1/8 ng tradisyonal na uncompressed three-replica setup.

- Hindi na kailangan ng bill mula sa external object storage:

  Direktang naka-imbak ang data sa sariling hard disk, kaya walang request fee at egress traffic fee para sa external cloud object storage.

### Paglampas sa Limitasyon ng Iisang Database at Maayos na Horizontal Scaling

- Napakagaan magsimula, hindi kailangan ng data migration kahit sumabog ang volume:

  Hindi tulad ng mga solusyong limitado sa 10 GB at single-point write ang iisang database, ang underlying layer ng AnyDB ay likas na nakabatay sa distributed sharded storage.

  Ang mga micro-database na madaling ginawa ay awtomatikong nag-e-expand sa iba't ibang shard at node kapag biglang tumaas ang traffic, nang walang downtime para sa paghahati o migration sa pagitan ng iba't ibang engine.

- Paghihiwalay ng background merge at online query:

  Ang heavy-disk na data merge at garbage collection ay maaaring ilipat sa isang hiwalay at low-cost machine, na tinitiyak ang stable query latency kahit sa high concurrency.

### Isang Foundation para sa Buong Stack, na Nagpapababa sa Operations Cost

- Huwag nang mag-assemble ng maraming external service:

  Isang image ang sumasaklaw sa database (kasama ang vector at full-text search), S3 object storage, at mga on-demand na serbisyo tulad ng domain resolution, awtomatikong certificate application, email, scheduled task, at serverless function runtime.

  Hindi na kailangang paulit-ulit na i-configure ang mga key sa pagitan ng dose-dosenang external cloud service; para sa isang organisasyon, maaaring i-unify ang authorization, limitasyon, at one-click na revocation.

- Native na proteksyon at usage-based na metering:

  Ang apat na antas ng timeout control, resource quota, at real-time usage metering ay sumasaklaw sa lahat ng protocol — kaya napipigilan ang mga task na lumalabas sa kontrol, at madali ring i-bill ayon sa aktwal na consumption.

## Tutorial para sa Single-Machine Development

Ang opisyal na image ay naka-publish sa [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), na may suporta para sa Linux AMD64 at ARM64, at binuo gamit ang non-privileged `distroless`.

Kasama sa image ang server-side na `anydbd`, client na `anydb`, at default na single-node configuration; sa pag-launch nito, awtomatikong nai-enable ang object storage, PostgreSQL, S3 gateway, at management at monitoring interface.

### Isang Command Para Mag-Launch

I-pull ang image at i-launch ang isang single-node instance na may persistent volume; palitan ang password ng iyong sariling password:

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Ang mga default na lokal na port na inilalantad ay ang mga sumusunod:

- `127.0.0.1:5432`: Entry point para sa PostgreSQL protocol; ang default na username at database name ay parehong `anydb`.
- `127.0.0.1:9000`: Entry point para sa S3 object storage; default na naka-enable ang SigV4 signature verification.
- `127.0.0.1:9187`: Entry point para sa operations at management; nagbibigay ito ng `/livez` para sa liveness probe, `/healthz` para sa readiness probe, at `/metrics` para sa monitoring metrics.

Kung nais mong direktang i-mount ang data sa isang directory sa host machine, inirerekomenda na ipasa ang `--user` na kapareho ng kasalukuyang user para maiwasan ang kakulangan sa write permission sa non-privileged container (default UID `65532`):

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Suriin ang Health Status ng Node

Kumpirmahin na handa na ang node at tingnan ang output ng mga metric:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Maaari ring direktang patakbuhin ang built-in diagnostic command ng image upang suriin ang PostgreSQL protocol stack:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Kumonekta sa database at i-verify ang persistence

May kasamang client na `anydb` ang image; kahit walang naka-install na `psql` sa host, maaari pa ring direktang gumawa ng table at mag-query:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Kung may naka-install na `psql` o anumang PostgreSQL driver sa local machine, direktang kumonekta gamit ang standard na paraan:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

I-restart ang container at kumpirmahin na na-persist na ang data sa underlying object segment storage:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Subukan ang multi-organization management at S3 gateway

Gumamit ng built-in client para gumawa ng organization at tingnan ang listahan ng mga organization:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Suriin ang S3 gateway port sa parehong node. Ang anonymous access sa root path ay magbabalik ng `403 AccessDenied` ayon sa S3 specification, na nangangahulugang aktibo na ang authentication chain:

```sh
curl -i http://127.0.0.1:9000/
```

Matapos mag-isyu ng access key para sa organization, maaaring ituro ang endpoint ng anumang S3-compatible na SDK o command-line tool sa `http://127.0.0.1:9000` upang magbasa at magsulat ng mga object sa loob ng iisang instance.

### Gamitin ang Compose upang i-orchestrate ang local development environment

Para sa pangmatagalang local development, inirerekomenda ang paggamit ng `compose.yaml` upang pamahalaan ang mga password, data volume, at health check:

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Simulin at hintayin na makapasa ang health check:

```sh
docker compose up -d --wait
docker compose ps
```

Kung kailangan ng one-click orchestration na may password-free na web console（pgAdmin 4, DbGate, atbp.）o native na PostgreSQL reference environment, maaaring direktang gamitin ang hiwalay na [container deployment repository](https://github.com/anydb-run/docker)（mirror sa China: [AtomGit](https://atomgit.com/anydb/docker)）:

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Gabay sa cluster deployment

Sa paglipat mula single-node patungong cluster, hindi nangangailangan ng pagpapalit ng image o pagdaragdag ng external coordination component.

Sapat na maghanda ng isang [NestedText](https://nestedtext.org/) configuration directory para sa bawat host at i-mount ito sa `/etc/anydb` upang maisimulan ang isang three-node high-availability cluster, o higit na hatiin ito sa isang storage-compute separation architecture.

### Pagpaplano ng port at network

Bukod sa mga external port（`5432`, `9000`, `9187`）, ang QUIC communication sa pagitan ng mga node ay gagamitin ang tatlong magkakasunod na UDP port simula sa `peer_listen`（default: `9200` hanggang `9202`）.

Bago mag-deploy, buksan ang grupong ito ng UDP port sa internal firewall ng cluster.

### Unang senaryo: three-node symmetric high-availability cluster

Ipagpalagay na ang tatlong internal host ay `10.0.0.1`（Node 1）, `10.0.0.2`（Node 2）, at `10.0.0.3`（Node 3）. Sama-sama silang bubuo ng isang three-replica witness consensus at `2+1` erasure-coded object pool, na kayang tiisin ang pag-down ng isang node nang walang data loss o service interruption.

Sa Node 1, gumawa ng configuration directory na `./conf` at isulat ang sumusunod na apat na file:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

Sa Node 2 at Node 3, gamitin ang parehong directory, ngunit palitan lamang ang `node_id` at `peer_listen` sa `node.nt`: `2` / `10.0.0.2:9200` at `3` / `10.0.0.3:9200`.

I-mount ng bawat host ang kani-kanilang local configuration at data directory, at simulan ang container gamit ang host network mode:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Matapos naka-start ang lahat ng tatlong node, i-verify ang readiness status ng mga node at ang mga miyembro ng witness consensus:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Sa puntong ito, anumang data na isusulat sa `5432` o `9000` port ng alinmang node ay awtomatikong ipe-persist sa pagitan ng mga node sa pamamagitan ng sharding routing at object layer; maaaring mag-attach ang application side ng isang standard na Layer 4 load balancer sa front end upang magbigay ng iisang unified entry point.

### Ikalawang senaryo: paghihiwalay sa storage at compute ayon sa role

Kapag patuloy na tumaas ang application throughput, maaaring i-deploy nang hiwalay ang stateful storage at stateless compute entry point, at i-scale nang indibidwal ang bawat layer.

- Hiwalay na stateless protocol gateway（halimbawa, Node 4 `10.0.0.4`）:

  Sa `node.nt`, i-disable ang local storage at consensus; panatilihin lamang ang routing list na tumuturo sa backend cluster, at ilagay lamang ang `pg.nt` o `s3.nt` sa configuration directory.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Hiwalay na asynchronous compaction node:

  Sa isang low-cost machine, i-configure ang `compact.nt` at patakbuhin ang `anydbd --roles compact` o ang hiwalay na daemon na `anydb-compactd`.

  Ilipat ang LSM merge at garbage collection palabas ng mga online query node.

- Cross-datacenter na bidirectional TLS hardening:

  Kapag ang mga node ay nag-uusap sa pamamagitan ng public network, dapat i-configure sa `tls` section ng `node.nt` ang kumpletong `peer_ca_cert`, `peer_cert`, at `peer_key` upang i-enable ang bidirectional authentication at encryption sa pagitan ng mga node gamit ang QUIC.

- Linux bare NVMe direct write:

  Maaari ng production storage node ang deklarasyon ng bare block device path sa `nvme_li` ng `obj.nt`.

  Para sa unang initialization ng isang blangkong bare disk, kailangang tahasang i-approve ang device identity gamit ang `--roles obj --init-raw-cluster <32-bit hex cluster identifier> --init-raw-device <major:minor:bytes>` upang maiwasan ang aksidenteng pagsulat sa system disk.

### Mabilis na sanggunian sa mga configuration item

Paliwanag sa mga karaniwang field ng `node.nt`:

- `node_id`: Natatanging node number sa loob ng cluster.
- `worker_core_cnt`: Bilang ng worker core; i-ba-bind ng system ang isang hiwalay na event loop sa bawat worker core, at mag-iiwan din ng karagdagang infrastructure core upang pamahalaan ang background reclamation at change stream.
- `pin_cpu_li`: Opsyonal na listahan ng CPU core na i-ba-bind（hal. `1,2,3,4`）, para sa core isolation sa production environment.
- `keyspace_prefix`: Logical prefix ng key space na pinagsasaluhan ng bawat engine.
- `data_dir`: Local disk path para sa mga object segment at directory metadata.
- `admin_listen`: Listen address para sa health check, monitoring metrics, at management interface.
- `peer_listen`: Listen address para sa internal QUIC channel sa pagitan ng mga node.
- `consensus`: Cluster identifier `cluster_id`, mga miyembro ng consensus `consensus_peer_li`, seed address `seed_li`, listahan ng witness `witness_li`, at paunang bilang ng shard `shard_count`.
- `tls`: Transport security configuration sa pagitan ng client at node, kabilang ang `mode`（`disabled`, `allow`, `require`）, `cert`, `key`, at ang `peer_ca_cert`, `peer_cert`, at `peer_key` para sa bidirectional authentication sa pagitan ng mga node.
- Mga opsyonal na role file: Maaaring magdagdag o magbawas ng `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt`, at `mail.nt` sa parehong directory ayon sa pangangailangan.

## Pag-build mula sa source code

Kung kailangang bawasan ang laki ng binary ayon sa role o makilahok sa kernel development, maaaring i-initialize at i-compile mula sa root directory ng main repository:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Halimbawa ng hiwalay na build na pinagsama-ayon sa role:

```sh
# I-build lamang ang storage foundation（object, key-value, consensus, at compaction）
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# I-build lamang ang PostgreSQL at S3 gateway
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Para sa pag-verify ng single-repo workspace, pagpapatakbo ng mga test ayon sa module, at mga gabay sa offline build, tingnan ang [Pag-build at Pagtatasa ng Single-Repo](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Mga Kaugnay na Repositoryo at Karagdagang Babasahin

- [Opisyal na Docker Hub Image](https://hub.docker.com/r/anydb/anydb): Prebuilt image para sa Linux AMD64 at ARM64.
- [Container Orchestration at One-Click Development Environment](https://github.com/anydb-run/docker): Orchestration para sa single-machine at dual-repo development, native PostgreSQL comparison environment, at web console.
- [Compatibility Test Suite](https://atomgit.com/anydb/compat): End-to-end na pag-verify ng compatibility para sa mga totoong driver at open-source na application.
- [Performance Evaluation Workspace](https://atomgit.com/anydb/bench): Mga benchmark test gamit ang YCSB, TPC-H, at mixed workloads para sa object storage.
