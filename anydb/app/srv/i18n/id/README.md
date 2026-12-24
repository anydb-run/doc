# anydbd

`anydbd` adalah daemon layanan anydb: mengikat pendengar PostgreSQL di `N` inti kerja, dengan inti Infra terpisah yang menanggung CDC katalog, GC, dan penagihan, serta menyediakan endpoint manajemen Prometheus secara bersamaan.

Solusi ini ditujukan untuk skenario yang memerlukan layanan kompatibel PostgreSQL multi-organisasi pada satu mesin atau dalam kontainer. Setiap inti kerja mengikat listener `SO_REUSEPORT` miliknya sendiri, tanpa penjadwalan terpusat; setiap sesi hanya menjadi milik satu inti.

Start klaster nyata menggunakan `server::run_topology`: `anydb::run_topology` membangun topologi pengikatan `N + 1` (inti Infra + inti kerja), di mana setiap inti kerja mengikat listener sendiri, dan inti kerja pertama juga menampung ujung manajemen.

Saat beberapa fitur mesin diaktifkan bersamaan, selain mengikat pendengar PostgreSQL, inti kerja yang sama juga akan mengikat port default untuk mesin lainnya sesuai deskriptor `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`), dan semua protokol berbagi satu event loop `hio` yang sama. Penanganan protokol mesin non-PostgreSQL akan dihubungkan kemudian oleh crate layanan masing-masing; konfigurasi saat ini bertanggung jawab atas pendengaran, jumlah inti kerja, dan penutupan yang elegan.

Fitur `pg` mengaktifkan layanan Wire dan endpoint manajemen secara bersamaan; saat hanya `mariadb`, `oracle`, atau `valkey` yang diaktifkan, `serve` hanya mengikat port default mesin yang bersangkutan dan endpoint manajemen tidak tersedia. Setiap fitur tunggal dapat dikompilasi secara independen tanpa menarik tumpukan protokol yang tidak relevan.

## Manajemen Organisasi dan Grup Komputasi

Untuk penerapan khusus, atur `ANYDB_VALKEY_PLANE=sys` untuk membuka direktori organisasi, atau atur ke `usage` untuk membuka kueri penggunaan organisasi saat ini. Keduanya diterapkan secara terpisah dengan ruang kunci dan kredensial independen. `ANYDB_VALKEY_PASSWORD` wajib disediakan saat startup. Jika tujuan tidak diatur, listener biasa tidak menyediakan perintah-perintah ini. `SELECT` tidak dapat beralih tujuan. Lihat [antarmuka manajemen](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) untuk detail.

Status nonaktif organisasi disimpan di ruang kunci sistem. Ketika katalog PostgreSQL dan katalog sistem dipisahkan, node kerja juga berlangganan metadata organisasi dan memulihkan langganan sesuai progres masing-masing. Valkey menggunakan kembali aliran perubahan sistem. Setelah nonaktifan dikirim, setiap node baru menutup koneksi lama setelah menerima pemberitahuan. Akun manajemen dan akun baca penggunaan yang diterapkan secara terpisah perlu dicabut haknya secara terpisah.

Prototipe menggunakan format rekaman organisasi dan database baru. Saat beralih versi, gunakan ruang kunci kosong dan inisialisasi ulang grup komputasi serta izin akun. Layanan tidak memigrasikan data lama secara otomatis.

Atur `ANYDB_POLICY_SOCKET` dan `ANYDB_POLICY_PASSWORD` secara bersamaan agar inti kerja PostgreSQL dan Valkey dapat membaca database manajemen melalui soket lokal. Aktifkan terlebih dahulu akun baca-saja layanan dengan `anydb_admin::AdminExt::set_policy_password`. Variabel yang hilang atau kosong akan memicu kesalahan. Jika keduanya tidak diatur, grup default lokal digunakan dengan batas CPU 1 detik per permintaan.

