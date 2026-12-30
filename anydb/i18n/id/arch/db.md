# Lapisan Basis Data Relasional

Di atas lapisan penyimpanan objek, dibangun basis data relasional terdistribusi yang secara native kompatibel dengan PostgreSQL, menyeimbangkan ringannya skala tunggal dengan kemampuan penskalaan horizontal.

## Kompatibilitas dengan PostgreSQL

- Kompatibilitas protokol dan ekosistem secara native:

  Secara langsung kompatibel dengan protokol wire PostgreSQL, dapat terhubung tanpa cela ke `psql` dan driver yang sudah ada di berbagai bahasa, tanpa perlu mengubah kode bisnis.

  Mendukung transaksi lengkap, optimisasi kueri, perubahan skema secara online, dan replikasi logis; selain dapat berjalan sebagai master independen, juga dapat berlangganan aliran replikasi logis dari PostgreSQL yang sudah ada untuk pencadangan, pembagian beban baca, atau migrasi mulus.

- Plugin bawaan yang siap pakai:

  Kami menulis ulang plugin PostgreSQL umum berikut ini dengan Rust dan langsung menyertakannya ke dalam mesin, sehingga tidak perlu menginstal pustaka dinamis eksternal. Cukup jalankan `CREATE EXTENSION` untuk mengaktifkannya:

  - [pgvector](https://github.com/pgvector/pgvector): Penyimpanan vektor dan pencarian kemiripan, digunakan untuk memori agen dan pencarian semantik.
  - [pg_cron](https://github.com/citusdata/pg_cron): Penjadwal tugas bawaan database, menjalankan SQL secara berkala dengan sintaks Cron standar.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Pencocokan teks fuzzy dan pencarian kesamaan berdasarkan trigram.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Fungsi enkripsi-dekripsi umum seperti hash, enkripsi, dan ringkasan kriptografis.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Menghasilkan UUID (Identitas Unik Global) dalam berbagai format standar.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Tipe string yang
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Menghilangkan simbol aksen pada karakter multibahasa untuk memudahkan pencarian terpadu.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Menghitung jarak edit string dan kemiripan pengucapan.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Menyimpan kumpulan pasangan kunci-nilai ringan dalam satu kolom.

  Selain itu, mesin secara native mendukung pencarian teks penuh dalam bahasa Mandarin dan multibahasa, serta menyediakan lapisan kompatibilitas ekstensi C native sehingga plugin PostgreSQL eksternal dapat dimuat sesuai kebutuhan.

## Mesin kunci-nilai yang dibangun di atas penyimpanan objek

- Mesin terdistribusi yang berorientasi pada penyimpanan objek (merujuk pada [SlateDB](https://github.com/slatedb/slatedb)):

  Basis data konvensional langsung menulis tabel dan indeks sebagai kumpulan file lokal, terbatas oleh kapasitas single-node dan jumlah file handle.

  AnyDB mengadopsi pendekatan [SlateDB](https://github.com/slatedb/slatedb) dengan membangun mesin LSM terdistribusi langsung di atas lapisan penyimpanan objek: penulisan terlebih dahulu dicatat ke log pre-write, setelah data di-flush ke disk terbentuk file data terurut immutable dan daftar versi, yang semuanya disimpan di lapisan penyimpanan objek.

  Dibandingkan basis data terdistribusi tiga-replica konvensional (data disimpan dalam tiga replika, masing-masing replika melakukan merge berulang), penyimpanan langsung di lapisan penyimpanan objek secara alami mewarisi keunggulan erasure coding dan kompresi transparan, menghemat lebih dari setengah kapasitas disk, serta menghilangkan pemborosan penulisan dan daya komputasi akibat merge berulang multi-replica.

  Penggabungan file data latar belakang dan garbage collection hanya perlu dijalankan sekali, dan dapat dipecah ke proses independen `anydb-compactd` yang dideploy di mesin murah untuk selesai secara asinkron, tanpa merebut CPU dan bandwidth disk dari query online.

- Penyatuan penyimpanan objek dengan mesin basis data, menghilangkan overhead panggilan jarak jauh:

  Skema "basis data ditambah penyimpanan objek cloud" yang umum di pasaran, setiap kali log di-flush ke disk atau cold data ditarik kembali harus melalui HTTPS ke layanan S3 eksternal, melewati resolusi nama domain, handshake enkripsi, autentikasi tanda tangan, dan perutean gateway; satu permintaan biasanya membutuhkan 10 hingga 50 milidetik, ekor panjang sering mencapai 50 hingga 150 milidetik atau lebih, dan penulisan frekuensi tinggi juga menghasilkan tagihan panggilan API yang tidak sedikit.

  AnyDB menyatukan penyimpanan objek dan mesin basis data dalam satu sistem, sepenuhnya melewati jalur gateway S3 eksternal:

  Pada node single-node atau node hybrid penyimpanan-komputasi, mesin basis data memanggil lapisan penyimpanan objek secara langsung dalam proses yang sama, tanpa overhead serialisasi jaringan, langsung menggunakan baca-tulis NVMe lokal; satu round-trip berada di level 0,1 hingga 0,5 milidetik.

  Dalam cluster multi-node, bahkan untuk baca-tulis antar-mesin, antar-node menggunakan koneksi langsung biner QUIC ringan (jaringan internal secara default menggunakan transmisi langsung tanpa enkripsi dengan verifikasi CRC32C, lintas jaringan publik mengaktifkan enkripsi autentikasi TLS dua arah sesuai kebutuhan); round-trip di jaringan lokal biasanya sekitar 0,5 hingga 2 milidetik.

  Secara estimasi keseluruhan, dibandingkan arsitektur yang mengexternalkan penyimpanan objek cloud, AnyDB pada dua jalur inti—sinkronisasi flush log transaksi dan cold query fetch—biasanya dapat menurunkan latensi 10 hingga 50 kali (dari puluhan milidetik menjadi sub-milidetik atau 1 hingga 2 milidetik), sekaligus sepenuhnya menghemat biaya per-panggilan penyimpanan objek eksternal.

  Dalam pengujian benchmark YCSB 8-core, latensi median point query SQL end-to-end sekitar 0,13 milidetik, latensi median beban campuran baca-tulis sekitar 0,86 milidetik, respons keseluruhan mendekati level basis data lokal.

## Cache hybrid dua tingkat dan cold read on-demand

- Cache hybrid dua tingkat memori-plus-disk lokal (merujuk pada [foyer](https://github.com/foyer-rs/foyer)):

  Untuk memiliki biaya rendah dan kapasitas tak terbatas dari penyimpanan objek sekaligus latensi rendah seperti basis data lokal, mesin mengadopsi referensi [foyer](https://github.com/foyer-rs/foyer) dan mengimplementasikan cache hybrid dua tingkat lock-free per-core.

  Tingkat pertama menggunakan cache `S3-FIFO` di memori, tingkat kedua menggunakan cache NVMe regional disk lokal, dan melalui frequency filter hanya membiarkan blok data hotspot yang sering diakses ditulis ke disk, menghindari pindai tabel besar yang sesekali mengevakuasi cache hot.

  Permintaan fetch konkuren untuk blok data yang sama juga akan otomatis digabungkan dan dihilangkan duplikatnya, mencegah invalidasi hotspot menyebabkan cache breakdown.

- Cold read on-demand berbutir halus:

  Ketika cold query mengalami cache miss, tidak perlu mengunduh seluruh file data.

  Point query menarik rentang presisi berdasarkan blok data 16 KB default (dapat diatur 4 KB hingga 64 KB); saat pertama kali membaca ekor file cold, indeks dan filter ditarik sekaligus 64 KB.

  Range scan menggabungkan blok-blok tetangga secara otomatis menjadi pembacaan kontinu maksimal 1 MB, mempertimbangkan latensi cold start dan throughput sekuensial.

## Komputasi stateless dan jaminan persistensi

- Lapisan komputasi bersifat stateless, dapat di-scale up/down kapan saja, dan tidak membebani saat node crash:

  Gateway SQL yang menangani koneksi dan eksekusi kueri sepenuhnya stateless, tidak menyimpan data persisten apa pun secara lokal, dan dapat menambah atau mengurangi node kapan saja sesuai lalu lintas.

  Node komputasi key-value yang menangani baca-tulis shard juga tidak bergantung pada disk lokal untuk menyimpan data otoritatif: buffer tulis memori dan dua tingkat cache hanyalah lapisan akselerasi yang dapat dibuang kapan saja; node hanya melayani shard melalui hak eksklusif berbasis lease.

  Apapun node komputasi yang mengalami mati listrik tak terduga, dibunuh, atau langsung di-offline-kan, tidak membutuhkan penyelamatan manual atau penyalinan disk lokal.

  Setelah lease node lama berakhir (default 15 detik, dapat dikonfigurasi sesuai kebutuhan) atau setelah handover shutdown proaktif, node lain dalam cluster secara otomatis mengambil alih shard: pertama meningkatkan secara atomik nomor epoch di lapisan penyimpanan objek untuk membangun fence, langsung menolak penulisan tertunda yang mungkin masih tersisa dari node lama guna mencegah split-brain; lalu membaca manifest terbaru dari penyimpanan objek dan mereplay log yang belum di-flush ke disk, sehingga layanan dapat segera dipulihkan.

- Jaminan persistensi (nol kehilangan transaksi ter-commit):

  Semua commit transaksi pada database relasional—baik single-shard maupun cross-shard—dipaksa melewati jalur group commit sinkron: log pre-write dari beberapa transaksi konkuren digabungkan menjadi batch, dan harus menunggu penulisan persisten ke lapisan penyimpanan objek serta menerima konfirmasi sebelum mengembalikan keberhasilan commit ke klien.

  Pada cluster multi-node, log akan melewati penulisan disk redundan multi-mesin di lapisan bawah; selama klien menerima keberhasilan `COMMIT`, meskipun node komputasi kehilangan daya satu milidetik kemudian, data ter-commit tidak akan pernah hilang (nol kehilangan data), dan transaksi yang belum ter-commit akan di-rollback secara otomatis setelah pemulihan kegagalan.

  Engine key-value di lapisan dasar juga mempertahankan mode flush batch asinkron yang opsional, untuk skenario berbasis cache yang dapat menoleransi jendela kehilangan data sangat singkat dan mengejar throughput ekstrem, dapat dipilih sesuai kebutuhan; sementara transaksi SQL standar secara default menjamin flush sinkron secara ketat.

## Implementasi Transaksi Terdistribusi

- Tanpa Otoritas Waktu Terpusat dan Snapshot Multi-Versi:

  AnyDB tidak bergantung pada server otoritas waktu terpusat yang terpisah, sehingga menghindari bottleneck titik-tunggal terpusat dan round-trip tambahan untuk mengambil timestamp antar-node.

  Setiap node menggunakan Hybrid Logical Clock (HLC) untuk menghasilkan timestamp versi yang monoton meningkat secara global; semua data disimpan dalam multi-versi berdasarkan key ditambah timestamp, request baca langsung membaca versi snapshot yang sesuai, dan baca-tulis tidak saling memblokir.

- Buffer Tulis Lokal dan Savepoint Ringan:

  Modifikasi selama eksekusi transaksi terlebih dahulu dicache di lapisan overlay lokal, sehingga tidak mengotori penyimpanan bawah sebelum commit.

  Nested `SAVEPOINT` dan rollback parsial hanya membatalkan key yang dimodifikasi oleh sub-transaksi tersebut sendiri; overheadnya sebanding dengan volume perubahan sub-transaksi, cocok untuk logika bisnis kompleks dan penanganan pengecualian.

- Jalur Cepat Tanpa Koordinasi untuk Single-Shard:

  Sebagian besar transaksi single-database atau single-shard tidak perlu menginisiasi two-phase commit yang kompleks.

  Saat commit, jika semua modifikasi jatuh di shard yang sama, engine secara serial memverifikasi konflik tulis dan pre-condition langsung di dalam shard, lalu menulis log melalui satu kali group commit sinkron yang langsung berlaku secara atomik—tanpa catatan status transaksi tambahan dan tanpa overhead koordinasi antar-node.

- Two-Phase Commit Cross-Shard Sesuai Kebutuhan:

  Ketika suatu transaksi secara bersamaan memodifikasi beberapa shard, secara otomatis naik ke two-phase commit yang menggunakan primary key sebagai titik commit atomik tunggal:

  Fase 1 (Prepare): Secara konkuren menulis intent lock persisten (merekam lokasi primary key dan waktu kedaluwarsa) serta record pending ke semua shard yang terlibat, lalu mem-flush secara sinkron; jika shard mana pun mendeteksi konflik, segera hentikan dan bersihkan intent lock.

  Fase 2 (Commit Atomik Primary Key): Menulis status ter-commit dan timestamp commit ke shard tempat primary key berada, lalu mem-flush secara sinkron. Begitu langkah ini berhasil, seluruh transaksi terdistribusi dinyatakan berlaku secara atomik; meskipun coordinator node crash pada saat itu, request berikutnya yang membaca intent lock residu akan secara otomatis memeriksa status primary key untuk melanjutkan commit atau membersihkan lock kedaluwarsa.

  Fase 3 (Berlaku di Shard Lain): Secara konkuren mengonversi intent lock pada shard-partisipan lainnya menjadi versi data resmi dan membersihkan record lock.

- Level Isolasi Lengkap dan Lock Baris Pesimis:

  Mendukung secara native standar PostgreSQL `READ COMMITTED` (default, setiap statement membaca snapshot ter-commit terbaru), `REPEATABLE READ` (isolasi snapshot level transaksi), dan `SERIALIZABLE` terdistribusi (memverifikasi read set dan predikat epoch saat commit untuk mencegah write skew).

  Juga mendukung lock baris pesimis `SELECT ... FOR UPDATE` dan `FOR SHARE`; update pada baris hot dengan kompetisi tinggi langsung di-queue untuk dikunci, menghindari perputaran sia-sia optimistic retry.

## Database Tanpa Batas dan Tabel Tanpa Batas

PostgreSQL native untuk setiap database atau tabel yang dibuat harus membuat direktori baru di file system, beberapa file fisik, dan menyalin katalog sistem, sehingga menempati beberapa MB disk serta memori resident dan file handle yang cukup besar; membuat puluhan ribu akan membuat node kewalahan.

Di AnyDB, setiap organisasi, database, dan tabel hanyalah prefiks penomoran ringan di dalam ruang key terurut yang seragam; semua data baris, indeks, dan katalog sistem disimpan dengan pengkodean key-value yang seragam.

Membuat database dan tabel tidak membuat file fisik, tidak mengalokasikan proses independen atau pool memori tetap: membuat organisasi kosong atau database kosong baru hanya menambah sekitar 1 KB metadata di disk; membuat tabel kosong baru hanya menambah beberapa ratus byte metadata struktur tabel.

Metadata dan blok data saat runtime dimuat sesuai kebutuhan dan secara otomatis dievakuasi saat idle. Bahkan jika cluster berisi jutaan database dan tabel yang dibuat oleh agen lalu lama dormant, overhead memori hampir nol saat tidak ada request, merespons seketika saat ada request, dan saat volume bisnis meledak, mekanisme shard di lapisan dasar yang sama secara otomatis melakukan scale horizontal.

## Rencana Jangka Panjang

Selanjutnya, dukungan protokol Valkey, MariaDB, dan Oracle akan diperluas di atas platform dasar yang sama.

Ini bukan sekadar menjejalkan beberapa database ke dalam proses yang sama, melainkan berasal dari desain decoupled di lapisan dasar:

- Decoupling Protokol dan Eksekusi Penyimpanan:

  Penyimpanan objek, key-value transaksi terdistribusi, indeks, pencarian full-text, serta planner dan eksekutor kueri SQL generik, semuanya decoupled dari protokol wire database spesifik.

  Untuk mengintegrasikan protokol database baru, cukup mengimplementasikan adaptasi protokol jaringan dan dialek sintaks yang sesuai, serta langsung menggunakan ulang kernel penyimpanan dan eksekusi yang telah terverifikasi.

- Isolasi Multi-Tenancy dan Ruang Key yang Terpadu:

  Pengawasan jaringan, isolasi organisasi, verifikasi izin, dan pengukuran penggunaan real-time di-abstraksi berdasarkan tipe engine sejak awal desain; protokol berbeda menyimpan data di bawah prefiks ruang key yang independen, tanpa saling mengganggu.

  Saat nanti beberapa protokol database diaktifkan, cukup merawat satu set cluster penyimpanan dan sistem operasi yang sama, tanpa perlu deployment dan backup terpisah untuk setiap database.

## Langkah Berikutnya

- [Runtime Fungsi dan Layanan Ekstensi](./runtime.md): Pelajari fungsi serverless dalam proses, tugas terjadwal, dan infrastruktur backend website.
- [Provisioning dan Izin PostgreSQL](../pg/provision.md): Buat organisasi, database, role, dan aktifkan ekstensi bawaan.
- [Koneksi dan Penggunaan Harian](../pg/usage.md): Menggunakan `psql`, driver bahasa, pencarian vektor, tugas terjadwal, dan kueri tagihan.
- [Cluster Produksi](../deploy/cluster.md): Deploy cluster tiga-node high-availability atau cluster pemisahan storage dan komputasi.
