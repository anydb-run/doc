# AnyDB

AnyDB adalah basis data terdistribusi multi-protokol yang ditulis sepenuhnya dalam Rust, dibangun di atas penyimpanan kunci-nilai [TiKV](https://github.com/tikv/tikv) dan penjadwalan tanpa kunci per-inti, serta secara native kompatibel dengan empat protokol: PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL), dan Valkey(Redis).

Protokol beragam disatukan ke dalam satu fondasi penyimpanan terdistribusi, multi-tenant, dan metering, sehingga tidak perlu memelihara klaster terpisah untuk setiap mesin; sekaligus mendukung penskalaan horizontal mulus hingga skala sepuluh juta dan pengelolaan jutaan koneksi menganggur.

Selain beroperasi sebagai master database mandiri, AnyDB juga dapat langsung dipasang sebagai replica dari master PostgreSQL(PG), MariaDB(MySQL), Oracle, dan Valkey(Redis) yang sudah ada, untuk backup lintas lokasi, pembagian beban analisis read-only, dan migrasi bertahap.

## Dukungan Protokol

Server secara default mengaktifkan seluruh protokol dan dapat diringkas sesuai kebutuhan melalui toggle fitur Cargo; masing-masing protokol mendengarkan port independen dan mengisolasi Keyspace-nya berdasarkan awalan yang dapat dikonfigurasi, sehingga satu klaster TiKV dapat menampung beberapa instans AnyDB yang tidak saling mengganggu.

| Protokol | Port default | Toggle fitur | Cakupan kompatibilitas & replikasi |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Protokol PostgreSQL 19 dan replikasi logika dua arah `pgoutput` |
| MariaDB(MySQL) | `3306` | `mariadb` | Protokol MariaDB 11.8 dan replikasi dua arah Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Mengacu pada semantik [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokol TNS, dan aliran perubahan logis |
| Valkey(Redis) | `6379` | `valkey` | Protokol Valkey 9.2 (default RESP2, mendukung upgrade ke RESP3 via `HELLO 3`), Lua 5.1/Function (default RESP2, mendukung pengaktifan RESP3 via `setresp(3)`), serta replikasi `PSYNC2`/AOF |

Uji regresi ujung-ke-ujungnya untuk kompatibilitas alur utama dengan aplikasi open-source dan alat manajemen tersedia di [compat](https://atomgit.com/anydb/compat).

## Replica dan Backup Lintas Lokasi

Dengan memanfaatkan aliran replikasi native dari masing-masing protokol, AnyDB dapat menyinkronkan data sebagai replica tanpa mengubah master database dan kode aplikasi yang sudah ada:

- Backup disaster recovery lintas lokasi: berlangganan perubahan dari upstream master antar pusat data, lalu memersistensikan secara terpusat ke satu klaster TiKV yang sama.
- Pembagian beban read-only & pelaporan: menangani kueri read-only bisnis, ekspor statistik, dan pengambilan backup untuk mengurangi beban pada master sumber.
- Pencegahan loop replikasi dua arah & peralihan bertahap: menghindari replikasi loop melalui penanda sumber transaksi, serta mendukung perbandingan dual-write dan simulasi peralihan selama migrasi.

## Multi-Tenant dan Governance

- Isolasi tenant & database: mendukung identifikasi tenant dan database level `u64`; tenant yang tidak aktif hanya mengonsumsi sekitar 1 KB metadata, tanpa alokasi thread atau Region kosong secara terpisah.
- Penjadwalan koneksi & dehidrasi: berdasarkan [hio](https://crates.io/crates/hio), implementasi per-core binding dan event loop jaringan lock-free memungkinkan status koneksi idle didehidrasi dan diparkir untuk mengontrol lantai memori.
- Governance timeout empat tingkat: mengambil nilai non-zero terkecil dari empat level—tenant, database, pengguna, dan sesi—sebagai batas atas timeout untuk secara seragam membatasi kueri lambat dan transaksi panjang.
- Pembagian biaya penggunaan: menghitung penggunaan baca-tulis, komputasi, dan penyimpanan secara real-time per tenant, per database, dan per pengguna, untuk memfasilitasi pembangunan sistem billing multi-tenant.

## Kontainer Skala Besar & Segmentasi Kata Bahasa Tionghoa

- Penyimpanan kontainer skala ratusan juta: Hash, Set, ZSet, List, Stream, dan Bitmap di bawah Valkey(Redis) dipecah menjadi sub-kunci versioned dan disimpan di TiKV; penghapusan kontainer besar dilakukan melalui peralihan versi yang dipadukan pembersihan asinkron di latar belakang, sementara antrean blocking dibangunkan melalui aliran perubahan dan notifikasi antar-core.
- Segmentasi kata bahasa Tionghoa & pencarian teks penuh: pencarian teks penuh SQL dan pencarian Valkey sama-sama menggunakan segmentasi kata bahasa Tionghoa [mcut](https://crates.io/crates/mcut) serta penggabungan bentuk kata [lexf](https://crates.io/crates/lexf) untuk membangun indeks terbalik.

## Struktur Modul

| Direktori | Tanggung jawab |
| --- | --- |
| `core/` | Tipe independen protokol, pengkodean aritmatik, serialisasi tuple, dan evaluasi ekspresi tervektorisasi |
| `codec/` | Pengkodean biner dan alat code generation |
| `kv/` | Lapisan transmisi TiKV gRPC, flow control, handle Keyspace, dan koordinasi transaksi |
| `engine/` | Metadata direktori, AutoID, indeks, penyimpanan transaksi, DDL online, partisi, dan pencarian teks penuh |
| `pg/` | Protokol wire PostgreSQL, akses jaringan, SPI, replikasi logika, dan server |
| `sql/` | Parsing SQL, optimizer, generasi rencana eksekusi, system view, bahasa prosedural, dan trigger |
| `plugin/` | Plugin ekstensi bawaan dan adaptasi kompatibilitas PG C ABI |
| `app/` | Runtime tertanam, service daemon, dan alat command-line |
| `tests/` | Evaluasi kompatibilitas inti dan kasus uji validasi ujung-ke-ujungnya |

## Build dan Eksekusi

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

File konfigurasi menggunakan format [NestedText](https://nestedtext.org/) (diparsing oleh [serde_nt](https://crates.io/crates/serde_nt)):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: nama Keyspace API v2.
- `auto_create_keyspace`: apakah Keyspace akan dibuat otomatis melalui PD jika tidak ditemukan.
- `worker_core_cnt`: jumlah core kerja; 1 core infrastruktur tambahan dialokasikan secara otomatis untuk CDC dan GC.
- `plain_listen`: alamat listening layanan plain-text.
- `admin_listen`: alamat listening untuk panel manajemen dan metrik monitoring.
- `default_tenant_timeout`: template timeout default untuk tenant baru (milidetik, `0` berarti tanpa batasan).
- `tls_mode`: mode keamanan transmisi, mendukung `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: daftar alamat node PD yang dipisahkan koma.

Hasil uji beban kinerja dan perbandingannya tersedia di [bench](https://atomgit.com/anydb/bench).