Setiap inti kerja meng-cache batas waktu per organisasi dan pengguna yang terikat. Pengguna yang tidak terikat berada di grup baca-saja 1. Platform mengonfigurasi hash `group` dengan nomor grup numerik; akun organisasi bersifat baca-saja. Pembacaan pertama menggabungkan permintaan konkuren; saat cache terisi, tidak perlu menunggu database manajemen. Pengguna aktif memicu penyegaran latar belakang setelah cache mencapai 2,5 detik, dan wajib memperoleh nilai baru setelah 5 detik. Pengguna yang tidak aktif tidak memicu polling.

Pembacaan grup mencakup antrean dengan waktu tunggu maksimal 2 detik; waktu tunggu ini tidak dihitung dalam CPU layanan. Jika tidak ada kebijakan valid, eksekusi ditolak dan PostgreSQL akan membatalkan (rollback) transaksi yang terbuka. Permintaan yang sudah dimulai tetap menggunakan anggaran semula. Konfigurasi grup tidak mengubah izin database atau riwayat penggunaan.

## Plugin kustom

`ServerApp` secara default memuat semua ekstensi bawaan yang diaktifkan oleh fitur saat ini, dan dapat ditumpuk dengan ekstensi kustom. Plugin stateless diinstal secara otomatis saat startup melalui `with_auto_plugin`, sedangkan `with_plugin` hanya mendaftarkan ekstensi dan menunggu `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Contoh ekstensi kustom")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Plugin yang memiliki status internal inti seperti `Rc` atau `Cell` menggunakan `with_plugin_factory` atau `with_auto_plugin_factory`; closure pabrik diteruskan lintas inti, dan instans plugin itu sendiri tidak memerlukan `Send`, karena dibuat ulang oleh setiap inti kerja:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Contoh lengkap ada di `examples/custom_plugin.rs`.

Ekstensi bawaan yang tidak diperlukan dapat dihilangkan di `Cargo.toml` sambil tetap mempertahankan fitur mesin yang dibutuhkan:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Ekstensi dari `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, dan `hstore` yang diaktifkan akan disertakan; ekstensi yang tidak diaktifkan beserta dependensinya tidak akan masuk ke dalam biner.

## Build dan jalankan

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Mulai PD dan TiKV terlebih dahulu. Tentukan alamat PD melalui `--pd-endpoint-li` atau file konfigurasi. Layanan menganalisis ruang kunci melalui PD dan terhubung ke TiKV; saat membuat ruang kunci untuk pertama kalinya, aktifkan `--auto-create-keyspace`.

Untuk menghentikan proses, gunakan `SIGTERM` atau `SIGINT`: layanan berhenti menerima koneksi baru, koneksi idle ditutup setelah menerima `FATAL 57P01`; sesi yang masih aktif menunggu paling lama selama `--shutdown-grace-ms`, lalu dibatalkan dan sumber dayanya dipulihkan setelah timeout melalui token pembatalan.

`anydb_conn{state="active"|"idle"}` di `/metrics` diambil dari setiap `ServerStat` dan mencerminkan jumlah sesi aktif serta koneksi yang tertahan saat ini, bukan jumlah eksekusi pernyataan.

### Build Debug

Di dalam workspace, build pengembangan dan pengujian `anydb_srv` mengaktifkan optimisasi tingkat satu serta mempertahankan assert debug dan unwinding exception. Hal ini mengecilkan tabel unwinding tumpukan untuk build protokol penuh sehingga tidak melampaui rentang offset format unwinding kompak macOS.

Gunakan `cargo build -p anydb_srv --all-features --bin anydbd` untuk membangun sisi server, lalu jalankan `size -m target/debug/anydbd` untuk melihat ukuran `__eh_frame`.

## Baris perintah

