# anydbd

`anydbd` ialah daemon perkhidmatan anydb: mengikat pendengar PostgreSQL pada `N` teras kerja, dengan teras Infra berasingan yang mengendalikan CDC katalog, GC dan pengebilan, serta menyediakan antara muka pengurusan Prometheus pada masa yang sama.

Ia ditujukan untuk senario yang memerlukan perkhidmatan serasi PostgreSQL bagi beberapa organisasi dijalankan pada satu mesin atau dalam kontena. Setiap teras kerja diikat kepada penstrim `SO_REUSEPORT` miliknya sendiri, tanpa penjadual pusat; setiap sesi hanya tergolong dalam satu teras.

Permulaan kluster sebenar melalui `server::run_topology`: `anydb::run_topology` membina topologi ikatan `N + 1` (teras Infra + teras kerja), dengan setiap teras kerja diikat kepada penstrimnya sendiri, dan teras kerja pertama turut mengendalikan bahagian pengurusan.

Apabila beberapa ciri enjin diaktifkan serentak, selain mengikat pendengar PostgreSQL, teras kerja yang sama juga mengikat port lalai untuk enjin lain mengikut deskriptor `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`), dan semua protokol berkongsi gelung peristiwa `hio` yang sama. Pengendalian protokol untuk enjin bukan PostgreSQL akan disepadukan kemudian oleh crate perkhidmatan masing-masing; pemasangan semasa bertanggungjawab untuk pendengaran, bilangan teras kerja dan penutupan yang teratur.

Ciri `pg` mengaktifkan perkhidmatan Wire dan antara muka pengurusan serentak; apabila hanya `mariadb`, `oracle` atau `valkey` diaktifkan, `serve` hanya mengikat port lalai enjin yang sepadan dan antara muka pengurusan tidak tersedia. Setiap ciri tunggal boleh dikompil secara bebas tanpa menarik timbunan protokol yang tidak berkaitan.

## Pengurusan organisasi dan kumpulan pengiraan

Untuk penggunaan khusus, tetapkan `ANYDB_VALKEY_PLANE=sys` untuk membuka direktori organisasi, atau set `usage` untuk membuka pertanyaan penggunaan organisasi ini. Kedua-duanya digunakan secara berasingan dengan ruang kunci dan kredensial yang bebas. Semasa permulaan, `ANYDB_VALKEY_PASSWORD` mesti disediakan. Jika tujuan tidak ditetapkan, penstrim biasa tidak menyediakan perintah ini. `SELECT` tidak boleh menukar tujuan. Rujuk [Antara muka pengurusan](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) untuk butiran lanjut.

Status penyahaktifan organisasi disimpan dalam ruang kunci sistem. Apabila direktori PostgreSQL dan direktori sistem diasingkan, nod kerja melanggan metadata organisasi secara tambahan dan menyambung semula langganan mengikut kemajuan masing-masing. Valkey menggunakan semula aliran perubahan sistem. Selepas penyahaktifan dihantar, setiap nod akan menutup sambungan lama selepas menerima pemberitahuan. Akaun pengurusan dan akaun bacaan penggunaan yang digunakan secara berasingan perlu dibatalkan kebenaran secara berasingan.

Prototaip menggunakan format rekod organisasi dan pangkalan data yang baharu. Apabila menukar versi, ruang kunci kosong digunakan untuk memulakan semula kumpulan pengiraan dan kebenaran akaun. Perkhidmatan tidak memindahkan data lama secara automatik.

Tetapkan `ANYDB_POLICY_SOCKET` dan `ANYDB_POLICY_PASSWORD` serentak supaya teras kerja PostgreSQL dan Valkey dapat membaca pustaka pengurusan melalui soket tempatan. Mula-mula, gunakan `anydb_admin::AdminExt::set_policy_password` untuk mengaktifkan akaun baca-sahaja perkhidmatan. Jika salah satu pemboleh ubah hilang atau kosong, ralat akan dilaporkan. Jika kedua-duanya tidak ditetapkan, kumpulan lalai tempatan akan digunakan, dengan had masa CPU 1 saat bagi setiap permintaan.

