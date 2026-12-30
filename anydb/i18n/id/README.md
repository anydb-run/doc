<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Klik untuk mencoba AnyDB, database terdistribusi" />
    </picture>
  </a>
</p>

# AnyDB

Di era kecerdasan buatan, pengguna utama database sedang bertransformasi dari manusia menjadi agen cerdas.

Satu dialog, satu tugas, satu generasi aplikasi—database dapat dibuat di mana saja dan kapan saja, terus tumbuh tanpa henti.

Model baru database tak terbatas ini secara langsung menembus arsitektur database tradisional:

- Tak mampu menampung jutaan micro-database:

  Database tradisional mengalokasikan proses, memori bersama, dan pool koneksi per instance; bahkan saat idle pun tetap mengonsumsi memori dalam jumlah besar.

  Dengan jutaan micro-database yang bisa dibuat kapan saja dan lama tertidur, baik dari sisi perangkat keras maupun tagihan, semuanya tidak seimbang.

- Kompleksitas operasional tinggi:

  Seiring menurunnya biaya pengembangan secara terus-menerus, "satu kalimat untuk membuat sebuah situs web" telah menjadi hal biasa.

  Membangun lingkungan dan mengonfigurasi kunci untuk agen cerdas sedang menjadi biaya operasional baru.

  Database, object storage, domain, sertifikat, email, dan cron job, dan seterusnya.

  Banyak layanan berjalan terpisah, biaya pemeliharaan tinggi.

- Keterskalan terbatas:

  Solusi yang diwakili oleh [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) dibangun berdasarkan SQLite dan object storage. Meskipun ringan di awal, kapasitas maksimum per database hanya 10 GB, dan penulisan dibatasi oleh serialisasi single-point.

  Begitu aplikasi yang dibuat secara impulsif mengalami lonjakan lalu lintas dan pertumbuhan data secara drastis, dalam waktu singkat akan menabrak batas atas arsitektur kapasitas dan throughput.

Era baru membutuhkan arsitektur baru.

AnyDB hadir untuk itu, dibangun dari nol berdasarkan Rust.

## Arsitektur Teknis

AnyDB = object storage + database + runtime fungsi serverless + cron job + server email + pengajuan sertifikat otomatis + resolusi domain + …

### Lapisan Object Storage

Lapisan object storage adalah fondasi persistensi seluruh sistem, menggunakan desain node peer-to-peer, mampu membangun konsensus tanpa bergantung pada layanan eksternal, menyimpan data berdasarkan erasure coding dan kompresi transparan berlapis, serta mendukung hot-scaling online tanpa downtime.

#### Kompatibel dengan Protokol S3

- Antarmuka standar siap pakai:

  Secara eksternal secara native kompatibel dengan protokol S3, mendukung autentikasi tanda tangan, multipart upload, kontrol versi, enkripsi di sisi server, kebijakan akses, konfigurasi cross-origin, dan pembersihan otomatis berdasarkan siklus hidup.

  Klien dan tool S3 dalam berbagai bahasa yang sudah ada dapat langsung terhubung tanpa modifikasi.

- Optimasi terpadu untuk objek besar dan kecil:

  Objek kecil otomatis dipaket dan digabung sebelum ditulis, menghindari jutaan file kecil yang membebani indeks; objek besar menggunakan baca-tulis streaming, tanpa meng-cache seluruh file ke memori.

  Metadata bucket dan objek memanfaatkan ulang lapisan key-value terdistribusi, sementara blok data aktual langsung ditulis ke lapisan object storage.

#### Penyimpanan Erasure Coding

- Konfigurasi fleksibel sesuai skala klaster:

  Erasure coding memotong satu data menjadi `K` blok data, lalu menghitung `M` blok paritas, total `K+M` fragmen, yang disimpan tersebar di node atau disk yang berbeda.

  Baik blok yang rusak berupa blok data maupun blok paritas, selama jumlah kerusakan simultan tidak melebihi `M`, data asli dapat direkonstruksi sepenuhnya dari sembarang `K` fragmen yang tersisa.

  Misalnya `2+1` total 3 fragmen, jika 1 fragmen rusak, 2 fragmen tersisa cukup untuk pemulihan; `4+2` total 6 fragmen, jika 2 fragmen rusak bersamaan, data tetap dapat dipulihkan sepenuhnya.

  Single-node defaultnya tulis langsung (`1+0`), tanpa redundansi tambahan.

  Semakin banyak node klaster, blok paritas dapat didistribusikan ke lebih banyak blok data, sehingga biaya penyimpanan efektif per unit semakin rendah.

  Klaster kecil 3 node dapat dikonfigurasi `2+1`, hanya membutuhkan 1,5× ruang, menghemat 50% disk dibanding tiga replika; 6 disk ke atas dapat dikonfigurasi `4+2`, pada ruang yang sama 1,5× dapat mentoleransi 2 disk gagal secara bersamaan; klaster besar 10 disk ke atas dapat dikonfigurasi `8+2` atau `16+4`, hanya membutuhkan 1,25× ruang, menghemat lebih dari 58% disk dibanding tiga replika.

- Skip disk lambat dan pembacaan paralel:

  Sistem secara real-time memantau kesehatan setiap disk, dan secara otomatis melompati disk lambat atau disk yang bermasalah.

  Saat membaca, pengambilan paralel dari banyak disk dilakukan; begitu `K` fragmen terkumpul, data lengkap langsung direkonstruksi, tanpa tertahan oleh satu disk lambat yang memperlambat respons keseluruhan.

- Pemulihan otomatis di latar belakang dan auto-yield:

  Di latar belakang, inspeksi rutin dilakukan untuk memperbaiki fragmen data yang rusak atau hilang.

  Saat terdeteksi baca-tulis online sibuk, tugas pemulihan otomatis menurunkan kecepatan untuk memberikan jalan, tidak merebut bandwidth bisnis.

#### Kompresi Transparan Berlapis

