# Lapisan Storan Objek

Lapisan storan objek merupakan asas kekekalan data bagi seluruh sistem, dengan reka bentuk nod sebaya yang membolehkan konsensus dibina tanpa bergantung pada perkhidmatan luaran. Data disimpan berdasarkan kod pengesat dan mampatan telus berstrata, dan peluasan panas dalam talian tanpa gangguan perkhidmatan disokong.

## Serasi dengan Protokol S3

- Antara muka piawai, sedia pakai:

  Secara lalai serasi dengan protokol S3 untuk akses luaran, menyokong pengesahan tanda tangan, muat naik berpotongan, kawalan versi, pengenkuran hujung pelayan, dasar akses, konfigurasi rentas domain, dan pembersihan automatik tamat tempoh kitaran hayat.

  Klien dan alatan S3 sedia ada dalam pelbagai bahasa boleh disambungkan terus tanpa sebarang pengubahsuaian.

- Optimasi bersepadu objek besar dan kecil:

  Objek kecil dibungkus dan digabungkan secara automatik sebelum ditulis untuk mengelakkan pelbagai fail kecil membebani indeks; objek besar menggunakan bacaan dan penulisan aliran tanpa mengandbox keseluruhan fail dalam memori.

  Bucket dan data meta objek memanfaatkan semula lapisan kunci-nilai terdedah, manakala blok data sebenar ditulis terus ke lapisan storan objek.

## Storan Kod Pengesat

- Konfigurasi fleksibel mengikut saiz kluster:

  Kod pengesat memotong satu unit data kepada `K` blok data, kemudian mengira `M` blok pengesahan, menjadikan jumlah `K+M` serpihan yang disimpan secara tersebar pada nod atau cakera keras yang berbeza.

  Sama ada blok data atau blok pengesahan yang rosak, selagi kerosakan serentak tidak melebihi `M` serpihan, mana-mana `K` serpihan yang tinggal boleh digunakan untuk memulihkan data asal secara lengkap.

  Contohnya `2+1` sejumlah 3 serpihan, rosak mana-mana 1 serpihan sahaja, 2 serpihan yang tinggal sudah cukup untuk pemulihan; `4+2` sejumlah 6 serpihan, rosak mana-mana 2 serpihan serentak pun masih boleh dipulihkan secara lengkap.

  Satu mesin secara lalai menulis terus (`1+0`), tanpa sebarang redundansi tambahan.

  Semakin banyak nod dalam kluster, blok pengesahan boleh disebar ke lebih banyak blok data, sekali gus mengurangkan kos storan berkesan setiap unit.

  Kluster kecil 3 nod boleh dikonfigurasikan `2+1`, hanya memerlukan 1.5 kali ruang, menjimatkan 50% cakera keras berbanding tiga salinan; 6 cakera atau lebih boleh dikonfigurasikan `4+2`, pada ruang 1.5 kali yang sama boleh menanggung dua blok rosak serentak; kluster besar 10 cakera atau lebih boleh dikonfigurasikan `8+2` atau `16+4`, hanya memerlukan 1.25 kali ruang, menjimatkan lebih daripada 58% cakera keras berbanding tiga salinan.

- Penglangkaian cakera perlahan dan pembacaan serentak:

  Sistem menjejak kesihatan setiap cakera keras secara masa nyata dan secara automatik melangkau cakera perlahan atau rosak.

  Semasa pembacaan, beberapa cakera menarik data secara serentak; sebaik sahaja `K` serpihan terkumpul, data penuh segera disusun semula tanpa dibebankan oleh satu cakera perlahan.

- Pemulihan latar belakang dan pemberlaraan automatik:

  Latar belakang melakukan pemeriksaan berkala dan membaiki serpihan data yang rosak atau hilang.

  Apabila baca-tulis dalam talian dikesan sibuk, tugasan pemulihan secara automatik mengurangkan kelajuan dan memberlarkan laluan tanpa menduduki jalur lebar perniagaan.

## Mampatan Telus Berstrata

- Mampatan berperingkat data panas dan sejuk:

  Lapisan bawah mengintegrasikan `mzstd` (Zstandard) dan LZ4 yang dilaksanakan dalam Rust tulen.

  Data panas menggunakan mampatan berkelajuan tinggi untuk mengekalkan latensi; data suam dan sejuk menggunakan nisbah mampatan tinggi `mzstd` dengan sokongan kamus perkongsian. Untuk rekod pangkalan data, JSON, log, dan teks lazim, biasanya masih boleh menjimatkan lagi 50% hingga 75% ruang.

- Penglangkaian automatik data tidak boleh dimampatkan:

  Mengidentifikasi secara automatik format yang telah dimampatkan seperti JPEG, PNG, WebP, MP4, GZIP serta data terenkripsi berentropi tinggi; jika tidak boleh dimampatkan, ditulis terus ke cakera secara asal tanpa membebankan CPU; jika hasil mampatan sangat kecil, data juga disimpan sebagai teks asal secara automatik.

