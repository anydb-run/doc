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

  Sa harap ng walang-hanggang micro-database na maaaring malikha anumang oras at manatiling inactive nang matagal, kulang na kulang ang hardware at tila imposibleng makasabay.

- Mataas ang kumplikasyon ng operasyon:

  Habang lumulubog ang gastos sa development, ang "isang pangungusapan para gumawa ng website" ay naging normal na.

  Ang paghahanda ng kapaligiran at pagse-configure ng mga susi para sa mga AI agent ay naging bagong gastusan sa operasyon.

  Database, object storage, domain, certificate, email, scheduled tasks, atbp.

  Ang maraming serbisyo ay nag-iisahan, mataas ang maintenance cost.

- Limitado ang scalability:

  Ang mga solusyon tulad ng [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) ay nakabatay sa SQLite at object storage; bagama't magaan sa simula, ang hangganan ng capacity ng isang database ay 10 GB lamang, at ang pag-write ay pinapansin ng single-point serial.

  Kapag tumibok ang traffic ng isang mabilis na likhain na app at tumalon ang data, mabilis na bumabanggit sa arkitekturang hangganan ng capacity at throughput.

Bagong panahon, kailangan ng bagong arkitektura.

Nilikha ang AnyDB para dito: binuo mula sa simula gamit ang Rust, ito ay isang full-stack foundation na partikular na idinisenyo para sa panahon ng artificial intelligence at sumusuporta sa walang-hanggang database.

AnyDB = Object Storage + Database + Serverless Function Runtime + Scheduled Tasks + Email Server + Awtomatikong Paggamit ng Certificate + Domain Resolution + …

## Mga Bentahe ng Arkitektura

### Suporta sa walang-hanggang database at walang-hanggang table

Sa tradisyonal na database, sa bawat paglikha ng isang database o table, kailangang gumawa ng bagong directory at maraming pisikal na file sa file system, gayundin kopyahin ang system directory. Kumakain ito ng ilang MB na disk space, malaking memorya, at maraming file handle; kapag umabot na sa libu-libo, mapapabagsak nito ang node.

Sa AnyDB, ang bawat organisasyon, database, at table ay isang magaan lamang na numbered prefix sa iisang unified key space; hindi ito lumilikha ng pisikal na file, at hindi rin naglalaan ng hiwalay na proseso o nakapirming memory pool.

Ang paglikha ng isang walang laman na organisasyon o database ay nagdaragdag lamang ng humigit-kumulang 1 KB na metadata sa disk; ang paglikha ng isang walang laman na table ay nagdaragdag lamang ng ilang daang byte na metadata.

Ang data at metadata ay kino-load ayon sa pangangailangan at awtomatikong inaalis kapag hindi ginagamit: kahit na may milyun-milyong database at table na nilikha ng mga agent at matagal nang inactive sa cluster, halos zero ang memory overhead kapag walang request, at agad na tumutugon kapag mayroon.

### Isang Foundation para sa Buong Stack, na Nagpapababa sa Operations Cost

Isang solong image ang naglalaman ng lahat ng kakayahang kailangan para sa backend ng isang buong website, at maaaring i-enable ayon sa pangangailangan:

- Distributed relational database (compatible sa PostgreSQL, may built-in vector at full-text search)
- Pagbasa at pagsulat ng key-value sa Valkey, mga Lua script, at read-only replica (i-enable ayon sa pangangailangan)
- Object storage na compatible sa S3
- Serverless function runtime
- Distributed scheduled task
- Mail server
- Awtomatikong pag-apply para sa certificate
- Authoritative domain name resolution

Hindi na kailangang paulit-ulit na i-configure ang mga key sa pagitan ng dose-dosenang external cloud service; para sa isang organisasyon, maaaring i-unify ang authorization, limitasyon, at one-click na revocation.

Ang pagsasama-sama ng serverless function runtime, database engine, at object storage sa iisang proseso ay direktang nag-aalis din ng gastos sa komunikasyon sa pagitan ng mga serbisyo, na nagdudulot ng malaking pagtaas sa performance:

- Tinatanggal ang gastos sa multi-hop network at gateway:

  Sa tradisyonal na cloud architecture, ang pag-query ng database mula sa isang function ay dumadaan sa network, TLS handshake, at connection pool proxy (karaniwang 1 hanggang 5 millisecond sa loob ng parehong data center, at madalas na 10 hanggang 30 millisecond kapag cross-region o dumadaan sa HTTP gateway); ang pagbasa o pagsulat ng function o database sa cloud object storage ay kailangan ding dumaan sa HTTPS, signature-based authentication, at gateway forwarding (10 hanggang 50 millisecond bawat beses, at ang long tail ay madalas na umaabot sa 50 hanggang 150 millisecond).

  Kung ang isang business request ay may kasamang ilang database query at isa o dalawang file read/write, ang round-trip sa network sa pagitan ng mga serbisyo pa lamang ay maaaring umubos ng sampu hanggang daan-daang millisecond.