- Kompresi bertingkat hot/cold:

  Di lapisan bawah terintegrasi `mzstd` (Zstandard) dan LZ4 yang diimplementasikan sepenuhnya dalam Rust.

  Data hot menggunakan kompresi ultra-cepat untuk menjaga latensi, data warm/cold menggunakan rasio kompresi tinggi `mzstd` dengan dukungan kamus bersama; untuk data umum seperti catatan database, JSON, log, dan teks, biasanya masih dapat menghemat 50% hingga 75% ruang lagi.

- Otomatis lewati data yang tidak bisa dikompresi:

  Secara otomatis mengenali format terkompresi seperti JPEG, PNG, WebP, MP4, GZIP serta data enkripsi entropi tinggi; jika tidak bisa dikompresi, langsung disimpan apa adanya tanpa membuang CPU; jika manfaat kompresi sangat kecil, secara otomatis menyimpan teks aslinya.

- Efisiensi biaya berjenjang:

  Kombinasi erasure coding dan kompresi transparan, dibandingkan dengan skema tiga replika tradisional tanpa kompresi, penggunaan disk untuk teks dan data struktural yang umum biasanya dapat dikurangi hingga satu perempat sampai satu perdelapan dari aslinya.

#### Hot-Scaling Online dan Graceful Draining

- Upgrade pool baru secara online (misalnya `2+1` naik ke `8+2`):

  `K+M` pool penyimpanan yang sudah ada dikunci di disk; perluasan tidak perlu merobohkan disk lama dan menghitung ulang data.

  Setelah klaster diperluas dari skala kecil, cukup masukkan mesin baru ke pool baru dengan rasio lebar yang lebih hemat ruang (misalnya `8+2`); setelah pratest sistem memastikan semua node baru online, jumlah disk cocok, dan tidak ada konflik alamat, pool langsung online secara atomik, tanpa downtime sepanjang proses.

  Setiap node secara berkelanjutan memantau perubahan topologi klaster di latar belakang; saat node ditambah/dihapus atau alamat diganti, koneksi di-refresh secara hot secara otomatis, tanpa perlu restart layanan.

- Arahkan data baru berdasarkan bobot:

  Setiap pool dapat menyesuaikan bobot penulisan secara independen. Setelah pool baru online, tingkatkan bobotnya, dan data baru akan otomatis mengalir ke pool baru yang lebih hemat ruang; data lama tetap di pool aslinya dan tetap bisa dibaca seperti biasa.

- Draining berbatas kecepatan dan pengunduran diri aman pool lama:

  Saat perlu mengundurkan pool lama `2+1` atau mengganti mesin lama, set bobot pool lama ke 0 untuk masuk mode draining.

  Di latar belakang, data lama dipindahkan ke pool baru secara berbatas kecepatan, mendukung resume dari titik putus dan verifikasi konten; indeks diganti terlebih dahulu sebelum data lama dihapus; jika ada penulisan paralel yang bertabrakan, otomatis dihindari; setelah selesai dipindahkan, pool lama dapat diundurkan dengan aman atau mesin lama dapat dipulihkan.

#### Protokol Konsensus dan Routing Konsisten

- Konsensus witness QuePaxa:

  Berdasarkan [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) yang dikembangkan sendiri untuk mengelola anggota klaster, afiliasi fragmen, dan failover primary/standby, tanpa bergantung pada klaster metadata terpisah.

  Dalam kondisi normal, satu putaran jaringan cukup untuk mengonfirmasi commit; saat terjadi jaringan tidak stabil atau node gagal, secara otomatis beralih dan konvergen, menghindari split-brain.

- Routing konsisten MementoHash:

  Berdasarkan [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), fragmen dipetakan secara merata ke berbagai node, tanpa perlu memelihara virtual node ring yang berat.

  Saat menambah atau mengeluarkan node, hanya sebagian kecil data yang terdampak yang dipindahkan, menghindari perpindahan data besar-besaran di seluruh jaringan saat scale-up.

#### Direktori Lokal dan Penulisan Langsung ke Raw Disk Linux

Untuk pengembangan dan deploy ringan, baca-tulis langsung ke direktori lokal, siap pakai.

Klaster produksi Linux dapat langsung mengambil alih disk mentah, melewati sistem berkas untuk mengurangi overhead tambahan.

### Lapisan basis data relasional

Di atas lapisan penyimpanan objek, dibangun basis data relasional terdistribusi yang secara native kompatibel dengan PostgreSQL, menyeimbangkan efisiensi ringan pada satu mesin dengan kemampuan penskalaan horizontal.

#### Kompatibel dengan PostgreSQL

- Protokol dan ekosistem native yang kompatibel:

  Secara langsung kompatibel dengan protokol PostgreSQL, sehingga dapat terhubung tanpa celah dengan `psql` dan driver bahasa pemrograman yang sudah ada, tanpa perlu mengubah kode bisnis.

  Mendukung transaksi lengkap, optimisasi kueri, modifikasi tabel secara daring, dan replikasi logis; selain dapat berjalan sebagai master independen, juga dapat berlangganan aliran replikasi logis dari PostgreSQL yang sudah ada untuk pencadangan, pembagian beban baca-only, atau migrasi yang mulus.

