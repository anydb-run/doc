# Lapisan Penyimpanan Objek

Lapisan penyimpanan objek adalah fondasi persistensi seluruh sistem, dirancang dengan topologi peer-to-peer, dapat membangun konsensus tanpa bergantung pada layanan eksternal, menyimpan data berbasis erasure coding dan kompresi transparan bertingkat, serta mendukung ekspansi panas online tanpa downtime.

## Kompatibel dengan Protokol S3

- Antarmuka standar siap pakai:

  Secara eksternal kompatibel secara native dengan protokol S3, mendukung autentikasi tanda tangan, upload terbagi, kontrol versi, enkripsi sisi server, kebijakan akses, konfigurasi lintas domain, dan pembersihan otomatis berdasarkan siklus hidup.

  Klien dan alat S3 yang ada di berbagai bahasa dapat langsung terhubung tanpa perlu modifikasi.

- Optimasi terpadu untuk objek besar dan kecil:

  Objek kecil secara otomatis dipaketkan dan digabungkan sebelum ditulis, menghindari ledakan indeks akibat jutaan file kecil; objek besar menggunakan baca-tulis streaming, tanpa meng-cache seluruh file di memori.

  Metadata bucket dan objek memanfaatkan ulang lapisan kunci-nilai terdistribusi, sedangkan blok data langsung ditulis ke lapisan penyimpanan objek.

## Penyimpanan Kode Koreksi

- Konfigurasi fleksibel sesuai skala klaster:

  Kode koreksi memecah satu salinan data menjadi `K` blok data, lalu menghitung `M` blok paritas, sehingga total `K+M` fragmen yang disimpan tersebar di node atau hard disk berbeda.

  Baik blok data maupun blok paritas yang rusak, selama jumlah rusak secara bersamaan tidak melebihi `M`, data asli dapat direkonstruksi utuh dari sisa `K` fragmen mana pun.

  Misalnya `2+1` total 3 fragmen, jika 1 fragmen rusak, 2 fragmen sisanya cukup untuk pemulihan; `4+2` total 6 fragmen, bahkan jika 2 fragmen rusak bersamaan, data tetap dapat dipulihkan secara utuh.

  Mode single-node secara default menulis langsung (`1+0`), tanpa redundansi tambahan.

  Semakin banyak node dalam klaster, blok paritas dapat tersebar ke lebih banyak blok data sehingga biaya penyimpanan efektif per unit semakin rendah.

  Klaster kecil 3 node dapat dikonfigurasi `2+1`, hanya butuh 1,5x ruang, menghemat 50% hard disk dibanding replikasi tiga; 6 disk atau lebih dapat dikonfigurasi `4+2`, pada ruang 1,5x yang sama dapat menahan kegagalan dua disk bersamaan; klaster besar 10 disk atau lebih dapat dikonfigurasi `8+2` atau `16+4`, hanya butuh 1,25x ruang, menghemat 58% atau lebih hard disk dibanding replikasi tiga.

- Lompati disk lambat dan baca paralel:

  Sistem melacak kondisi kesehatan setiap hard disk secara real-time dan otomatis melompati disk lambat atau disk yang gagal.

  Saat membaca, beberapa disk menarik data secara paralel; begitu terkumpul `K` fragmen, data utuh langsung dirakit kembali tanpa terhambat oleh satu disk lambat.

- Pemulihan mandiri di latar belakang dan prioritas otomatis:

  Pemeriksaan rutin di latar belakang dan perbaikan fragmen data yang rusak atau hilang.

  Saat terdeteksi baca/tulis online sedang sibuk, tugas self-healing otomatis menurunkan kecepatan untuk memberi jalan, tidak merebut bandwidth bisnis.

## Kompresi transparan bertingkat

- Kompresi bertingkat data panas/dingin:

  Lapisan dasar mengintegrasikan implementasi Rust murni `mzstd` (Zstandard) dan LZ4.

  Data panas memakai kompresi ultra-cepat untuk menjaga latensi, data hangat/dingin memakai rasio kompresi tinggi `mzstd` dan mendukung kamus bersama; untuk data umum seperti catatan database, JSON, log, dan teks, biasanya masih bisa menghemat 50% hingga 75% ruang.