- Penebangan kos berlapis:

  Kod pengesat digabungkan dengan mampatan telus, berbanding tiga salinan tanpa mampatan secara tradisional, penggunaan cakera untuk teks dan data terstruktur lazim biasanya boleh diturunkan kepada satu suku hingga satu lapan bahagian saiz asal.

## Peluasan Panas Dalam Talian dan Penarikan Diri Anggun

- Penambahbaikan kolam baharu dalam talian (contohnya `2+1` dinaikkan kepada `8+2`):

  Konfigurasi `K+M` kolam storan sedia ada dikunci ke cakera; peluasan tidak memerlukan penghapusan cakera lama dan pengiraan semula data.

  Selepas kluster diperbesarkan daripada skala kecil, cukup untuk mengesemasikan mesin baharu mengikut nisbah lebar yang lebih menjimatkan ruang (contohnya `8+2`) menjadi kolam baharu. Selepas prapemeriksaan sistem mengesahkan semua nod baharu dalam talian, bilangan cakera sepadu, dan alamat tiada pertembungan, ia boleh dikemasukkan secara atomik, keseluruhan proses tanpa gangguan perkhidmatan.

  Latar belakang setiap nod secara berterusan memantau perubahan topologi kluster; apabila nod ditambah atau dibuang, atau alamat ditukar, sambungan disegarkan secara automatik tanpa perluan memulakan semula perkhidmatan.

- Arahan data baharu mengikut berat:

  Setiap kolam boleh melaraskan berat penulisan secara berasingan. Selepas kolam baharu dikemasukkan, naikkan beratnya; data baharu akan secara automatik mengalir ke kolam yang lebih menjimatkan ruang, manakala data lama kekal di kolam asal dan dibaca seperti biasa.

- Pengosongan berhad kelajuan dan persaraan selamat kolam lama:

  Apabila perlu memersaraikan kolam lama `2+1` atau menyingkirkan mesin lama, setkan berat kolam lama kepada 0 untuk masuk dalam keadaan pengosongan.

  Latar belakang memindahkan data lama ke kolam baharu dengan had kelajuan, menyokong sambungan berputus dan pengesahan kandungan; selepas indeks ditukar, data lama dihapus. Apabila penulisan serentak dikesan, secara automatik elakkan pertembungan; setelah semua dipindahkan, kolam lama boleh disapu atau mesin lama dipulihkan secara selamat.

## Protokol Konsensus dan Penjaluran Konsisten

- Konsensus Saksi QuePaxa:

  Berdasarkan [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) yang dibangunkan sendiri, mengurus ahli kluster, pemilikan serpihan, dan pertukaran utama/standby tanpa bergantung pada kluster metadata bebas.

  Dalam keadaan normal, satu pusingan perjalanan rangkaian sahaja diperlukan untuk mengesahkan penghantaran; apabila gangguan rangkaian atau kerosakan nod dikesan, pertukaran konvergensi dilakukan secara automatik untuk mengelakkan split-brain.

- Penjaluran Konsisten MementoHash:

  Berdasarkan [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), serpihan dipetakan secara sekata ke setiap nod tanpa perlukan pemeliharaan cincin nod maya yang berat.

  Apabila nod ditambah atau diundurkan, hanya sebahagian kecil data yang terjejas dipindahkan, mengelakkan peluasan daripada menyebabkan pemindahan data berskala besar di seluruh rangkaian.

## Direktori Tempatan dan Penulisan Terus ke Cakera Telanjang Linux

Untuk pembangunan dan pelancaran ringan, baca-tulis ke direktori tempatan secara langsung, sedia pakai.

Kluster pengeluaran Linux boleh mengambil alih cakera telanjang secara langsung, melewati sistem fail untuk mengurangkan kos tambahan.

## Langkah Seterusnya

- [Lapisan Pangkalan Data Relasional](./db.md): Kenali enjin kunci-nilai terdedah yang dibina di atas storan objek, cache dua peringkat, dan pelaksanaan serasi dengan PostgreSQL.
- [Pembukaan dan Pelancaran Storan Objek](../storage/provision.md): Konfigurasi kolam storan dan kunci akses.
- [Baca-Tulis dan Sambungan Klien](../storage/usage.md): Menggunakan AWS CLI dan SDK untuk membaca dan menulis objek.
- [Peluasan Dalam Talian dan Pengoperasian](../storage/ops.md): Prapemeriksaan, pemasangan kolam baharu, arahan berat, dan pengosongan kolam lama.
- [Rujukan Fail Konfigurasi](../deploy/config.md): Lihat penerangan lengkap item konfigurasi `obj.nt` dan `s3.nt`.
