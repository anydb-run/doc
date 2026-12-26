<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ms/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ms/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ms/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ms/mobile.24.svg" width="100%" alt="Klik untuk cuba AnyDB pangkalan data bersebari multi protokol" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB ialah pangkalan data protokol berbilang tersebar yang sepenuhnya ditulis dalam Rust. Ia berasaskan kekunci [TiKV](https://github.com/tikv/tikv)

Ia mengintegrasikan pelbagai protokol ke atas tapak storan tersebar, penyewaan berbilang dan metering penggunaan yang bersatu, tanpa perlu mengekalkan kluster berasingan bagi setiap enjin. Ia menyokong pengembangan mendatar yang lancar, boleh dikembangkan hingga skala berpuluh-puluh juta, dan mampu menampung berbilang juta sambungan idle.

Selain beroperasi sebagai pangkalan data utama berasingan, AnyDB juga boleh dipasang terus sebagai replika bagi pangkalan data utama PostgreSQL (PG) atau Valkey (Redis) sedia ada, untuk sandaran jarak jauh, pembebanan analisis baca-sahaja dan migrasi inkremental. Kecupan setara untuk MariaDB dan Oracle masih dalam peta jalan.

## Sokongan Protokol

PostgreSQL dan Valkey dikaktifkan secara lalai di pelayan, dan boleh dipangkas mengikut keperluan melalui tanda ciri Cargo. MariaDB dan Oracle bukan sebahagian daripada set ciri lalai, dan perlu diaktifkan secara eksplisit. Setiap protokol mendengar port berasingan dan mengasingkan ruang kekunci eksklusifnya melalui prefiks boleh konfigurasi, membolehkan satu kluster TiKV melawankan beberapa instans AnyDB tanpa saling mengganggu.

