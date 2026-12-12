# anydb

`anydb` ialah crate enjin terbenam bagi anydb: ia memasang «satu teras Infra/CDC/GC + N teras kerja SQL» dalam proses yang sama, memanggil katalog, pelaksana dan klien TiKV secara langsung, serta melangkau pengekodan/nyahkodan PostgreSQL Wire.

Ia menyelesaikan dua jenis masalah:

- Aplikasi atau ujian perlu menjalankan enjin SQL berbilang penyewa yang sebenar dalam proses yang sama, tanpa memperkenalkan overhed rangkaian dan protokol;
- Proses latar belakang `anydbd` memerlukan asas masa jalan yang boleh diguna semula: pemilihan teras, pengikatan, siaran kegagalan rentas teras, pengumpulan pengebilan dan penutupan terkawal semuanya disepadukan di sini.

## Permulaan Pantas

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Tambah 1 lagi teras Infra, jumlah keseluruhan 3 teras
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` hanya mempunyai satu slot instans pada bebenang semasa. Penciptaan berulang akan mengembalikan `Error::DuplicateInstance`; instans pertama boleh dicipta semula selepas dimusnahkan.

## Jenis Teras

- `AnyDbInstance`: memiliki teras Infra dan `worker_core_cnt` teras kerja; bertanggungjawab untuk pemilihan teras, siaran kegagalan CDC yang teratur, pengebilan dan baris kawalan.
- `SessionHandle`: pemegang SQL terbenam yang `!Send`, terikat kepada reactor semasa. Pernyataan dilaksanakan melalui `anydb_parser -> anydb_plan -> anydb_exec`, jadual maya disintesis oleh `anydb_sysview`, dan `EXPLAIN` dirender oleh `anydb_gen`; menyokong JOIN berbilang jadual, `WHERE`, agregasi, fungsi tetingkap, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transaksi eksplisit dan parameter protokol lanjutan.
- `PgTenantAuth`: penghuraian log masuk dan kemasukan sambungan berdasarkan `TenantPlane`, dengan penghalaan mengikut urutan TLS SNI, parameter `tenant`, `user@tenant` dan penyewa lalai, serta melaksanakan had maksimum bilangan sambungan pada tiga peringkat—penyewa/pangkalan data/role—melalui `SYS_CONN_LEASE`.
- `EmbedSqlSession`: melaksanakan `SqlSessionSpi`, membolehkan `pg/server` memacunya secara langsung melalui sambungan PG Wire.
- `EmbedReplBackend`: melaksanakan `ReplBackend` bagi `pg/repl`; slot dan aras capaian snapshot menggunakan transaksi Percolator optimistik untuk compare-and-put atomik, manakala aliran perubahan datang daripada CDC keyspace yang sama.
- `UsageFlushMsg`: hirisan pengebilan `Copy` yang dihantar dari teras kerja ke teras Infra melalui `hio::chan`.

## Pintu Ciri

Ciri `pg` mengaktifkan rantaian pelaksanaan SQL lengkap, Tier-2, carian teks penuh dan keupayaan partisi, serta menarik kebergantungan seperti `sql/*`, `anydb_fts` dan `anydb_partition`; `mariadb`, `oracle` dan `valkey` buat masa ini hanya mendaftar deskriptor `EngineModuleSpi` masing-masing, tanpa memperkenalkan tindanan SQL.

Jika hanya enjin bukan PostgreSQL diperlukan, gunakan `--no-default-features --features valkey` (atau `mariadb`, `oracle`): lapisan terbenam hanya mendedahkan konfigurasi, deskriptor modul, metrik masa jalan dan hirisan pengebilan; jenis SQL seperti `AnyDbInstance`, `EmbedSqlSession` tidak disertakan dalam kompilasi.

## Konfigurasi

`AnyDbConfig` meliputi keyspace, pemilihan teras, work_mem, penalaan TiKV 9, pemampatan gRPC, cache AutoID, TLS, penulisan semula pengebilan dan placeholder lapisan sejuk. Apabila `pd_endpoint_li` kosong, ia menggunakan kluster mock deterministik dalam proses; jika tidak kosong, ia menyambung ke PD, menghuraikan atau mencipta keyspace, menemui store dan menubuhkan klien TiKV sebenar.

`tls_mode_explicit` merekodkan sama ada mod tersebut ditetapkan secara eksplisit oleh pengendali: hanya mod yang disimpulkan akan dinaik taraf kepada `allow` apabila sijil lengkap, manakala `disabled` yang ditetapkan secara eksplisit kekal tidak berubah. `auto_create_keyspace` mengawal sama ada keyspace akan dicipta apabila tiada.

Kekangan utama:

- `default_tenant_timeout` hanyalah templat untuk tempoh penciptaan `CREATE TENANT`; nilai lalai `0` bermakna tiada had; tiada had masa tamat global yang ketat semasa masa jalan.
- Tempoh tamat sesi mengambil nilai terkecil yang bukan sifar daripada empat peringkat—penyewa, pangkalan data, role dan sesi; `SET ... = 0` atau nilai yang sangat besar tidak dapat mengatasi had bukan sifar peringkat atasan.
- `autoid` secara lalai mempunyai `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` secara lalai ialah `None`.

## Semantik Pelaksanaan Pernyataan

- Satu `SimpleQuery` boleh mengandungi beberapa pernyataan: `execute_simple` melaksanakannya satu persatu mengikut sempadan pernyataan yang diberikan oleh penghurai, mengembalikan output bagi setiap pernyataan, dan berhenti pada kegagalan pertama. Kegagalan dalam transaksi eksplisit akan membatalkan transaksi semasa dan memasuki keadaan `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` mengekalkan kedalaman titik simpanan dalam transaksi semasa; penggunaannya di luar transaksi mengembalikan `25P01`; `BEGIN ISOLATION LEVEL ...` memulakan transaksi mengikut tahap pengasingan yang diminta, manakala kemiringan penulisan dalam transaksi bersiri ditolak semasa penyerahan melalui semakan predikat dan mengembalikan `40001`.
- Portal yang digantung mematerialkan dan menyimpan semua baris dalam cache semasa `Execute` pertama; `Execute` berikutnya hanya memotong mengikut ofset dan tidak akan memainkan semula DML. Tempoh tamat disemak sebelum pengikatan.
- CTE pengubahsuaian data melaksanakan `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` terlebih dahulu, mematerialkan baris yang dikembalikan sebagai hubungan `VALUES`, kemudian melaksanakan pernyataan utama; CTE pengubahsuaian tanpa `RETURNING` tidak disokong. Dalam transaksi tersirat, keseluruhan pernyataan diserahkan dalam satu transaksi yang sama.
- Kursor SQL dimaterialkan dalam transaksi melalui `DECLARE ... CURSOR FOR`; `FETCH`/`MOVE` menyokong `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` dan `BACKWARD`, manakala `CLOSE` menutup satu atau semua kursor; kursor yang tidak dipegang ditutup semasa commit atau rollback, dan `WITH HOLD` mengembalikan `0A000`.
- Masa pernyataan seperti `now()` dan `current_timestamp` adalah konsisten bagi semua baris dan ungkapan dalam pernyataan yang sama.
- DML yang tidak menggunakan `RETURNING` masih menjana `INSERT 0 N`, `UPDATE N` dan `DELETE N` berdasarkan bilangan baris yang terjejas secara sebenar.
- `ON CONFLICT DO UPDATE` hanya menindih lajur `SET` bermula daripada baris yang berkonflik; `EXCLUDED` dan lajur jadual sasaran boleh terlibat serentak dalam ungkapan. Apabila `anydb.on_conflict_defer_autoid` diaktifkan, konflik kunci primer dan indeks unik dikesan terlebih dahulu sebelum AutoID diperuntukkan; kegagalan penulisan akan membatalkan peruntukan terakhir. Jika sasaran konflik yang sama dicapai kali kedua dalam perintah yang sama, `21000` dikembalikan; `DO UPDATE`, `DO SELECT` dan `MERGE` masing-masing membawa mesej petunjuk asal PostgreSQL.

## Keupayaan Tier-2

`SessionHandle` memproses sekumpulan pernyataan lanjutan sebelum planner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` dan `SELECT func()` tanpa parameter dikompil dan dilaksanakan oleh `anydb_plpgsql`. Hos semasa hanya melaksanakan aliran kawalan, penetapan, `RAISE` dan ungkapan; SQL yang terselit dalam badan fungsi akan mengembalikan `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` mendaftar deskriptor `anydb_trigger`. Sebelum dan selepas `INSERT`/`UPDATE`/`DELETE`, pencetus peringkat pernyataan `BEFORE`/`AFTER` dicetuskan sekali bagi setiap peristiwa. Protokol pertanyaan mudah dan lanjutan menggunakan laluan pencetus yang sama; pencetus peringkat baris dan jadual peralihan masih memerlukan saluran paip baris pada pelaksana.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` mencipta direktori `anydb_partition`, dan `partition_for(table, key)` mengembalikan partition fizikal yang dipadankan.
- `to_tsvector(...) @@ to_tsquery(...)` dinilai terus oleh `anydb_fts`. Parameter dipecahkan mengikut koma di peringkat teratas, tetapi koma dalam rentetan tidak dipecahkan. `LISTEN`/`UNLISTEN`/`NOTIFY` diedarkan melalui jadual pendengaran sesi dalam enjin, dan `take_notification_li()` mengambil serta menghantarnya. `NOTIFY` hanya dihantar semasa commit transaksi; item yang disimpan sementara akan dibuang semasa rollback atau kegagalan pernyataan. `rls_visible(table, cmd, ...)` menentukan keterlihatan baris menggunakan `RlsPolicy`/`RlsPlan`.

## Topologi dan Penutupan

`new()` memilih teras melalui `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; jika `pin_cpu_li` tidak kosong, `Placement::PinList` digunakan. Kontena terhad yang menolak penempelan CPU akan mengekalkan teras yang dipilih dan mencatat satu amaran yang jelas.

`run_topology()` menggunakan `hio::run_each` untuk memulakan `N + 1` bebenang tertempal yang sebenar: setiap bebenang memanggil `pin_verify` secara dalaman, teras Infra mengumpul `CoreState` daripada setiap teras kerja, menyerahkan titik akhir penerima yang diasingkan oleh `ChangeWatcher` kepada teras kerja yang sepadan, memadatkan hirisan pengebilan, dan memajukan titik selamat GC pada kluster sebenar. Setiap teras kerja mencipta enjinnya sendiri dan menjalankan gelung kerja yang disediakan oleh pemanggil.

Teras Infra mengekalkan saluran paip katalog CDC yang tertib, penyelarasan GC dan pemadatan pengebilan secara eksklusif; teras kerja tidak berkongsi status perniagaan yang boleh ditulis antara satu sama lain. `CdcPipeline` memaparkan perubahan yang telah diserahkan sebagai `InvalidationKey` yang padat, manakala `ChangeWatcher` menghantarnya mengikut urutan penyerahan kepada pemproses pembatalan katalog, penyewa, AutoID dan partition bagi setiap teras kerja; apabila baris giliran bulat teras kerja penuh, pembatalan digabungkan menjadi satu pembatalan penuh, dan penghantaran disambung semula selepas pemulihan tanpa kehilangan paket secara senyap. Pemasangan berbebenang tunggal terbenam dan `run_topology` menggunakan set titik akhir `ChangeWatcher` yang sama.

Slot singleton ialah penanda atomik peringkat proses: instans kedua dalam proses yang sama mengembalikan `Error::DuplicateInstance`, dan penanda dilepaskan selepas instans pertama dinyahbina. `shutdown()` menghentikan penerimaan kerja dan melepaskan penanda tersebut; tiada pemegang tertinggal.
