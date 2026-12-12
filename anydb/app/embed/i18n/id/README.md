# anydb

`anydb` adalah crate engine tertanam untuk anydb: merangkai "satu core Infra/CDC/GC + N core SQL pekerja" dalam satu proses, memanggil langsung catalog, executor, dan klien TiKV, melewati encode/decode Wire PostgreSQL.

Ini menyelesaikan dua jenis masalah:

- Aplikasi atau pengujian memerlukan engine SQL multi-tenant yang nyata berjalan dalam proses yang sama, tanpa memperkenalkan overhead jaringan dan protokol;
- Daemon `anydbd` memerlukan fondasi runtime yang dapat digunakan ulang: pemilihan core, pengikatan, broadcast invalidasi lintas-core, agregasi tagihan, dan shutdown anggun semua terpusat di sini.

## Mulai cepat

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // tambah 1 core Infra lagi, total 3 core
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` hanya memiliki satu slot instance per thread. Pembuatan ulang akan mengembalikan `Error::DuplicateInstance`; setelah instance pertama didestruksi, dapat dibuat ulang.

## Tipe utama

- `AnyDbInstance`: memiliki core Infra dan `worker_core_cnt` core pekerja; bertanggung jawab atas pemilihan core, broadcast invalidasi CDC berurutan, tagihan, dan antrean kontrol.
- `SessionHandle`: handle SQL tertanam `!Send`, terikat ke reactor saat ini. Statement dieksekusi melalui `anydb_parser -> anydb_plan -> anydb_exec`, tabel virtual disintesis oleh `anydb_sysview`, `EXPLAIN` dirender oleh `anydb_gen`; mendukung JOIN multi-tabel, `WHERE`, agregasi, fungsi window, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transaksi eksplisit, dan parameter protokol extended.
- `PgTenantAuth`: resolusi login dan admisi koneksi berdasarkan `TenantPlane`, dengan routing berurutan melalui TLS SNI, parameter `tenant`, `user@tenant`, dan tenant default, serta menerapkan batas jumlah koneksi di tiga lapisan tenant/database/role melalui `SYS_CONN_LEASE`.
- `EmbedSqlSession`: mengimplementasikan `SqlSessionSpi`, untuk `pg/server` menggerakkan langsung di koneksi PG Wire.
- `EmbedReplBackend`: mengimplementasikan `ReplBackend` dari `pg/repl`; slot dan watermark snapshot dilakukan secara atomik compare-and-put
- `UsageFlushMsg`: irisan penagihan `Copy`, dikirim dari inti kerja ke inti Infra melalui `hio::chan`.

## Pengendalian Fitur

Fitur `pg` mengaktifkan rantai eksekusi SQL lengkap, Tier-2, pencarian teks penuh, dan kemampuan partisi, serta menarik dependensi seperti `sql/*`, `anydb_fts`, `anydb_partition`; `mariadb`, `oracle`, dan `valkey` saat ini hanya mendaftarkan deskriptor `EngineModuleSpi` masing-masing dan tidak memperkenalkan tumpukan SQL.

Jika hanya memerlukan mesin non-PostgreSQL, gunakan `--no-default-features --features valkey` (atau `mariadb`, `oracle`): lapisan tertanam hanya mengekspos konfigurasi, deskripsi modul, metrik waktu berjalan, dan irisan penagihan; tipe SQL seperti `AnyDbInstance`, `EmbedSqlSession` tidak ikut dikompilasi.

## Konfigurasi

`AnyDbConfig` mencakup keyspace, pemilihan inti, work_mem, penyetelan TiKV 9, kompresi gRPC, cache AutoID, TLS, flush penagihan, dan placeholder lapisan dingin. Jika `pd_endpoint_li` kosong, klaster mock deterministik dalam proses digunakan; jika tidak kosong, terhubung ke PD, mengurai atau membuat keyspace, menemukan store, dan membangun klien TiKV yang nyata.

`tls_mode_explicit` mencatat apakah mode diberikan secara eksplisit oleh operator: hanya mode yang disimpulkan akan ditingkatkan menjadi `allow` jika sertifikat lengkap; `disabled` eksplisit tetap tidak berubah. `auto_create_keyspace` mengontrol apakah keyspace akan dibuat saat tidak ada.

Kendala utama:

- `default_tenant_timeout` hanyalah templat periode pembuatan untuk `CREATE TENANT`, default `0` berarti tanpa batas; pada waktu berjalan tidak ada batas keras timeout global apa pun.
- Timeout sesi diambil dari nilai non-nol terkecil di empat lapisan: tenant, basis data, peran, dan sesi; `SET ... = 0` maupun nilai yang sangat besar tidak dapat melampaui batas non-nol dari lapisan di atasnya.
- `autoid` default: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` default `None`.

## Semantik Eksekusi Pernyataan

- Satu `SimpleQuery` dapat berisi beberapa pernyataan: `execute_simple` mengeksekusi per pernyataan sesuai batas yang diberikan parser, mengembalikan output setiap pernyataan, dan berhenti pada kegagalan pertama. Kegagalan dalam transaksi eksplisit akan membatalkan transaksi saat ini dan memasuki status `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` memelihara kedalaman savepoint dalam transaksi saat ini; penggunaan di luar transaksi mengembalikan `25P01`; `BEGIN ISOLATION LEVEL ...` memulai transaksi sesuai level isolasi yang diminta, dan write skew pada transaksi serialisasi ditolak saat commit melalui validasi predikat serta mengembalikan `40001`.
- Portal yang tertunda akan mematerialisasi seluruh baris dan meng-cache saat `Execute` pertama; `Execute` berikutnya hanya memotong sesuai offset dan tidak akan memutar ulang DML. Timeout diperiksa sebelum pengikatan.
- CTE yang memodifikasi data terlebih dahulu mengeksekusi `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, mematerialisasi baris yang dikembalikan menjadi relasi `VALUES` sebelum mengeksekusi pernyataan utama; CTE modifikasi tanpa `RETURNING` tidak didukung. Dalam transaksi implisit, seluruh pernyataan di-commit dalam transaksi yang sama.
- Kursor SQL diwujudkan dalam transaksi oleh `DECLARE ... CURSOR FOR`, `FETCH`/`MOVE` mendukung `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD`, dan `BACKWARD`, sedangkan `CLOSE` menutup satu atau semua kursor; kursor yang tidak dipegang ditutup saat commit atau rollback, dan `WITH HOLD` mengembalikan `0A000`.
- Waktu pernyataan seperti `now()` dan `current_timestamp` tetap konsisten di semua baris dan ekspresi dalam satu pernyataan yang sama.
- DML yang tidak menggunakan `RETURNING` tetap menghasilkan `INSERT 0 N`, `UPDATE N`, dan `DELETE N` berdasarkan jumlah baris yang benar-benar terpengaruh.
- `ON CONFLICT DO UPDATE` hanya menimpa kolom yang ditentukan dalam `SET` dari baris yang berkonflik, dan `EXCLUDED` serta kolom tabel target dapat digunakan bersama dalam ekspresi; saat `anydb.on_conflict_defer_autoid` diaktifkan, konflik pada kunci primer dan indeks unik dideteksi terlebih dahulu, baru kemudian AutoID dialokasikan, dan kegagalan penulisan akan membatalkan alokasi terakhir. Jika target konflik yang sama terkena untuk kedua kalinya dalam perintah yang sama, akan dikembalikan `21000`. `DO UPDATE`, `DO SELECT`, dan `MERGE` masing-masing membawa pesan asli PostgreSQL.

## Kemampuan Tier-2

`SessionHandle` memproses sekumpulan pernyataan ekstensi sebelum planner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL`, dan `SELECT func()` tanpa parameter dikompilasi dan dieksekusi oleh `anydb_plpgsql`. Host saat ini hanya mengeksekusi alur kontrol, penetapan nilai, `RAISE`, dan ekspresi; SQL yang disematkan dalam badan fungsi akan mengembalikan `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` mendaftarkan deskriptor `anydb_trigger`. Sebelum dan sesudah `INSERT`/`UPDATE`/`DELETE`, trigger tingkat pernyataan `BEFORE`/`AFTER` dipicu sekali untuk setiap peristiwa. Protokol kueri sederhana dan kueri ekstensi menggunakan jalur trigger yang sama, sedangkan trigger tingkat baris dan transition table tetap memerlukan pipeline eksekutor baris.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` membuat direktori `anydb_partition`, dan `partition_for(table, key)` mengembalikan partisi fisik yang cocok.
- `to_tsvector(...) @@ to_tsquery(...)` dievaluasi langsung oleh `anydb_fts`. Parameternya dipisahkan berdasarkan koma di tingkat atas, sehingga koma di dalam string tidak akan dipisahkan. `LISTEN`/`UNLISTEN`/`NOTIFY` didistribusikan melalui tabel pendengar sesi di dalam mesin, dan `take_notification_li()` mengambil serta menyalurkannya. `NOTIFY` hanya dikirim saat transaksi di-commit; rollback atau kegagalan pernyataan akan membuang item yang tertunda. `rls_visible(table, cmd, ...)` menentukan keterlihatan baris menggunakan `RlsPolicy`/`RlsPlan`.

## Topologi dan Penutupan

`new()` memilih core melalui `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; jika `pin_cpu_li` tidak kosong, maka `Placement::PinList` digunakan. Kontainer terbatas yang menolak penempelan CPU akan mempertahankan core yang terpilih dan mencatat satu peringatan eksplisit.

`run_topology()` menggunakan `hio::run_each` untuk memulai `N + 1` thread yang ditempel secara nyata: setiap thread memanggil `pin_verify` di dalamnya. Core Infra mengumpulkan `CoreState` dari setiap core kerja, menyerahkan endpoint penerima yang dipisahkan dari `ChangeWatcher` ke core kerja yang bersangkutan, memadatkan irisan penagihan, dan memajukan titik aman GC pada klaster nyata. Setiap core kerja membuat mesinnya sendiri dan menjalankan siklus kerja yang disediakan oleh pemanggil.

Inti Infra secara eksklusif memiliki pipeline CDC katalog terurut, koordinasi GC, dan pemadatan penagihan; inti kerja tidak berbagi status bisnis yang dapat ditulis. `CdcPipeline` memproyeksikan perubahan yang telah di-commit menjadi `InvalidationKey` yang ringkas, dan `ChangeWatcher` mengirimkannya sesuai urutan commit ke handler invalidasi katalog, tenant, AutoID, dan partisi pada setiap inti kerja; saat antrean lingkar inti kerja penuh, perubahan digabungkan menjadi satu invalidasi penuh, lalu dikirimkan kembali setelah pulih, tanpa membuang paket secara diam-diam. Perakitan single-thread tertanam dan `run_topology` menggunakan set endpoint `ChangeWatcher` yang sama.

Slot singleton adalah penanda atomik tingkat proses: instans kedua dalam proses yang sama mengembalikan `Error::DuplicateInstance`, dan penanda dilepaskan setelah instans pertama dihancurkan. `shutdown()` berhenti menerima pekerjaan dan melepaskan penanda tersebut; tidak menghasilkan handle sisa.
