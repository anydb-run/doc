# anydb

`anydb` ialah crate enjin terbenam untuk anydb: ia merakit "satu teras Infra/CDC/GC + N teras pekerja SQL" dalam proses, memanggil katalog, executor, dan klien TiKV secara langsung, serta mengecualikan enkod/decode Wire PostgreSQL.

Ia menangani dua kategori masalah:

- Aplikasi atau ujian perlu menjalankan enjin SQL berbilang organisasi yang sebenar dalam proses yang sama tanpa menanggung beban rangkaian atau protokol;
- Daemon `anydbd` memerlukan substrat masa laksana boleh guna semula: pemilihan teras, pengikatan, siaran pengosongan silang-teras, agregat penagihan, dan penghentian yang lancar semuanya dipusatkan di sini.

## Mula Pantas

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // menambah 1 teras Infra, 3 teras keseluruhan
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` mempunyai satu slot instans setiap thread. Penciptaan berkembar-kembar mengembalikan `Error::DuplicateInstance`; instans boleh dicipta semula selepas yang pertama dibuang.

## Jenis Teras

- `AnyDbInstance`: memiliki teras Infra dan `worker_core_cnt` teras pekerja; bertanggungjawab bagi pemilihan teras, siaran pengosongan CDC beratur, penagihan, dan barisan kawalan.
- `SessionHandle`: pemegang SQL terbenam `!Send` yang diikat kepada reaktor semasa. Penyata dilaksanakan melalui `anydb_parser -> anydb_plan -> anydb_exec`; jadual maya disintesakan oleh `anydb_sysview` dan `EXPLAIN` dilakar oleh `anydb_gen`. Menyokong JOIN berbilang jadual, `WHERE`, agregasi, fungsi tetingkap, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transaksi eksplisit, dan parameter protokol lanjutan.
- `PgOrgAuth`: penyelesaian log masuk dan kemasukan sambungan berdasarkan `OrgPlane`, penghalaan mengikut susunan TLS SNI, parameter `org`, `user@org`, dan org lalai, serta penguatkuasaan had sambungan pada peringkat org/jadual data/rol melalui `SYS_CONN_LEASE`.
- `EmbedSqlSession`: melaksanakan `SqlSessionSpi`, membolehkan `pg/server` mengendalikannya secara langsung melalui sambungan PG Wire.
- `EmbedReplBackend`: melaksanakan `ReplBackend` dari `pg/repl`; slot dan tanda aras snap menggunakan transaksi Percolator optimistik untuk banding-dan-letak atomik, dengan aliran perubahan berasal daripada CDC kunci ruang yang sama.
- `UsageFlushMsg`: potongan penagihan `Copy` dihantar dari teras pekerja ke teras Infra melalui `hio::chan`.

## Pintu Ciri

Ciri `pg` membolehkan rantaian eksekusi SQL penuh, Tier-2, carian teks penuh, dan keupayaan pembahagian, menarik masuk dependensi seperti `sql/*`, `anydb_fts`, dan `anydb_partition`; `mariadb`, `oracle`, dan `valkey` buat masa ini hanya mendaftar penerang `EngineModuleSpi` masing-masing tanpa menarik masuk susun atur SQL.

Apabila enjin bukan-PostgreSQL sahaja yang diperlukan, gunakan `--no-default-features --features valkey` (atau `mariadb`, `oracle`): lapisan terbina dalam kemudian hanya mendedahkan konfigurasi, penerang modul, metrik masa laluan, dan sekat pengebilan, manakala jenis SQL seperti `AnyDbInstance` dan `EmbedSqlSession` dikecualikan daripada kompilasi.

## Konfigurasi

`AnyDbConfig` merangkumi keyspace, pemilihan teras, work_mem, penalaan TiKV 9, mampatan gRPC, cache AutoID, TLS, pelupusan pengebilan, dan slot sementara tier sejuk. Apabila `pd_endpoint_li` kosong, kluster mock deterministik dalam-proses digunakan; apabila bukan kosong, ia menyambung ke PD, menyelesaikan atau mencipta keyspace, mengenal pasti store, dan menubuhkan klien TiKV sebenar.

`tls_mode_explicit` merakam sama ada mod tersebut dinyatakan secara eksplisit oleh operator: hanya mod yang disimpulkan akan dinaikkan kepada `allow` apabila sijil tersedia, manakala `disabled` eksplisit kekal tidak berubah. `auto_create_keyspace` mengawal sama ada keyspace akan dicipta apabila tiada.

Sekat utama:

- `default_org_timeout` hanyalah templat masa penciptaan untuk `CREATE ORG`; nilai lalai `0` bermaksud tiada had. Tiada had keras masa tamat global pada masa laluan.
- Masa tamat sesi ditentukan dengan mengambil nilai minimum bukan-nol merentasi peringkat organisasi, pangkalan data, peranan, dan sesi; `SET ... = 0` atau nilai yang melebihi had tidak dapat mengatasi had atas bukan-nol di peringkat lebih tinggi.
- Nilai lalai `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` lalai kepada `None`.

## Semantik Eksekusi Perintah

- Sebuah `SimpleQuery` mungkin mengandungi beberapa pernyataan: `execute_simple` melaksanakannya satu persatu pada sempadan yang disediakan oleh penghurai, mengembalikan output setiap pernyataan, dan berhenti pada kegagalan pertama. Kegagalan dalam transaksi eksplisit akan membatalkan transaksi semasa dan memasuki keadaan `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` mengekalkan kedalaman titik simpanan dalam transaksi semasa; penggunaannya di luar transaksi akan mengembalikan `25P01`. `BEGIN ISOLATION LEVEL ...` memulakan transaksi pada tahap pengasingan yang diminta; write-skew dalam transaksi boleh diserialkan akan ditolak pada masa komit melalui pengesahan predikat dan mengembalikan `40001`.
- Portal yang tertangguh akan menjelmakan dan menyimpan semua baris dalam cache semasa `Execute` pertama; panggilan `Execute` berikutnya hanya memotong mengikut ofset dan tidak memainkan semula DML. Masa tamat diperiksa sebelum pengikatan.
- CTE pengubah suai data terlebih dahulu melaksanakan `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, menjelmakan baris yang dikembalikan ke dalam hubungan `VALUES`, dan kemudian melaksanakan pernyataan utama; CTE pengubah suai tanpa `RETURNING` tidak disokong. Di bawah transaksi tersirat, keseluruhan pernyataan akan dikomit dalam transaksi yang sama.
- Kursor SQL dijelmakan dalam transaksi melalui `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` menyokong `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD`, dan `BACKWARD`. `CLOSE` menutup satu kursor atau semua kursor. Kursor yang tidak dipegang akan ditutup semasa komit atau pembatalan. `WITH HOLD` mengembalikan `0A000`.
- Cap masa pernyataan seperti `now()` dan `current_timestamp` kekal konsisten merentasi semua baris dan ungkapan dalam pernyataan yang sama.
- DML tanpa `RETURNING` masih menjana `INSERT 0 N`, `UPDATE N`, dan `DELETE N` berdasarkan bilangan sebenar baris yang terjejas.
- `ON CONFLICT DO UPDATE` hanya mengatasi lajur `SET` daripada baris yang berkonflik. Kedua-dua lajur `EXCLUDED` dan lajur jadual sasaran boleh terlibat dalam ungkapan. Apabila `anydb.on_conflict_defer_autoid` diaktifkan, konflik kunci utama dan indeks unik dikesan terlebih dahulu sebelum AutoID ditetapkan. Kegagalan penulisan akan membatalkan penetapan AutoID terakhir. Pukulan kedua pada sasaran konflik yang sama dalam perintah yang sama akan mengembalikan `21000`. `DO UPDATE`, `DO SELECT`, dan `MERGE` masing-masing membawa mesej ralat asli PostgreSQL mereka sendiri.

## Keupayaan Tahap-2

`SessionHandle` memproses satu set pernyataan sambungan sebelum perancang:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL`, dan `SELECT func()` tanpa parameter dikompil dan dilaksanakan oleh `anydb_plpgsql`. Hos semasa hanya melaksanakan aliran kawalan, pengassignan, `RAISE`, dan ungkapan. SQL yang terbenam dalam badan fungsi mengembalikan `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` mendaftar deskriptor untuk `anydb_trigger`. Sebelum dan selepas `INSERT`/`UPDATE`/`DELETE`, pencetus peringkat pernyataan `BEFORE`/`AFTER` dicetuskan sekali bagi setiap peristiwa. Protokol pertanyaan ringkas dan lanjutan berkongsi laluan pencetus yang sama. Pencetus peringkat baris dan jadual peralihan masih memerlukan saluran paip baris daripada pelaksana.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` mencipta direktori `anydb_partition`. `partition_for(table, key)` mengembalikan partition fizikal yang sepadan.
- `to_tsvector(...) @@ to_tsquery(...)` dinilai secara langsung oleh `anydb_fts`. Parameter dipecahkan pada koma peringkat teratas. Koma di dalam rentetan tidak dipecahkan. `LISTEN`/`UNLISTEN`/`NOTIFY` dihantar melalui jadual pendengaran sesi enjin. `take_notification_li()` mengambil dan menyampaikan pemberitahuan. `NOTIFY` hanya disampaikan semasa transaksi disahkan. Item tertunggak dibuang semasa pembatalan atau kegagalan pernyataan. `rls_visible(table, cmd, ...)` menentukan keterlihatan baris menggunakan `RlsPolicy`/`RlsPlan`.

## Topologi dan penutupan

`new()` memilih teras melalui `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Apabila `pin_cpu_li` tidak kosong, `Placement::PinList` digunakan. Jika pengikatan CPU ditolak dalam bekas terhad, teras yang dipilih dikekalkan dan satu amaran eksplisit direkodkan.

`run_topology()` menggunakan `hio::run_each` untuk melancarkan bebenang terikat `N + 1` yang sebenar. Setiap bebenang secara dalaman memanggil `pin_verify`. Teras Infra mengumpul `CoreState` daripada semua teras pekerja, menyerahkan titik akhir penerimaan yang dipecahkan daripada `ChangeWatcher` kepada teras pekerja yang sepadan, memuktamadkan hirisan pengebilan, dan memajukan titik selamat GC pada kluster sebenar. Setiap teras pekerja membina enjinnya sendiri dan menjalankan gelung kerja yang disediakan oleh pemanggil.

Teras Infra secara eksklusif memiliki paip CDC katalog tersusun, penyelarasan GC, dan penamatan pengebilan. Teras pekerja tidak berkongsi keadaan perniagaan yang boleh ditulis. `CdcPipeline` memetakan perubahan yang telah disahkan kepada entri `InvalidationKey` yang padat. `ChangeWatcher` menghantarkannya mengikut urutan pengesahan kepada pengendali invalidasi katalog, org, AutoID, dan sebahagian bagi setiap teras pekerja. Apabila peti gasing teras pekerja penuh, kemaskini digabungkan menjadi satu invalidasi penuh dan dihantar selepas pemulihan, tanpa kehilangan senyap. Perakitan berbenang tunggal yang terbina dan `run_topology` berkongsi hujung `ChangeWatcher` yang sama.

Slot tunggal ini ialah bendera atomik pada tahap proses. Instans kedua dalam proses yang sama mengembalikan `Error::DuplicateInstance`. Bendera dilepaskan selepas instans pertama dijatuhkan. `shutdown()` berhenti menerima kerja dan melepaskan bendera. Tiada pemegang sisa yang dijana.
