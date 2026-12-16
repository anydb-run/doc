# AnyDB

AnyDB ialah pangkalan data teragih berbilang protokol yang ditulis sepenuhnya dalam Rust. Dibina berasaskan storan kunci-nilai [TiKV](https://github.com/tikv/tikv) dan penjadualan bebas kunci bagi setiap teras, ia kini menyediakan PostgreSQL (PG) dan Valkey (Redis) sebagai barisan utama, sambil terus memperkukuh asas kongsi bagi org, catalog, transaksi, indeks, dan pengumpulan sampah. MariaDB (MySQL) dan Oracle (IvorySQL) masih mengekalkan pelaksanaan dan ujiannya tetapi dilumpuhkan secara lalai serta dipindahkan ke pelan hala tuju.

Ia menyatukan pelbagai protokol ke atas satu asas storan teragih, sokongan berbilang penyewa, dan pengukuran, sekali gus menghapuskan keperluan untuk menyelenggara kluster berasingan bagi enjin yang berbeza. Ia juga menyokong penskalaan mendatar yang lancar sehingga skala puluhan juta dan mampu menghoskan jutaan sambungan terbiar.

Selain beroperasi sebagai pangkalan data utama yang berdiri sendiri, AnyDB boleh disambungkan secara langsung sebagai replika kepada pangkalan data utama PostgreSQL (PG) atau Valkey (Redis) sedia ada untuk sandaran luar tapak, pembebanan analitik baca-sahaja, dan penghijrahan berperingkat. Keupayaan yang sama untuk MariaDB dan Oracle masih berada dalam pelan hala tuju.

## Sokongan Protokol

PostgreSQL dan Valkey diaktifkan secara lalai pada pelayan dan boleh dikurangkan secara terpilih menggunakan bendera ciri Cargo. MariaDB dan Oracle bukan sebahagian daripada set ciri lalai dan memerlukan pilihan masuk secara eksplisit. Setiap protokol mendengar pada port yang berasingan dan mengasingkan Keyspace miliknya sendiri menggunakan awalan yang boleh dikonfigurasikan, membolehkan satu kluster TiKV menghoskan beberapa instans AnyDB tanpa gangguan.

| Protokol | Port Lalai | Bendera Ciri | Keadaan Lalai | Skop Keserasian dan Replikasi |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Diaktifkan | Protokol PostgreSQL 19 dan replikasi logik dua hala melalui `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Diaktifkan | Protokol Valkey 9.2 (RESP2 secara lalai, dengan naik taraf RESP3 melalui `HELLO 3`), Lua 5.1/Fungsi (RESP2 secara lalai, dengan RESP3 diaktifkan melalui `setresp(3)`), dan replikasi `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Dilumpuhkan, pelan hala tuju | Protokol MariaDB 11.8 dan replikasi Binlog dua hala |
| Oracle(IvorySQL) | `1521` | `oracle` | Dilumpuhkan, pelan hala tuju | Semantik berasaskan [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokol TNS, dan aliran perubahan logik |

Ujian regresi hujung-ke-hujung yang merangkumi keserasian aliran kerja teras dengan aplikasi sumber terbuka dan alat pentadbiran tersedia dalam [compat](https://atomgit.com/anydb/compat).

## Replika dan Sandaran Luar Tapak

Dengan menelan strim replikasi asli setiap protokol, AnyDB dapat menyegerakkan data sebagai replika tanpa mengubah pangkalan data primer sedia ada atau kod aplikasi:

- Sandaran pemulihan bencana luar tapak: melanggan perubahan daripada primer huluan merentasi pusat data dan menyimpannya secara berpusat dalam kluster TiKV yang sama.
- Pengurangan beban bacaan sahaja dan pelaporan: mengendalikan pertanyaan perniagaan bacaan sahaja, eksport statistik, dan penarikan sandaran untuk mengurangkan beban pada primer sumber.
- Pencegahan gelung dua hala dan peralihan berperingkat: menggunakan pengecam asal transaksi untuk mencegah gelung replikasi, dengan sokongan untuk perbandingan tulisan dwi dan latihan peralihan semasa penghijrahan.

## Multi-Sewa dan Tadbir Urus

- Pengasingan organisasi dan pangkalan data: menyokong pengecam organisasi `u64` dan pengecam pangkalan data `u64`. Organisasi yang tidak aktif hanya menggunakan kira-kira 1 KB metadata dan tidak diperuntukkan bebenang khusus atau Rantau kosong.
- Penjadualan sambungan dan penyahhidratan: melaksanakan penetapan per-teras dan gelung peristiwa rangkaian tanpa kunci menggunakan [hio](https://crates.io/crates/hio). Keadaan sambungan yang tidak aktif boleh dinyahhidrat dan diparkir untuk memastikan penggunaan memori asas terkawal.
- Tadbir urus masa tamat empat peringkat: nilai terkecil yang bukan sifar merentasi peringkat organisasi, pangkalan data, pengguna, dan sesi digunakan sebagai had masa tamat, memberikan kekangan seragam terhadap pertanyaan yang perlahan dan transaksi yang berjalan lama.
- Pengukuran penggunaan dan peruntukan kos: menyediakan statistik masa nyata tentang bacaan dan tulisan, penggunaan pengkomputeran, serta storan mengikut organisasi, pangkalan data, dan pengguna, memudahkan pembinaan sistem pengebilan berbilang organisasi.

## Bekas Skala Besar dan Pemenggalan Perkataan Cina

- Storan untuk ratusan juta bekas: bekas Hash, Set, ZSet, List, Stream, dan Bitmap dalam Valkey (Redis) dipecahkan kepada subkunci versi dan disimpan dalam TiKV. Bekas besar dipadam melalui penukaran versi yang digabungkan dengan pembersihan latar belakang secara asinkron, manakala rangsangan untuk barisan sekatan didorong oleh strim perubahan dan pemberitahuan antara teras.
- Pemenggalan perkataan Cina dan carian teks penuh: carian teks penuh SQL dan Valkey Search kedua-duanya menggunakan [mcut](https://crates.io/crates/mcut) untuk pemenggalan perkataan Cina dan [lexf](https://crates.io/crates/lexf) untuk penormalan bentuk perkataan bagi membina indeks terbalik.

## Peta Jalan: MariaDB dan Oracle

Skop penghantaran yang boleh dilihat oleh pengguna untuk fasa ini ialah PostgreSQL, Valkey, dan asas kongsi. Suite protokol, dialek, paparan sistem, replikasi, dan keserasian MariaDB serta Oracle kekal dalam repositori dan gerbang regresi, tetapi ia bukan sebahagian daripada edaran lalai:

- Ciri Cargo lalai bagi `app/srv` dan `app/embed` hanya mengandungi `pg`, `valkey`, `builtin_all`, dan `pg_abi`; untuk membina MariaDB atau Oracle, ciri `mariadb` atau `oracle` perlu dinyatakan secara eksplisit.
- Konfigurasi pembangunan kontena dan setempat menetapkan `mariadb.enabled` dan `oracle.enabled` kepada `false` secara lalai; konfigurasi penyepaduan khusus boleh mengaktifkannya semula.
- Kad tugasan mereka terletak di bawah `issue/next/`, dikumpulan mengikut suite keserasian, pentadbiran, replikasi, aplikasi ekosistem, dan prestasi. Talian utama semasa tidak melancarkan landasan serentak untuknya.
- `./test.sh` dan `./sh/clippy.sh` terus menggunakan `--all-features`, jadi ujian sedia ada untuk kedua-dua enjin kekal sebagai gerbang anti-regresi dan bukannya sasaran penerimaan semasa.

Untuk mengaktifkannya semula, perlu mengurangkan tunggakan P0/P1 bagi PostgreSQL, Valkey, dan asas kongsi, menyediakan sekurang-kurangnya satu laluan penerimaan aplikasi sebenar yang boleh direplikasi, serta mengesahkan bahawa ia tidak mengambil alih laluan pelaksana atau protokol kongsi sekali lagi.

## Struktur Modul

| Direktori | Tanggungjawab |
| --- | --- |
| `core/` | Jenis agnostik protokol, pengekodan aritmetik, penseralan tupel, dan penilaian ungkapan tervector |
| `codec/` | Pengekodan binari dan alat penjanaan kod |
| `kv/` | Lapisan pengangkutan gRPC TiKV, kawalan aliran, pemegang Keyspace, dan penyelarasan transaksi |
| `engine/` | Metadata katalog, AutoID, indeks, storan transaksional, DDL dalam talian, pembahagian, dan carian teks penuh |
| `pg/` | Protokol wayar PostgreSQL, kemasukan rangkaian, SPI, replikasi logik, dan pelayan |
| `sql/` | Penghuraian SQL, pengoptimum, penjanaan pelan pelaksanaan, paparan sistem, bahasa atur cara, dan pencetus |
| `plugin/` | Pemalam sambungan terbina dalam dan penyesuai keserasian PG C ABI |
| `app/` | Masa jalan terbenam, demon perkhidmatan, dan alat baris perintah |
| `tests/` | Penilaian keserasian teras dan kes ujian pengesahan hujung ke hujung |

## Permulaan Pantas dengan Kontena

Klon repositori [penempatan kontena AnyDB](https://github.com/anydb-run/docker) yang berdiri sendiri untuk melancarkan kluster demo atau persekitaran pembangunan setempat dengan konsol terbina dalam dalam satu klik:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Kluster teras minimum (kekalan data dipasang pada ./data/pd dan ./data/tikv)
./up.js

# Atau lancarkan persekitaran pembangunan tempatan sekali klik dengan konsol pgAdmin 4 dan phpMyAdmin tanpa kata laluan
./dev.js
```

Untuk rangkaian di tanah besar China, anda boleh menggunakan URL AtomGit `https://atomgit.com/anydb/docker.git` sebagai gantinya; lihat [docker](https://atomgit.com/anydb/docker) untuk maklumat lanjut mengenai pilihan konfigurasi dan parameter.

## Membina dan Menjalankan

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Fail konfigurasi menggunakan format [NestedText](https://nestedtext.org/) dan dihurai oleh [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace`: Nama Keyspace API v2.
- `auto_create_keyspace`: sama ada Keyspace hendaklah dicipta secara automatik melalui PD jika tiada.
- `worker_core_cnt`: bilangan teras pekerja. Satu teras infrastruktur tambahan diperuntukkan secara automatik untuk CDC dan GC.
- `plain_listen`: alamat pendengaran untuk perkhidmatan teks biasa.
- `admin_listen`: alamat pendengaran untuk antara muka pentadbiran dan metrik pemantauan.
- `default_org_timeout`: templat tamat masa lalai untuk organisasi baharu, dalam milisaat (`0` bermakna tiada had).
- `tls_mode`: mod keselamatan pengangkutan; menyokong `disabled`, `allow`, dan `require`.
- `tikv.pd_endpoint_li`: senarai alamat nod PD yang dipisahkan dengan koma.

Lihat [bench](https://atomgit.com/anydb/bench) untuk ujian tekanan prestasi dan hasil perbandingan.
