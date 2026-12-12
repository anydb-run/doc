# anydbd

`anydbd` adalah daemon layanan anydb: mengikat pendengar PostgreSQL di `N` inti kerja, dengan inti Infra terpisah yang menanggung CDC katalog, GC, dan penagihan, serta menyediakan endpoint manajemen Prometheus secara bersamaan.

Ini ditujukan untuk skenario yang memerlukan layanan kompatibel PostgreSQL multi-tenant di satu mesin atau dalam kontainer. Setiap inti kerja mengikat pendengar `SO_REUSEPORT` miliknya sendiri, tanpa penjadwalan terpusat; setiap sesi hanya menjadi milik satu inti.

Startup klaster nyata menggunakan `server::run_topology`: `anydb::run_topology` membangun topologi pengikatan `N + 1` (inti Infra + inti kerja), setiap inti kerja mengikat pendengarnya sendiri, dan inti kerja pertama juga menanggung endpoint manajemen. Konfigurasi `--mock` tetap menggunakan `serve` single-thread, untuk pengujian deterministik yang didorong langsung.

Saat beberapa fitur mesin diaktifkan bersamaan, selain mengikat pendengar PostgreSQL, inti kerja yang sama juga akan mengikat port default untuk mesin lainnya sesuai deskriptor `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`), dan semua protokol berbagi satu event loop `hio` yang sama. Penanganan protokol mesin non-PostgreSQL akan dihubungkan kemudian oleh crate layanan masing-masing; konfigurasi saat ini bertanggung jawab atas pendengaran, jumlah inti kerja, dan penutupan yang elegan.

Fitur `pg` mengaktifkan layanan Wire dan endpoint manajemen secara bersamaan; saat hanya `mariadb`, `oracle`, atau `valkey` yang diaktifkan, `serve` hanya mengikat port default mesin yang bersangkutan dan endpoint manajemen tidak tersedia. Setiap fitur tunggal dapat dikompilasi secara independen tanpa menarik tumpukan protokol yang tidak relevan.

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
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` menggunakan klaster deterministik dalam proses, cocok untuk pengembangan dan pengujian integrasi. Tanpa parameter ini, program membaca `--pd-endpoint-li`, lalu mengurai keyspace melalui PD, menemukan store, dan membangun klien TiKV yang nyata.

Untuk menghentikan proses, gunakan `SIGTERM` atau `SIGINT`: layanan berhenti menerima koneksi baru, koneksi idle ditutup setelah menerima `FATAL 57P01`; sesi yang masih aktif menunggu paling lama selama `--shutdown-grace-ms`, lalu dibatalkan dan sumber dayanya dipulihkan setelah timeout melalui token pembatalan.

`anydb_conn{state="active"|"idle"}` di `/metrics` diambil dari setiap `ServerStat` dan mencerminkan jumlah sesi aktif serta koneksi yang tertahan saat ini, bukan jumlah eksekusi pernyataan.

## Baris perintah

- `--config <PATH>`: membaca file konfigurasi `.nt`.
- `--keyspace <NAME>`: nama keyspace API v2, default `anydb`.
- `--keyspace-id <24-BIT>`: pengidentifikasi keyspace secara eksplisit.
- `--auto-create-keyspace <true|false>`: membuat keyspace melalui PD API v2 jika tidak ada, default aktif; nilai `false` secara eksplisit menimpa default.
- `--worker-core-cnt <N>`: jumlah inti kerja SQL; ada 1 inti Infra tambahan.
- `--pin-cpu-li <0,2,4>`: daftar CPU yang diikat secara eksplisit.
- `--default-tenant-timeout <MS>`: template periode pembuatan untuk `CREATE TENANT`, default `0` berarti tidak terbatas.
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
- `--mock`: menggunakan klaster deterministik dalam proses.

Prioritas ditetapkan secara tetap: baris perintah > file `.nt` > bawaan internal.

## File konfigurasi

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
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
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` dan `autoid.max_entry` keduanya dapat digunakan, dan keduanya setara.

`default_tenant_timeout` hanya memengaruhi templat periode pembuatan saat `CREATE TENANT` tidak secara eksplisit menentukan batas, bukan batas keras saat runtime.

## Antarmuka manajemen

- `GET /healthz`: pemeriksaan kesiapan, mengembalikan `ok`.
- `GET /livez`: pemeriksaan kelangsungan hidup, mengembalikan `ok`.
- `GET /metrics`: teks Prometheus, mencakup jumlah koneksi, latensi TSO, `slow_score` TiKV, latensi CDC, flush penagihan, fallback paging/bucket, resolusi kunci, retry Region, dan latensi replikasi. Jumlah koneksi dan hitungan permintaan berasal dari penghitung waktu nyata pada inti kerja, dan akan langsung berubah setelah kueri.

Setiap koneksi antarmuka manajemen diproses dalam tugas terpisah; pembacaan header permintaan memiliki batas waktu, jumlah konkurensi memiliki batas atas, dan klien lambat tidak akan memblokir `/metrics`, `/healthz`, atau `/livez`.

## Jaringan dan kernel

Listener mengaktifkan `SO_REUSEPORT` dan `TCP_DEFER_ACCEPT`, serta mengatur keep-alive dan `TCP_USER_TIMEOUT` seoptimal mungkin untuk koneksi. Hanya mengandalkan penyesuaian otomatis sysctl `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, tanpa membatasi `SO_RCVBUF`, guna menghindari penonaktifan penyesuaian otomatis jendela penerimaan.
