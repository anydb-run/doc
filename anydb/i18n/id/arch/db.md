# Lapisan Basis Data Relasional

Di atas lapisan penyimpanan objek, dibangun basis data relasional terdistribusi yang secara native kompatibel dengan PostgreSQL, sekaligus menyeimbangkan ringannya deployment satu mesin dengan kemampuan penskalaan horizontal.

## Kompatibel dengan PostgreSQL

- Kompatibilitas protokol dan ekosistem bawaan:

  Kompatibel langsung dengan protokol jaringan PostgreSQL, dapat terhubung mulus menggunakan `psql` dan driver yang sudah ada di berbagai bahasa, tanpa perlu menulis ulang kode bisnis.

  Mendukung transaksi lengkap, optimasi kueri, modifikasi skema daring, dan replikasi logis; selain dapat berjalan sebagai basis data primer independen, juga dapat berlangganan alur replikasi logis PostgreSQL yang sudah ada untuk pencadangan, pengalihan beban baca, atau migrasi mulus.

- Plugin bawaan siap pakai:

  Kami menulis ulang plugin PostgreSQL umum berikut dengan Rust dan langsung menyematkannya ke dalam mesin, sehingga tidak perlu menginstal pustaka dinamis eksternal. Cukup jalankan `CREATE EXTENSION` untuk mengaktifkannya:

  - [pgvector](https://github.com/pgvector/pgvector): Penyimpanan vektor dan pencarian kemiripan, digunakan untuk memori agen cerdas dan pencarian semantik.
  - [pg_cron](https://github.com/citusdata/pg_cron): Kompatibel dengan tugas terjadwal bawaan basis data dalam mode `cron`, menjalankan SQL secara berkala menggunakan sintaks Cron standar.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Pencocokan teks samar dan pencarian kemiripan berbasis trigram.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Fungsi kriptografi umum seperti hashing, enkripsi, dan ringkasan kata sandi.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Menghasilkan UUID pengidentifikasi unik global dalam berbagai format standar.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Tipe string yang tidak membedakan huruf besar dan kecil, sering digunakan untuk alamat email dan nama pengguna.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Menghapus tanda diakritik pada karakter multibahasa untuk memudahkan pencarian terpadu.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Menghitung jarak edit string dan tingkat kemiripan pelafalan.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Menyimpan kumpulan pasangan kunci-nilai ringan dalam satu kolom.

  Selain itu, mesin ini secara native mendukung pencarian teks penuh dalam bahasa Mandarin dan multibahasa, serta menyediakan lapisan kompatibilitas ekstensi C native sehingga plugin PostgreSQL eksternal dapat dimuat sesuai kebutuhan.

## Mesin kunci-nilai di atas penyimpanan objek

- Mesin terdistribusi untuk penyimpanan objek (lihat [SlateDB](https://github.com/slatedb/slatedb)):

  Database tradisional menulis tabel dan indeks langsung ke sekumpulan file lokal, sehingga terbatas oleh kapasitas satu mesin dan jumlah handle file.

  AnyDB mengadopsi pendekatan [SlateDB](https://github.com/slatedb/slatedb) dengan membangun mesin LSM terdistribusi langsung di atas lapisan penyimpanan objek: penulisan masuk terlebih dahulu ke log pra-tulis, lalu setelah data ditulis ke disk, terbentuk file data terurut yang tidak dapat diubah beserta daftar versi, yang semuanya disimpan di lapisan penyimpanan objek.

  Dibandingkan database terdistribusi tiga-replika tradisional (data disimpan dalam tiga replika yang masing-masing melakukan penggabungan berulang), penempatan langsung di lapisan penyimpanan objek secara inheren mewarisi keunggulan erasure coding dan kompresi transparan, sehingga penggunaan disk berkurang lebih dari separuh serta menghilangkan pemborosan penulisan dan daya komputasi akibat penggabungan berulang antar replika.

  Penggabungan file data dan pemungutan sampah di latar belakang cukup dieksekusi sekali, bahkan dapat didelegasikan ke proses independen `anydb-compactd` yang dijalankan di mesin berbiaya rendah secara asinkron, sehingga tidak merebut CPU dan bandwidth disk dari kueri online.

- Penyimpanan objek dan mesin database terintegrasi, menghilangkan overhead panggilan jarak jauh:

  Solusi "basis data plus penyimpanan objek cloud" yang umum di pasaran mengharuskan setiap penulisan log ke disk atau pengambilan kembali data dingin melewati panggilan HTTPS ke layanan S3 eksternal, yang melewati resolusi domain, jabat tangan enkripsi, otentikasi tanda tangan, dan penerusan gateway. Satu permintaan biasanya membutuhkan 10 hingga 50 milidetik, dengan ekor panjang sering mencapai 50 hingga lebih dari 150 milidetik. Penulisan berfrekuensi tinggi juga akan menghasilkan tagihan panggilan antarmuka yang signifikan.

  AnyDB mengintegrasikan penyimpanan objek dan mesin basis data ke dalam satu sistem, sepenuhnya menghindari jalur gateway S3 eksternal:

  Pada node tunggal atau node yang menggabungkan penyimpanan dan komputasi, mesin basis data memanggil lapisan penyimpanan objek secara langsung dalam proses yang sama, tanpa overhead serialisasi jaringan, dan langsung menggunakan baca-tulis NVMe lokal. Satu kali bolak-balik berada di tingkat 0,1 hingga 0,5 milidetik.

  Dalam klaster multi-node, bahkan saat baca-tulis lintas mesin, komunikasi antar-node tetap menggunakan koneksi langsung biner QUIC yang ringan (di jaringan internal, transmisi langsung tanpa enkripsi dengan verifikasi CRC32C menjadi default; untuk jaringan publik, otentikasi enkripsi TLS dua arah dapat diaktifkan sesuai kebutuhan). Bolak-balik di dalam jaringan lokal biasanya sekitar 0,5 hingga 2 milidetik.

  Secara keseluruhan, dibandingkan arsitektur yang menggunakan penyimpanan objek cloud eksternal, AnyDB dapat mengurangi latensi pada dua jalur inti—penulisan sinkron log transaksi ke disk dan pengambilan kembali kueri dingin—sekitar 10 hingga 50 kali (dari puluhan milidetik menjadi submilidetik atau 1 hingga 2 milidetik), sekaligus sepenuhnya menghemat biaya per permintaan ke penyimpanan objek eksternal.

  Dalam pengujian tolok ukur YCSB dengan 8-core, latensi median kueri titik SQL ujung-ke-ujung sekitar 0,13 milidetik, latensi median beban campuran baca-tulis sekitar 0,86 milidetik. Respons keseluruhan mendekati tingkat basis data lokal.

## Cache hibrida dua tingkat dan pembacaan dingin sesuai kebutuhan

- Cache hibrida dua tingkat memori dan disk lokal (referensi [foyer](https://github.com/foyer-rs/foyer)):

  Agar memiliki biaya rendah dan kapasitas tak terbatas dari penyimpanan objek sekaligus latensi rendah layaknya basis data lokal, mesin ini mengimplementasikan cache hibrida dua tingkat tanpa kunci per-core dengan mengacu pada [foyer](https://github.com/foyer-rs/foyer).

  Tingkat pertama menggunakan cache `S3-FIFO` di memori, sedangkan tingkat kedua menggunakan cache disk area NVMe lokal. Melalui filter frekuensi, hanya blok data panas yang diakses berulang kali yang masuk ke disk, sehingga pemindaian tabel besar yang sesekali terjadi tidak mengosongkan cache panas.

  Permintaan pengambilan kembali yang konkuren untuk blok data yang sama juga akan digabungkan dan dideduplikasi secara otomatis, untuk mencegah cache breakdown akibat kedaluwarsa data panas.

- Pembacaan dingin granular sesuai kebutuhan:

  Saat kueri dingin tidak ditemukan di cache, tidak perlu mengunduh seluruh file data.

  Kueri titik mengambil data secara presisi berdasarkan blok data default 16 KB (dapat disesuaikan 4 KB hingga 64 KB). Saat bagian akhir file dingin pertama kali dibaca, indeks dan filter diambil kembali sekaligus dalam satu unduhan 64 KB.

  Pemindaian rentang secara otomatis menggabungkan blok-blok berdekatan menjadi pembacaan kontinu berukuran maksimal 1 MB, menyeimbangkan latensi cold start dan throughput sekuensial.

## Komputasi Stateless dan Jaminan Persistensi

- Layer komputasi bersifat stateless, dapat diskalakan naik-turun kapan saja, dan kegagalan tidak membebani sistem:

  SQL gateway yang menangani koneksi dan eksekusi kueri sepenuhnya stateless, tidak menyimpan data persisten apa pun secara lokal, dan jumlah node dapat ditambah atau dikurangi kapan saja sesuai lalu lintas.

  Node komputasi key-value yang menangani pembacaan dan penulisan sharding juga tidak bergantung pada disk lokal untuk menyimpan data otoritatif: penyangga penulisan memori dan cache dua tingkat hanyalah layer akselerasi yang dapat dibuang kapan saja; node hanya melayani sharding melalui hak eksklusif berbasis lease.

  Jika node komputasi mana pun kehilangan daya secara tidak sengaja, dihentikan paksa, atau langsung offline, tidak diperlukan penyelamatan manual maupun penyalinan disk lokal.

  Setelah lease node lama berakhir (default 15 detik, dapat dikonfigurasi sesuai kebutuhan) atau node tersebut secara aktif menyerahkan tugas sebelum dimatikan, node lain dalam klaster akan otomatis mengambil alih sharding: pertama, epoch dinaikkan secara atomik di layer object storage untuk membentuk fence, sehingga menolak penulisan tertunda yang mungkin masih tersisa dari node lama dan mencegah split-brain; kemudian, manifest terbaru dibaca dari object storage dan log yang belum flush ke disk diputar ulang, sehingga layanan dapat dipulihkan dengan

- Garansi persistensi (nol kehilangan transaksi yang sudah commit):

  Semua commit transaksi pada basis data relasional—baik yang berada dalam satu shard maupun lintas shard—wajib melewati jalur commit grup sinkron: log pra-tulis dari beberapa transaksi konkuren digabungkan menjadi batch, dan harus menunggu hingga persistensi berhasil ditulis ke lapisan penyimpanan objek serta konfirmasi diterima sebelum mengembalikan hasil commit sukses ke klien.

  Pada klaster multi-node, log akan disimpan secara redundan di beberapa mesin melalui lapisan bawah; selama klien menerima `COMMIT` sukses, bahkan jika node komputasi mati pada milidetik berikutnya, data yang sudah commit sama sekali tidak akan hilang (nol kehilangan data), dan transaksi yang belum commit akan otomatis di-rollback setelah pemulihan kegagalan.

  Mesin key-value di lapisan bawah juga menyediakan mode penyimpanan batch asinkron opsional, yang dapat dipilih sesuai kebutuhan untuk skenario berbasis cache yang mampu menoleransi kehilangan data dalam jendela sangat singkat demi throughput maksimal, sedangkan transaksi SQL standar secara default menjamin penyimpanan sinkron secara ketat.

## Implementasi transaksi terdistribusi

- Tanpa sinkronisasi waktu pusat dan snapshot multi-versi:

  AnyDB tidak bergantung pada server sinkronisasi waktu pusat yang terpisah, sehingga menghindari bottleneck titik tunggal pusat serta overhead bolak-balik tambahan untuk mengambil timestamp antar-node.

  Setiap node menggunakan Hybrid Logical Clock (HLC) untuk menghasilkan stempel waktu versi yang meningkat secara monoton secara global; semua data disimpan dalam beberapa versi berdasarkan kunci ditambah stempel waktu, dan permintaan baca langsung membaca versi snapshot yang sesuai tanpa menghalangi operasi tulis.

- Buffer tulis lokal dan savepoint ringan:

  Perubahan selama eksekusi transaksi terlebih dahulu di-cache di lapisan overlay lokal, sehingga tidak mengotori penyimpanan di bawahnya sebelum commit.

  `SAVEPOINT` bersarang dan rollback lokal hanya membatalkan kunci yang diubah oleh subtransaksi itu sendiri; overhead-nya sebanding dengan jumlah perubahan subtransaksi, sehingga cocok untuk logika bisnis yang kompleks dan penanganan pengecualian.

- Jalur cepat tanpa koordinasi untuk shard tunggal:

  Sebagian besar transaksi yang hanya melibatkan satu basis data atau satu shard tidak perlu memulai Two-Phase Commit yang rumit.

  Saat commit, jika semua perubahan berada di shard yang sama, engine secara serial memverifikasi konflik tulis dan prasyarat di dalam shard tersebut; melalui satu kali grup commit sinkron yang menulis ke log, perubahan langsung berlaku secara atomik—tanpa pencatatan status transaksi tambahan dan tanpa overhead koordinasi antarnode.

- Two-Phase Commit antashard sesuai kebutuhan:

  Ketika satu transaksi mengubah beberapa shard secara bersamaan, mekanisme secara otomatis ditingkatkan menjadi Two-Phase Commit yang menggunakan kunci primer sebagai titik commit atomik tunggal:

  Fase 1 (prepare): Secara konkuren, intent lock persisten (mencatat posisi kunci primer dan waktu kedaluwarsa) beserta record tertunda ditulis ke semua shard yang terlibat dan disinkronkan ke disk; jika ada shard yang mendeteksi konflik, proses segera dihentikan dan intent lock dibersihkan.

  Fase 2 (commit atomik kunci primer): Status committed dan stempel waktu commit ditulis ke shard tempat kunci primer berada, lalu disinkronkan ke disk. Begitu langkah ini berhasil, seluruh transaksi terdistribusi dinyatakan berlaku secara atomik; bahkan jika node coordinator crash saat itu, permintaan yang kemudian membaca intent lock sisa akan otomatis memeriksa status kunci primer untuk melanjutkan commit atau membersihkan lock yang sudah kedaluwarsa.

  Fase 3 (aktivasi shard pengikut): Secara konkuren, intent lock di shard partisipan lainnya dikonversi menjadi versi data resmi dan record lock dibersihkan.

- Tingkat isolasi lengkap dan row lock pesimistik:

  Mendukung secara native standar PostgreSQL `READ COMMITTED` (default, setiap statement membaca snapshot committed terbaru), `REPEATABLE READ` (isolasi snapshot tingkat transaksi), serta `SERIALIZABLE` terdistribusi (memverifikasi read set dan predikat epoch saat commit untuk mencegah write skew).

  Mendukung secara bersamaan `SELECT ... FOR UPDATE` dan `FOR SHARE` untuk penguncian baris pesimistis; pembaruan pada baris panas dengan persaingan tinggi langsung mengantre untuk mengunci, menghindari putaran sia-sia dari percobaan ulang optimistis.

## Database tanpa batas dan tabel tanpa batas

Setiap kali membuat database atau tabel di PostgreSQL asli, perlu membuat direktori baru, beberapa file fisik, dan menyalin direktori sistem di sistem file, yang memakan beberapa MB disk serta memori permanen dan handle file yang signifikan; jika jumlahnya mencapai puluhan ribu, node akan kewalahan.

Di AnyDB, setiap organisasi, database, dan tabel hanyalah awalan bernomor ringan dalam ruang kunci terurut yang terpadu; semua data baris, indeks, dan direktori sistem disimpan dengan pengodean kunci-nilai yang seragam.

Pembuatan database dan tabel tidak membuat file fisik, tidak mengalokasikan proses terpisah atau pool memori tetap: membuat organisasi atau database kosong baru hanya menambah sekitar 1 KB metadata di disk; membuat tabel kosong baru hanya menambah beberapa ratus byte metadata struktur tabel.

Metadata dan blok data pada runtime dimuat sesuai kebutuhan dan secara otomatis dibuang saat tidak aktif. Bahkan jika di klaster terdapat jutaan database dan tabel yang dibuat oleh agen cerdas dan telah lama tidak aktif, penggunaan memori hampir nol saat tidak ada permintaan; saat ada permintaan, respons langsung diberikan; ketika beban bisnis melonjak, mekanisme fragmentasi tingkat bawah yang sama secara otomatis melakukan penskalaan horizontal.

## Bagaimana PostgreSQL dan Valkey berbagi kemampuan tingkat bawah

PostgreSQL dan Valkey menggunakan protokol klien yang berbeda, tetapi berbagi direktori tenant, penyimpanan transaksi, dan mekanisme perangkuman penggunaan. Data keduanya diisolasi berdasarkan awalan kunci, sehingga aplikasi tidak perlu menerapkan instans Valkey terpisah untuk setiap tenant.

Administrator memanggil `anydb.valkey_enable()` di PostgreSQL untuk mengaktifkan sumber daya, lalu memeriksa izin dan konfigurasi replikasi melalui tabel sistem yang hanya bisa dibaca. Aplikasi membaca dan menulis kunci-nilai melalui port Valkey, dan perintah dalam skrip menggunakan transaksi yang sama.

Protokol MariaDB dan Oracle masih dalam tahap perencanaan.

## Langkah selanjutnya

- [Waktu jalan fungsi dan layanan ekstensi](./runtime.md): Pelajari tentang fungsi tanpa server dalam proses yang sama, tugas terjadwal, dan infrastruktur backend situs web.
- [Pengaktifan dan izin PostgreSQL](../pg/provision.md): Membuat organisasi, database, peran, dan mengaktifkan ekstensi bawaan.
- [Koneksi dan penggunaan sehari-hari](../pg/usage.md): Menggunakan `psql`, driver bahasa, pencarian vektor, tugas terjadwal, dan pengecekan tagihan.
- [Pengaktifan dan otorisasi Valkey](../valkey/provision.md)
- [Klaster produksi](../deploy/cluster.md): Menerapkan klaster ketersediaan tinggi tiga node atau klaster dengan pemisahan komputasi dan penyimpanan.
