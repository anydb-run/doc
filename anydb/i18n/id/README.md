<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/id/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/id/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/id/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/id/mobile.24.svg" width="100%" alt="Klik untuk mencoba AnyDB, basis data terdistribusi multi-protokol" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB adalah basis data multi-protokol yang sepenuhnya ditulis dalam Rust, dibangun di atas antarmuka penyimpanan kunci-nilai terpadu, runtime bebas kunci dengan berbagi inti tunggal, serta mesin penyimpanan lokal berdensitas tinggi.

Protokol-protolok tersebut diintegrasikan ke dalam mesin penyimpanan terpadu, multi-tenant, dan dasar metring penggunaan, sehingga tidak perlu memelihara instans terpisah untuk setiap mesin. Mendukung penskalaan mulus serta penghentian jutaan koneksi idle melalui dehidrasi.

Selain dapat dijalankan sebagai database utama yang berdiri sendiri, AnyDB juga dapat langsung dipasang sebagai replika dari database utama PostgreSQL (PG) atau Valkey (Redis) yang sudah ada, untuk pencadangan lintas lokasi, pelepasan beban analisis baca-saja, serta migrasi inkremental. Kemampuan serupa untuk MariaDB dan Oracle masih berada dalam peta jalan.

## Dukungan Protokol

PostgreSQL dan Valkey diaktifkan secara default di sisi server, dan dapat diatur sesuai kebutuhan melalui flag fitur Cargo. MariaDB dan Oracle tidak termasuk dalam set fitur default, sehingga perlu diaktifkan secara eksplisit. Setiap protokol mendengarkan port independen dan mengisolasi interval data eksklusifnya melalui prefiks key space, sehingga satu instans dapat menampung banyak workspace tanpa saling mengganggu.