| Protokol | Port Lalai | Tanda Ciri | Status Lalai | Kompatibiliti & Skop Replikasi |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Diaktifkan | Protokol PostgreSQL 19 dan replikasi logik dua arah berasaskan `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Diaktifkan | Protokol Valkey 9.2 (RESP2 lalai, naik taraf kepada RESP3 melalui `HELLO 3`), Lua 5.1/fungsi (RESP2 lalai, RESP3 diaktifkan melalui `setresp(3)`) dan replikasi `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Dilumpangkan, peta jalan | Protokol MariaDB 13.2 dan replikasi Binlog dua arah |
| Oracle(IvorySQL) | `1521` | `oracle` | Dilumpangkan, peta jalan | Semantik berasaskan [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokol TNS dan aliran perubahan logik |

Ujian regresi hujung-ke-hujung yang merangkumi kompatibiliti dengan aliran kerja teras aplikasi dan alat pengurusan open source, lihat [compat](https://atomgit.com/anydb/compat) untuk butiran.

## Replika & Sandaran Jarak Jauh

Dengan menyerap aliran replikasi asli bagi setiap protokol, AnyDB boleh menyegerakkan data dalam mod replika tanpa mengubah pangkalan data utama atau kod aplikasi sedia ada:

- Sandaran kecalaman jarak jauh: Langganan perubahan pangkalan utama hulu merentas pusat data, dan mempamekannya secara berpusat ke dalam kluster TiKV yang sama.
- Pembahagian muatan baca-sahaja dan laporan: Menangani pertanyaan perniagaan baca-sahaja, eksport statistik dan penarikan sandaran, untuk mengurangkan muatan pada pangkalan utama sumber.
- Pencegahan gelung dua arah dan pemutusan bertahap: Menggunakan pengenal pasti sumber urusan untuk mencegah gelung replikasi, menyokong perbandingan penulisan berganda dan latihan pemutusan semasa migrasi.

## Berbilang Penyewa dan Tadbir Urus

- Pemisahan organisasi dan pangkalan data: Menyokong pengenal pasti organisasi `u64` dan pengenal pasti pangkalan data `u64`. Organisasi idle hanya menggunakan kira-kira 1 KB meta data, tanpa menugaskan benang khusus atau Region kosong.
- Jadualan sambungan dan penyusutan keadaan: Menggunakan [hio](https://crates.io/crates/hio) untuk mencapai pengikatan setiap teras dan gelung peristiwa rangkaian tanpa kunci. Keadaan sambungan idle boleh menyusut dan ditangguhkan untuk mengawal garis dasar memori dalam had yang munasabah.
- Tadbiran masa tamat empat tahap: Mengambil nilai bukan sifar terkecil daripada peringkat organisasi, pangkalan data, pengguna dan sesi sebagai had atas masa tamat, mengenakan kekangan bersatu terhadap pertanyaan perlahan dan urusan panjang.
- Metering penggunaan dan agihan kos: Menjana statistik masa nyata baca/tulis, pengkomputan dan penggunaan storan mengikut organisasi, pangkalan data dan pengguna, memudahkan pembinaan sistem pengebilan multi-organisasi.

## Kontena Skala Sangat Besar & Pembahagian Kata Bahasa Cina

- Storan kontena skala beratus juta: Kontena Hash, Set, ZSet, List, Stream dan Bitmap dalam Valkey (Redis) akan dipecahkan kepada sub-kekunci berversi dan disimpan dalam TiKV. Kontena besar dihapus melalui penukaran versi digabungkan dengan pembersihan latar belakang asinkron, manakala pengaktifan barisan penghalang didorong oleh aliran perubahan dan notifikasi antara teras.
- Pembahagian kata bahasa Cina & carian penuh: Carian penuh SQL dan Valkey Search kedua-duanya menggunakan [mcut](https://crates.io/crates/mcut) untuk pembahagian kata bahasa Cina, dan menggunakan [lexf](https://crates.io/crates/lexf) untuk normalisasi bentuk kata bagi pembinaan indeks terbalik.

## Peta Jalan: MariaDB & Oracle

Skop penghantaran berhadapan pengguna pada fasa ini termasuk PostgreSQL, Valkey dan komponen tapak bersama. Protokol, dialek, paparan sistem, replikasi dan suite kompatibiliti untuk MariaDB dan Oracle masih dikekalkan dalam repositori kod dan gerbang ujian regresi, tetapi tidak disertakan dalam edisi lalai:

- Ciri Cargo lalai untuk `app/srv` dan `app/embed` hanya merangkumi `pg`, `valkey`, `builtin_all` dan `pg_abi`; pembinaaan MariaDB atau Oracle memerlukan aktivasi eksplisit ciri `mariadb` atau `oracle`.
- Konfigurasi kontena dan pembangunan tempatan secara lalai menetapkan `mariadb.enabled` dan `oracle.enabled` kepada `false`; konfigurasi integrasi khusus boleh mengaktifkannya semula.
- Kad tugas berkaitan terletak di bawah direktori `issue/next/`, dikelompokkan mengikut kategori suite kompatibiliti, pengurusan, replikasi, aplikasi ekosistem dan prestasi. Garis utama semasa belum menugaskan laluan pengembangan selari untuk mereka.
- `./test.sh` dan `./sh/clippy.sh` masih menggunakan `--all-features`, oleh itu ujian sedia ada untuk kedua-dua enjin masih berkhidmat sebagai gerbang ujian regresi, bukan sasaran penerimaan semasa.

Untuk mengaktifkannya semula, tugas tertunggak P0/P1 bagi PostgreSQL, Valkey dan komponen tapak bersama perlu diselesaikan terlebih dahulu, menyediakan sekurang-kurangnya satu laluan penerimaan aplikasi dunia sebenar yang boleh dipulihkan, dan mengesahkan bahawa mereka tidak akan menduduki pelaksana bersama atau laluan protokol sekali lagi.

## Struktur Modul

| Direktori | Tanggungjawab |
| --- | --- |
| `core/` | Jenis tak bergantung protokol, pengkodan/pemecahan bingkai, pengekodan aritmetik, penserasian tupel, struktur tapak carian penuh dan penilaian ungkapan vektor |
| `net/` | Primitif rangkaian bersama merentas protokol dan perkhidmatan pendengar |
| `kv/` | Lapisan penghantaran TiKV gRPC, pemproses bersama, kawalan trafik, pemegang Keyspace dan penyelarasan urusan |
| `engine/` | Meta data katalog, AutoID, indeks, storan urusan, DDL dalam talian, pembahagian, carian penuh, katalog organisasi, metering penggunaan dan penangkapan perubahan |
| `sql/` | Dialek SQL, perwakilan antara, pengoptimuman pelan, pelaksana, mesin maya, dan pencetus |
| `db/pg/` | Protokol PostgreSQL, penghuraian, pengikatan, akses rangkaian, enjin, paparan sistem, dan replikasi logik |
| `db/valkey/` | Protokol Valkey, storan, pelayan, replikasi, baris giliran, Lua, JSON, dan carian |
| `db/mariadb/`、`db/oracle/` | Protokol dan pelaksanaan MariaDB serta Oracle dalam peta hala tuju |
| `plugin/` | Pemalam lanjutan terbina dalam dan penyesuai serasi PG C ABI |
| `app/` | Masa jalan terbenam, demon perkhidmatan, antara muka pengurusan, dan alat baris perintah |
| `dev/` | Gantian ujian dan masa jalan bantuan pembangunan |
| `tests/` | Kes ujian penilaian keserasian teras dan pengesahan hujung ke hujung |

## Permulaan pantas menggunakan kontena

Klon [repositori penggunaan kontena AnyDB](https://github.com/anydb-run/docker) yang berasingan, dan anda boleh memulakan kluster demonstrasi atau persekitaran pembangunan tempatan dengan konsol terbina dalam dalam satu klik:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Kluster teras minimum (data dipertahankan secara kekal ke ./data/pd dan ./data/tikv)
./up.js

# Atau mulakan melalui persekitaran pembangunan tempatan satu klik, yang merangkumi konsol pgAdmin 4 dan phpMyAdmin tanpa kata laluan
./dev.js
```

Untuk rangkaian di Tanah Besar China, anda boleh menggunakan alamat AtomGit `https://atomgit.com/anydb/docker.git` sebagai gantian; untuk maklumat lanjut mengenai pilihan konfigurasi dan parameter, sila rujuk [docker](https://atomgit.com/anydb/docker).

## Pembinaan dan Pelaksanaan

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Menjalankan ujian

Jalankan `./test.sh` dalam direktori akar repositori, aktifkan semua ciri, laksanakan ujian biasa dan rangkumkan item yang gagal. Semasa pembangunan, gunakan `-p` untuk memilih pakej dan `--test` untuk memilih kumpulan ujian bagi mengelakkan pengkompaian ujian yang tidak berkaitan. Anda boleh menambah fragmen nama kes ujian di hujung.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Kes ujian kebenaran, perintah, rangkaian, saluran paip, dan storan Valkey masing-masing berada di bawah `access`, `command`, `network`, `pipeline`, dan `storage`. Masukkan kes ujian baharu ke dalam direktori yang sepadan dan daftar modul dalam `main.rs`. Ujian yang memerlukan pengagih global bebas perlu dikompilkan secara berasingan.

Antara muka pengurusan mempunyai ruang kerja tersendiri; jalankan `./app/admin/test.sh` untuk memeriksa kebenaran tempatan serta baca dan tulis penggunaan. Tambah `--all` untuk mengesahkan pembukaan pangkalan data sebenar, kumpulan pengiraan, dan aliran pengukuran secara serentak; `anydbd` perlu dibina terlebih dahulu.

### Konfigurasi

Fail konfigurasi menggunakan format [NestedText](https://nestedtext.org/) dan dihuraikan oleh [serde_nt](https://crates.io/crates/serde_nt):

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
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: Awalan ruang kunci API v2 yang dikongsi oleh semua enjin.
- `node_id`: Nombor nod pengiraan unik global.
- `auto_create_keyspace`: Sama ada untuk mencipta ruang kunci secara automatik melalui PD jika ia tidak wujud.
- `worker_core_cnt`: Bilangan teras pekerja. Sistem akan memperuntukkan satu teras infrastruktur tambahan secara automatik untuk CDC dan GC.
- `admin_listen`: Alamat pendengaran untuk antara muka pengurusan dan metrik pemantauan.
- `default_org_timeout`: Templat masa tamat lalai untuk organisasi yang baru dicipta, dalam milisaat (`0` bermakna tiada had).
- `tls_mode`: Mod keselamatan penghantaran; menyokong `disabled`, `allow`, dan `require`; dua yang terakhir memerlukan konfigurasi serentak `tls_cert` dan `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: Bahagian konfigurasi bebas bagi setiap enjin; `enabled` mengawal suis pendengaran, manakala `plain_listen` mengkonfigurasi alamat pendengaran teks biasa.
- `valkey.inline_value_max_byte`: Had penyimpanan nilai dalam talian; setelah melebihi had ini, ia dipindahkan ke laluan berpecah.
- `tikv.pd_endpoint_li`: Senarai alamat nod PD yang dipisahkan oleh koma.

## Pelepasan Pra-kompilasi dan Pembinaan Rentas Platform

Setiap kali tag `pg-v*` dihantar, aliran kerja akan membina pakej pelepasan secara serentak dalam kontena Linux untuk enam sasaran iaitu Linux, macOS dan Windows (MSVC) (`anydb.pg-<os>-<arch>.tar.zst` dan `SHA256SUMS.txt`), kemudian melepaskannya ke GitHub Releases.

Aliran kerja pembinaan pra-ujian, pengesahan dan pelepasan sekali klik di peranti tempatan:

```bash
# Kompilasi silang tempatan menggunakan Docker dan sahkan semua sasaran (secara lalai menggunakan sumber imej ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Pratonton atau laksanakan pelepasan sekali klik (kemas kini VERSION, hantar, cipta tag dan hantar ke GitHub melalui SSH)
./dist.js --dry-run
./dist.js
```

Untuk maklumat mengenai pemboleh ubah persekitaran berperingkat (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), kemas kini imej berjadual dan skrip aliran kerja, rujuk [Pelepasan Rentas Platform dan Integrasi Berterusan](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Untuk maklumat lanjut mengenai ujian tekanan prestasi dan hasil perbandingan, sila rujuk [bench](https://atomgit.com/anydb/bench).