- `--config <PATH>`: membaca file konfigurasi `.nt`.
- `--keyspace <NAME>`: nama keyspace API v2, default `anydb`.
- `--keyspace-id <24-BIT>`: pengidentifikasi keyspace secara eksplisit.
- `--auto-create-keyspace <true|false>`: membuat keyspace melalui PD API v2 jika tidak ada, default aktif; nilai `false` secara eksplisit menimpa default.
- `--worker-core-cnt <N>`: jumlah inti kerja SQL; ada 1 inti Infra tambahan.
- `--pin-cpu-li <0,2,4>`: daftar CPU yang diikat secara eksplisit.
- `--default-org-timeout <MS>`: Templat fase pembuatan untuk `CREATE ORG`; default `0` berarti tidak terbatas.
- `--tls-mode <disabled|allow|require>`: mode keamanan transmisi; `disabled` yang eksplisit tidak akan diubah menjadi `allow` oleh pasangan sertifikat.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: sertifikat dan kunci privat sisi server.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: alamat pendengaran plaintext dan TLS terpisah; keduanya aktif secara bersamaan.
- `--admin-listen <ADDR>`: alamat endpoint manajemen, default `127.0.0.1:9187`.
- `--pg-port <PORT>`: port dalam nama file socket lokal.
- `--uds-dir <DIR>`: direktori socket lokal; setelah diatur, akan mendengarkan tambahan `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: masa tenggang penutupan, default `30000`.
- `--grpc-compression <none|gzip>` serta `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: kompresi gRPC TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: cache AutoID.
- `--pd-endpoint-li <A,B>`: alamat PD yang dipisahkan koma.

Prioritas ditetapkan secara tetap: baris perintah > file `.nt` > bawaan internal.