- PostgreSQL (`pg`, diaktifkan secara default, port default `5432`): Protokol PostgreSQL 19 dan replikasi logika dua arah berbasis `pgoutput`.
- Valkey (`valkey`, diaktifkan secara default, port default `6379`): Protokol Valkey 9.2 (default RESP2, upgrade ke RESP3 melalui `HELLO 3`), Lua 5.1/fungsi (default RESP2, aktifkan RESP3 melalui `setresp(3)`), serta replikasi `PSYNC2`/AOF.
- MariaDB (`mariadb`, dinonaktifkan secara default, roadmap, port default `3306`): Protokol MariaDB 13.2 dan replikasi Binlog dua arah.
- Oracle (`oracle`, dinonaktifkan secara default, roadmap, port default `1521`): Semantik berbasis [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokol TNS, dan alur perubahan logika.

Uji regresi ujung-ke-ujung yang mencakup kompatibilitas dengan alur kerja inti aplikasi sumber terbuka dan alat manajemen, lihat [compat](https://atomgit.com/anydb/compat) untuk detailnya.

## Replika dan pencadangan lintas lokasi

Dengan menyerap aliran replikasi asli dari setiap protokol, AnyDB dapat menyinkronkan data dalam mode replika tanpa perlu mengubah database utama atau kode aplikasi yang sudah ada:

- Cadangan pemulihan bencana jarak jauh: Berlangganan perubahan pada basis data upstream lintas pusat data, kemudian menyimpannya secara persisten ke penyimpanan kunci-nilai terpadu.
- Pelepasan beban baca-saja dan pelaporan: menangani kueri bisnis baca-saja, ekspor statistik, dan pengambilan cadangan untuk mengurangi beban pada database utama sumber.
- Pencegahan lingkaran replikasi dua arah serta peralihan bertahap: memanfaatkan pengidentifikasi sumber transaksi untuk mencegah lingkaran replikasi, serta mendukung perbandingan penulisan ganda dan simulasi peralihan selama migrasi.

## Multi-Tenant dan Governance

- Isolasi organisasi dan basis data: Mendukung pengenal organisasi `u64` dan pengenal basis data `u64`. Organisasi idle hanya mengonsumsi sekitar 1 KB metadata, tanpa mengalokasikan thread khusus atau area kosong.
- Penjadwalan koneksi dan dehidrasi status: memanfaatkan [hio](https://crates.io/crates/hio) untuk binding per-core dan event loop jaringan tanpa kunci. Status koneksi yang menganggur dapat didehidrasi dan dijeda untuk menjaga ambang batas memori tetap dalam rentang yang wajar.
- Pengelolaan timeout empat tingkat: mengambil nilai non-nol terkecil dari tingkat organisasi, database, pengguna, dan sesi sebagai batas timeout, lalu menerapkan batasan yang seragam pada kueri lambat dan transaksi panjang.
- Pencatatan penggunaan dan pembagian biaya: menghitung penggunaan baca-tulis, komputasi, dan penyimpanan secara real-time berdasarkan organisasi, database, dan pengguna, sehingga memudahkan pembangunan sistem penagihan multi-organisasi.

## Kontainer berskala sangat besar dan segmentasi kata bahasa Mandarin

- Penyimpanan kontainer skala ratusan juta: Kontainer Hash, Set, ZSet, List, Stream, dan Bitmap di Valkey (Redis) dipecah menjadi sub-kunci ber versi lalu disimpan ke penyimpanan kunci-nilai. Kontainer besar dihapus melalui penggantian versi yang dikombinasikan dengan pembersihan latar belakang asinkron, sementara pembangkitan antrean pemblokiran didorong oleh alur perubahan dan notifikasi antarekorn.
- Segmentasi kata bahasa Mandarin dan pencarian teks lengkap: pencarian teks lengkap SQL dan Valkey Search sama-sama menggunakan [mcut](https://crates.io/crates/mcut) untuk segmentasi kata bahasa Mandarin, serta [lexf](https://crates.io/crates/lexf) untuk normalisasi bentuk kata guna membangun indeks terbalik.

## Peta jalan: MariaDB dan Oracle

Cakupan pengiriman kepada pengguna pada tahap ini mencakup PostgreSQL, Valkey, serta komponen dasar bersama. Protokol, dialek, tampilan sistem, replikasi, dan rangkaian kompatibilitas untuk MariaDB dan Oracle masih dipertahankan dalam repositori kode dan gerbang uji regresi, tetapi tidak akan disertakan dalam rilis default:

- Fitur Cargo default untuk `app/srv` dan `app/embed` hanya mencakup `pg`, `valkey`, `builtin_all`, dan `pg_abi`; untuk membangun MariaDB atau Oracle, fitur `mariadb` atau `oracle` perlu diaktifkan secara eksplisit.
- Kontainer dan konfigurasi pengembangan lokal secara default mengatur `mariadb.enabled` dan `oracle.enabled` menjadi `false`; konfigurasi integrasi khusus dapat mengaktifkannya kembali.
- Kartu tugas terkait berada di direktori `issue/next/`, dikelompokkan berdasarkan kategori rangkaian kompatibilitas, manajemen, replikasi, aplikasi ekosistem, dan performa. Rute utama saat ini belum mengalokasikan jalur pengembangan paralel untuk tugas-tugas tersebut.
- `./test.sh` dan `./sh/clippy.sh` masih menggunakan `--all-features`, sehingga pengujian yang ada untuk kedua mesin tersebut tetap berfungsi sebagai gerbang uji regresi, bukan sebagai target penerimaan saat ini.

Untuk mengaktifkannya kembali, tugas-tugas tertunggak P0/P1 untuk PostgreSQL, Valkey, dan komponen dasar bersama harus diselesaikan terlebih dahulu, setidaknya satu jalur penerimaan aplikasi nyata yang dapat direproduksi harus disediakan, dan harus dipastikan bahwa keduanya tidak kembali menggunakan eksekutor bersama atau jalur protokol.

## Struktur Modul

- `core/`: Tipe dasar independen protokol, pengkodean aritmatika, serialisasi tuple, infrastruktur full-text, dan evaluasi ekspresi vektor.
- `net/`: Primitif jaringan bersama lintas protokol dan perakitan listener.
- `kv/`: Antarmuka penyimpanan terpadu (`spi`), format kompak, mesin LSM lokal, transaksi MVCC, perutean sharding, RPC, dan kompresi asinkron.
- `engine/`: Metadata katalog, AutoID, indeks, penyimpanan transaksi, DDL online, partisi, pencarian full-text, katalog organisasi, metring penggunaan, dan penangkapan perubahan.
- `sql/`: Dialek SQL, representasi intermediate, optimasi rencana, eksekutor, virtual machine, dan trigger.
- `db/pg/`: Protokol PostgreSQL, parsing, binding, akses jaringan, mesin, sistem view, dan replikasi logika.
- `db/valkey/`: Protokol Valkey, penyimpanan, server, replikasi, antrean, Lua, JSON, dan pencarian.
- `db/mariadb/`, `db/oracle/`: Protokol dan implementasi MariaDB serta Oracle dalam roadmap.
- `plugin/`: Plugin ekstensi bawaan dan adaptor kompatibel ABI C PG.
- `app/`: Runtime tertanam, daemon layanan, antarmuka manajemen, dan alat baris perintah.
- `dev/`: Stub pengujian dan runtime bantu pengembangan.
- `tests/`: Skenario pengujian evaluasi kompatibilitas inti dan validasi ujung-ke-ujung.

## Memulai dengan cepat menggunakan kontainer

Kloning [repo deployment kontainer AnyDB](https://github.com/anydb-run/docker) yang terpisah, dan lingkungan pengembangan single-node lokal atau dengan konsol bawaan dapat dimulai dalam satu klik:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Layanan single-node minimal (data persistensi dimount ke ./data/anydb)
./up.js

# atau melalui lingkungan pengembangan lokal one-click yang mencakup konsol pgAdmin 4, phpMyAdmin, dan DbGate tanpa password
./dev.js
```

Untuk jaringan di Tiongkok Daratan, Anda dapat menggunakan alamat AtomGit `https://atomgit.com/anydb/docker.git` sebagai pengganti; untuk informasi lebih lanjut tentang opsi konfigurasi dan parameter, lihat [docker](https://atomgit.com/anydb/docker).

## Build dan Eksekusi

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Menjalankan pengujian

Jalankan `./test.sh` di direktori root repositori untuk mengaktifkan semua fitur, menjalankan pengujian reguler, dan merangkum item yang gagal. Saat mengembangkan, gunakan `-p` untuk memilih paket dan `--test` untuk memilih grup pengujian guna menghindari kompilasi pengujian yang tidak relevan. Anda juga dapat menambahkan fragmen nama kasus uji di akhir.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Kasus uji untuk hak akses, perintah, jaringan, pipeline, dan penyimpanan Valkey masing-masing berada di bawah `access`, `command`, `network`, `pipeline`, dan `storage`. Masukkan kasus uji baru ke direktori yang sesuai dan daftarkan modulnya di `main.rs`. Pengujian yang memerlukan alokator global terpisah harus dikompilasi secara terpisah.

Antarmuka manajemen memiliki ruang kerja tersendiri. Jalankan `./app/admin/test.sh` untuk memeriksa hak akses lokal serta pembacaan dan penulisan penggunaan. Tambahkan `--all` untuk memverifikasi pembukaan basis data nyata, grup komputasi, dan alur pengukuran secara bersamaan; Anda perlu membangun `anydbd` terlebih dahulu.

### Konfigurasi

File konfigurasi menggunakan format [NestedText](https://nestedtext.org/) dan diurai oleh [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
```

- `keyspace_prefix`: Prefiks key space yang digunakan bersama oleh semua mesin.
- `node_id`: Nomor node yang unik secara global.
- `auto_create_keyspace`: Apakah key space dibuat secara otomatis jika belum ada.
- `worker_core_cnt`: Jumlah inti kerja. Sistem akan secara otomatis mengalokasikan satu inti infrastruktur tambahan untuk CDC dan GC.
- `admin_listen`: Alamat pendengaran untuk antarmuka manajemen dan metrik pemantauan.
- `default_org_timeout`: Templat batas waktu default untuk organisasi yang baru dibuat, dalam milidetik (`0` berarti tanpa batas).
- `tls_mode`: Mode keamanan transfer; mendukung `disabled`, `allow`, dan `require`. Dua opsi terakhir memerlukan konfigurasi `tls_cert` dan `tls_key` secara bersamaan.
- `pg`, `mariadb`, `oracle`, `valkey`: Blok konfigurasi terpisah untuk setiap mesin; `enabled` mengontrol aktivasi pendengaran, sedangkan `plain_listen` mengonfigurasi alamat pendengaran teks biasa.
- `valkey.inline_value_max_byte`: Batas maksimum penyimpanan inline untuk nilai; jika melebihi batas ini, nilai akan dipindahkan ke jalur terfragmentasi.

## Rilis Pre-kompilasi dan Build Lintas Platform

Setiap kali tag `pg-v*` di-push, workflow akan membangun secara paralel di dalam container Linux paket rilis untuk enam target Linux, macOS, dan Windows (MSVC) (`anydb.pg-<os>-<arch>.tar.zst` dan `SHA256SUMS.txt`), lalu menerbitkannya ke GitHub Releases.

Alur pra-laku build, verifikasi, dan rilis satu-klik secara lokal:

```bash
# Kompilasi silang Docker lokal dan verifikasi semua target (secara default menggunakan source image di ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Pratinjau atau jalankan rilis satu-klik (perbarui VERSION, commit, tag, lalu push ke GitHub via SSH)
./dist.js --dry-run
./dist.js
```

Variabel lingkungan berlapis (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), pembaruan image terjadwal, dan deskripsi skrip workflow dapat dilihat di [Rilis Lintas Platform dan Integrasi Kontinu](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Untuk hasil pengujian tekanan kinerja dan perbandingan, lihat [bench](https://atomgit.com/anydb/bench).