- Ang direct intra-process connection ay nagpapabilis nang malaki sa end-to-end na komunikasyon:

  Pinagsasama ng AnyDB ang naka-embed na `workerd` function runtime, database engine, at object storage sa iisang proseso, at pinagsasaluhan ang iisang `hio` event loop. Kapag ina-access ng function ang database, object storage, at event trigger sa parehong node, dumadaan ito nang direkta sa intra-process channel—walang HTTP, walang karagdagang encryption handshake, at walang external gateway forwarding.

  Ang isang database query o object read/write sa loob ng parehong node ay bumababa sa antas na 0.1 hanggang 0.5 millisecond (kahit ang cross-node na komunikasyon sa loob ng cluster gamit ang internal QUIC direct link ay 0.5 hanggang 2 millisecond lamang).

  Kung ikukumpara sa tradisyonal na arkitektura na binubuo ng maraming serbisyo, ang latency sa bawat storage at database communication ay maaaring mabawasan nang 10 hanggang 50 beses; para sa mga karaniwang interface at agent task na sunud-sunod na nagsasagawa ng database query, file read/write, at callback trigger sa iisang request, ang end-to-end response time ay karaniwang bumibilis nang 5 hanggang 20 beses, at malaki rin ang pagliit ng long-tail latency sa ilalim ng mataas na concurrency.

### Malaking Pagbaba sa Storage Cost

- Object storage: erasure code kasama ng layered transparent compression

  Kung ikukumpara sa tradisyonal na three-replica setup na nangangailangan ng 3 beses na disk space, ang erasure code ay nangangailangan lamang ng 1.5 beses (sa maliliit na cluster, `2+1` at `4+2`) o kahit 1.25 beses (sa malalaking cluster, `8+2` at `16+4`). Sa redundancy pa lamang, nakakatipid na ito ng 50% hanggang 58% o higit pa sa espasyo.

  Kapag idinagdag pa ang layered transparent compression na `mzstd` at LZ4, na parehong puro Rust ang implementasyon, karaniwang nakakatipid pa ito ng 50% hanggang 75% para sa mga log, JSON, at text-based na object (awtomatikong nilalaktawan ang mga naka-compress nang audio at video, gayundin ang mga larawan, upang hindi masayang ang computing power).

- Relational database: malaking pagbaba ng gastos kumpara sa tradisyonal na three-replica PostgreSQL

  Ang tradisyonal na high-availability PostgreSQL ay karaniwang naka-deploy bilang isang primary at dalawang replica—tatlong replica sa kabuuan—kung saan ang table data, index, at log ay kailangang i-store nang buo sa tatlong kopya.

  Bukod dito, sa default, ang PostgreSQL ay nagti-trigger lamang ng single-value compression (TOAST, gamit ang `pglz` o `lz4`) para sa malalaking field na higit sa 2 KB. Sa mga karaniwang business table, karamihan sa maliliit na row, maiikling text, at index page ay halos hindi nako-compress.

  Isinasagawa ng AnyDB ang layered compression sa buong data block para sa mga table at index (LZ4 para sa hot tier, at ang `mzstd` na may mas mataas na compression ratio para sa warm at cold tier, kasama ang suporta para sa shared dictionary), bago i-store sa disk gamit ang erasure code (1.5 beses o 1.25 beses). Isang beses lang din kailangang magsagawa ng merge ang background process.

  Dahil sa pinagsamang bentahe ng compression at erasure code: kahit na ang business data ay dominado ng malalaking text (kung saan na-trigger na ng PostgreSQL ang TOAST compression), ang kabuuang disk usage ay karaniwang nasa pagitan lamang ng one-third at one-fifth ng tradisyonal na three-replica setup; kung nangingibabaw naman ang karaniwang maliliit na row at maraming index, maaari pa itong bumaba sa one-fifth hanggang one-tenth.

### Paglampas sa Limitasyon ng Iisang Database at Maayos na Horizontal Scaling

- Napakagaan magsimula, hindi kailangan ng data migration kahit sumabog ang volume:

  Ang underlying layer ng AnyDB ay likas na nakabatay sa distributed sharded storage.

  Ang mga micro-database na madaling ginawa ay awtomatikong nag-e-expand sa iba't ibang shard at node kapag biglang tumaas ang traffic, nang walang downtime para sa paghahati o migration sa pagitan ng iba't ibang engine.