Setiap teras kerja menyimpan cache tempoh masa mengikut organisasi dan pengguna yang telah diikat. Pengguna yang tidak diikat tergolong dalam kumpulan baca-sahaja 1. Platform menggunakan nombor kumpulan digital untuk mengkonfigurasi cincangan `group`, dan akaun organisasi hanya boleh dibaca. Bacaan pertama menggabungkan permintaan serentak; jika cache berjaya, tiada perlu menunggu pustaka pengurusan. Pengguna aktif mencetuskan penyegaran latar belakang selepas cache mencapai 2.5 saat, dan selepas 5 saat mesti mendapatkan nilai baharu. Pengguna tidak aktif tidak mencetuskan pertanyaan berkala.

Bacaan kumpulan termasuk penantian dalam baris giliran sehingga 2 saat; masa menunggu ini tidak dikira dalam CPU perniagaan. Jika tiada polisi yang sah, pelaksanaan ditolak, dan PostgreSQL akan menggulung balik transaksi yang telah dibuka. Permintaan yang sudah bermula terus menggunakan bajet asal. Konfigurasi kumpulan tidak mengubah kebenaran pustaka atau penggunaan sejarah.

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
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Mula-mula, jalankan PD dan TiKV. Tentukan alamat PD melalui `--pd-endpoint-li` atau fail konfigurasi. Perkhidmatan menghurai ruang kunci melalui PD dan menyambung ke TiKV; semasa mencipta ruang kunci buat kali pertama, `--auto-create-keyspace` mesti diaktifkan.

Gunakan `SIGTERM` atau `SIGINT` untuk menghentikan proses: perkhidmatan berhenti menerima sambungan baharu, sambungan lengang ditutup selepas menerima `FATAL 57P01`; sesi yang masih aktif menunggu sehingga tempoh `--shutdown-grace-ms`, dan selepas tamat tempoh, ia dibatalkan dan sumbernya dipulihkan melalui token pembatalan.

`anydb_conn{state="active"|"idle"}` pada `/metrics` diambil daripada setiap `ServerStat` dan mencerminkan bilangan sesi serta sambungan yang ditangguhkan pada masa ini, bukannya bilangan pelaksanaan pernyataan.

### Binaan nyahpepijat

Dalam ruang kerja, binaan pembangunan dan ujian `anydb_srv` mengaktifkan pengoptimuman tahap satu, sambil mengekalkan penegasan nyahpepijat dan pengembangan pengecualian. Ini membolehkan mengurangkan saiz jadual pengembangan timbunan bagi binaan protokol penuh, agar tidak melebihi julat ofset format pengembangan padat macOS.

Gunakan `cargo build -p anydb_srv --all-features --bin anydbd` untuk membina bahagian pelayan, kemudian jalankan `size -m target/debug/anydbd` untuk melihat saiz `__eh_frame`.

## Baris perintah

- `--config <PATH>`: membaca fail konfigurasi `.nt`.
- `--keyspace <NAME>`: nama keyspace API v2, lalai `anydb`.
- `--keyspace-id <24-BIT>`: pengecam keyspace secara eksplisit.
- `--auto-create-keyspace <true|false>`: mencipta keyspace melalui PD API v2 jika ia tidak wujud, diaktifkan secara lalai; nilai `false` yang eksplisit akan mengatasi nilai lalai.
- `--worker-core-cnt <N>`: bilangan teras kerja SQL; terdapat juga 1 teras Infra.
- `--pin-cpu-li <0,2,4>`: senarai pengikatan CPU secara eksplisit.
- `--default-org-timeout <MS>`: Templat tempoh masa semasa penciptaan `CREATE ORG`, nilai lalai `0` bermakna tiada had.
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

