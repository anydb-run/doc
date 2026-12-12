# AnyDB

AnyDB ialah pangkalan data teragih berbilang protokol yang ditulis sepenuhnya dalam Rust, dibina berasaskan storan kunci-nilai [TiKV](https://github.com/tikv/tikv) dan penjadualan tanpa kunci bagi setiap teras, serta serasi secara asli dengan empat protokol: PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) dan Valkey(Redis).

Ia menyepadukan pelbagai protokol ke atas satu set storan teragih, sokongan berbilang penyewa dan asas pengukuran yang sama, sekali gus mengelakkan keperluan untuk menyelenggara kluster secara berasingan bagi setiap enjin; pada masa yang sama, ia menyokong peluasan mendatar yang lancar untuk skala sehingga puluhan juta serta pengurusan jutaan sambungan terbiar.

Selain beroperasi sebagai pangkalan data utama yang bebas, AnyDB juga boleh dipasang terus sebagai pangkalan data hamba kepada pangkalan data utama PostgreSQL(PG), MariaDB(MySQL), Oracle atau Valkey(Redis) sedia ada, untuk sandaran lokasi jauh, pengagihan beban analisis baca-sahaja dan penghijrahan secara berperingkat.

## Sokongan Protokol

Pelayan mengaktifkan semua protokol secara lalai, tetapi boleh disesuaikan mengikut keperluan melalui suis ciri Cargo; setiap protokol mendengar pada port yang berasingan dan mengasingkan Keyspace masing-masing mengikut awalan yang boleh dikonfigurasi. Oleh itu, satu kluster TiKV boleh menampung beberapa instans AnyDB yang tidak mengganggu antara satu sama lain.

| Protokol | Port Lalai | Suis Ciri | Skop Keserasian dan Penyalinan |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Protokol PostgreSQL 19 dan penyalinan logik dua hala `pgoutput` |
| MariaDB(MySQL) | `3306` | `mariadb` | Protokol MariaDB 11.8 dan penyalinan dua hala Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Rujuk semantik [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokol TNS dan aliran perubahan logik |
| Valkey(Redis) | `6379` | `valkey` | Protokol Valkey 9.2 (lalai RESP2, menyokong naik taraf ke RESP3 melalui `HELLO 3`), Lua 5.1/Function (lalai RESP2, menyokong pengaktifan RESP3 melalui `setresp(3)`) serta penyalinan `PSYNC2`/AOF |

Ujian regresi hujung ke hujung bagi keserasian aliran utama dengan aplikasi sumber terbuka dan alat pengurusan terletak di [compat](https://atomgit.com/anydb/compat).

## Pangkalan Data Hamba dan Sandaran Lokasi Jauh

Dengan memanfaatkan akses kepada aliran penyalinan asli bagi setiap protokol, AnyDB boleh menyegerakkan data sebagai pangkalan data hamba tanpa mengubah pangkalan data utama perniagaan sedia ada atau kod aplikasi:

- Sandaran pemulihan bencana lokasi jauh: Melanggan perubahan daripada pangkalan data utama di lokasi berbeza merentasi pusat data, dan menyimpannya secara berpusat ke dalam satu kluster TiKV yang sama.
- Pengagihan beban baca-sahaja dan laporan: Menangani pertanyaan baca-sahaja perniagaan, eksport statistik dan pengambilan sandaran, sekali gus mengurangkan beban ke atas pangkalan data utama sumber.
- Pencegahan gelung dua hala dan peralihan kelabu: Mengelakkan penyalinan gelung melalui penanda sumber transaksi, serta menyokong perbandingan tulis-dua-hala dan latihan peralihan semasa penghijrahan.

## Berbilang Penyewa dan Tadbir Urus

- Pengasingan penyewa dan pangkalan data: Menyokong pengenal pasti penyewa dan pangkalan data peringkat `u64`; penyewa terbiar hanya menggunakan kira-kira 1 KB metadata, tanpa memperuntukkan bebenang atau Region yang berasingan.
- Penjadualan sambungan dan pengekangan: Berdasarkan [hio](https://crates.io/crates/hio), ia melaksanakan pengikatan setiap teras dan gelung peristiwa rangkaian tanpa kunci. Status sambungan terbiar boleh dikekang dan dihentikan untuk mengawal penggunaan memori asas.
- Tadbir urus masa tamat empat peringkat: Mengambil nilai bukan sifar terkecil daripada empat peringkat—penyewa, pangkalan data, pengguna dan sesi—sebagai had masa tamat, bagi mengawal selia pertanyaan perlahan dan transaksi berlarutan secara seragam.
- Pembahagian kos penggunaan: Mengira penggunaan baca-tulis, pengiraan dan storan secara masa nyata mengikut penyewa, pangkalan data dan pengguna, untuk memudahkan pembinaan sistem pengebilan berbilang penyewa.

## Bekas Skala Besar dan Pemecahan Perkataan Cina

- Storan ratusan juta bekas: Hash, Set, ZSet, List, Stream dan Bitmap di bawah Valkey(Redis) dipecahkan kepada subkunci versi dan disimpan dalam TiKV. Pemadaman bekas besar diselesaikan melalui penukaran versi bersama pembersihan asinkron di latar belakang, manakala barisan sekatan dibangunkan menggunakan aliran perubahan dan pemberitahuan antara teras.
- Pemecahan perkataan Cina dan carian teks penuh: Carian teks penuh SQL dan carian Valkey berkongsi [mcut](https://crates.io/crates/mcut) untuk pemecahan perkataan Cina serta [lexf](https://crates.io/crates/lexf) untuk penggabungan bentuk perkataan bagi membina indeks terbalik.

## Struktur Modul

| Direktori | Tanggungjawab |
| --- | --- |
| `core/` | Jenis bebas protokol, pengekodan aritmetik, penjujukan tupel dan penilaian ungkapan tervektor |
| `codec/` | Pengekodan binari dan alat penjanaan kod |
| `kv/` | Lapisan penghantaran gRPC TiKV, kawalan aliran, pemegang Keyspace dan penyelarasan transaksi |
| `engine/` | Metadata direktori, AutoID, indeks, storan transaksi, DDL dalam talian, partisi dan carian teks penuh |
| `pg/` | Protokol baris PostgreSQL, akses rangkaian, SPI, penyalinan logik dan pelayan |
| `sql/` | Penghuraian SQL, pengoptimum, penjanaan pelan pelaksanaan, paparan sistem, bahasa prosedur dan pencetus |
| `plugin/` | Pemalam lanjutan terbina dalam dan penyesuaian keserasian PG C ABI |
| `app/` | Masa jalan terbenam, demon perkhidmatan dan alat baris perintah |
| `tests/` | Penilaian keserasian teras dan kes pengesahan hujung ke hujung |

## Pembinaan dan Pelaksanaan

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Fail konfigurasi menggunakan format [NestedText](https://nestedtext.org/) (dihuraikan oleh [serde_nt](https://crates.io/crates/serde_nt)):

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

- `keyspace`: Nama Keyspace API v2.
- `auto_create_keyspace`: Sama ada untuk mencipta Keyspace secara automatik melalui PD apabila ia tidak wujud.
- `worker_core_cnt`: Bilangan teras kerja; satu lagi teras infrastruktur akan diperuntukkan secara automatik untuk CDC dan GC.
- `plain_listen`: Alamat pendengaran perkhidmatan teks biasa.
- `admin_listen`: Alamat pendengaran untuk bahagian pengurusan dan metrik pemantauan.
- `default_tenant_timeout`: Templat masa tamat lalai untuk penyewa baharu (milisaat; `0` bermakna tiada had).
- `tls_mode`: Mod keselamatan penghantaran; menyokong `disabled`, `allow` dan `require`.
- `tikv.pd_endpoint_li`: Senarai alamat nod PD yang dipisahkan dengan koma.

Keputusan ujian tekanan dan perbandingan prestasi boleh didapati di [bench](https://atomgit.com/anydb/bench).
