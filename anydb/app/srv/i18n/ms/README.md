# anydbd

`anydbd` ialah daemon perkhidmatan anydb: mengikat pendengar PostgreSQL pada `N` teras kerja, dengan teras Infra berasingan yang mengendalikan CDC katalog, GC dan pengebilan, serta menyediakan antara muka pengurusan Prometheus pada masa yang sama.

Ia ditujukan untuk senario yang memerlukan perkhidmatan serasi PostgreSQL berbilang penyewa dijalankan pada satu mesin atau dalam bekas. Setiap teras kerja mengikat pendengar `SO_REUSEPORT`nya sendiri tanpa penjadual pusat; setiap sesi hanya tergolong dalam satu teras.

Permulaan kluster sebenar melalui `server::run_topology`: `anydb::run_topology` membina topologi pengikatan `N + 1` (teras Infra + teras kerja), setiap teras kerja mengikat pendengarnya sendiri, teras kerja pertama turut mengendalikan antara muka pengurusan. Konfigurasi `--mock` masih menggunakan `serve` berbenang tunggal untuk membolehkan ujian deterministik dijalankan secara langsung.

Apabila beberapa ciri enjin diaktifkan serentak, selain mengikat pendengar PostgreSQL, teras kerja yang sama juga mengikat port lalai untuk enjin lain mengikut deskriptor `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`), dan semua protokol berkongsi gelung peristiwa `hio` yang sama. Pengendalian protokol untuk enjin bukan PostgreSQL akan disepadukan kemudian oleh crate perkhidmatan masing-masing; pemasangan semasa bertanggungjawab untuk pendengaran, bilangan teras kerja dan penutupan yang teratur.

Ciri `pg` mengaktifkan perkhidmatan Wire dan antara muka pengurusan serentak; apabila hanya `mariadb`, `oracle` atau `valkey` diaktifkan, `serve` hanya mengikat port lalai enjin yang sepadan dan antara muka pengurusan tidak tersedia. Setiap ciri tunggal boleh dikompil secara bebas tanpa menarik timbunan protokol yang tidak berkaitan.

## Pemalam tersuai

`ServerApp` secara lalai memuatkan semua sambungan terbina dalam yang diaktifkan oleh ciri semasa, dan boleh menambah sambungan tersuai di atasnya. Pemalam tanpa keadaan dipasang secara automatik semasa permulaan oleh `with_auto_plugin`, manakala `with_plugin` hanya mendaftar sambungan dan menunggu `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Contoh sambungan tersuai")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Pemalam yang menyimpan keadaan dalam teras seperti `Rc` atau `Cell` menggunakan `with_plugin_factory` atau `with_auto_plugin_factory`. Penutupan kilang dihantar merentasi teras, dan instans pemalam itu sendiri tidak memerlukan `Send`; ia dibina semula oleh setiap teras kerja:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Contoh lengkap terdapat dalam `examples/custom_plugin.rs`.

Sambungan terbina dalam yang tidak diperlukan boleh dibuang dalam `Cargo.toml` sambil mengekalkan ciri enjin yang diperlukan:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Hanya sambungan yang diaktifkan daripada `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` dan `hstore` akan disertakan; sambungan yang tidak diaktifkan serta kebergantungannya tidak akan dimasukkan ke dalam fail binari.

## Pembinaan dan pelaksanaan

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` menggunakan kluster deterministik dalam proses, sesuai untuk pembangunan dan ujian penyepaduan. Tanpa parameter ini, ia membaca `--pd-endpoint-li`, menghuraikan keyspace melalui PD, menemui store dan membina klien TiKV sebenar.

Gunakan `SIGTERM` atau `SIGINT` untuk menghentikan proses: perkhidmatan berhenti menerima sambungan baharu, sambungan lengang ditutup selepas menerima `FATAL 57P01`; sesi yang masih aktif menunggu sehingga tempoh `--shutdown-grace-ms`, dan selepas tamat tempoh, ia dibatalkan dan sumbernya dipulihkan melalui token pembatalan.

