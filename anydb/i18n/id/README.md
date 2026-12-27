<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Klik untuk mencoba basis data terdistribusi multi-protokol AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB adalah basis data multi-protokol yang seluruhnya ditulis dalam Rust, dibangun di atas antarmuka penyimpanan kunci-nilai terpadu, runtime bebas-kunci single-core, serta mesin penyimpanan lokal berdensitas tinggi.

Produk ini mengintegrasikan berbagai protokol dalam satu mesin penyimpanan terpadu, dengan fondasi multi-tenancy dan pengukuran penggunaan, sehingga tidak perlu lagi mengelola instans terpisah untuk setiap mesin. AnyDB mendukung penskalaan yang mulus serta penangguhan jutaan koneksi yang tidak aktif.

Selain dapat dijalankan sebagai basis data primer mandiri, AnyDB juga dapat dipasang langsung sebagai replika dari basis data primer PostgreSQL (PG) atau Valkey (Redis) yang sudah ada untuk pencadangan di lokasi terpisah, pengalihan beban analitik baca-saja, serta migrasi bertahap. Kemampuan serupa untuk MariaDB dan Oracle masih dalam rencana pengembangan.

## Dukungan Protokol

PostgreSQL dan Valkey sudah diaktifkan secara default di server, dan dapat dinonaktifkan sesuai kebutuhan melalui flag fitur Cargo. MariaDB dan Oracle tidak termasuk dalam set fitur default dan harus diaktifkan secara eksplisit. Setiap protokol mendengarkan portnya sendiri dan mengisolasi rentang data khusus melalui awalan keyspace, sehingga satu instans dapat menampung beberapa ruang kerja tanpa saling mengganggu.

