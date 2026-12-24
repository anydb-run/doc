# anydb

`anydb` adalah crate mesin tertanam anydb: ia menyusun "satu inti Infra/CDC/GC + N inti kerja SQL" di dalam proses, memanggil direktori, eksekutor, dan klien TiKV secara langsung, serta melewati pengodean/pendekodean PostgreSQL Wire.

Ini mengatasi dua kategori masalah:

- Aplikasi atau pengujian perlu menjalankan mesin SQL multi-tenant yang sesungguhnya dalam proses yang sama, tanpa menanggung overhead jaringan atau protokol;
- Daemon `anydbd` memerlukan fondasi runtime yang dapat digunakan kembali: pemilihan inti, pengikatan, penyebaran kegagalan lintas inti, agregasi penagihan, dan penutupan yang elegan semuanya dipusatkan di sini.

## Panduan Cepat

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Tambahkan 1 inti Infra, total 3 inti
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` hanya memiliki satu slot instans per thread. Pembuatan ulang akan mengembalikan `Error::DuplicateInstance`; instans baru hanya dapat dibuat setelah instans pertama dilepaskan.

## Tipe Inti

- `AnyDbInstance`: memiliki inti Infra dan `worker_core_cnt` inti kerja; bertanggung jawab atas pemilihan inti, penyebaran kegagalan CDC yang terurut, penagihan, serta antrean kontrol.
- `SessionHandle`: handle SQL tertanam `!Send` yang terikat pada Reactor saat ini. Pernyataan dieksekusi melalui `anydb_parser -> anydb_plan -> anydb_exec`; tabel virtual disintesis oleh `anydb_sysview`, sedangkan `EXPLAIN` dirender oleh `anydb_gen`. Mendukung JOIN multi-tabel, `WHERE`, agregasi, fungsi jendela, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transaksi eksplisit, serta parameter protokol ekstensi.
- `PgOrgAuth`: analisis login dan akses koneksi berbasis `OrgPlane`, melakukan perutean berdasarkan urutan TLS SNI, parameter `org`, `user@org`, dan tenant default, serta secara paksa menerapkan batasan koneksi pada tingkat tenant/database/role melalui `SYS_CONN_LEASE`.
- `EmbedSqlSession`: mengimplementasikan `SqlSessionSpi`, memungkinkan `pg/server` terhubung langsung melalui driver PG Wire.
- `EmbedReplBackend`: mengimplementasikan `ReplBackend` dalam `pg/repl`; slot dan level air tinggi snapshot menggunakan transaksi Percolator optimistis untuk implementasi compare-and-swap (CAS) atomik, dengan aliran perubahan yang berasal dari CDC pada ruang kunci yang sama.
- `UsageFlushMsg`: irisan penagihan `Copy` yang dikirim dari inti kerja ke inti Infra melalui `hio::chan`.

## Sakelar Fitur

Fitur `pg` dapat mengaktifkan tumpukan eksekusi SQL lengkap, Tier-2, pencarian teks lengkap, dan fitur partisi, serta memperkenalkan dependensi seperti `sql/*`, `anydb_fts`, dan `anydb_partition`; sedangkan `mariadb`, `oracle`, dan `valkey` saat ini hanya mendaftarkan deskriptor `EngineModuleSpi` masing-masing, tanpa memperkenalkan tumpukan SQL.

Jika hanya memerlukan mesin non-PostgreSQL, gunakan `--no-default-features --features valkey` (atau `mariadb`, `oracle`): dalam kondisi ini, lapisan tertanam hanya mengekspos konfigurasi, deskriptor modul, metrik runtime, dan irisan penagihan, sedangkan tipe SQL seperti `AnyDbInstance` dan `EmbedSqlSession` tidak akan dikompilasi.

## Konfigurasi

`AnyDbConfig` mencakup ruang kunci, pemilihan inti, memori kerja, penyesuaian TiKV 9, kompresi gRPC, cache AutoID, TLS, penulisan ulang penagihan, serta placeholder penyimpanan dingin. Ketika `pd_endpoint_li` kosong, klaster simulasi deterministik dalam proses akan digunakan; ketika tidak kosong, ia akan terhubung ke PD, menganalisis atau membuat ruang kunci, menemukan node penyimpanan, dan membangun klien TiKV yang sesungguhnya.

`tls_mode_explicit` digunakan untuk mencatat apakah mode ini ditentukan secara eksplisit oleh operator: ketika sertifikat tersedia, hanya mode yang disimpulkan akan ditingkatkan menjadi `allow`, sedangkan `disabled` yang ditentukan secara eksplisit tetap tidak berubah. `auto_create_keyspace` digunakan untuk mengontrol apakah ruang kunci akan dibuat secara otomatis jika tidak ada.

Kendala kunci:

- `default_org_timeout` hanya berfungsi sebagai templat saat `CREATE ORG` dibuat; nilai default `0` berarti tidak ada batasan. Tidak ada batas atas keras global untuk timeout pada saat runtime.
- Timeout sesi ditentukan oleh nilai terkecil yang tidak nol di setiap tingkat organisasi, database, role, dan sesi; `SET ... = 0` atau nilai yang terlalu besar tidak dapat menimpa batas atas tingkat induk yang tidak nol.
- Nilai default `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` defaultnya adalah `None`.

## Semantik Eksekusi Pernyataan

- `SimpleQuery` dapat berisi beberapa pernyataan: `execute_simple` mengeksekusi pernyataan-pernyataan ini satu per satu sesuai dengan pembatas yang disediakan oleh parser, mengembalikan output setiap pernyataan, dan berhenti pada kegagalan pertama. Kegagalan dalam transaksi eksplisit akan membatalkan transaksi saat ini dan masuk ke status `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` menjaga kedalaman titik simpan dalam transaksi saat ini; penggunaannya di luar transaksi akan mengembalikan `25P01`. `BEGIN ISOLATION LEVEL ...` memulai transaksi dengan tingkat isolasi yang diminta; deviasi tulis dalam transaksi serializable akan ditolak saat commit melalui validasi predikat, dan mengembalikan `40001`.
- Portal yang tertunda akan dimaterialisasi dan semua barisnya disimpan dalam cache saat `Execute` pertama kali dipanggil; panggilan `Execute` berikutnya hanya memotong hasil berdasarkan offset, tanpa memutar ulang DML. Timeout diperiksa sebelum pengikatan.
- CTE modifikasi data pertama-tama mengeksekusi `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, mematerialisasi baris yang dikembalikan sebagai relasi `VALUES`, lalu mengeksekusi pernyataan utama; CTE modifikasi tanpa `RETURNING` tidak didukung. Dalam transaksi implisit, seluruh pernyataan di-commit dalam transaksi yang sama.
- Kursor SQL diwujudkan dalam transaksi melalui `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` mendukung `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD`, dan `BACKWARD`. `CLOSE` menutup satu kursor atau semua kursor. Kursor yang tidak dipegang ditutup saat commit atau rollback. `WITH HOLD` mengembalikan `0A000`.
- Stempel waktu pernyataan (seperti `now()` dan `current_timestamp`) konsisten di seluruh baris dan ekspresi dalam satu pernyataan yang sama.
- DML tanpa `RETURNING` tetap menghasilkan `INSERT 0 N`, `UPDATE N`, dan `DELETE N` berdasarkan jumlah baris yang benar-benar terpengaruh.
- `ON CONFLICT DO UPDATE` hanya menimpa kolom dalam klausa `SET` dengan nilai dari baris konflik. Baik `EXCLUDED` maupun kolom tabel target dapat terlibat dalam perhitungan ekspresi. Ketika `anydb.on_conflict_defer_autoid` diaktifkan, konflik kunci primer dan indeks unik dideteksi terlebih dahulu sebelum AutoID dialokasikan. Kegagalan penulisan akan membatalkan alokasi AutoID terakhir. Akses kedua ke target konflik yang sama dalam satu perintah mengembalikan `21000`. `DO UPDATE`, `DO SELECT`, dan `MERGE` masing-masing membawa pesan kesalahan asli PostgreSQL.

## Kemampuan sekunder

`SessionHandle` memproses sejumlah pernyataan ekstensi sebelum planner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL`, dan `SELECT func()` tanpa parameter dikompilasi dan dieksekusi oleh `anydb_plpgsql`. Host saat ini hanya mengeksekusi alur kontrol, penetapan nilai, `RAISE`, dan ekspresi. SQL yang tertanam dalam badan fungsi akan mengembalikan `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` mendaftarkan deskriptor untuk `anydb_trigger`. Sebelum dan sesudah `INSERT`/`UPDATE`/`DELETE`, pemicu tingkat pernyataan `BEFORE`/`AFTER` dipicu sekali untuk setiap peristiwa. Protokol kueri sederhana dan protokol kueri ekstensif berbagi jalur pemicu yang sama. Pemicu tingkat baris dan pemicu tabel transisi masih memerlukan dukungan pipeline baris dari eksekutor.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` membuat sebuah direktori `anydb_partition`. `partition_for(table, key)` mengembalikan partisi fisik yang cocok.
- `to_tsvector(...) @@ to_tsquery(...)` dievaluasi langsung oleh `anydb_fts`. Parameter dipisahkan oleh koma di tingkat teratas; koma di dalam string tidak dianggap sebagai pemisah. `LISTEN`/`UNLISTEN`/`NOTIFY` didistribusikan melalui tabel pendengar sesi mesin. `take_notification_li()` mengambil dan mengirimkan notifikasi. `NOTIFY` hanya dikirim saat transaksi di-commit. Item tertunda dibuang saat rollback atau kegagalan pernyataan. `rls_visible(table, cmd, ...)` menggunakan `RlsPolicy`/`RlsPlan` untuk menentukan visibilitas baris.

## Topologi dan penutupan

`new()` memilih inti melalui `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Ketika `pin_cpu_li` tidak kosong, `Placement::PinList` digunakan. Jika pengikatan CPU ditolak dalam kontainer terbatas, inti yang dipilih dipertahankan dan sebuah log peringatan yang jelas dicatat.

`run_topology()` menggunakan `hio::run_each` untuk memulai `N + 1` thread terikat yang sebenarnya. Setiap thread secara internal memanggil `pin_verify`. Inti Infra mengumpulkan `CoreState` dari semua inti kerja, menyerahkan titik akhir penerima yang dipisahkan oleh `ChangeWatcher` ke inti kerja yang sesuai, menyelesaikan irisan penagihan, dan memajukan titik aman GC pada klaster nyata. Setiap inti kerja membangun mesinnya sendiri dan menjalankan loop kerja yang disediakan oleh pemanggil.

Inti Infra secara eksklusif mengelola pipeline CDC direktori terurut, koordinasi GC, dan penyelesaian tagihan. Inti kerja tidak berbagi status bisnis yang dapat ditulis. `CdcPipeline` memproyeksikan perubahan yang telah di-commit menjadi entri `InvalidationKey` yang ringkas. `ChangeWatcher` mendistribusikan entri sesuai urutan commit ke pemroses invalidasi direktori, organisasi, AutoID, dan partisi di setiap inti kerja. Ketika antrean melingkar suatu inti kerja penuh, pembaruan digabungkan menjadi satu notifikasi invalidasi penuh dan dikirim setelah pemulihan, tanpa hilang secara diam-diam. Assembly single-thread yang tertanam berbagi titik akhir `ChangeWatcher` yang sama dengan `run_topology`.

Slot singleton adalah flag atomik tingkat proses. Membuat instans kedua dalam proses yang sama akan mengembalikan `Error::DuplicateInstance`. Setelah instans pertama dilepaskan, flag tersebut ikut dihapus. `shutdown()` menghentikan penerimaan tugas dan melepaskan flag tersebut tanpa meninggalkan handle apa pun.