`anydb_conn{state="active"|"idle"}` pada `/metrics` diambil daripada setiap `ServerStat` dan mencerminkan bilangan sesi serta sambungan yang ditangguhkan pada masa ini, bukannya bilangan pelaksanaan pernyataan.

## Baris perintah

- `--config <PATH>`: membaca fail konfigurasi `.nt`.
- `--keyspace <NAME>`: nama keyspace API v2, lalai `anydb`.
- `--keyspace-id <24-BIT>`: pengecam keyspace secara eksplisit.
- `--auto-create-keyspace <true|false>`: mencipta keyspace melalui PD API v2 jika ia tidak wujud, diaktifkan secara lalai; nilai `false` yang eksplisit akan mengatasi nilai lalai.
- `--worker-core-cnt <N>`: bilangan teras kerja SQL; terdapat juga 1 teras Infra.
- `--pin-cpu-li <0,2,4>`: senarai pengikatan CPU secara eksplisit.
- `--default-tenant-timeout <MS>`: templat tempoh masa untuk `CREATE TENANT`, lalai `0` bermakna tiada had.
- `--tls-mode <disabled|allow|require>`: mod keselamatan penghantaran; `disabled` yang eksplisit tidak akan diubah kepada `allow` oleh padanan sijil.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: sijil dan kunci peribadi pelayan.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: alamat pendengaran teks biasa dan TLS berasingan; kedua-duanya aktif serentak.
- `--admin-listen <ADDR>`: alamat antara muka pengurusan, lalai `127.0.0.1:9187`.
- `--pg-port <PORT>`: port dalam nama fail soket tempatan.
- `--uds-dir <DIR>`: direktori soket tempatan; selepas ditetapkan, ia turut mendengar `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: tempoh budi penutupan, lalai `30000`.
- `--grpc-compression <none|gzip>` serta `--grpc-gzip-level`, `--grpc-compress-min-byte` dan `--grpc-max-decode-byte`: pemampatan gRPC TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: cache AutoID.
- `--pd-endpoint-li <A,B>`: alamat PD yang dipisahkan koma.
- `--mock`: menggunakan kluster deterministik dalam proses.

Keutamaan ditetapkan secara tetap: baris perintah > fail `.nt` > tetapan lalai terbina dalam.

## Fail konfigurasi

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

`autoid.max_entries` dan `autoid.max_entry` kedua-duanya boleh digunakan, dan kedua-duanya setara.

`default_tenant_timeout` hanya mempengaruhi templat tempoh penciptaan apabila had tidak dinyatakan secara eksplisit dalam `CREATE TENANT`, bukannya had keras semasa waktu operasi.

## Antara muka pengurusan

- `GET /healthz`: pemeriksaan kesediaan, mengembalikan `ok`.
- `GET /livez`: pemeriksaan ketersediaan, mengembalikan `ok`.
- `GET /metrics`: teks Prometheus, termasuk bilangan sambungan, kependaman TSO, `slow_score` TiKV, kependaman CDC, penulisan semula pengebilan, penurunan taraf paging/bucket, penghuraian kunci, percubaan semula Region dan kependaman replikasi. Bilangan sambungan dan kiraan permintaan diperoleh daripada pembilang masa nyata teras kerja, dan nilainya akan berubah serta-merta selepas pertanyaan dibuat.

Setiap sambungan antara muka pengurusan diproses dalam tugasan berasingan. Bacaan pengepala mempunyai had masa tamat, bilangan serentak mempunyai had atas, dan klien yang perlahan tidak akan menyekat `/metrics`, `/healthz` atau `/livez`.

## Rangkaian dan kernel

Penyenggara mengaktifkan `SO_REUSEPORT` dan `TCP_DEFER_ACCEPT`, serta menetapkan keep-alive dan `TCP_USER_TIMEOUT` secara terbaik untuk sambungan. Ia hanya bergantung pada penalaan automatik sysctl `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, tanpa mengekang `SO_RCVBUF`, bagi mengelakkan penutupan penalaan automatik tetingkap penerimaan.