- Stateless na compute layer:

  Ang lahat ng persistent data ay nakaimbak sa object storage layer; ang mga compute node ay nagpapanatili lamang ng acceleration cache na maaaring itapon anumang oras.

  Maaaring dagdagan o bawasan ang mga compute node anumang oras ayon sa traffic; kahit na biglang mag-crash, hindi na kailangang iligtas ang local disk. Kapag nag-expire ang lease (15 segundo sa default, ngunit maaaring i-configure), awtomatikong aako ang ibang node, at walang mawawalang committed transaction.

- Sinusuportahan ang hot scaling:

  Ang mga storage node at storage pool ay maaaring palawakin online nang hindi itinitigil ang serbisyo, nang hindi nangangailangan ng downtime para sa data migration o muling pagbuo ng lumang data.

  Halimbawa, kung sa simula ay gumamit ng 3 machine para bumuo ng isang `2+1` storage pool, habang lumalaki ang data, maaaring magdagdag ng mga bagong machine at direktang i-mount ang isang bagong pool gamit ang mas matipid na `8+2` ratio. Sa pagtaas lamang ng weight ng bagong pool, awtomatikong dadaloy ang bagong data dito.

  Kapag kailangang i-offline ang mga lumang machine, ibaba lang ang weight ng lumang pool sa 0. Awtomatikong babagalin ng background process ang paglipat ng lumang data sa bagong pool para bigyang-daan ang online read at write; kapag naubos na ang paglipat, ligtas nang i-retire ang lumang pool.

- Paghihiwalay ng background merge at online query:

  Ang data merge at garbage collection na matindi ang paggamit sa disk ay maaaring ilipat sa hiwalay at murang machine para tumakbo nang asynchronous, upang hindi agawin ang computing power at disk bandwidth ng mga online query at mapanatiling stable ang latency sa ilalim ng mataas na concurrency.

### Sariling-develop na underlying runtime at connection sleep