- Lompati otomatis data yang tidak bisa dikompres:

  Mengidentifikasi otomatis format terkompresi seperti JPEG, PNG, WebP, MP4, GZIP, serta data enkripsi ber-entropi tinggi; jika tidak bisa dikompres, langsung dituliskan apa adanya ke disk tanpa membuang CPU; jika keuntungan kompresi sangat kecil, otomatis menyimpan teks asli.

- Penghematan biaya bertumpuk:

  Kode erasure dikombinasikan dengan kompresi transparan; dibanding skema tiga replika tanpa kompresi, penggunaan disk untuk teks umum dan data struktural biasanya bisa turun menjadi seperempat hingga seperdelapan dari aslinya.

## Skalasi hot online dan decommissioning graceful

- Upgrade pool baru secara online (misalnya dari `2+1` ke `8+2`):

  `K+M` yang sudah tertanam di disk pada pool penyimpanan existing dikunci, sehingga scaling tidak perlu menghapus disk lama dan menghitung ulang data.

  Setelah cluster diperbesar dari skala kecil, cukup susun mesin baru ke pool baru dengan rasio lebar yang lebih hemat ruang (misalnya `8+2`); setelah sistem memverifikasi semua node baru online, jumlah disk cocok, dan tidak ada konflik alamat, pool bisa langsung online secara atomik tanpa downtime.

  Setiap node secara berkesinambungan memantau perubahan topologi cluster di latar belakang; saat node ditambahkan/dihapus atau alamat diganti, koneksi diperbarui hot secara otomatis tanpa perlu restart layanan.

- Arahkan data baru berdasarkan bobot:

  Setiap pool dapat menyesuaikan bobot tulis secara independen. Setelah pool baru online, tingkatkan bobotnya sehingga data baru otomatis mengalir ke pool baru yang lebih hemat ruang, sementara data lama tetap di pool aslinya dan bisa dibaca seperti biasa.

- Draining berbatas kecepatan dan decommissioning aman pool lama:

  Saat perlu decommissioning pool lama `2+1` atau menghilangkan mesin lama, set bobot pool lama ke 0 untuk masuk ke mode draining.

  Di latar belakang, data lama dipindahkan ke pool baru dengan pembatasan kecepatan, mendukung resume dari titik terputus dan verifikasi konten; setelah indeks dialihkan, data lama baru dihapus; jika ada penulisan konkuren, sistem otomatis menghindar, dan setelah data habis dipindahkan, pool lama bisa di-decommission dengan aman atau mesin lama dikembalikan.

## Protokol konsensus dan routing konsisten

- Konsensus witness QuePaxa:

  Berdasarkan [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) yang dikembangkan internal, mengelola keanggotaan cluster, keanggotaan shard, dan failover utama/standby, tanpa bergantung pada cluster metadata terpisah.

  Dalam kondisi normal, satu round-trip jaringan cukup untuk mengonfirmasi commit; saat terjadi jitter jaringan atau kegagalan node, sistem secara otomatis beralih dan konvergen untuk menghindari split-brain.

- Routing konsisten MementoHash:

  Berdasarkan [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), memetakan shard secara merata ke setiap node, tanpa perlu memelihara cincin virtual node yang berat.

  Saat menambah atau meng-offline node, hanya memindahkan sebagian kecil data yang terdampak, menghindari migrasi data besar-besaran di seluruh jaringan saat scaling.

## Direktori lokal dan penulisan langsung ke disk mentah Linux

Untuk pengembangan dan deployment ringan, baca/tulis langsung ke direktori lokal, siap pakai.

Cluster produksi Linux dapat langsung mengambil alih hard disk mentah, melewati filesystem untuk mengurangi overhead tambahan.

## Langkah berikutnya

- [Lapisan basis data relasional](./db.md): Pelajari mesin key-value terdistribusi yang dibangun di atas penyimpanan objek, cache dua tingkat, dan implementasi kompatibel PostgreSQL.
- [Provisioning dan deployment penyimpanan objek](../storage/provision.md): Konfigurasi pool penyimpanan dan kunci akses.
- [Baca-tulis dan integrasi klien](../storage/usage.md): Baca dan tulis objek menggunakan AWS CLI dan SDK.
- [Ekspansi online dan operasional](../storage/ops.md): Prapemeriksaan, pemasangan pool baru, pengalihan lalu lintas berbasis bobot, dan pengosongan pool lama.
- [Referensi file konfigurasi](../deploy/config.md): Lihat penjelasan lengkap item konfigurasi `obj.nt` dan `s3.nt`.