Keutamaan ditetapkan secara tetap: baris perintah > fail `.nt` > tetapan lalai terbina dalam.

## Fail konfigurasi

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

`autoid.max_entries` dan `autoid.max_entry` kedua-duanya boleh digunakan, dan kedua-duanya setara.

`default_org_timeout` hanya mempengaruhi templat tempoh masa penciptaan apabila had tidak dinyatakan secara jelas dalam `CREATE ORG`, dan bukan had keras semasa pelaksanaan.

## Penulisan pukal penggunaan

`usage.flush_interval_ms` mengawal selang masa latar belakang untuk menulis penggunaan ke TiKV, nilai lalai 60 saat. Pertanyaan memeriksa had masa CPU mengikut kumpulan pengiraan secara masa nyata. Kedua-dua konfigurasi ini bebas.

Pustaka perniagaan mengumpul nanosaat CPU bebenang mengikut nombor pengguna yang stabil; pengguna yang tidak dapat dikenal pasti disenaraikan secara berasingan. Storan dikira berdasarkan perubahan bersih tempatan bagi setiap proses, dan disemak setiap minit sama ada penambahan atau pengurangan telah mencapai 128 MB; baki dihantar pada permulaan jam UTC. Direktori organisasi dan pustaka khas untuk pertanyaan penggunaan tidak disambungkan ke baris giliran pengebilan. Statistik diagnostik yang dipaparkan oleh bahagian pengurusan mengikut peranan tidak lagi ditulis ke pustaka pengebilan.

Pengumpul yang sama menggabungkan peningkatan bagi setiap organisasi dan mula mengira masa selepas menerima rekod pertama. Pertanyaan berterusan tidak menangguhkan penghantaran. Apabila tidak aktif, penggunaan pangkalan data tidak ditulis; setiap nod bagi setiap enjin hanya mengemas kini kemajuan penghantaran pada permulaan jam. Apabila entri yang tertunda mencapai separuh kapasiti, semasa penyegaran eksplisit, atau semasa penutupan biasa, penghantaran dicuba lebih awal. Setiap penyegaran dibahagikan kepada blok mengikut ruang kunci sasaran; jika gagal, nombor kelompok digunakan semula untuk percubaan semula.

Perkhidmatan PostgreSQL dengan satu gelung peristiwa tunggal mengumpul peningkatan setiap 10 saat bersama isyarat jantung dan memeriksa sama ada tempoh masa telah tamat. Di bawah konfigurasi lalai, peningkatan yang baru terlepas isyarat jantung mungkin perlu menunggu sehingga kira-kira 70 saat sebelum mula ditulis. Perkhidmatan berbilang teras membangkitkan pengumpul apabila menerima peningkatan.

Apabila PostgreSQL berbilang teras ditutup, ia menunggu teras kerja selesai dan menerima baki peningkatan. Valkey menunggu bahagian penulisan mendaftar sebelum penstrim perniagaan bermula; semasa penutupan biasa, ia menunggu sehingga 1 saat untuk mengosongkan baris giliran. Jika masa tamat, ia masih akan cuba menghantar data yang telah diterima dan mengekalkan status laporan hilang. Penutupan proses secara tidak normal mungkin menyebabkan peningkatan yang belum dihantar hilang. Memendekkan selang masa boleh mengurangkan tetingkap risiko semasa operasi normal, tetapi juga meningkatkan bilangan penulisan.

## Penerbitan penggunaan setiap pangkalan data

Latar belakang yang dipercayai memanggil `server::ledger::publish_database`, dengan menghantar storan penggunaan bagi ruang kunci perniagaan, sambungan ke pustaka pengebilan, resit pembukaan pustaka yang telah disahkan oleh direktori, dan `end_hour`. Setiap pustaka diproses oleh satu tugas penerbitan mengikut urutan masa. Pertanyaan biasa tidak menyambung ke pustaka pengebilan.