- Sariling-develop na asynchronous runtime at network library:

  Ang underlying layer ay nakabatay sa sariling-develop na [hio](https://atomgit.com/anydb/hio), na sumasaklaw nang buo sa asynchronous scheduling, file I/O, at mga network stack para sa TCP, UDP, TLS, HTTP, at QUIC. Sa Linux, awtomatiko nitong ine-enable ang `io_uring` at nagiging compatible sa `epoll`.

  Gumagamit ito ng per-core single-thread architecture, kung saan ang bawat worker thread ay nakatali sa isang partikular na CPU core. Bawat core ay may sariling event loop at memory pool, na inaalis ang cross-core lock contention at context switching sa mga hot path.

  Sa paghahambing sa 11 na totoong machine sa iba't ibang platform at 103 benchmark scenario, ang average speedup nito ay ×1.4 kumpara sa mga pangunahing Rust async runtime.

- Halos hindi kumukonsumo ng memorya ang napakaraming idle connection:

  Sa mga pagsusuri sa Linux, 20,000 idle TCP connection ang kumakain lamang ng 311.2 KiB na heap memory—katumbas ng 15 byte bawat connection.

  Kapag naging idle na ang isang connection, inilalabas ng system ang read/write cache at execution context nito, at nag-iiwan lamang ng isang napakaliit na marker para mag-monitor sa port, nang hindi na nag-aaksaya ng memorya.

  Para sa mga connection na matagal nang walang aktibidad, ang session state ay mas pinagsasama-sama at ini-package; ang napalayang physical memory ay regular na inaayos at ibinabalik sa operating system.

  Sa sandaling magpadala ng bagong request ang client, agad na ginigising at ibinabalik ng system ang dating estado nang hindi napapansin ng application.

## Mabilis na pagsisimula

Gamit ang isang Docker command, mag-launch ng isang single-node instance na may persistent volume (palitan ang password ng iyong sariling password):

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

Para sa karagdagang impormasyon tungkol sa local development, health checks, at Compose orchestration, tingnan ang [Development Environment](./deploy/dev.md); para sa production bare-metal binary installation at high-availability cluster, tingnan ang [Online Cluster](./deploy/cluster.md).

Ang `ANYDB_POSTGRESQL_PASSWORD` ay para lamang sa pagtatakda ng default na password ng PostgreSQL; kung kailangan ding i-initialize ang access key para sa S3 object storage, tingnan ang [Pag-initialize at Pamamahala ng Credentials](./deploy/init.md).

## Navigasyon ng Dokumentasyon

- [Pangkalahatang-ideya ng Arkitektura](./arch/overview.md): Pagtukoy ng bawat layer sa full-stack, pamamahala ng multi-tenant, at mekanismo ng integrasyon ng bawat layer sa iisang proseso.
- [Layer ng Object Storage](./arch/storage.md): Kompatibilidad sa S3 protocol, erasure coding, layered compression, hot scaling, consensus routing, at direktang pagsulat sa raw disk.
- [Layer ng Relational Database](./arch/db.md): Kompatibilidad sa PostgreSQL, key-value engine na nakatuon sa object storage, two-level cache, stateless computation, at distributed transactions.
- [Function Runtime at Mga Extension Service](./arch/runtime.md): Embedded na `workerd` function runtime, distributed scheduled tasks, email, mga certificate, at domain name resolution.
- [Development Environment](./deploy/dev.md): Mabilis na single-node startup gamit ang Docker, pag-verify ng persistence, pamamahala ng maraming organisasyon, at Compose orchestration.
- [Production Cluster](./deploy/cluster.md): Linux binary installation package at deployment gamit ang systemd, three-node high availability, at cluster na may hiwalay na storage at compute.
- [Pag-initialize at Pamamahala ng Credentials](./deploy/init.md): Password para sa single-node, pag-initialize ng lahat ng engine (PostgreSQL at S3 key), at pag-recover ng root administrator.
- [Paghahati ng gawain sa control plane at token](./deploy/control.md): paghahati ng gawain sa pagitan ng database at HTTP interface, native na awtorisasyon ng role, at pinag-isang modelo ng token.
- [Pag-activate at mga Permisyon ng PostgreSQL](./pg/provision.md): Pamamahala ng maraming organisasyon at database, role-based authorization, at built-in na mga extension.
- [Pag-activate at awtorisasyon ng Valkey](./valkey/provision.md), kabilang ang [Pagkonekta at pagbasa/pagsulat](./valkey/usage.md), [Pagpapatakbo ng Lua script](./valkey/lua.md), [Read-only replica](./valkey/replica.md), at [Pagtatanong sa paggamit](./valkey/metering.md).
- [Pag-activate at Deployment ng Object Storage](./storage/provision.md): Storage pool, access key, pag-access ng client, at online scaling.
- [Pag-activate at Deployment ng Function Runtime](./fn/provision.md): Pag-publish ng function, pag-trigger ng invocation, at in-process binding.
- [Sanggunian sa Configuration File](./deploy/config.md): Kumpletong paliwanag sa `node.nt` at sa mga opsyonal na `.nt` file para sa bawat role, pati na rin sa mga environment variable.
- [Domain Name Resolution](./dns/provision.md): Authoritative zone at mga record, pati na rin ang dynamic na pagbuo ng mga email record.
- [Awtomatikong Pamamahala ng Certificate](./cert/provision.md): Awtomatikong pag-issue at renewal gamit ang ACME, hot loading, at multi-end push.
- [Serbisyo ng Email](./mail/provision.md): Pag-activate ng email domain, DKIM, routing at forwarding, at mga account para sa pagpapadala.

## Pag-build mula sa source code

Kung kailangang bawasan ang laki ng binary ayon sa role o makilahok sa development ng kernel, maaaring direktang i-clone ang open-source repository na `anydb` para mag-build (i-install muna ang Rust toolchain at ang [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Kunin ang naka-lock na bersyon ng standalone na workerd (kinakailangan para i-resolve ang mga dependency ng application workspace)
./sync.js

# I-build ang server (anydbd) at ang command-line tool (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Kasama na sa default build ang mga kakayahan ng PostgreSQL, S3, object storage, distributed key-value, consensus, scheduled tasks, domain name resolution, at email, kaya hindi na kailangang mag-install ng Bazel. Kung nais i-compile ang serverless function runtime (`workerd`) kasama, i-install muna ang Bazel, tapos i-enable ang feature na `worker_workerd`.

Halimbawa ng hiwalay na build na pinagsama-ayon sa role:

```sh
# I-build lamang ang storage foundation（object, key-value, consensus, at compaction）
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# I-build lamang ang PostgreSQL at S3 gateway
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Kung nais makilahok sa development at patakbuhin ang test suite, i-run ang `./init.sh` para i-install ang mga shared development script, tapos i-run ang `./test.sh`; bago mag-build, maaari ring gamitin ang `./sync.js --dry-run` para i-precheck ang workspace directory. Para sa karagdagang detalye tungkol sa workspace validation, pag-test ayon sa module, at offline build, tingnan ang [Build at Test ng Single-repo](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Mga Kaugnay na Repositoryo at Karagdagang Babasahin

- [Opisyal na Docker Hub Image](https://hub.docker.com/r/anydb/anydb): Prebuilt image para sa Linux AMD64 at ARM64.
- [Container Orchestration at One-Click Development Environment](https://github.com/anydb-run/docker): Orchestration para sa single-machine at dual-repo development, native PostgreSQL comparison environment, at web console.
- [Compatibility Test Suite](https://atomgit.com/anydb/compat): End-to-end na pag-verify ng compatibility para sa mga totoong driver at open-source na application.
- [Performance Evaluation Workspace](https://atomgit.com/anydb/bench): Mga benchmark test gamit ang YCSB, TPC-H, at mixed workloads para sa object storage.
