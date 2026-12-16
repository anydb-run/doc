# AnyDB

AnyDB adalah basis data terdistribusi multi-protol yang ditulis sepenuhnya dalam Rust. Berbasis pada key-value store [TiKV](https://github.com/tikv/tikv) dan penjadwalan bebas kunci per-inti, AnyDB saat ini menghadirkan PostgreSQL (PG) dan Valkey (Redis) sebagai lini utama, sambil terus memperkuat fondasi bersama untuk organisasi, katalog, transaksi, indeks, dan pengumpulan sampah. MariaDB (MySQL) dan Oracle (IvorySQL) mempertahankan implementasi dan tesnya, namun dinonaktifkan secara default dan dipindahkan ke peta jalan.

AnyDB mengonsolidasikan beberapa protokol ke dalam satu fondasi penyimpanan terdistribusi, multi-tenant, dan metering, sehingga menghilangkan kebutuhan untuk mengelola kluster terpisah untuk setiap mesin. AnyDB juga mendukung penskalaan horizontal yang mulus hingga skala puluhan juta dan mampu menampung jutaan koneksi idle.

Selain berjalan sebagai basis data primer independen, AnyDB dapat dihubungkan langsung sebagai replika dari basis data primer PostgreSQL (PG) atau Valkey (Redis) yang sudah ada untuk cadangan offsite, pengalihan analitik read-only, dan migrasi inkremental. Kemampuan serupa untuk MariaDB dan Oracle tetap berada di peta jalan.

## Dukungan Protokol

PostgreSQL dan Valkey diaktifkan secara default di sisi server dan dapat dipangkas secara selektif menggunakan bendera fitur Cargo. MariaDB dan Oracle bukan bagian dari set fitur default dan memerlukan opt-in eksplisit. Setiap protokol mendengarkan pada port terpisah dan mengisolasi Keyspace-nya sendiri menggunakan prefix yang dapat dikonfigurasi, sehingga memungkinkan satu kluster TiKV untuk menampung banyak instans AnyDB tanpa gangguan.

| Protokol | Port Default | Bendera Fitur | Status Default | Cakupan Kompatibilitas dan Replikasi |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Diaktifkan | Protokol PostgreSQL 19 dan replikasi logika bidirectional via `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Diaktifkan | Protokol Valkey 9.2 (RESP2 secara default, dengan upgrade RESP3 via `HELLO 3`), Lua 5.1/Function (RESP2 secara default, dengan RESP3 diaktifkan via `setresp(3)`), dan replikasi `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Dinonaktifkan, peta jalan | Protokol MariaDB 11.8 dan replikasi Binlog bidirectional |
| Oracle(IvorySQL) | `1521` | `oracle` | Dinonaktifkan, peta jalan | Semantik berdasarkan [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokol TNS, dan stream perubahan logis |

Tes regresi end-to-end yang mencakup kompatibilitas alur kerja inti dengan aplikasi dan alat administrasi open-source tersedia di [compat](https://atomgit.com/anydb/compat).

## Replika dan Cadangan Offsite

Dengan menyerap aliran replikasi asli dari setiap protokol, AnyDB dapat menyinkronkan data sebagai replika tanpa memodifikasi basis data primer atau kode aplikasi yang sudah ada:

- Cadangan pemulihan bencana di lokasi terpisah: berlangganan perubahan dari basis data primer hulu di seluruh pusat data dan menyimpannya secara terpusat dalam klaster TiKV yang sama.
- Pengurangan beban untuk baca-saja dan pelaporan: menangani kueri bisnis baca-saja, ekspor statistik, dan penarikan cadangan untuk mengurangi beban pada basis data primer sumber.
- Pencegahan loop dua arah dan peralihan bertahap: menggunakan pengidentifikasi asal transaksi untuk mencegah loop replikasi, dengan dukungan perbandingan penulisan ganda dan simulasi peralihan selama migrasi.

## Multi-Tenancy dan Tata Kelola

- Isolasi organisasi dan basis data: mendukung pengidentifikasi organisasi `u64` dan pengidentifikasi basis data `u64`. Organisasi yang tidak aktif hanya mengonsumsi sekitar 1 KB metadata dan tidak dialokasikan thread khusus atau Region kosong.
- Penjadwalan koneksi dan dehidrasi: menerapkan penempelan per-core dan loop peristiwa jaringan bebas kunci menggunakan [hio](https://crates.io/crates/hio). Status koneksi yang tidak aktif dapat didehidrasi dan diparkir untuk menjaga penggunaan memori dasar tetap terkendali.
- Tata kelola timeout empat tingkat: nilai terkecil yang tidak nol dari tingkat organisasi, basis data, pengguna, dan sesi digunakan sebagai batas timeout, memberikan batasan seragam pada kueri lambat dan transaksi yang berjalan lama.
- Pengukuran penggunaan dan alokasi biaya: menyediakan statistik waktu nyata tentang bacaan dan penulisan, penggunaan komputasi, serta penyimpanan berdasarkan organisasi, basis data, dan pengguna, sehingga memudahkan pembangunan sistem penagihan multi-organisasi.

## Kontainer Skala Masif dan Segmentasi Kata Bahasa Mandarin

- Penyimpanan untuk ratusan juta kontainer: kontainer Hash, Set, ZSet, List, Stream, dan Bitmap di Valkey (Redis) dibagi menjadi subkey berbasis versi dan disimpan di TiKV. Kontainer besar dihapus melalui pengalihan versi yang dikombinasikan dengan pembersihan latar belakang asinkron, sementara pemicu untuk antrean pemblokiran didorong oleh aliran perubahan dan notifikasi antar-core.
- Segmentasi kata bahasa Mandarin dan pencarian teks lengkap: pencarian teks lengkap SQL dan Valkey Search keduanya menggunakan [mcut](https://crates.io/crates/mcut) untuk segmentasi kata bahasa Mandarin dan [lexf](https://crates.io/crates/lexf) untuk normalisasi bentuk kata guna membangun indeks terbalik.

## Peta Jalan: MariaDB dan Oracle

Skop pengiriman yang terlihat oleh pengguna untuk fase ini adalah PostgreSQL, Valkey, dan fondasi bersama. Rangkaian protokol, dialek, tampilan sistem, replikasi, dan kompatibilitas MariaDB serta Oracle tetap berada di repositori dan gerbang regresi, tetapi tidak termasuk dalam distribusi default:

- Fitur Cargo default dari `app/srv` dan `app/embed` hanya berisi `pg`, `valkey`, `builtin_all`, dan `pg_abi`; membangun MariaDB atau Oracle memerlukan fitur `mariadb` atau `oracle` secara eksplisit.
- Konfigurasi kontainer dan pengembangan lokal secara default mengatur `mariadb.enabled` dan `oracle.enabled` ke `false`; konfigurasi integrasi khusus dapat mengaktifkannya kembali.
- Kartu tugas mereka berada di bawah `issue/next/`, dikelompokkan berdasarkan rangkaian kompatibilitas, administrasi, replikasi, aplikasi ekosistem, dan performa. Rute utama saat ini tidak mengalokasikan jalur konkuren untuk mereka.
- `./test.sh` dan `./sh/clippy.sh` tetap menggunakan `--all-features`, sehingga pengujian yang ada untuk kedua mesin tetap menjadi gerbang non-regresi, bukan target penerimaan saat ini.

Mengaktifkannya kembali memerlukan penyelesaian antrean tugas P0/P1 dari PostgreSQL, Valkey, dan fondasi bersama, menyediakan setidaknya satu jalur penerimaan aplikasi nyata yang dapat direproduksi, serta memastikan bahwa keduanya tidak lagi mengambil alih jalur eksekutor atau protokol bersama.

## Struktur Modul

| Direktori | Tanggung Jawab |
| --- | --- |
| `core/` | Tipe agnostik-protokol, pengodean aritmetika, serialisasi tupel, dan evaluasi ekspresi tervektorisasi |
| `codec/` | Pengodean biner dan alat pembuatan kode |
| `kv/` | Lapisan transportasi gRPC TiKV, kontrol aliran, penangan Keyspace, dan koordinasi transaksi |
| `engine/` | Metadata katalog, AutoID, indeks, penyimpanan transaksional, DDL online, partisi, dan pencarian teks lengkap |
| `pg/` | Protokol kawat PostgreSQL, akses jaringan, SPI, replikasi logis, dan server |
| `sql/` | Parsing SQL, pengoptimal, pembuatan rencana eksekusi, tampilan sistem, bahasa prosedural, dan pemicu |
| `plugin/` | Plugin ekstensi bawaan dan adaptor kompatibilitas C ABI PG |
| `app/` | Runtime tertanam, daemon layanan, dan alat baris perintah |
| `tests/` | Evaluasi kompatibilitas inti dan kasus pengujian validasi ujung-ke-ujung |

## Panduan Cepat dengan Kontainer

Klon repositori [penyebaran kontainer AnyDB](https://github.com/anydb-run/docker) yang berdiri sendiri untuk menjalankan klaster demo atau lingkungan pengembangan lokal dengan konsol bawaan dalam satu klik:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Klaster inti minimal (persistensi data dipasang di ./data/pd dan ./data/tikv)
./up.js

# Atau luncurkan lingkungan pengembangan lokal sekali klik dengan pgAdmin 4 tanpa kata sandi dan konsol phpMyAdmin
./dev.js
```

Untuk jaringan di daratan Tiongkok, Anda dapat menggunakan URL AtomGit `https://atomgit.com/anydb/docker.git` sebagai gantinya; lihat [docker](https://atomgit.com/anydb/docker) untuk informasi lebih lanjut tentang opsi konfigurasi dan parameter.

## Membangun dan Menjalankan

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

File konfigurasi menggunakan format [NestedText](https://nestedtext.org/) dan diurai oleh [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: nama Keyspace API v2.
- `auto_create_keyspace`: apakah membuat Keyspace secara otomatis melalui PD jika tidak ada.
- `worker_core_cnt`: jumlah inti pekerja. Satu inti infrastruktur tambahan dialokasikan secara otomatis untuk CDC dan GC.
- `plain_listen`: alamat pendengaran untuk layanan teks biasa.
- `admin_listen`: alamat pendengaran untuk antarmuka administrasi dan metrik pemantauan.
- `default_org_timeout`: templat batas waktu default untuk organisasi baru, dalam milidetik (`0` berarti tanpa batas).
- `tls_mode`: mode keamanan transport; mendukung `disabled`, `allow`, dan `require`.
- `tikv.pd_endpoint_li`: daftar alamat node PD yang dipisahkan koma.

Lihat [bench](https://atomgit.com/anydb/bench) untuk uji stres kinerja dan hasil perbandingan.