- `end_hour` ialah jam akhir yang tidak termasuk dalam statistik. Pengumpulan dibuat mengikut bulan kalendar UTC, dan jam 12:00 pagi pada hari pertama bulan berikutnya digunakan untuk penutupan akaun bulan sebelumnya.
- Baca kemajuan nod secara automatik daripada titik tangkap TiKV enjin perniagaan. Nod yang sedang mendaftar, aktif, dan hilang laporan semuanya mengambil bahagian dalam semakan. Jika masa tamat permintaan melebihi masa pengesahan nod yang paling lambat, penerbitan ditolak. Gunakan `TiKvUsageStore::source_progress` untuk menyiasat. Penjadualan automatik latar belakang dan pemulihan laporan hilang masih belum disepadukan.
- Pengguna lalai mengekalkan nilai sifar walaupun tidak aktif. Penggunaan yang tidak tergolong dalam mana-mana kumpulan disenaraikan secara berasingan dengan nombor pengguna sifar. Ringkasan dan butiran seluruh pustaka berasal daripada bacaan yang sama, jadi tidak boleh dikutip dua kali. Jika penerbitan gagal, kelompok yang sama dicuba semula terlebih dahulu.

Jalankan `./app/admin/test.sh --ledger` dalam direktori akar repositori. Imej ujian Docker, `valkey-server` dan `valkey-cli` diperlukan. Laluan program boleh ditentukan melalui `VALKEY_SERVER`. Skrip ini memulakan TiKV dan Valkey sementara, mengesahkan main semula dwi-nod, kapasiti rentas bulan, penolakan laporan yang hilang dan pertanyaan baca-sahaja, kemudian membersihkannya selepas tamat. Menetapkan `ANYDB_TEST_PD` akan menggunakan semula kluster ujian luaran dan mengekalkan data ujian di dalamnya.

## Sahkan pemulihan latar belakang Valkey

Jalankan `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test`, periksa sama ada tugas tertunggak dapat dikosongkan selepas but semula, sama ada proses boleh terus serta-merta selepas setiap pusingan mencapai had maksimum, dan sama ada imbasan boleh dihentikan semasa tempoh lengang. Data berskala kecil dipadam kunci demi kunci; data berskala besar boleh digabungkan untuk pemulihan. Ujian ini mengesahkan barisan tunggu pemulihan — bilangan tugas yang diproses atau penggunaan storan tidak boleh disimpulkan daripada bilangan pemadaman segmen keseluruhan.

## Antara muka pengurusan

- `GET /healthz`: pemeriksaan kesediaan, mengembalikan `ok`.
- `GET /livez`: pemeriksaan ketersediaan, mengembalikan `ok`.
- `GET /metrics`: teks Prometheus, termasuk bilangan sambungan, kependaman TSO, `slow_score` TiKV, kependaman CDC, penulisan semula pengebilan, penurunan taraf paging/bucket, penghuraian kunci, percubaan semula Region dan kependaman replikasi. Bilangan sambungan dan kiraan permintaan diperoleh daripada pembilang masa nyata teras kerja, dan nilainya akan berubah serta-merta selepas pertanyaan dibuat.

Setiap sambungan antara muka pengurusan diproses dalam tugasan berasingan. Bacaan pengepala mempunyai had masa tamat, bilangan serentak mempunyai had atas, dan klien yang perlahan tidak akan menyekat `/metrics`, `/healthz` atau `/livez`.

## Rangkaian dan kernel

Penyenggara mengaktifkan `SO_REUSEPORT` dan `TCP_DEFER_ACCEPT`, serta menetapkan keep-alive dan `TCP_USER_TIMEOUT` secara terbaik untuk sambungan. Ia hanya bergantung pada penalaan automatik sysctl `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, tanpa mengekang `SO_RCVBUF`, bagi mengelakkan penutupan penalaan automatik tetingkap penerimaan.