- Plugin bawaan siap pakai:

  Kami menulis ulang plugin PostgreSQL yang umum digunakan berikut ini dengan Rust dan langsung menyertakannya ke dalam mesin, sehingga tidak perlu menginstal pustaka dinamis eksternal. Cukup jalankan `CREATE EXTENSION` untuk mengaktifkannya:

  - [pgvector](https://github.com/pgvector/pgvector): Penyimpanan vektor dan pencarian kemiripan, digunakan untuk memori agen cerdas dan pencarian semantik.
  - [pg_cron](https://github.com/citusdata/pg_cron): Tugas terjadwal bawaan basis data, menggunakan sintaks Cron standar untuk menjalankan SQL secara berkala.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Pencocokan teks fuzzy dan pencarian kemiripan berbasis trigram.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Fungsi kriptografi umum seperti hashing, enkripsi, dan ringkasan kata sandi.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Menghasilkan UUID pengidentifikasi unik global dalam berbagai format standar.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Tipe string yang mengabaikan perbedaan huruf besar-kecil, sering digunakan untuk alamat email dan nama pengguna.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Menghapus tanda diakritik pada karakter multibahasa agar pencarian dapat disatukan.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Menghitung jarak edit dan tingkat kemiripan pengucapan antar string.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Menyimpan kumpulan pasangan kunci-nilai ringan dalam satu kolom.

  Selain itu, mesin ini secara native mendukung pencarian teks lengkap dalam bahasa Mandarin dan multibahasa, serta menyediakan lapisan kompatibilitas ekstensi C native agar plugin PostgreSQL eksternal dapat dimuat sesuai kebutuhan.

#### Mesin kunci-nilai yang dibangun di atas penyimpanan objek

- Mesin terdistribusi yang berorientasi pada penyimpanan objek (lihat [SlateDB](https://github.com/slatedb/slatedb)):

  Basis data tradisional menulis tabel dan indeks langsung ke sekumpulan berkas lokal, sehingga terbatas oleh kapasitas satu mesin dan jumlah handle berkas.

  AnyDB mengadopsi konsep [SlateDB](https://github.com/slatedb/slatedb) dengan membangun mesin LSM terdistribusi langsung di atas lapisan penyimpanan objek: penulisan pertama-tama masuk ke log pra-tulis, lalu setelah data ditulis ke disk, terbentuklah berkas data terurut yang tidak dapat diubah beserta daftar versi, yang semuanya disimpan di lapisan penyimpanan objek.

  Dibandingkan basis data terdistribusi tiga-replika tradisional (data disimpan dalam tiga replika yang masing-masing digabungkan secara berulang), penempatan langsung di lapisan penyimpanan objek secara alami mewarisi keunggulan erasure code dan kompresi transparan, sehingga penggunaan disk dapat berkurang lebih dari separuh. Hal ini juga menghilangkan pemborosan penulisan dan daya komputasi akibat penggabungan berulang antar replika.

  Penggabungan berkas data dan pembersihan sampah di latar belakang hanya perlu dieksekusi sekali, bahkan dapat dibagi ke proses terpisah `anydb-compactd` yang dijalankan di mesin berbiaya rendah secara asinkron, sehingga tidak merebut CPU dan bandwidth disk dari kueri daring.

- Integrasi penyimpanan objek dan mesin basis data menghilangkan overhead panggilan jarak jauh:

  Solusi umum di pasaran yang menggabungkan basis data dengan penyimpanan objek cloud memerlukan panggilan HTTPS ke layanan S3 eksternal setiap kali log ditulis ke disk atau data dingin diambil kembali. Proses ini mencakup resolusi DNS, jabat tangan enkripsi, autentikasi tanda tangan, dan penerusan gateway, sehingga satu permintaan biasanya memakan waktu 10 hingga 50 milidetik, dengan latensi ekor panjang sering mencapai 50 hingga lebih dari 150 milidetik. Penulisan frekuensi tinggi juga akan menimbulkan tagihan panggilan antarmuka yang signifikan.

  AnyDB menyatukan penyimpanan objek dan mesin basis data ke dalam satu sistem, sehingga sepenuhnya menghindari tautan gateway S3 eksternal:

  Pada satu mesin atau node yang menggabungkan penyimpanan dan komputasi, mesin basis data memanggil lapisan penyimpanan objek langsung dalam proses yang sama, tanpa overhead serialisasi jaringan, dan langsung menggunakan baca-tulis NVMe lokal. Satu kali perjalanan bolak-balik hanya memakan waktu sekitar 0,1 hingga 0,5 milidetik.

  Dalam klaster multi-node, bahkan saat melakukan baca-tulis lintas mesin, antar node berkomunikasi langsung melalui koneksi persisten biner QUIC yang ringan (di jaringan internal secara default menggunakan transmisi langsung tanpa enkripsi dengan verifikasi CRC32C, sedangkan di jaringan publik enkripsi dan autentikasi TLS dua arah dapat diaktifkan sesuai kebutuhan). Waktu bolak-balik di jaringan lokal biasanya sekitar 0,5 hingga 2 milidetik.

  Secara estimasi gabungan, dibandingkan arsitektur yang terhubung ke penyimpanan objek cloud eksternal, latensi pada dua jalur utama AnyDB—sinkronisasi penulisan log transaksi dan pengambilan data dingin untuk kueri—biasanya dapat berkurang 10 hingga 50 kali lipat (dari puluhan milidetik menjadi sub-milidetik atau 1 hingga 2 milidetik), sekaligus sepenuhnya menghilangkan biaya per permintaan dari penyimpanan objek eksternal.

  Dalam pengujian benchmark YCSB dengan 8 core, latensi median kueri titik SQL end-to-end sekitar 0,13 milidetik, sedangkan latensi median beban kerja campuran baca-tulis sekitar 0,86 milidetik. Respons keseluruhannya mendekati tingkat basis data lokal.

#### Cache hibrida dua tingkat dan pembacaan dingin sesuai permintaan

- Cache hibrida dua tingkat yang menggabungkan memori dan disk lokal (lihat [foyer](https://github.com/foyer-rs/foyer)):

  Untuk memadukan biaya rendah dan kapasitas tak terbatas dari penyimpanan objek dengan latensi rendah layaknya basis data lokal, mesin ini mengadopsi konsep [foyer](https://github.com/foyer-rs/foyer) untuk mengimplementasikan cache hibrida dua tingkat tanpa kunci per core.

  Tingkat pertama menggunakan cache `S3-FIFO` di memori, sedangkan tingkat kedua menggunakan cache disk area NVMe lokal. Frekuensi filter digunakan agar hanya blok data panas yang diakses berulang kali yang masuk ke disk, sehingga pemindaian tabel besar yang sesekali terjadi tidak mengosongkan cache panas.

  Permintaan pengambilan data secara bersamaan untuk blok data yang sama juga akan digabungkan dan diduplikasi secara otomatis, mencegah cache-busting akibat kegagalan cache pada data panas.

- Pembacaan dingin granular sesuai permintaan:

  Saat kueri dingin tidak menemukan data di cache, tidak perlu mengunduh seluruh berkas data.

  Untuk kueri titik, data diambil secara presisi berdasarkan blok data default berukuran 16 KB (dapat disesuaikan dari 4 KB hingga 64 KB). Saat bagian akhir berkas dingin pertama kali dibaca, indeks dan filter diambil kembali sekaligus dalam satu kali unduhan sebesar 64 KB.

  Range scan secara otomatis menggabungkan blok bertetangga menjadi bacaan kontinu hingga 1 MB, menyeimbangkan latensi cold start dan throughput sekuensial.

#### Komputasi Tanpa Status dan Jaminan Persistensi

- Lapisan komputasi bersifat stateless; dapat diperluas atau dikurangi kapan saja, tanpa beban saat downtime:

  SQL gateway yang menangani koneksi dan eksekusi kueri sepenuhnya stateless, tidak menyimpan data persisten apa pun secara lokal, dan dapat menambah atau mengurangi node sesuai trafik kapan saja.

  Node komputasi key-value yang menangani baca-tulis shard juga tidak mengandalkan disk lokal untuk menyimpan data otoritatif: buffer tulis memori dan cache dua tingkat hanyalah lapisan akselerasi yang dapat dibuang kapan saja; node hanya melayani shard melalui hak eksklusif ber-lease.

  Apabila node komputasi mana pun mati listrik mendadak, dibunuh, atau langsung dihapus dari layanan, tidak diperlukan intervensi manual atau penyalinan disk lokal.

  Setelah lease node lama kadaluarsa (default 15 detik, dapat dikonfigurasi sesuai kebutuhan) atau penghentian aktif dan serah terima selesai, node lain dalam klaster secara otomatis mengambil alih shard: terlebih dahulu menaikkan epoch number secara atomik di lapisan object storage untuk memasang pagar, sehingga langsung menolak penulisan tertunda yang mungkin masih tersisa dari node lama dan mencegah split-brain; kemudian membaca manifest terbaru dari object storage dan memutar ulang log yang belum di-flush ke disk, sehingga layanan dapat segera pulih.

- Jaminan persistensi (nol kehilangan transaksi yang sudah committed):

  Semua commit transaksi pada database relasional—baik single-shard maupun cross-shard—dipaksa melalui jalur synchronous group commit: pre-write log dari beberapa transaksi konkuren digabungkan menjadi batch, dan harus menunggu penulisan persisten ke lapisan object storage serta penerimaan konfirmasi sebelum mengembalikan commit sukses ke klien.

  Pada klaster multi-node, log akan di-flush secara redundan ke beberapa mesin di lapisan bawah; selama klien telah menerima `COMMIT` sukses, meskipun node komputasi mati listrik pada milidetik berikutnya, data yang sudah committed tidak akan hilang (nol kehilangan data), dan transaksi yang belum committed akan otomatis di-rollback setelah pemulihan gangguan.

  Engine key-value di lapisan bawah juga menyediakan mode flush batch asinkron opsional, yang dapat dipilih sesuai kebutuhan untuk skenario caching yang toleran terhadap jeda kehilangan data sangat singkat dan mengutamakan throughput maksimal, sementara transaksi SQL standar secara default menjamin flush sinkron secara ketat.

#### Implementasi Transaksi Terdistribusi

- Tanpa server waktu terpusat dan snapshot multi-versi:

  AnyDB tidak bergantung pada server waktu terpusat yang independen, sehingga terhindar dari bottleneck single point of failure dan extra round-trip pengambilan timestamp antarnode.

  Setiap node menggunakan Hybrid Logical Clock (HLC) untuk menghasilkan timestamp versi yang secara global monoton meningkat; semua data disimpan dalam multi-versi berdasarkan key plus timestamp, dan request baca langsung membaca versi snapshot yang sesuai sehingga baca dan tulis tidak saling memblokir.

- Buffer tulis lokal dan savepoint ringan:

  Modifikasi selama eksekusi transaksi terlebih dahulu di-cache di lapisan overlay lokal dan tidak mengotori penyimpanan di lapisan bawah sebelum commit.

  `SAVEPOINT` bersarang dan rollback lokal hanya mencabut key yang dimodifikasi oleh sub-transaksi itu sendiri; overheadnya sebanding dengan jumlah perubahan sub-transaksi, sehingga cocok untuk logika bisnis kompleks dan penanganan pengecualian.

- Jalur cepat tanpa koordinasi untuk single-shard:

  Sebagian besar transaksi single-database atau single-shard tidak memerlukan two-phase commit yang rumit.

  Saat commit, jika semua modifikasi berada di shard yang sama, engine secara langsung memverifikasi konflik tulis dan prasyarat secara sekuensial di dalam shard; satu kali synchronous group commit menulis log dan langsung berlaku secara atomik—tanpa catatan status transaksi tambahan dan tanpa overhead koordinasi antarnode.

- Two-phase commit on-demand untuk cross-shard:

  Ketika satu transaksi memodifikasi beberapa shard secara bersamaan, sistem secara otomatis menaikkan menjadi two-phase commit yang menggunakan primary key sebagai titik commit atomik tunggal:

  Fase pertama (prepare): secara konkuren menulis intent lock yang persisten (mencatat posisi primary key dan waktu kedaluwarsa) serta record tertunda ke semua shard yang terlibat, lalu flush secara sinkron; jika shard mana pun mendeteksi konflik, segera abort dan bersihkan intent lock.

  Fase kedua (commit atomik primary key): tulis status committed dan timestamp commit ke shard tempat primary key berada, lalu flush secara sinkron. Begitu langkah ini berhasil, seluruh transaksi terdistribusi dinyatakan berlaku secara atomik; bahkan jika coordinator crash saat itu, request yang kemudian membaca intent lock sisa akan otomatis menanyakan status primary key untuk memajukan commit atau membersihkan lock yang kadaluarsa.

  Fase ketiga (efektif di shard lainnya): secara konkuren mengubah intent lock di shard peserta lain menjadi versi data resmi dan membersihkan record lock.

- Level isolasi lengkap dan pessimistic row lock:

  Mendukung secara native `READ COMMITTED` standar PostgreSQL (default, setiap statement membaca snapshot committed terbaru), `REPEATABLE READ` (isolasi snapshot level transaksi), dan `SERIALIZABLE` terdistribusi (saat commit memvalidasi read set dan predicate epoch untuk mencegah write skew).

  Mendukung pula `SELECT ... FOR UPDATE` dan `FOR SHARE` sebagai pessimistic row lock; update pada hot row yang sangat berkompetitif langsung antre untuk mengunci, menghindari pemborosan dari optimistic retry.

#### Database Tanpa Batas dan Tabel Tanpa Batas

Pada PostgreSQL native, setiap pembuatan database atau tabel baru mengharuskan pembuatan direktori baru di file system, beberapa file fisik, dan replikasi system catalog, sehingga memakan ber-MB disk serta memori dan file handle yang signifikan; mencapai puluhan ribu akan menguras node.

Pada AnyDB, setiap organisasi, database, dan tabel hanyalah prefix penomoran ringan di dalam unified ordered key space; semua data baris, indeks, dan system catalog disimpan dengan pengkodean key-value terpadu.

Pembuatan database dan tabel tidak membuat file fisik, tidak mengalokasikan proses independen atau pool memori tetap: membuat organisasi kosong atau database kosong baru hanya menambah sekitar 1 KB metadata di disk; membuat tabel kosong baru hanya menambah beberapa ratus byte metadata struktur tabel.

Metadata dan data block pada runtime dimuat on-demand dan otomatis dikeluarkan saat idle. Bahkan jika ada jutaan database dan tabel yang dibuat oleh agen AI dan lama dorman di dalam klaster, tanpa request overhead memori hampir nol; saat ada request langsung merespons seketika, dan saat trafik melonjak mekanisme shard di lapisan bawah secara otomatis melakukan skala horisontal.

#### Rencana Jangka Panjang

Ke depannya, dukungan protokol Valkey, MariaDB, dan Oracle akan diperluas di atas platform yang sama.

Ini bukan sekadar mengemas beberapa database ke dalam satu proses, melainkan berasal dari desain decoupling di lapisan bawah:

- Decoupling protokol dan penyimpanan/eksekusi:

  Object storage, key-value transaksi terdistribusi, indeks, full-text search, serta SQL query planner dan executor yang universal, semuanya ter-decouple dari protokol wire database spesifik.

  Untuk mengintegrasikan protokol database baru, cukup mengimplementasikan adaptasi protokol jaringan dan dialek sintaks yang sesuai, lalu langsung menggunakan ulang inti penyimpanan dan eksekusi yang telah terverifikasi.

- Isolasi multi-tenant dan key space yang terpadu:

  Network listening, isolasi organisasi, validasi hak akses, dan pengukuran penggunaan real-time sejak awal dirancang sebagai abstraksi berdasarkan tipe engine; protokol berbeda menyimpan data dengan prefix key space yang independen sehingga tidak saling mengganggu.

  Saat di masa depan beberapa protokol database diaktifkan, cukup memelihara satu klaster penyimpanan dan sistem operasi yang sama; tidak perlu deployment dan backup terpisah untuk setiap database.

### Lapisan Runtime Fungsi Serverless

Mengintegrasikan engine open-source Cloudflare [workerd](https://github.com/cloudflare/workerd) sebagai runtime fungsi serverless, mendukung eksekusi langsung kode JavaScript dan WebAssembly, sehingga agen dan developer dapat langsung mendeploy logika bisnis di samping data.

- Akses langsung dalam proses yang sama ke database, object storage, dan email:

  Fungsi berjalan di dalam sistem layanan yang sama dengan AnyDB, dan melalui binding bawaan dapat langsung mengakses database organisasi (read-only atau read-write), object storage bucket, serta kemampuan pengiriman email.

  Kode bisnis tidak perlu lagi merangkai string koneksi eksternal dan segudang kunci API pihak ketiga, sekaligus menghemat latensi tambahan dari melintasi gateway jaringan luar.

  Juga menyediakan manajemen kunci enkripsi, request `fetch` standar, dan pengendalian kebijakan jaringan keluar.

- Publish atomik dan pemicu event transaksi:

  Paket kode dipublish dan dialihkan secara atomik melalui version manifest; saat deployment, konfigurasi tugas terjadwal yang terkait secara otomatis disinkronkan.

  Mekanisme pemicu event berbasis outbox transaksi database bawaan: saat bisnis menulis ke database, event pemicu didaftarkan dalam transaksi yang sama, memastikan konsistensi ketat antara commit data dan pemicuan fungsi; kegagalan pengantaran di-retry secara otomatis dengan exponential backoff.

- Isolasi multi-tenant dan pengaman sumber daya:

  Berjalan di dalam sandbox terisolasi V8, mengontrol jumlah instance konkuren per core, serta membatasi memori per instance (default 64 MB) dan timeout eksekusi sekali (default 30 detik) untuk mencegah skrip bermasalah melumpuhkan node.

### Layer Tugas Berkala

Layer penjadwalan terpadu yang dibangun di atas fondasi key-value terdistribusi; satu engine mencakup sekaligus tugas periodik database dan wake-up terjadwal fungsi serverless, tanpa perlu lagi deploy sistem penjadwal eksternal secara terpisah.

- Kompatibel dengan `pg_cron` dan penjadwalan lintas layanan:

  Kompatibel secara native dengan `pg_cron` 1.6 di dalam database; tugas periodik dan tugas terjadwal sekali jalan dapat dikelola menggunakan SQL standar, dan riwayat eksekusi dapat ditelusuri.

  Engine penjadwalan yang sama juga dapat langsung memicu fungsi serverless atau aliran event sesuai jadwal, cocok untuk pembersihan data berkala, ringkasan laporan terjadwal, serta wake-up agent terjadwal.

- Pencegahan eksekusi ganda terdistribusi dan pemulihan otomatis dari kegagalan:

  Status penjadwalan dipersistenkan ke dalam shard key-value terdistribusi, dikombinasikan dengan gerbang epoch shard dan lease tugas (default 30 detik) untuk pengakuan eksekusi.

  Setiap tugas yang jatuh tempo hanya diakui sekali oleh node master yang sah pada satu titik waktu; jika node eksekusi gagal di tengah jalan, setelah lease kedaluwarsa node lain akan otomatis mengambil alih—tidak ada yang terlewat dan tidak ada eksekusi ganda.

- Wake-up berdasar event dan kontrol konkurensi:

  Loop penjadwalan melakukan sleep dan wake-up presisi berdasarkan waktu jatuh tempo terlama; respons langsung saat tugas baru dituliskan atau terjadi pergantian shard, menghindari polling kosong berfrekuensi tinggi yang menguras CPU; sekaligus membatasi jumlah konkuren maksimum per mesin untuk mencegah pemicu masif yang melumpuhkan downstream.

### Email, Sertifikat, dan Resolusi Nama Domain

Ditujukan untuk skenario "rilis situs web lengkap dalam satu kalimat"; cukup aktifkan sesuai kebutuhan untuk melengkapi infrastruktur jaringan dan komunikasi yang umum di backend situs web, berbagi sistem penyimpanan dan hak akses multi-tenant yang sama:

- Layanan email: aktifkan kemampuan penerimaan (inbound) dan pengiriman (outbound) sesuai kebutuhan, serta mendukung integrasi dengan fungsi serverless untuk memproses email.
- Pengajuan sertifikat otomatis: memvalidasi, menyimpan, dan mendistribusikan sertifikat TLS domain secara terpusat, menyederhanakan operasional HTTPS multi-domain.
- Resolusi nama domain otoritatif: layanan DNS otoritatif UDP/TCP bawaan, bersama database dan object storage, menyelesaikan hosting situs dalam satu tempat.

### Layer Tata Kelola Multi-Tenant

Mekanisme multi-tenant yang terpadu merentang melalui semua protokol, memungkinkan organisasi dalam skala besar berbagi satu cluster secara aman.

- Isolasi ringan:

  Memisahkan ruang data dan hak akses per organisasi dan per database; organisasi yang idle hampir tidak mengonsumsi thread resident maupun memori.

- Timeout dan kuota:

  Mendukung pembatasan timeout empat level—organisasi, database, peran, dan sesi—serta mengatur kuota sumber daya PostgreSQL dan S3 secara terpadu.

- Metering real-time:

  Menghitung penggunaan komputasi, baca-tulis, dan penyimpanan per organisasi secara kontinu, memudahkan integrasi langsung dengan penagihan dan alokasi biaya.

### Bagaimana Setiap Layer Diintegrasikan

Berlayer bukan berarti banyak set microservice yang saling meneruskan. AnyDB mengintegrasikan seluruh kemampuan menjadi satu kesatuan melalui dua mekanisme.

- Pemanggilan langsung dalam satu proses dan transisi transparan antarnode:

  Saat deployment single-node, setiap layer dipanggil langsung dalam satu proses, tanpa overhead serialisasi jaringan.

  Setelah dipecah ke beberapa mesin, antarmuka yang sama otomatis beralih menjadi panggilan jaringan QUIC antarnode (LAN default tanpa enkripsi + checksum CRC32C untuk mengurangi overhead, lintas internet publik mengaktifkan autentikasi TLS mutual), logika layer atas tidak berubah.

- Pemotongan modul sesuai kebutuhan dan orkestrasi role berbasis direktori:

  Sisi server mendukung pemotongan modul pada saat kompilasi sesuai kebutuhan; pada runtime, cukup letakkan file `.nt` yang sesuai di direktori konfigurasi untuk menentukan role mesin tersebut.

  Satu image yang sama dapat menjalankan node tunggal serba bisa, atau dipecah menjadi node storage murni, node saksi konsensus, node merger latar, atau gerbang protokol stateless.

## Keunggulan Arsitektur

### Densitas Tinggi Mikro-Database dan Overhead Idle yang Sangat Rendah

- Footprint minimum per core sangat rendah:

  Lapisan dasar berbasis runtime single-thread per core yang dikembangkan sendiri, [hio](https://atomgit.com/anydb/hio), memori resident per core di bawah 64 KB, penjadwalan tanpa lock dalam core.

  Dalam perbandingan 11 perangkat keras lintas platform dan 103 skenario benchmark, rata-rata akselerasi ×1,4 dibanding runtime asinkron Rust yang umum digunakan.

- Jutaan koneksi idle hampir tidak memakan memori:

  Teruji di Linux, 20.000 koneksi TCP idle hanya mengonsumsi 311,2 KiB memori heap, setara 15 byte per koneksi (lihat [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Sesi yang idle dalam waktu lama akan secara otomatis mengalami dehidrasi dan masuk ke mode tidur, serta mengembalikan memori fisik idle ke sistem operasi.

- Mikro-database idle tanpa proses resident:

  Organisasi dan database terisolasi secara ringan dalam ruang kunci terpadu; tidak ada proses independen atau pool memori tetap yang dialokasikan untuk database idle, sehingga satu mesin dapat menampung ribuan database tidur.

### Biaya Penyimpanan Turun Signifikan

- Erasure coding ditambah kompresi transparan:

  Erasure coding terlebih dahulu menghemat 50%–58%+ ruang hard disk dibanding replikasi tiga salinan tradisional, lalu ditambahkan kompresi transparan berlapis `mzstd` dan LZ4; penggunaan hard disk aktual untuk data terstruktur dan teks dapat turun hingga satu per empat sampai satu per delapan dari replikasi tiga salinan tanpa kompresi.

- Bebas tagihan object storage eksternal:

  Data disimpan langsung di hard disk sendiri, menghilangkan biaya request dan biaya traffic keluar untuk cloud object storage yang dibeli dari luar.

### Melewati Batas Single Database, Skal Horisontal Mulus

- Mulai sangat ringan, lonjakan trafik tanpa migrasi database:

  Berbeda dengan skema yang terbatas pada satu database 10 GB dan single-writer, AnyDB secara fundamental berbasis storage shard terdistribusi di lapisan dasar.

  Mikro-database yang dibuat secara kasual akan berekspansi otomatis melampaui shard dan node saat trafik melonjak, tanpa perlu downtime untuk splitting atau migrasi lintas engine.

- Pemisahan merge latar dan kueri online:

  Merge data dan reclaims berintensitas disk tinggi dapat dipisahkan ke mesin berbiaya rendah yang independen, menjamin stabilitas latensi kueri di bawah konkurensi tinggi.

### Satu Fondasi Mencakup Full-Stack, Menurunkan Biaya Operasional

- Berhenti merakit banyak layanan eksternal:

  Satu image secara terpadu menampung database (termasuk pencarian vektor dan full-text), object storage S3, serta resolusi nama domain, pengajuan sertifikat otomatis, email, tugas terjadwal, dan runtime fungsi serverless yang diaktifkan sesuai kebutuhan.

  Tidak perlu lagi mengonfigurasi kunci di antara belasan layanan cloud eksternal; cukup berpusat pada satu organisasi untuk otorisasi terpadu, pembatasan kuota, dan pencabutan satu klik.

- Perlindungan native dan metering berbasis penggunaan:

  Kontrol timeout empat level, kuota sumber daya, dan metering penggunaan real-time mencakup seluruh protokol; mampu menghentikan tugas yang keluar kendali sekaligus memudahkan penagihan langsung berdasarkan konsumsi aktual.

## Panduan Pengembangan Single-Node

Image resmi tersedia di [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), mendukung arsitektur ganda Linux AMD64 dan ARM64, dibangun berbasis `distroless` non-priveleged.

Image ini sudah menyertakan server `anydbd`, klien `anydb`, dan konfigurasi default single-node; saat startup langsung mengaktifkan object storage, PostgreSQL, gerbang S3, dan antarmuka manajemen & monitoring.

### Jalankan dengan Satu Perintah

Tarik image dan jalankan instance single-node dengan volume persisten, ganti kata sandi dengan password Anda:

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Port lokal yang terbuka secara default:

- `127.0.0.1:5432`: pintu masuk protokol PostgreSQL, nama pengguna dan nama database default keduanya `anydb`.
- `127.0.0.1:9000`: pintu masuk object storage S3, validasi tanda tangan SigV4 aktif secara default.
- `127.0.0.1:9187`: pintu masuk manajemen operasional, menyediakan `/livez` liveness probe, `/healthz` readiness probe, dan `/metrics` metrik monitoring.

Jika ingin data langsung di-mount ke direktori host, disarankan untuk menyertakan `--user` yang sesuai dengan user saat ini guna menghindari masalah hak tulis pada container non-priveleged (UID default `65532`):

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Periksa Status Kesehatan Node

Konfirmasi node siap dan periksa output metrik:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Anda juga dapat langsung menjalankan perintah diagnostik bawaan image untuk mendeteksi tumpukan protokol PostgreSQL:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Sambungkan ke database dan verifikasi persistensi

Image ini dilengkapi klien `anydb`, sehingga Anda dapat langsung membuat tabel dan melakukan kueri meskipun host tidak menginstal `psql`:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Jika host sudah memiliki `psql` atau driver PostgreSQL untuk bahasa apa pun, langsung sambungkan dengan cara standar:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Mulai ulang kontainer dan pastikan data telah dipersistensikan ke penyimpanan object segment lapisan bawah:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Coba manajemen multi-organisasi dan gateway S3

Buat organisasi menggunakan klien bawaan dan lihat daftar organisasi:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Periksa port gateway S3 pada node yang sama. Akses anonim ke root path akan mengembalikan `403 AccessDenied` sesuai spesifikasi S3, yang menandakan alur autentikasi telah aktif:

```sh
curl -i http://127.0.0.1:9000/
```

Setelah menerbitkan kunci akses untuk organisasi, Anda dapat mengarahkan endpoint SDK atau alat baris perintah apa pun yang kompatibel dengan S3 ke `http://127.0.0.1:9000` untuk membaca dan menulis object dalam instance yang sama.

### Gunakan Compose untuk mengorkestrasi lingkungan pengembangan lokal

Untuk pengembangan lokal jangka panjang, disarankan menggunakan `compose.yaml` untuk mengelola kata sandi, volume data, dan pemeriksaan kesehatan:

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Mulai dan tunggu hingga pemeriksaan kesehatan berhasil:

```sh
docker compose up -d --wait
docker compose ps
```

Jika Anda memerlukan orkestrasi sekali klik dengan konsol web tanpa kata sandi (seperti pgAdmin 4, DbGate, dll.) atau lingkungan perbandingan PostgreSQL asli, Anda dapat langsung menggunakan [repositori penerapan kontainer](https://github.com/anydb-run/docker) terpisah (mirror domestik: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Tutorial penerapan klaster

Beralih dari satu node ke klaster tidak memerlukan penggantian image atau penambahan komponen koordinasi eksternal.

Cukup siapkan direktori konfigurasi [NestedText](https://nestedtext.org/) untuk setiap host dan mount ke `/etc/anydb` untuk meluncurkan klaster high availability tiga node, atau membaginya lebih lanjut menjadi arsitektur compute-storage terpisah.

### Perencanaan port dan jaringan

Selain port eksternal (`5432`, `9000`, `9187`), komunikasi QUIC antarnode akan menggunakan tiga port UDP berurutan mulai dari `peer_listen` (default `9200` hingga `9202`).

Sebelum penerapan, buka akses untuk rangkaian port UDP ini di firewall jaringan internal klaster.

### Skenario 1: Klaster high availability simetris tiga node

Misalkan tiga host jaringan internal adalah `10.0.0.1` (Node 1), `10.0.0.2` (Node 2), dan `10.0.0.3` (Node 3). Ketiganya membentuk quorum witness tiga replika serta object pool erasure code `2+1`, yang mampu menoleransi kegagalan satu node tanpa kehilangan data atau gangguan layanan.

Buat direktori konfigurasi `./conf` di Node 1 dan tulis empat file berikut:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

Gunakan direktori yang sama di Node 2 dan Node 3, lalu ubah `node_id` dan `peer_listen` di `node.nt` masing-masing menjadi `2` / `10.0.0.2:9200` dan `3` / `10.0.0.3:9200`.

Mount direktori konfigurasi dan data lokal di ketiga host, lalu mulai kontainer dengan mode jaringan host:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Setelah ketiga node berhasil dimulai, verifikasi status kesiapan node dan anggota konsensus witness:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Data yang ditulis ke port `5432` atau `9000` di node mana pun akan secara otomatis dipersistensikan antarnode melalui perutean shard dan lapisan object. Sisi bisnis cukup menyambungkan load balancer layer 4 biasa di frontend untuk menyediakan satu titik akses eksternal.

### Skenario 2: Pisahkan klaster menjadi lapisan penyimpanan dan komputasi berdasarkan peran

Ketika throughput bisnis terus meningkat, Anda dapat memisahkan penyimpanan stateful dan akses komputasi stateless, sehingga setiap lapisan dapat diskalakan secara independen.

- Gateway protokol stateless terpisah (misalnya Node 4 `10.0.0.4`):

  Nonaktifkan penyimpanan lokal dan konsensus di `node.nt`, hanya pertahankan daftar perutean ke klaster backend, dan letakkan hanya `pg.nt` atau `s3.nt` di direktori konfigurasi.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Node compaction asinkron terpisah:

  Konfigurasikan `compact.nt` pada mesin berbiaya rendah, lalu jalankan `anydbd --roles compact` atau daemon terpisah `anydb-compactd`.

  Pindahkan penggabungan LSM dan garbage collection dari node kueri online.

- Penguatan TLS dua arah antarkantor cabang:

  Saat node berkomunikasi melalui jaringan publik, Anda harus mengonfigurasi `peer_ca_cert`, `peer_cert`, dan `peer_key` secara lengkap di bagian `tls` pada `node.nt` untuk mengaktifkan autentikasi dua arah dan enkripsi QUIC antarnode.

- Penulisan langsung ke NVMe bare-metal di Linux:

  Node penyimpanan produksi dapat mendeklarasikan path perangkat blok bare-metal di `nvme_li` dalam `obj.nt`.

  Saat menginisialisasi disk bare-metal kosong untuk pertama kalinya, Anda harus secara eksplisit menyetujui identitas perangkat melalui `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>` untuk mencegah penulisan tidak sengaja ke disk sistem.

### Referensi cepat item konfigurasi

Penjelasan field umum di `node.nt`:

- `node_id`: Nomor node unik dalam klaster.
- `worker_core_cnt`: Jumlah core kerja. Sistem akan mengikat event loop terpisah ke setiap core kerja, serta menyisakan core infrastruktur tambahan untuk menangani garbage collection dan aliran perubahan di latar belakang.
- `pin_cpu_li`: Daftar core CPU opsional yang dapat diikat (misalnya `1,2,3,4`) untuk isolasi antarkore di lingkungan produksi.
- `keyspace_prefix`: Prefiks logis shared keyspace untuk semua engine.
- `data_dir`: Path penyimpanan lokal untuk object segment dan metadata direktori.
- `admin_listen`: Alamat pendengaran untuk pemeriksaan kesehatan, metrik pemantauan, dan antarmuka manajemen.
- `peer_listen`: Alamat pendengaran saluran internal QUIC antarnode.
- `consensus`: Identifikasi klaster `cluster_id`, anggota konsensus `consensus_peer_li`, alamat seed `seed_li`, daftar witness `witness_li`, dan jumlah shard awal `shard_count`.
- `tls`: Konfigurasi keamanan transmisi untuk klien dan antarnode, termasuk `mode` (`disabled`, `allow`, `require`), `cert`, `key`, serta `peer_ca_cert`, `peer_cert`, dan `peer_key` untuk autentikasi dua arah antarnode.
- File peran opsional: Anda dapat menambah atau mengurangi `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt`, dan `mail.nt` sesuai kebutuhan di direktori yang sama.

## Bangun dari kode sumber

Jika Anda ingin memotong ukuran biner berdasarkan peran atau berpartisipasi dalam pengembangan kernel, inisialisasi dan kompilasi di direktori root repositori utama:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Contoh build terpisah berdasarkan peran:

```sh
# Hanya bangun fondasi penyimpanan (object, key-value, konsensus, dan compaction)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Hanya bangun gateway PostgreSQL dan S3
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Validasi workspace monorepo, pengujian berbasis modul, dan panduan build offline, lihat [Build dan Uji Monorepo](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Repositori Terkait dan Bacaan Lanjutan

- [Citra Resmi Docker Hub](https://hub.docker.com/r/anydb/anydb): Citra prebuilt arsitektur ganda Linux AMD64 dan ARM64.
- [Orkestrasi Container dan Lingkungan Pengembangan Sekali Klik](https://github.com/anydb-run/docker): Orkestrasi pengembangan node tunggal dan basis data ganda, lingkungan pembanding PostgreSQL native, dan konsol web.
- [Suite Uji Kompatibilitas](https://atomgit.com/anydb/compat): Verifikasi kompatibilitas end-to-end untuk driver riil dan aplikasi open source.
- [Workspace Penilaian Performa](https://atomgit.com/anydb/bench): Uji benchmark beban campuran YCSB, TPC-H, dan penyimpanan objek.