## File konfigurasi

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 60000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` dan `autoid.max_entry` keduanya dapat digunakan, dan keduanya setara.

`default_org_timeout` hanya memengaruhi templat fase pembuatan ketika `CREATE ORG` tidak secara eksplisit memberikan batas; bukan batas keras saat runtime.

## Penulisan Penggunaan Berubah

`usage.flush_interval_ms` mengontrol interval penulisan penggunaan ke TiKV oleh latar belakang, default 60 detik. Kueri memeriksa batas CPU secara real-time per grup komputasi. Kedua konfigurasi ini independen.

Database layanan mengumpulkan nanodetik CPU thread berdasarkan ID pengguna yang stabil; pengguna yang tidak dapat diidentifikasi dicatat dalam kolom terpisah. Penyimpanan dihitung berdasarkan perubahan bersih lokal per proses; setiap menit diperiksa apakah delta mencapai 128 MB, dan sisanya dikirim pada menit ke-0 UTC. Direktori organisasi dan database khusus kueri penggunaan tidak terhubung ke antrean penagihan. Statistik diagnostik yang ditampilkan ujung manajemen per peran tidak lagi ditulis ke database penagihan.

Kolektor yang sama menggabungkan kenaikan dari semua organisasi dan mulai menghitung waktu setelah menerima entri pertama. Kueri berkelanjutan tidak menunda pengiriman. Saat tidak ada aktivitas, penggunaan database tidak ditulis; setiap node dari setiap mesin hanya memperbarui progres pengiriman pada menit ke-0. Pengiriman awal dicoba saat entri tertunda mencapai setengah kapasitas, saat flush eksplisit, atau saat shutdown normal. Satu flush dipartisi per ruang kunci target; jika gagal, nomor batch digunakan kembali untuk percobaan ulang.

Layanan PostgreSQL dengan satu event loop mengumpulkan kenaikan setiap 10 detik bersamaan dengan heartbeat dan memeriksa apakah tenggat telah tercapai. Dengan konfigurasi default, kenaikan yang baru saja melewatkan heartbeat mungkin harus menunggu sekitar 70 detik sebelum penulisan dimulai. Layanan multi-inti membangkitkan kolektor saat menerima kenaikan.

Saat shutdown PostgreSQL multi-inti, layanan menunggu inti kerja selesai dan menerima kenaikan sisa. Valkey menunggu pendaftaran sisi penulisan sebelum listener bisnis dimulai; saat shutdown normal, menunggu maksimal 1 detik untuk mengosongkan antrean. Setelah timeout, tetap mencoba mengirim data yang telah diterima dan mempertahankan status laporan hilang. Keluar tidak normal proses dapat kehilangan kenaikan yang belum dikirim. Memperpendek interval mengurangi

## Publikasikan penggunaan per basis data

Backend tepercaya memanggil `server::ledger::publish_database`, dengan meneruskan store penggunaan keyspaces bisnis, koneksi basis data penagihan, receipt aktivasi basis data yang telah diverifikasi melalui katalog, serta `end_hour`. Setiap basis data ditangani oleh satu tugas penerbitan secara berurutan berdasarkan waktu. Kueri biasa tidak terhubung ke basis data penagihan.

- `end_hour` adalah batas jam yang tidak termasuk dalam statistik. Akumulasi dilakukan per bulan kalender UTC, dan pukul nol pada hari pertama bulan berikutnya digunakan untuk penutupan buku bulan sebelumnya.
- Progress node dibaca secara otomatis dari snapshot TiKV engine bisnis. Node yang sedang didaftarkan, aktif, dan tidak melapor semuanya berpartisipasi dalam proses verifikasi. Penerbitan ditolak jika batas waktu permintaan melebihi waktu konfirmasi node terlama. Gunakan `TiKvUsageStore::source_progress` untuk melakukan investigasi. Penjadwalan otomatis di background dan perbaikan pelaporan yang terlewat masih menunggu integrasi.
- Pengguna default tetap mempertahankan nilai nol meskipun dalam keadaan idle. Penggunaan yang tidak teratribusi dicatat terpisah sebagai nomor pengguna nol. Agregat keseluruhan basis data dan rincian berasal dari satu pembacaan yang sama, sehingga tidak boleh dikenakan biaya ganda. Jika penerbitan gagal, coba ulang batch yang sama terlebih dahulu.

Jalankan `./app/admin/test.sh --ledger` di direktori root repositori. Memerlukan citra pengujian Docker, `valkey-server`, dan `valkey-cli`. Jalur program dapat ditentukan melalui `VALKEY_SERVER`. Skrip ini memulai TiKV dan Valkey sementara, memverifikasi replay dua node, kapasitas lintas bulan, penolakan laporan hilang, dan kueri hanya-baca, lalu membersihkan semuanya setelah keluar. Menentukan `ANYDB_TEST_PD` akan menggunakan kembali klaster pengujian eksternal dan mempertahankan data pengujian di dalamnya.

## Memverifikasi reclamation latar belakang Valkey

Jalankan `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test`, periksa apakah tugas yang menumpuk dapat dikosongkan setelah restart, apakah dapat segera dilanjutkan setelah batas tercapai pada setiap putaran, dan apakah pemindaian dapat dihentikan saat idle. Data dalam rentang kecil dihapus per kunci, sedangkan data dalam rentang besar dapat direclaim secara gabungan. Uji memverifikasi antrean yang menunggu reclamation; jumlah tugas yang telah diproses maupun penggunaan penyimpanan tidak dapat ditaksir dari jumlah penghapusan per segmen utuh.

## Antarmuka manajemen

- `GET /healthz`: pemeriksaan kesiapan, mengembalikan `ok`.
- `GET /livez`: pemeriksaan kelangsungan hidup, mengembalikan `ok`.
- `GET /metrics`: teks Prometheus, mencakup jumlah koneksi, latensi TSO, `slow_score` TiKV, latensi CDC, flush penagihan, fallback paging/bucket, resolusi kunci, retry Region, dan latensi replikasi. Jumlah koneksi dan hitungan permintaan berasal dari penghitung waktu nyata pada inti kerja, dan akan langsung berubah setelah kueri.

Setiap koneksi antarmuka manajemen diproses dalam tugas terpisah; pembacaan header permintaan memiliki batas waktu, jumlah konkurensi memiliki batas atas, dan klien lambat tidak akan memblokir `/metrics`, `/healthz`, atau `/livez`.

## Jaringan dan kernel

Listener mengaktifkan `SO_REUSEPORT` dan `TCP_DEFER_ACCEPT`, serta mengatur keep-alive dan `TCP_USER_TIMEOUT` seoptimal mungkin untuk koneksi. Hanya mengandalkan penyesuaian otomatis sysctl `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, tanpa membatasi `SO_RCVBUF`, guna menghindari penonaktifan penyesuaian otomatis jendela penerimaan.
