# anydb

`anydb` ialah crate enjin terbenam anydb: ia menyusun "satu teras Infra/CDC/GC + N teras kerja SQL" dalam proses yang sama, memanggil direktori, pelaksana dan klien TiKV secara langsung, lalu memintas pengekodan/penyahkodan PostgreSQL Wire.

Ia menangani dua kategori masalah:

- Aplikasi atau ujian perlu menjalankan enjin SQL berbilang penyewa yang sebenar dalam proses yang sama, tanpa menanggung kos rangkaian atau protokol;
- Daemon `anydbd` memerlukan asas masa jalan yang boleh diguna semula: pemilihan teras, pengikatan, penyebaran kegagalan merentas teras, pengagregatan pengebilan dan penutupan terkawal semuanya disepadukan di sini.

## Permulaan Pantas

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Tambah 1 teras Infra, menjadikan jumlah 3 teras
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` hanya mempunyai satu slot instans bagi setiap bebenang. Penciptaan berulang akan mengembalikan `Error::DuplicateInstance`; instans baharu hanya boleh dicipta semula selepas instans pertama dilepaskan.

## Jenis Teras

- `AnyDbInstance`: memiliki teras Infra dan `worker_core_cnt` teras kerja; bertanggungjawab untuk pemilihan teras, penyebaran kegagalan CDC secara teratur, pengebilan dan baris kawalan.
- `SessionHandle`: pemegang SQL terbenam `!Send` yang terikat kepada Reactor semasa. Penyataan dilaksanakan melalui `anydb_parser -> anydb_plan -> anydb_exec`; jadual maya disintesis oleh `anydb_sysview`, manakala `EXPLAIN` dirender oleh `anydb_gen`. Ia menyokong JOIN berbilang jadual, `WHERE`, pengagregatan, fungsi tetingkap, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transaksi eksplisit dan parameter protokol lanjutan.
- `PgOrgAuth`: penghuraian log masuk dan kemasukan sambungan berasaskan `OrgPlane`, yang menghala mengikut urutan TLS SNI, parameter `org`, `user@org` dan penyewa lalai, serta menguatkuasakan had sambungan pada peringkat penyewa/pangkalan data/role melalui `SYS_CONN_LEASE`.
- `EmbedSqlSession`: melaksanakan `SqlSessionSpi`, membolehkan `pg/server` dipacu secara terus melalui sambungan PG Wire.
- `EmbedReplBackend`: melaksanakan `ReplBackend` dalam `pg/repl`; slot dan paras air cap masa menggunakan transaksi Percolator optimistik untuk melaksanakan perbandingan-dan-tukar (CAS) secara atomik, dengan aliran perubahan berasal daripada CDC bagi ruang kunci yang sama.
- `UsageFlushMsg`: hirisan pengebilan `Copy` yang dihantar oleh teras kerja kepada teras Infra melalui `hio::chan`.

## Suis Fungsi

Fungsi `pg` boleh mengaktifkan rantaian pelaksanaan SQL penuh, Tier-2, carian teks penuh dan fungsi partisi, serta memperkenalkan kebergantungan seperti `sql/*`, `anydb_fts` dan `anydb_partition`; manakala `mariadb`, `oracle` dan `valkey` pada masa ini hanya mendaftar deskriptor `EngineModuleSpi` masing-masing dan tidak memperkenalkan timbunan SQL.

Apabila hanya memerlukan enjin bukan PostgreSQL, gunakan `--no-default-features --features valkey` (atau `mariadb`, `oracle`): dalam keadaan ini, lapisan terbenam hanya mendedahkan konfigurasi, deskriptor modul, metrik masa jalan dan hirisan pengebilan, manakala jenis SQL seperti `AnyDbInstance` dan `EmbedSqlSession` tidak akan dikompil.

## Konfigurasi

`AnyDbConfig` merangkumi ruang kunci, pemilihan teras, memori kerja, penalaan TiKV 9, pemampatan gRPC, cache AutoID, TLS, penulisan semula pengebilan dan pemegang tempat storan sejuk. Apabila `pd_endpoint_li` kosong, kluster simulasi deterministik dalam proses akan digunakan; apabila tidak kosong, ia akan menyambung ke PD, menghuraikan atau mencipta ruang kunci, menemui nod storan dan menubuhkan klien TiKV yang sebenar.

`tls_mode_explicit` digunakan untuk merekodkan sama ada mod ini ditentukan secara eksplisit oleh pengendali: apabila sijil tersedia, hanya mod yang disimpulkan akan dinaik taraf kepada `allow`, manakala `disabled` yang ditentukan secara eksplisit akan kekal tidak berubah. `auto_create_keyspace` digunakan untuk mengawal sama ada ruang kunci akan dicipta secara automatik jika tiada.

Kekangan kunci:

- `default_org_timeout` hanya berfungsi sebagai templat semasa `CREATE ORG` dicipta; nilai lalai `0` bermakna tiada had. Tiada had keras masa tamat tempoh global semasa masa jalan.
- Masa tamat sesi ditentukan oleh nilai bukan sifar yang terkecil di peringkat organisasi, pangkalan data, role dan sesi; `SET ... = 0` atau nilai yang terlalu besar tidak dapat mengatasi had peringkat induk yang bukan sifar.
- Nilai lalai `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` secara lalai ialah `None`.

## Semantik Eksekusi Perintah

- `SimpleQuery` boleh mengandungi beberapa penyataan: `execute_simple` melaksanakan penyataan ini satu persatu mengikut sempadan yang disediakan oleh penghurai, mengembalikan output bagi setiap penyataan, dan berhenti pada kegagalan pertama. Kegagalan dalam transaksi eksplisit akan membuat rollback transaksi semasa dan memasuki keadaan `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` mengekalkan kedalaman titik simpanan dalam transaksi semasa; penggunaannya di luar transaksi akan mengembalikan `25P01`. `BEGIN ISOLATION LEVEL ...` memulakan transaksi dengan tahap pengasingan yang diminta; sisihan penulisan dalam transaksi boleh diserialkan akan ditolak semasa penyerahan melalui pengesahan predikat, dan mengembalikan `40001`.
- Portal yang belum diproses akan dimaterialisasikan dan semua baris disimpan dalam cache semasa `Execute` pertama; panggilan `Execute` seterusnya hanya memotong hasil mengikut ofset tanpa memainkan semula DML. Masa tamat tempoh diperiksa sebelum pengikatan.
- CTE pengubahsuaian data melaksanakan `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` terlebih dahulu, mematerialisasikan baris yang dikembalikan sebagai hubungan `VALUES`, kemudian melaksanakan penyataan utama; CTE pengubahsuaian tanpa `RETURNING` tidak disokong. Di bawah transaksi tersirat, keseluruhan penyataan diserahkan dalam transaksi yang sama.
- Kursor SQL dimaterialkan dalam transaksi melalui `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` menyokong `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` dan `BACKWARD`. `CLOSE` menutup satu kursor atau semua kursor. Kursor yang tidak dipegang ditutup semasa commit atau rollback. `WITH HOLD` mengembalikan `0A000`.
- Cap masa pernyataan (seperti `now()` dan `current_timestamp`) adalah konsisten merentasi semua baris dan ungkapan dalam pernyataan yang sama.
- DML yang tidak mengandungi `RETURNING` masih akan menjana `INSERT 0 N`, `UPDATE N` dan `DELETE N` berdasarkan bilangan baris yang benar-benar terjejas.
- `ON CONFLICT DO UPDATE` hanya menindih lajur dalam klausa `SET` dengan nilai daripada baris yang berkonflik. Kedua-dua lajur `EXCLUDED` dan lajur jadual sasaran boleh digunakan dalam pengiraan ungkapan. Apabila `anydb.on_conflict_defer_autoid` diaktifkan, konflik kunci primer dan indeks unik dikesan terlebih dahulu sebelum AutoID diperuntukkan. Kegagalan penulisan akan membatalkan peruntukan AutoID yang terakhir. Kejadian kedua yang menyasarkan konflik yang sama dalam perintah yang sama mengembalikan `21000`. `DO UPDATE`, `DO SELECT` dan `MERGE` masing-masing membawa mesej ralat asli PostgreSQL.

## Keupayaan peringkat kedua

`SessionHandle` memproses satu set pernyataan lanjutan sebelum perancang:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` serta `SELECT func()` tanpa parameter dikompil dan dilaksanakan oleh `anydb_plpgsql`. Hos semasa hanya melaksanakan aliran kawalan, penetapan, `RAISE` dan ungkapan. SQL yang terbenam dalam badan fungsi akan mengembalikan `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` mendaftar deskriptor untuk `anydb_trigger`. Sebelum dan selepas `INSERT`/`UPDATE`/`DELETE`, pencetus peringkat pernyataan `BEFORE`/`AFTER` dicetuskan sekali bagi setiap kejadian. Protokol pertanyaan mudah dan protokol pertanyaan lanjutan berkongsi laluan pencetus yang sama. Pencetus peringkat baris dan pencetus jadual peralihan masih memerlukan sokongan saluran paip baris daripada pelaksana.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` akan mencipta direktori `anydb_partition`. `partition_for(table, key)` mengembalikan partition fizikal yang sepadan.
- `to_tsvector(...) @@ to_tsquery(...)` dinilai secara langsung oleh `anydb_fts`. Parameter dipisahkan oleh koma di peringkat teratas; koma dalam rentetan tidak dianggap sebagai pemisah. `LISTEN`/`UNLISTEN`/`NOTIFY` diedarkan melalui jadual pendengaran sesi enjin. `take_notification_li()` mengambil dan menghantar notifikasi. `NOTIFY` hanya dihantar semasa commit transaksi. Item yang tertunda dibuang semasa rollback atau kegagalan pernyataan. `rls_visible(table, cmd, ...)` menggunakan `RlsPolicy`/`RlsPlan` untuk menentukan keterlihatan baris.

## Topologi dan penutupan

`new()` memilih teras melalui `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Apabila `pin_cpu_li` tidak kosong, `Placement::PinList` digunakan. Jika pengikatan CPU ditolak dalam kontena terhad, teras yang dipilih dikekalkan dan log amaran yang jelas direkodkan.

`run_topology()` menggunakan `hio::run_each` untuk memulakan jumlah sebenar `N + 1` benang terikat. Setiap benang memanggil `pin_verify` secara dalaman. Teras Infra mengumpul `CoreState` daripada semua teras kerja, menyerahkan hujung penerima yang dipecahkan oleh `ChangeWatcher` kepada teras kerja yang sepadan, menyiapkan slais pengebilan, dan menggerakkan titik selamat GC pada kluster sebenar. Setiap teras kerja membina enjinnya sendiri dan menjalankan gelung kerja yang dibekalkan oleh pihak pemanggil.

Teras Infra memiliki secara eksklusif paip CDC direktori berurutan, penyelarasan GC, dan penyelesaian bil. Teras kerja tidak berkongsi keadaan perniagaan yang boleh ditulis antara satu sama lain. `CdcPipeline` memprojeksikan perubahan yang telah dihantar kepada item `InvalidationKey` yang ringkas. `ChangeWatcher` mengedarkan item mengikut urutan penghantaran kepada pemproses penyahaktifan direktori, organisasi, AutoID, dan zon pada setiap teras kerja. Apabila gilir sirkular bagi sesuatu teras kerja sudah penuh, kemas kini akan digabungkan menjadi satu notis penyahaktifan penuh dan dihantar selepas pulih; ia tidak akan hilang secara senyap. Asembli berbenang tunggal terbenam dan `run_topology` berkongsi hujung `ChangeWatcher` yang sama.

Slot singleton ialah bendera atomi peringkat proses. Apabila instans kedua dicipta dalam proses yang sama, `Error::DuplicateInstance` akan dikembalikan. Selepas instans pertama dibebaskan, bendera tersebut turut dilepaskan. `shutdown()` berhenti menerima tugas dan membebaskan bendera tersebut; tiada pemegang baki akan dihasilkan.