- PostgreSQL (`pg`, aktif secara default, port default `5432`): protokol PostgreSQL 19 dan replikasi logis dua arah berbasis `pgoutput`.
- Valkey (`valkey`, aktif secara default, port default `6379`): protokol Valkey 9.2 (RESP2 secara default, ditingkatkan ke RESP3 melalui `HELLO 3`), Lua 5.1/fungsi (RESP2 secara default, RESP3 diaktifkan melalui `setresp(3)`), serta replikasi `PSYNC2`/AOF.
- MariaDB (`mariadb`, nonaktif secara default, dalam rencana pengembangan, port default `3306`): protokol MariaDB 13.2 dan replikasi Binlog dua arah.
- Oracle (`oracle`, nonaktif secara default, dalam rencana pengembangan, port default `1521`): semantik berbasis [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokol TNS, dan aliran perubahan logis.

Uji regresi ujung-ke-ujungg yang mencakup kompatibilitas dengan alur kerja inti aplikasi sumber terbuka dan alat manajemen; lihat [compat](https://atomgit.com/anydb/compat) untuk detailnya.

## Replikasi & Cadangan Lokasi Jauh

Dengan menyerap aliran replikasi asli dari setiap protokol, AnyDB dapat menyinkronkan data sebagai replika tanpa memodifikasi basis data primer atau kode aplikasi yang ada:

- Cadangan pemulihan bencana lintas pusat data: Berlangganan perubahan pada basis data primer hulu di berbagai pusat data dan simpan perubahan tersebut ke penyimpanan kunci-nilai terpadu.
- Pengurangan beban baca-saja dan pelaporan: Menangani kueri bisnis baca-saja, ekspor statistik, dan penarikan cadangan untuk mengurangi beban pada sumber primer.
- Pencegahan loop dua arah dan peralihan bertahap: Gunakan pengidentifikasi asal transaksi untuk mencegah loop replikasi, mendukung perbandingan tulis-ganda dan simulasi peralihan selama migrasi.

## Multi-Tenancy dan Tata Kelola

- Isolasi organisasi dan basis data: Mendukung pengidentifikasi organisasi `u64` dan pengidentifikasi basis data `u64`. Organisasi yang tidak aktif mengonsumsi sekitar 1 KB metadata dan tidak mengalokasikan thread atau arena khusus.
- Penjadwalan koneksi dan dehidrasi status: Pengikatan per-core dan loop peristiwa jaringan bebas-kunci diimplementasikan melalui [hio](https://crates.io/crates/hio). Status koneksi yang tidak aktif dapat didehidrasi dan ditangguhkan untuk menjaga baseline memori tetap dalam batas wajar.
- Pengaturan waktu tunggu empat tingkat: Nilai terkecil yang tidak nol di antara tingkat organisasi, basis data, pengguna, dan sesi berfungsi sebagai batas waktu tunggu, menerapkan batasan seragam pada kueri lambat dan transaksi yang berjalan lama.
- Pengukuran penggunaan dan alokasi biaya: Penggunaan baca/tulis, komputasi, dan penyimpanan dilacak secara real-time per organisasi, basis data, dan pengguna, sehingga memudahkan sistem penagihan multi-organisasi.

## Kontainer Ultra-Besar & Segmentasi Kata Bahasa Mandarin

- Penyimpanan kontainer berskala ratusan juta: Kontainer Hash, Set, ZSet, List, Stream, dan Bitmap di Valkey (Redis) diuraikan menjadi sub-kunci berbasis versi dan disimpan dalam penyimpanan kunci-nilai. Kontainer besar dihapus melalui pergantian versi yang dikombinasikan dengan pembersihan latar belakang asinkron, sementara pembangkitan antrean yang memblokir didorong oleh aliran perubahan dan notifikasi antar-core.
- Segmentasi kata bahasa Mandarin dan pencarian teks lengkap: Baik pencarian teks lengkap SQL maupun Valkey Search menggunakan [mcut](https://crates.io/crates/mcut) untuk segmentasi kata bahasa Mandarin dan [lexf](https://crates.io/crates/lexf) untuk lemmatisasi guna membangun indeks terbalik.

## Peta Jalan: MariaDB & Oracle

Cakupan pengiriman yang berfokus pada pengguna untuk fase ini mencakup PostgreSQL, Valkey, dan infrastruktur bersama. Protokol, dialek, tampilan sistem, replikasi, dan rangkaian kompatibilitas untuk MariaDB dan Oracle tetap ada dalam basis kode dan pintu gerbang uji regresi, tetapi tidak termasuk dalam distribusi default:

- Fitur Cargo default untuk `app/srv` dan `app/embed` hanya mencakup `pg`, `valkey`, `builtin_all`, dan `pg_abi`; membangun MariaDB atau Oracle memerlukan aktivasi fitur `mariadb` atau `oracle` secara eksplisit.
- Konfigurasi kontainer dan pengembangan lokal secara default mengatur `mariadb.enabled` dan `oracle.enabled` ke `false`; profil integrasi khusus dapat mengaktifkannya kembali.
- Kartu tugas terkait terletak di bawah `issue/next/`, dikelompokkan berdasarkan kategori seperti rangkaian kompatibilitas, administrasi, replikasi, aplikasi ekosistem, dan kinerja. Tidak ada jalur pengembangan paralel yang ditetapkan untuk kartu-kartu tersebut pada jalur utama saat ini.
- `./test.sh` dan `./sh/clippy.sh` masih menggunakan `--all-features`, sehingga pengujian yang ada untuk kedua mesin tetap menjadi pintu gerbang uji regresi, bukan kriteria penerimaan saat ini.

Untuk mengaktifkannya kembali, item backlog P0/P1 untuk PostgreSQL, Valkey, dan infrastruktur bersama harus diselesaikan terlebih dahulu, setidaknya satu jalur penerimaan aplikasi nyata yang dapat direproduksi harus disediakan, dan harus dipastikan bahwa item-item tersebut tidak akan lagi bersaing untuk eksekutor bersama atau jalur protokol.

## Struktur Modul

- `core/`: Jenis primitif yang agnostik terhadap protokol, pengodean aritmetika, serialisasi tupel, infrastruktur teks lengkap, dan evaluasi ekspresi tervektorisasi.
- `net/`: Primitif jaringan bersama dan perakitan pendengar lintas protokol.
- `kv/`: Antarmuka penyimpanan terpadu (`spi`), format ringkas, mesin LSM lokal, transaksi MVCC, perutean shard, RPC, dan kompresi asinkron.
- `engine/`: Metadata katalog, AutoID, indeks, penyimpanan transaksional, DDL online, partisi, pencarian teks lengkap, direktori organisasi, pengukuran penggunaan, dan penangkapan data perubahan.
- `sql/`: Dialek SQL, representasi antara, optimisasi rencana, eksekutor, mesin virtual, dan pemicu.
- `db/pg/`: Protokol PostgreSQL, parsing, binding, akses jaringan, mesin, tampilan sistem, dan replikasi logis.
- `db/valkey/`: Protokol Valkey, penyimpanan, server, replikasi, antrean, Lua, JSON, dan pencarian.
- `db/mariadb/`, `db/oracle/`: Protokol dan implementasi MariaDB dan Oracle yang berada dalam peta jalan.
- `plugin/`: Plugin ekstensi bawaan dan adaptor yang kompatibel dengan PG C ABI.
- `app/`: Runtime tertanam, daemon layanan, antarmuka manajemen, dan alat baris perintah.
- `dev/`: Stub pengujian dan runtime pendukung pengembangan.
- Kasus uji evaluasi kompatibilitas inti dan verifikasi ujung-ke-ujung.

## Panduan cepat dengan kontainer

Klon repositori [penyebaran kontainer AnyDB](https://github.com/anydb-run/docker) yang berdiri sendiri untuk menjalankan lingkungan pengembangan node tunggal lokal atau konsol bawaan dengan satu perintah:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Layanan node tunggal minimal (data disimpan secara persisten ke ./data/anydb)
./up.js

# Atau jalankan lingkungan pengembangan lokal sekali klik yang menyertakan konsol pgAdmin 4, phpMyAdmin, dan DbGate tanpa kata sandi
./dev.js
```

Untuk jaringan di daratan Tiongkok, Anda dapat menggunakan alamat AtomGit `https://atomgit.com/anydb/docker.git` sebagai gantinya; untuk informasi lebih lanjut tentang opsi konfigurasi dan parameter, lihat [docker](https://atomgit.com/anydb/docker).

## Membangun dan Menjalankan

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Jalankan pengujian

Jalankan `./test.sh` di root repositori untuk mengaktifkan semua fitur, menjalankan pengujian reguler, dan merangkum kegagalan. Selama pengembangan, gunakan `-p` untuk memilih paket dan `--test` untuk memilih grup pengujian, sehingga menghindari kompilasi pengujian yang tidak terkait. Anda dapat menambahkan fragmen nama kasus uji di bagian akhir.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Kasus uji izin, perintah, jaringan, pipeline, dan penyimpanan Valkey masing-masing berada di bawah `access`, `command`, `network`, `pipeline`, dan `storage`. Tempatkan kasus uji baru di direktori yang sesuai dan daftarkan modulnya di `main.rs`. Pengujian yang memerlukan alokator global independen harus dikompilasi secara terpisah.

Antarmuka manajemen memiliki ruang kerja tersendiri; jalankan `./app/admin/test.sh` untuk memverifikasi izin lokal dan penggunaan baca/tulis. Menambahkan `--all` juga memverifikasi pembuatan database aktual, grup komputasi, dan alur kerja pengukuran, tetapi Anda harus terlebih dahulu membangun `anydbd`.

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

- `keyspace_prefix`: Awalan keyspace yang digunakan bersama oleh semua mesin.
- `node_id`: Pengidentifikasi node yang unik secara global.
- `auto_create_keyspace`: Apakah keyspace dibuat secara otomatis jika belum ada.
- `worker_core_cnt`: Jumlah inti pekerja. Sistem secara otomatis mengalokasikan satu inti infrastruktur tambahan untuk CDC dan GC.
- `admin_listen`: Alamat listen untuk antarmuka manajemen dan metrik pemantauan.
- default_org_timeout: Templat batas waktu default untuk organisasi yang baru dibuat, dalam milidetik (`0` berarti tidak terbatas).
- `tls_mode`: Mode keamanan transport; mendukung `disabled`, `allow`, dan `require`, dan dua mode terakhir memerlukan konfigurasi `tls_cert` serta `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: Bagian konfigurasi independen untuk setiap mesin; `enabled` mengontrol apakah listener diaktifkan, dan `plain_listen` mengonfigurasi alamat dengar plaintext.
- `valkey.inline_value_max_byte`: Ukuran maksimum untuk menyematkan nilai secara inline; nilai yang melebihi batas ini akan dialihkan ke jalur chunked.

## Rilis Pra-Kompilasi dan Build Lintas Platform

Setiap kali tag `pg-v*` di-push, alur kerja secara bersamaan membangun paket rilis untuk enam target di Linux, macOS, dan Windows (MSVC) dalam kontainer Linux (`anydb.pg-<os>-<arch>.tar.zst` dan `SHA256SUMS.txt`) serta mempublikasikannya ke GitHub Releases.

Proses build dry-run lokal, verifikasi, dan rilis sekali klik:

```bash
# Kompilasi lintas platform dan verifikasi semua target secara lokal dengan Docker (secara default menggunakan sumber mirror ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Pratinjau atau eksekusi rilis sekali klik (perbarui VERSION, commit, tag, dan push ke GitHub melalui SSH)
./dist.js --dry-run
./dist.js
```

Untuk variabel lingkungan berlapis (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), pembaruan image terjadwal, dan dokumentasi skrip alur kerja, lihat [Rilis Lintas Platform dan Integrasi Berkelanjutan](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Untuk hasil uji stres performa dan perbandingan, lihat [bench](https://atomgit.com/anydb/bench).
