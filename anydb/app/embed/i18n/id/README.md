# anydb

`anydb` adalah crate mesin tertanam untuk anydb: merakit "satu inti Infra/CDC/GC + N inti pekerja SQL" dalam proses, memanggil katalog, eksekutor, dan klien TiKV secara langsung, dengan melewati enkode/decode PostgreSQL Wire.

Ini mengatasi dua kategori masalah:

- Aplikasi atau pengujian perlu menjalankan mesin SQL multi-org yang sesungguhnya dalam proses yang sama tanpa menimbulkan overhead jaringan atau protokol;
- Daemon `anydbd` memerlukan substrat runtime yang dapat digunakan kembali: pemilihan inti, pengikatan, penyebaran invalidasi lintas-inti, agregasi penagihan, dan penutupan yang mulus semuanya dipusatkan di sini.

## Panduan Cepat

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // menambahkan 1 inti Infra, total 3 inti
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` memiliki satu slot instans per thread. Pembuatan duplikat akan mengembalikan `Error::DuplicateInstance`; instans dapat dibuat ulang setelah instans pertama dihapus.

## Tipe Inti

- `AnyDbInstance`: memiliki inti Infra dan `worker_core_cnt` inti pekerja; bertanggung jawab atas pemilihan inti, penyebaran invalidasi CDC terurut, penagihan, dan antrean kontrol.
- `SessionHandle`: handle SQL tertanam `!Send` yang terikat pada reaktor saat ini. Pernyataan dieksekusi melalui `anydb_parser -> anydb_plan -> anydb_exec`; tabel virtual disintesis oleh `anydb_sysview` dan `EXPLAIN` dirender oleh `anydb_gen`. Mendukung JOIN multi-tabel, `WHERE`, agregasi, fungsi jendela, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transaksi eksplisit, dan parameter protokol yang diperluas.
- `PgOrgAuth`: resolusi login dan penerimaan koneksi berdasarkan `OrgPlane`, perutean sesuai urutan TLS SNI, parameter `org`, `user@org`, dan org default, serta penegakan batas koneksi pada tingkat org/database/peran melalui `SYS_CONN_LEASE`.
- `EmbedSqlSession`: mengimplementasikan `SqlSessionSpi`, memungkinkan `pg/server` mengendalikannya secara langsung melalui koneksi PG Wire.
- `EmbedReplBackend`: mengimplementasikan `ReplBackend` dari `pg/repl`; slot dan watermark snapshot menggunakan transaksi Percolator optimistis untuk operasi banding-dan-simpan atomik, dengan aliran perubahan bersumber dari CDC pada keyspace yang sama.
- `UsageFlushMsg`: irisan penagihan `Copy` yang dikirim dari inti pekerja ke inti Infra melalui `hio::chan`.

## Gerbang Fitur

Fitur `pg` mengaktifkan rantai eksekusi SQL lengkap, Tier-2, pencarian teks penuh, dan kemampuan partisi, menarik dependensi seperti `sql/*`, `anydb_fts`, dan `anydb_partition`; `mariadb`, `oracle`, dan `valkey` saat ini hanya mendaftarkan deskriptor `EngineModuleSpi` masing-masing tanpa menarik tumpukan SQL.

Jika hanya dibutuhkan mesin non-PostgreSQL, gunakan `--no-default-features --features valkey` (atau `mariadb`, `oracle`): lapisan tertanam kemudian hanya mengekspos konfigurasi, deskriptor modul, metrik runtime, dan slice penagihan, sedangkan tipe SQL seperti `AnyDbInstance` dan `EmbedSqlSession` dikecualikan dari kompilasi.

## Konfigurasi

`AnyDbConfig` mencakup keyspace, pemilihan core, work_mem, penyetelan TiKV 9, kompresi gRPC, cache AutoID, TLS, flush penagihan, dan placeholder tier dingin. Ketika `pd_endpoint_li` kosong, klaster mock deterministik dalam-proses digunakan; ketika tidak kosong, klien terhubung ke PD, menyelesaikan atau membuat keyspace, menemukan store, dan menetapkan klien TiKV sesungguhnya.

`tls_mode_explicit` mencatat apakah mode tersebut ditentukan secara eksplisit oleh operator: hanya mode yang disimpulkan yang ditingkatkan menjadi `allow` ketika sertifikat tersedia, sedangkan `disabled` eksplisit tetap tidak berubah. `auto_create_keyspace` mengontrol apakah keyspace akan dibuat ketika tidak ada.

Kendala utama:

- `default_org_timeout` hanyalah template saat pembuatan untuk `CREATE ORG`; nilai bawaan `0` berarti tanpa batas. Tidak ada batas keras timeout global pada saat runtime.
- Timeout sesi ditentukan dengan mengambil minimum non-nol di tingkat org, database, role, dan sesi; `SET ... = 0` atau nilai yang melebihi batas tidak dapat menimpa batas non-nol dari tingkat atas.
- Nilai bawaan `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` secara bawaan bernilai `None`.

## Semantik Eksekusi Pernyataan

- Sebuah `SimpleQuery` dapat berisi beberapa pernyataan: `execute_simple` mengeksekusinya satu per satu pada batas yang ditentukan oleh parser, mengembalikan keluaran dari setiap pernyataan, dan berhenti pada kegagalan pertama. Kegagalan di dalam transaksi eksplisit melakukan *rollback* transaksi saat ini dan memasuki status `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` menjaga kedalaman *savepoint* di dalam transaksi saat ini; menggunakannya di luar transaksi mengembalikan `25P01`. `BEGIN ISOLATION LEVEL ...` memulai transaksi pada level isolasi yang diminta; *write-skew* pada transaksi *serializable* ditolak pada saat *commit* melalui validasi predikat dan mengembalikan `40001`.
- Portal yang tertunda mematerialisasi dan meng-cache semua baris pada `Execute` pertama; panggilan `Execute` berikutnya hanya memotong berdasarkan *offset* dan tidak mengulang DML. *Timeout* dicek sebelum pengikatan.
- CTE pengubah data terlebih dahulu mengeksekusi `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, mematerialisasi baris yang dikembalikan ke dalam relasi `VALUES`, dan kemudian mengeksekusi pernyataan utama; CTE pengubah tanpa `RETURNING` tidak didukung. Di bawah transaksi implisit, seluruh pernyataan *commit* di dalam transaksi yang sama.
- Kursor SQL dimaterialisasi di dalam transaksi melalui `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` mendukung `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD`, dan `BACKWARD`. `CLOSE` menutup satu kursor atau semua kursor. Kursor yang tidak ditahan (*non-held*) ditutup pada *commit* atau *rollback*. `WITH HOLD` mengembalikan `0A000`.
- Timestamp pernyataan seperti `now()` dan `current_timestamp` tetap konsisten di semua baris dan ekspresi di dalam pernyataan yang sama.
- DML tanpa `RETURNING` tetap menghasilkan `INSERT 0 N`, `UPDATE N`, dan `DELETE N` berdasarkan jumlah baris yang sebenarnya terpengaruh.
- `ON CONFLICT DO UPDATE` menimpa hanya kolom `SET` dari baris yang berkonflik. Baik `EXCLUDED` maupun kolom tabel target dapat berpartisipasi dalam ekspresi. Ketika `anydb.on_conflict_defer_autoid` diaktifkan, konflik kunci primer dan indeks unik dideteksi terlebih dahulu sebelum AutoID ditugaskan. Kegagalan penulisan melakukan *rollback* penugasan AutoID terakhir. Temuan kedua pada target konflik yang sama di dalam perintah yang sama mengembalikan `21000`. `DO UPDATE`, `DO SELECT`, dan `MERGE` masing-masing membawa pesan error asli PostgreSQL.

## Kemampuan Tier-2

`SessionHandle` memproses set pernyataan ekstensi sebelum *planner*:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL`, dan `SELECT func()` tanpa parameter dikompilasi dan dieksekusi oleh `anydb_plpgsql`. Host saat ini hanya mengeksekusi alur kontrol, penugasan, `RAISE`, dan ekspresi. SQL yang tertanam dalam badan fungsi mengembalikan `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` mendaftarkan deskriptor untuk `anydb_trigger`. Sebelum dan sesudah `INSERT`/`UPDATE`/`DELETE`, pemicu tingkat pernyataan `BEFORE`/`AFTER` dipicu sekali per peristiwa. Protokol kueri sederhana dan lanjutan berbagi jalur pemicu yang sama. Pemicu tingkat baris dan tabel transisi masih memerlukan lini baris dari eksekutor.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` membuat direktori `anydb_partition`. `partition_for(table, key)` mengembalikan partisi fisik yang cocok.
- `to_tsvector(...) @@ to_tsquery(...)` dievaluasi langsung oleh `anydb_fts`. Parameter dipisahkan berdasarkan koma di tingkat atas. Koma di dalam string tidak dipisahkan. `LISTEN`/`UNLISTEN`/`NOTIFY` dikirimkan melalui tabel pendengar sesi mesin. `take_notification_li()` mengambil dan mengirimkan notifikasi. `NOTIFY` hanya dikirimkan saat transaksi dikomit. Item tertunda dibuang saat rollback atau kegagalan pernyataan. `rls_visible(table, cmd, ...)` menentukan visibilitas baris menggunakan `RlsPolicy`/`RlsPlan`.

## Topologi dan penutupan

`new()` memilih inti melalui `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Ketika `pin_cpu_li` tidak kosong, `Placement::PinList` digunakan. Jika pengikatan CPU ditolak dalam kontainer terbatas, inti yang dipilih tetap dipertahankan dan satu peringatan eksplisit dicatat.

`run_topology()` menggunakan `hio::run_each` untuk meluncurkan `N + 1` thread terikat yang sebenarnya. Setiap thread secara internal memanggil `pin_verify`. Inti Infra mengumpulkan `CoreState` dari semua inti pekerja, menyerahkan titik akhir penerimaan yang dipisahkan dari `ChangeWatcher` ke inti pekerja yang sesuai, memfinalisasi irisan penagihan, dan memajukan titik aman GC pada klaster nyata. Setiap inti pekerja membangun mesinnya sendiri dan menjalankan loop kerja yang disediakan oleh pemanggil.

Infra core secara eksklusif memiliki pipeline CDC katalog berurutan, koordinasi GC, dan finalisasi tagihan. Worker cores tidak berbagi status bisnis yang dapat ditulis. `CdcPipeline` memetakan perubahan yang terkonfirmasi ke entri `InvalidationKey` yang ringkas. `ChangeWatcher` menyampaikannya dalam urutan commit ke handler invalidasi katalog, org, AutoID, dan partisi pada setiap worker core. Saat ring queue pada worker core terisi penuh, pembaruan digabungkan menjadi satu invalidasi penuh dan disampaikan setelah pemulihan, tanpa kehilangan data secara diam-diam. Perakitan single-threaded tertanam dan `run_topology` berbagi endpoint `ChangeWatcher` yang sama.

Slot singleton adalah flag atomik tingkat proses. Instansi kedua dalam proses yang sama mengembalikan `Error::DuplicateInstance`. Flag dilepaskan setelah instans pertama di-drop. `shutdown()` menghentikan penerimaan pekerjaan dan melepaskan flag. Tidak ada handle residual yang dihasilkan.
