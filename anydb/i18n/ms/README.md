<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Klik untuk cuba pangkalan data terabangan AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

Di era kecerdasan buatan, pengguna utama pangkalan data sedang berubah daripada manusia kepada ejen pintar.

Satu perbualan, satu tugasan, satu jana aplikasi, pangkalan data boleh dicipta di mana-mana dan bila-bila masa, terus berkembang.

Model baharu pangkalan data tanpa had ini terus menembusi struktur pangkalan data tradisional:

- Tidak mampu menampung mikro-pangkalan dalam jumlah besar:

  Pangkalan data tradisional melancarkan proses, memori berkongsi dan kolam sambungan mengikut setiap instans, walaupun dalam keadaan kosong pun masih menggunakan memori dalam jumlah besar.

  Dihadapi mikro-pangkalan tanpa had yang boleh dicipta sebarang masa dan terus tidur lama, kedua-dua kos perkakasan dan bil tidak lagi boleh dikalkulasi.

- Tahap kerumitan operasi dan penyelenggaraan tinggi:

  Apabila kos pembangunan terus menurun, 'buat tapak web dengan satu ayat' menjadi perkara biasa.

  Membina persekitaran untuk ejen pintar dan memasang kunci merupakan kos operasi baharu.

  Pangkalan data, penyimpanan objek, domain, sijil, e-mel dan tugas terjadual, dan lain-lain.

  Pelbagai perkhidmatan berfungsi secara berasingan, kos penyelenggaraan tinggi.

- Daya berkembang terhad:

  Skema yang diwakili oleh [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) dibina atas SQLite dan penyimpanan objek, walaupun permulaan ringan, tetapi had kapasiti setiap pangkalan hanya 10 GB, dan penulisan juga terhad kepada titik tunggal secara siri.

  Sebaik sahaja aplikasi yang dicipta secara ringkas mengalami lonjakan trafik dan peningkatan data mendadak, ia segera terhujung pada had struktur kapasiti dan aliran data.

Era baharu memerlukan struktur baharu.

AnyDB dilahirkan untuk ini, dibina dari awal berasaskan Rust.

## Struktur Teknologi

AnyDB = Penyimpanan objek + Pangkalan data + Masa laksana fungsi tanpa pelayan + Tugas terjadual + Pelayan e-mel + Permohonan sijil automatik + Resolusi domain + …

### Lapisan Penyimpanan Objek

Lapisan penyimpanan objek merupakan asas kekekalan seluruh sistem, direka bentuk dengan nod setara, boleh membina konsensus tanpa bergantung pada perkhidmatan luar, menyimpan data berdasarkan kod pembaikan dan mampatan lutsinar berstrata, menyokong pengembangan panas dalam talian tanpa gangguan perkhidmatan.

#### Serasi dengan Protokol S3

- Antara muka standard sedia untuk digunakan:

  Serasi secara asal dengan protokol S3 kepada pihak luar, menyokong pengesahan tanda tangan, muat naik bersegmen, kawalan versi, penyulitan hujung pelayan, dasar akses, konfigurasi rentas domain dan pembersihan luput automatik kitaran hayat.

  Klien S3 dan alat dalam pelbagai bahasa sedia ada boleh disambung terus tanpa sebarang perubahan.

- Optimisasi bersepadu objek besar dan kecil:

  Objek kecil dibungkus dan digabungkan secara automatik sebelum ditulis, mengelakkan pelbagai fail kecil daripada membebankan indeks; objek besar menggunakan baca dan tulis aliran, tidak mengekalkan keseluruhan fail dalam memori.

  Bukit penyimpanan dan meta data objek mengguna semula lapisan nilai kunci terabangan, manakala blok data sebenar terus dipancarkan ke lapisan penyimpanan objek.

#### Penyimpanan Kod Pembaikan

- Konfigurasi fleksibel mengikut saiz kelompok:

  Kod pembaikan memotong satu bahagian data kepada `K` blok data, kemudian mengira `M` blok pengesahan, jumlah `K+M` pecahan, tersebar dan disimpan pada nod atau cakera keras yang berbeza.

  Walaupun yang rosak adalah blok data atau blok pengesahan, selagi kerosakan serentak tidak melebihi `M` bahagian, mana-mana `K` pecahan yang berbaki sudah cukup untuk mengira semula data asal dengan lengkap.

  Contohnya `2+1` jumlah 3 bahagian, rosak mana-mana 1 bahagian, 2 bahagian yang berbaki sudah boleh dipulihkan; `4+2` jumlah 6 bahagian, mana-mana 2 bahagian rosak serentak pun masih boleh dipulihkan sepenuhnya.

  Mesin tunggal secara lalai ditulis terus (`1+0`), tiada lebihan tambahan.

  Makin banyak nod dalam kelompok, blok pengesahan boleh diagihkan kepada lebih banyak blok data, dan kos penyimpanan efektif setiap unit semakin rendah.

  Kelompok kecil 3 nod boleh dikonfigurasikan `2+1`, hanya memerlukan 1.5 kali ruang, menjimatkan 50% cakera keras berbanding tiga salinan; 6 cakera atau lebih boleh dikonfigurasikan `4+2`, pada ruang yang sama 1.5 kali boleh sekaligus bertolak ansur dua kegagalan cakera; kelompok besar 10 cakera atau lebih boleh dikonfigurasikan `8+2` atau `16+4`, hanya memerlukan 1.25 kali ruang, menjimatkan lebih daripada 58% cakera keras berbanding tiga salinan.

- Langkau cakera perlahan dan bacaan serentak:

  Sistem mengesan keadaan kesihatan setiap cakera keras secara masa nyata, dan secara automatik melangkau cakera perlahan atau cacat.

  Semasa membaca, pelbagai cakera mengambil secara serentak, sebaik sahaja `K` pecahan lengkap, data penuh segera disambung semula, tidak diperlahankan oleh satu cakera perlahan yang membebankan respons keseluruhan.

- Pemulihan diri latar dan pelepasan automatik:

  Secara berkala di latar belakang, sistem memeriksa dan membaiki pecahan data yang rosak atau hilang.

  Apabila bacaan dan penulisan dalam talian dideteksi sibuk, tugasan pemulihan diri secara automatik mengurangkan kelajuan dan melepas laluan, tidak merebut jalur lebar perniagaan.

#### Mampatan Lutsinar Berstrata

- Penyusutan berperingkat data panas dan sejuk:

  Lapisan dasar mengintegrasi `mzstd` (Zstandard) dan LZ4 yang dilaksanakan sepenuhnya dalam Rust.

  Data panas menggunakan penyusutan berkelajuan tinggi untuk mengekalkan latensi, data suam dan sejuk menggunakan nisbah penyusutan tinggi `mzstd` dengan sokongan kamus bersama; untuk data biasa seperti rekod pangkalan data, JSON, log dan teks, biasanya boleh menjimatkan lagi 50% hingga 75% ruang.

- Langkau data tidak boleh dimampat secara automatik:

  Mengenali secara automatik format yang sudah dimampat seperti JPEG, PNG, WebP, MP4, GZIP dan data entropi tinggi yang dilenkapi, jika tidak boleh dimampat terus disimpan seperti asalnya, tidak membazirkan CPU; apabila keuntungan mampatan sangat kecil, teks asal juga disimpan secara automatik.

- Kumulatif penjimatan kos:

  Kod pembaikan digabungkan dengan mampatan lutsinar, berbanding skim tiga salinan tanpa mampatan tradisional, penggunaan cakera keras untuk teks dan data tersusun yang biasa biasanya boleh diturunkan kepada satu perempat hingga satu per lapan daripada asal.

#### Pengembangan Panas Dalam Talian dan Penamatan Anggun

- Peningkatan dalam talian kolam baharu (contohnya `2+1` dinaikkan kepada `8+2`):

  Nyah `K+M` kolam penyimpanan sedia ada dikunci pada cakera, pengembangan tidak memerlukan cakera lama diruntuhkan dan data dikira semula.

  Setelah kelompok dikembangkan dari skala kecil, hanya perlunya memasukkan mesin baharu dengan nisbah lebar yang lebih menjimatkan ruang (contohnya `8+2`) untuk membentuk kolam baharu, sistem pra-periksa semua nod baharu dalam talian, jumlah cakera sepadan dan alamat tidak saling bertentangan, dan boleh dihidupkan secara atomik, seluruh proses tanpa gangguan perkhidmatan.

  Setiap nod secara berterusan memantau perubahan topologi kelompok di latar belakang, apabila nod ditambah, dipadam atau diganti alamat, sambungan diperbaharui secara automatik tanpa perlu memulakan semula perkhidmatan.

- Mengalihkan data baharu mengikut berat:

  Setiap kolam boleh melaras berat penulisan secara berasingan. Selepas kolam baharu dihidupkan, beratnya dinaikkan, data baharu akan secara automatik mengalir ke kolam baharu yang lebih menjimatkan ruang, data lama kekal di kolam asal dan dibaca seperti biasa.

- Kosongkan dengan had kelajuan dan pencalonan selamat kolam lama:

  Apabila kolam lama `2+1` perlu dicalonkan atau mesin lama perlu ditolak, berat kolam lama ditetapkan kepada 0 untuk memasuki keadaan pengosongan.

  Latar belakang akan memindahkan data lama ke kolam baharu dengan had kelajuan, menyokong sambungan semula titik putus dan pengesahan kandungan, kemudian menukar indeks sebelum memadam data lama; apabila berjumpa penulisan serentak, secara automatik menghindar, setelah semua dipindahkan, kolam lama boleh dicalonkan secara selamat atau mesin lama boleh ditarik balik.

#### Protokol Konsensus dan Penalaian Seragam

- QuePaxa Saksi Konsensus:

  Berasaskan [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) yang dibangunkan sendiri, mengurus ahli kelompok, pemilikan pecahan dan pertukaran utama-sedia, tidak bergantung pada kelompok meta data berasingan.

  Dalam keadaan normal, satu pusingan pergi-balik rangkaian sudah cukup untuk mengesahkan penghantaran; apabila berjumpa gegaran rangkaian atau kerosakan nod, secara automatik beralih dan konvergen, mengelak perpecahan otak.

- MementoHash Penalaian Seragam:

  Berasaskan [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), memetakan pecahan secara seragam ke setiap nod, tidak perlu mengekalkan cincin nod maya yang berat.

  Apabila nod ditambah atau ditarik, hanya bahagian kecil data yang terkesan dipindahkan, mengelakkan pengembangan mencetuskan pemindahan data besar-besaran di seluruh rangkaian.

#### Direktori Tempatan dan Penulisan Langsung ke Cakera Telanjang Linux

Pembangunan dan pelancaran ringan membaca dan menulis terus ke direktori tempatan, sedia untuk digunakan.

Kluster pengeluaran Linux boleh mengambil alih cakera keras mentah secara langsung, memintas sistem fail untuk mengurangkan overhed tambahan.

### Lapisan pangkalan data hubungan

Di atas lapisan storan objek, bina pangkalan data hubungan teragih yang serasi secara asli dengan PostgreSQL, dengan mengimbangi kecairan nod tunggal dan keupayaan pengembangan mendatar.

#### Keserasian dengan PostgreSQL

- Keserasian protokol dan ekosistem secara asli:

  Serasi secara langsung dengan protokol baris PostgreSQL; boleh menyambung tanpa halangan melalui `psql` dan pemacu sedia ada dalam pelbagai bahasa, tanpa perlu menulis semula kod perniagaan.

  Mendukung transaksi lengkap, pengoptimuman pertanyaan, pengubahsuaian skema dalam talian, dan replikasi logik; selain beroperasi sebagai pangkalan data utama yang berdiri sendiri, ia juga boleh melanggan aliran replikasi logik PostgreSQL sedia ada untuk sandaran, pembahagian bacaan sahaja, atau penghijrahan lancar.

- Plugin terbina dalam yang sedia guna:

  Kami telah menulis semula plugin PostgreSQL biasa berikut menggunakan Rust dan membina terus ke dalam enjin, tanpa memerlukan pemasangan pustaka dinamik luaran. Jalankan `CREATE EXTENSION` untuk mengaktifkannya:

  - [pgvector](https://github.com/pgvector/pgvector): Storan vektor dan carian keserupaan, digunakan untuk memori ejen pintar dan carian semantik.
  - [pg_cron](https://github.com/citusdata/pg_cron): Tugasan berjadual terbina dalam pangkalan data; melaksanakan SQL secara berkala menggunakan sintaks Cron standard.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Padanan kabur teks dan carian keserupaan berasaskan trigram.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Fungsi penyulitan dan penyahsulitan biasa seperti hash, penyulitan, dan ringkasan kata laluan.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Menjana UUID pengenal pasti unik global dalam pelbagai format standard.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Jenis rentetan yang mengabaikan perbezaan huruf besar-kecil, sering digunakan untuk e-mel dan nama pengguna.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Mengalih keluar tanda diakritik daripada aksara pelbagai bahasa untuk memudahkan carian seragam.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Mengira jarak suntingan dan tahap keserupaan sebutan antara rentetan.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Menyimpan koleksi pasangan kunci-nilai yang ringan dalam satu lajur.

  Selain itu, enjin ini secara asli mendukung carian teks penuh dalam bahasa Cina dan pelbagai bahasa, serta menyediakan lapisan keserasian sambungan C asli untuk memuatkan plugin PostgreSQL luaran mengikut keperluan.

#### Enjin kunci-nilai yang dibina di atas storan objek

- Enjin teragih yang menyasarkan storan objek (rujuk [SlateDB](https://github.com/slatedb/slatedb)):

  Pangkalan data tradisional menulis jadual dan indeks secara langsung ke sekumpulan fail tempatan, lalu dihadkan oleh kapasiti nod tunggal dan bilangan pemegang fail.

  AnyDB merujuk kepada pendekatan [SlateDB](https://github.com/slatedb/slatedb) dengan membina enjin LSM teragih terus di atas lapisan storan objek: penulisan terlebih dahulu direkodkan ke log prapenulisan, dan selepas data ditulis ke cakera, ia membentuk fail data terurut yang tidak boleh diubah serta senarai versi; semua data disimpan di lapisan storan objek.

  Berbanding pangkalan data teragih tiga replika tradisional (data disimpan dalam tiga salinan yang masing-masing digabungkan semula secara berulang), penempatan terus di lapisan storan objek secara semula jadi mewarisi kelebihan kod pemadaman dan pemampatan telus, mengurangkan penggunaan cakera keras lebih separuh, serta menghapuskan pembaziran penulisan dan kuasa pengkomputeran tambahan akibat penggabungan berbilang replika.

  Penggabungan fail data dan pengumpulan sampah di latar belakang hanya perlu dilaksanakan sekali; malah boleh diagihkan kepada proses berasingan `anydb-compactd` yang dijalankan pada mesin kos rendah secara asinkron, tanpa merampas CPU dan lebar jalur cakera untuk pertanyaan dalam talian.

- Penggabungan storan objek dan enjin pangkalan data, menghapuskan overhed panggilan jarak jauh:

  Penyelesaian lazim di pasaran yang menggabungkan pangkalan data dengan storan objek awan memerlukan setiap penulisan log ke cakera atau pemulihan data sejuk melalui panggilan HTTPS ke perkhidmatan S3 luaran, melalui resolusi nama domain, jabat tangan penyulitan, pengesahan tandatangan, dan penghantaran gerbang; setiap permintaan biasanya mengambil masa 10 hingga 50 milisaat, dengan ekor panjang sering mencapai 50 hingga 150 milisaat atau lebih. Penulisan frekuensi tinggi juga menjana bil panggilan antara muka yang ketara.

  AnyDB menggabungkan storan objek dan enjin pangkalan data ke dalam satu sistem, sekali gus memintas sepenuhnya pautan gerbang S3 luaran:

  Pada nod tunggal atau nod gabungan storan-pengkomputeran, enjin pangkalan data memanggil lapisan storan objek secara langsung dalam proses yang sama, tanpa overhed penjujukan rangkaian, menggunakan bacaan dan penulisan NVMe tempatan secara terus; setiap perjalanan pergi-balik berada pada tahap 0.1 hingga 0.5 milisaat.

  Dalam kluster berbilang nod, walaupun untuk bacaan dan penulisan merentasi mesin, nod-nod berkomunikasi secara terus melalui sambungan binari QUIC yang ringan (dalam rangkaian dalaman, penghantaran terus tanpa penyulitan diaktifkan secara lalai bersama pengesahan CRC32C; merentasi rangkaian awam, penyulitan dan pengesahan TLS dua hala diaktifkan mengikut keperluan); perjalanan pergi-balik dalam rangkaian kawasan setempat biasanya mengambil masa 0.5 hingga 2 milisaat.

  Secara anggaran keseluruhan, berbanding seni bina yang menggunakan storan objek awan luaran, AnyDB biasanya dapat mengurangkan kependaman pada dua laluan utama—penyegerakan penulisan log transaksi ke cakera dan pemulihan pertanyaan sejuk—sebanyak 10 hingga 50 kali ganda (daripada puluhan milisaat kepada submilisaat atau 1 hingga 2 milisaat), sambil menghapuskan sepenuhnya kos permintaan mengikut penggunaan storan objek luaran.

  Dalam ujian penanda aras YCSB 8 teras, kependaman median pertanyaan titik SQL hujung ke hujung ialah kira-kira 0.13 milisaat, kependaman median bagi beban kerja campuran bacaan-penulisan ialah kira-kira 0.86 milisaat, dan respons keseluruhan menghampiri tahap pangkalan data tempatan.

#### Cache hibrid dua peringkat dan bacaan sejuk mengikut keperluan

- Cache hibrid dua peringkat dengan memori dan cakera tempatan (rujuk [foyer](https://github.com/foyer-rs/foyer)):

  Untuk menggabungkan kos rendah dan kapasiti tanpa had storan objek dengan kependaman rendah seperti pangkalan data tempatan, enjin ini merujuk kepada [foyer](https://github.com/foyer-rs/foyer) dan melaksanakan cache hibrid dua peringkat tanpa kunci bagi setiap teras.

  Peringkat pertama menggunakan cache `S3-FIFO` dalam memori, manakala peringkat kedua menggunakan cache cakera kawasan NVMe tempatan. Penapis frekuensi memastikan hanya blok data panas yang diakses berulang kali disimpan ke cakera, bagi mengelakkan imbasan jadual besar yang sekali-sekala menghabiskan cache panas.

  Permintaan pemulihan serentak untuk blok data yang sama juga digabungkan dan dinyahduplikasi secara automatik, bagi mengelakkan kegagalan cache berantai apabila data panas tamat tempoh.

- Bacaan sejuk terperinci mengikut keperluan:

  Apabila pertanyaan sejuk tidak menemui data dalam cache, keseluruhan fail data tidak perlu dimuat turun.

  Pertanyaan titik menarik data secara tepat mengikut blok data lalai 16 KB (boleh dilaraskan antara 4 KB hingga 64 KB). Apabila bahagian akhir fail sejuk dibaca buat kali pertama, indeks dan penapis ditarik balik secara gabungan dalam satu operasi 64 KB.

  Pindaan julat secara automatik menggabungkan blok bersebelahan kepada pembacaan berterusan sehingga 1 MB, dengan mengambil kira latensi mula sejuk dan throughput berurutan.

#### Komputasi Tanpa Keadaan dan Jaminan Kekalan

- Lapisan komputasi bersifat tanpa keadaan, boleh dikembangkan dan diperkecil pada bila-bila masa, tanpa beban semasa keanehan:

  Gerbang SQL yang bertanggungjawab atas sambungan dan pelaksanaan pertanyaan sepenuhnya tanpa keadaan, tidak menyimpan sebarang data kekal secara tempatan, dan boleh menambah atau mengurangkan nod mengikut trafik pada bila-bila masa.

  Nod komputasi kunci-nilai yang mengendalikan pembacaan dan penulisan pecahan juga tidak bergantung pada cakera tempatan untuk menyimpan data berkuasa: penyangga tulis memori dan dua peringkat cache hanyalah lapisan pecayaan yang boleh dibuang pada bila-bila masa, dan nod hanya menyediakan perkhidmatan pecahan melalui kuasa eksklusif yang mempunyai sewa.

  Sekiranya sebarang nod komputasi mengalami pemotongan kuasa tidak dijangka, dimatikan, atau diturunkan terus, tiada penyelamatan manual atau salinan cakera tempatan diperlukan.

  Selepas sewa nod lama tamat tempoh (lalai 15 saat, boleh dikonfigurasikan mengikut keperluan) atau penggambaran penamatan aktif, nod lain dalam kluster secara automatik mengambil alih pecahan: terlebih dahulu meningkatkan nombor era secara atomik pada lapisan stor objek untuk menegakkan pagar, terus menolak penulisan lewat yang mungkin masih tertinggal dari nod lama bagi mengelakkan belah otak; kemudian membaca senarai terkini daripada stor objek dan memutar semula log yang belum disegarkan ke cakera, bagi memulihkan perkhidmatan dengan pantas.

- Jaminan kekalan (tiada kehilangan transaksi yang dihantar):

  Semua penghantaran transaksi dalam pangkalan data relasional—sama ada pecahan tunggal atau merentas pecahan—dipaksa menggunakan laluan penghantaran kumpulan secara segerak: log pratuilisan berbilang transaksi selari digabungkan menjadi kumpulan, dan mesti menunggu penulisan kekal ke lapisan stor objek serta penerimaan pengesahan sebelum membalas kejayaan penghantaran kepada klien.

  Dalam kluster berbilang nod, log akan melalui penyimpanan berbilang mesin berlebihan pada lapisan rendah; selagi klien menerima pengesahan `COMMIT` yang berjaya, walaupun nod komputasi dipotong kuasanya pada milisaat seterusnya, data yang dihantar tidak akan hilang (tiada kehilangan data), dan transaksi yang belum dihantar akan ditarik balik secara automatik selepas pemulihan kerosakan.

  Enjin kunci-nilai pada lapisan rendah juga mengekalkan mod penyimpanan berperingkat secara tidak segerak secara pilihan, untuk senario jenis cache yang boleh menerima tingkap kehilangan data yang sangat singkat dan menuntut throughput maksimum, manakala transaksi SQL lalai menjamin penyimpanan secara segerak dengan ketat.

#### Pelaksanaan Transaksi Beredar

- Tanpa penganugerahan masa pusat dan snapshot berbilang versi:

  AnyDB tidak bergantung pada pelayan penganugerahan masa pusat yang berasingan, mengelak leher botol titik pusat dan pusingan tambahan untuk mendapatkan tanda masa antara nod.

  Setiap nod menggunakan jam logik hibrid (HLC) untuk menjana tanda masa versi global yang monoton meningkat, semua data disimpan dalam berbilang versi berdasarkan kunci ditambah tanda masa, permintaan bacaan terus membaca versi snapshot yang sepadan, dan bacaan serta tulisan tidak saling menghalang.

- Penyangga tulis tempatan dan titik simpanan ringan:

  Pengubahsuaian semasa pelaksanaan transaksi terlebih dahulu disanarkan dalam lapisan penutup tempatan, dan tidak mencemari stor lapisan rendah sebelum penghantaran.

  `SAVEPOINT` tersarang dan tarikan balik bahagian hanya membatalkan kunci yang diubahsuaikan oleh sub-transaksi itu sendiri, beban berkadar dengan jumlah pengubahsuaian sub-transaksi, sesuai untuk logik perniagaan yang kompleks dan pengendalian pengecualian.

- Laluan pantas tanpa penyelarasan bagi pecahan tunggal:

  Kebanyakan transaksi pangkalan tunggal atau pecahan tunggal tidak memerlukan permulaan penghantaran dua peringkat yang kompleks.

  Semasa penghantaran, jika semua pengubahsuaian berada dalam pecahan yang sama, enjin terus mengesahkan konflik tulisan dan prasyarat secara bersiri dalam pecahan, dan melalui satu penulisan log dalam kumpulan penghantaran segerak sahaja ia berkesan secara atomik, tanpa rekod keadaan transaksi tambahan, dan tanpa beban penyelarasan antara nod.

- Penghantaran dua peringkat mengikut keperluan merentas pecahan:

  Apabila sebuah transaksi mengubahsuaikan beberapa pecahan secara serentak, ia dinaik taraf secara automatik kepada penghantaran dua peringkat dengan kunci utama sebagai titik penghantaran atomik tunggal:

  Fasa pertama (persediaan): secara selari menulis kekunci niat kekal (merekod lokasi kunci utama dan masa tamat) dan rekod tertangguh ke semua pecahan penyertaan serta menyimpan secara segerak; jika sebarang pecahan mendapati pertentangan, ia terus dihentikan dan kekunci niat dibersihkan.

  Fasa kedua (penghantaran atomik kunci utama): menulis keadaan dihantar dan tanda masa penghantaran ke pecahan yang mengandungi kunci utama serta menyimpan secara segerak. Sekiranya langkah ini berjaya, keseluruhan transaksi beredar diisytiharkan berkesan secara atomik; walaupun nod penyelarasan runtuh pada ketika itu, permintaan yang kemudian membaca kekunci niat yang masih tinggal akan secara automatik membuat pertanyaan status kunci utama, menggerakkan penghantaran atau membersihkan kekunci yang tamat tempoh.

  Fasa ketiga (berkesan dari pecahan): secara selari menukar kekunci niat di pecahan penyertaan lain kepada versi data rasmi dan membersihkan rekod kekunci.

- Tahap pengasingan lengkap dan kekunci baris pesimis:

  Menyokong secara asli `READ COMMITTED` (lalai, setiap ungkapan membaca snapshot dihantar terkini), `REPEATABLE READ` (pengasingan snapshot peringkat transaksi) mengikut standard PostgreSQL, serta `SERIALIZABLE` beredar (mengesahkan set bacaan dan era predikat semasa penghantaran, mencegah penyelewengan tulisan).

  Malah menyokong `SELECT ... FOR UPDATE` dan `FOR SHARE` sebagai kekunci baris pesimis, kemaskini baris titik panas yang sangat bercontangan terus beratur untuk kekunci, mengelakkan percubaan optimistik yang sia-sia.

#### Pangkalan Data Tidak Terhad dan Jadual Tidak Terhad

Dalam PostgreSQL secara asli, setiap kali membina sebuah pangkalan data atau jadual, perlu mewujudkan direktori baharu, beberapa fail fizikal, dan menyalin direktori sistem pada sistem fail, mengambil ruang beberapa MB cakera serta memori kekal dan pemegang fail yang ketara; apabila mencecah puluh ribu, nod akan menjadi terbeban.

Dalam AnyDB, setiap organisasi, pangkalan data, dan jadual hanyalah prefiks penomboran ringan dalam ruang kunci tersusun seragam, dan semua data baris, indeks, serta direktori sistem disimpan dengan pengekodan kunci-nilai seragam.

Pembinaan pangkalan data dan jadual tidak mewujudkan fail fizikal, tidak melaraskan proses bebas atau kolam memori tetap: pembinaan organisasi kosong atau pangkalan data kosong hanya menambah sekitar 1 KB meta data pada cakera; pembinaan jadual kosong hanya menambah beberapa ratus bait meta data struktur jadual.

Meta data dan blok data semasa operasi dimuatkan mengikut keperluan dan dibuang secara automatik apabila kosong. Walaupun kluster mengandungi berjuta pangkalan data dan jadual yang dicipta oleh ejen dan lama terbiar, beban memori hampir sifar apabila tiada permintaan, bertindak balas serta-merta apabila ada permintaan, dan mekanisme pecahan lapisan rendah yang sama secara automatik meluaskan secara mendatar apabila kelancaran perniagaan memuncak.

#### Perancangan Jangka Panjang

Mendatangnya, sokongan protokol Valkey, MariaDB, dan Oracle akan diperluaskan pada tapak asas yang sama.

Ini bukan sekadar memasukkan beberapa pangkalan data ke dalam proses yang sama, tetapi berpunca daripada reka bentuk pengasingan pada lapisan rendah:

- Pengasingan protokol dan pelaksanaan stor:

  Stor objek, kunci-nilai transaksi beredar, indeks, carian teks penuh, serta perancangan dan pelaksana pertanyaan SQL sejagat, semuanya terbeza daripada protokol jalur pangkalan data khusus.

  Penyambungan protokol pangkalan data baharu hanya memerlukan pelaksanaan protokol rangkaian dan penyesuaian dialek sintaks yang sepadan, terus menggunakan kembali teras stor dan pelaksanaan yang telah disahkan.

- Pengasingan berbilang penyewa dan ruang kunci seragam:

  Pemantauan rangkaian, pengasingan organisasi, pengesahan hak, dan pengukuran penggunaan masa nyata telah ditukang mengikut jenis enjin sejak awal reka bentuk; protokol berbeza menyimpan data mengikut prefiks ruang kunci berasingan, tidak saling mengganggu.

  Apabila beberapa protokol pangkalan data diaktifkan pada masa hadapan, hanya satu set kluster stor dan sistem pengoperasian yang perlu diuruskan, tanpa perlu pelaburan dan sandaran berasingan untuk setiap pangkalan data.

### Lapisan Masa Jalan Fungsi Tanpa Pelayan

Berintegrasi dengan enjin sumber terbuka Cloudflare [workerd](https://github.com/cloudflare/workerd) sebagai masa jalan fungsi tanpa pelayan, menyokong pelaksanaan terus kod JavaScript dan WebAssembly, membolehkan ejen dan pembangun menubuhkan logik perniagaan terus di sisi data.

- Sambungan terus pangkalan data, stor objek, dan e-mel dalam proses yang sama:

  Fungsi dijalankan dalam sistem perkhidmatan yang sama dengan AnyDB, dan melalui penjodohan terbina dalam boleh mengakses secara terus pangkalan data organisasi sendiri (hanya baca atau baca-tulis), baldi stor objek, dan keupayaan penghantaran e-mel.

  Kod perniagaan tidak perlu lagi merangkai rentang sambungan luaran dan sekumpulan kekunci antara muka pihak ketiga, serta menjimatkan kelewatan tambahan merentas gerbang rangkaian luaran.

  Malah menyediakan pengurusan kekunci pengesahan, permintaan `fetch` standard, dan kawalan dasar rangkaian keluar.

- Penerbitan atomik dan pencetus peristiwa transaksi:

  Pakej kod diterbitkan dan ditukar secara atomik melalui senarai versi, dan konfigurasi tugas jadual yang berkaitan diselaraskan secara automatik semasa pelaburan.

  Mekanisme pencetus peristiwa terbina dalam berdasarkan peti keluar transaksi pangkalan data: semasa perniagaan menulis ke pangkalan data, peristiwa pencetus didaftarkan dalam transaksi yang sama, memastikan penghantaran data dan pencetus fungsi adalah konsisten secara ketat; kegagalan penghantaran akan dicuba semula secara automatik mengikut penarikan balik eksponen.

- Pengasingan berbilang penyewa dan penghadapan sumber:

  Beroperasi dalam peti pasir V8 yang terasing, mengawal bilangan instans serempangan mengikut teras, serta menetapkan had memori setiap instans (lalai 64 MB) dan tamat tempoh setiap pelaksanaan (lalai 30 saat) untuk mencegah skrip yang tidak stabil daripada merosakkan nod.

### Lapisan Tugas Bertjadwal

Lapisan penjadualan seragam yang dibina di atas tapak kunci-nilai teragregat; satu enjin merangkumi tugasan kitaran pangkalan data dan kebangkitan bertjadwal fungsi tanpa pelayan secara serentak, tiada perlu mengedarkan sistem penjadualan luaran secara berasingan.

- Serasi dengan `pg_cron` dan penjadualan rentas perkhidmatan:

  Sedutan `pg_cron` 1.6 asli dalam pangkalan data, pengurusan tugasan kitaran dan tugas bertjadwal sekali guna dengan SQL piawai, dan sejarah pelaksanaan boleh dimpertikaikan.

  Set enjin penjadualan yang sama juga boleh mencetuskan fungsi tanpa pelayan atau aliran peristiwa secara langsung mengikut jadual, sesuai untuk pembersihan data berkala, penghimpunan laporan bertjadwal dan kebangkitan ejen secara bertjadwal.

- Pencegahan pelarian semula teragregat dan pemulihan sendiri gangguan:

  Keadaan penjadualan dipatkankan dalam pecahan kunci-nilai teragregat, digabungkan dengan pagar era pecahan dan sewa tugas (lalai 30 saat) untuk menuntut pelaksanaan.

  Setiap tugasan yang sampai tenggat hanya dituntut sekali oleh nod induk yang sah pada masa yang sama; jika nod pelaksanaan rosak di tengah jalan, selepas tamat tempoh sewa, nod lain akan mengambil alih secara automatik — tiada tugasan terlepas dan tiada pelaksanaan berkali-kali.

- Kebangkitan dipacu peristiwa dan kawalan serempangan:

  Gelung penjadualan tidur dan bangun secara tepat mengikut masa tenggat terawal; bertindak balas serta-merta apabila tugasan baharu ditulis atau pecahan bertukar, mengelakkan putaran kosong berfrekuensi tinggi yang menggunakan CPU; pada masa yang sama menetapkan had serempangan maksimum bagi setiap mesin, mencegah pencetusan berpusat daripada merosakkan hiliran.

### E-mel, Sijil dan Penyelesaian Nama Domain

Ditujukan untuk senario "lancarkan tap web lengkap dalam satu ayat"; boleh diaktifkan mengikut keperluan untuk melengkapkan infrastruktur rangkaian dan komunikasi yang biasa digunakan oleh bahagian belakang tap web, berkongsi set sistem storan dan kebenaran pelbagai penyewa yang sama:

- Perkhidmatan e-mel: Keupayaan penerima e-mel masuk dan penghantaran keluar boleh diaktifkan mengikut keperluan, serta menyokong pengendalian e-mel secara bersamasama dengan fungsi tanpa pelayan.
- Permohonan sijil automatik: Pengesahan, penyimpanan dan pembahagian sijil TLS nama domain secara berpusat, menguraikan operasi dan penyelenggaraan HTTPS pelbagai domain.
- Penyelesaian nama domain berkuasa: Perkhidmatan penyelesaian nama domain berkuasa UDP/TCP terbina dalam, dipadankan dengan pangkalan data dan storan objek untuk melengkapkan tumpangan tap web di satu tempat.

### Lapisan Tadbiran Pelbagai Penyewa

Mekanisme pelbagai penyewa yang seragam merentasi semua protokol, membolehkan sejumlah besar organisasi berkongsi set kluster yang sama secara selamat.

- Pengepalaan ringan:

  Ruang data dan kebenaran diasingkan mengikut organisasi dan pangkalan data; organisasi yang menganggur hampir tidak menggunakan hentaian dan memori tetap.

- Tamat tempoh dan kuota:

  Menyokong empat tahap had tamat tempoh untuk organisasi, pangkalan data, peranan dan sesi, dengan sekatan seragam ke atas kuota sumber PostgreSQL dan S3.

- Pengukuran masa nyata:

  Penggunaan pengiraan, baca-tulis dan storan dikira secara berterusan mengikut organisasi, memudahkan penyambungan terus kepada pembillingan dan pembahagian kos.

### Bagaimana Setiap Lapisan Diintegrasikan

Pelapisan tidak bermaksud pelbagai set perkhidmatan mikro saling menghantar. AnyDB mengintegrasikan semua keupayaan menjadi satu kesatuan melalui dua mekanisme.

- Sambungan terus dalam proses yang sama dan penukaran telus rentas nod:

  Semasa pengedaran mesin tunggal, setiap lapisan dipanggil terus dalam proses yang sama, tanpa beban pengurusteksan rangkaian.

  Setelah dipecahkan kepada beberapa mesin, set antara muka yang sama secara automatik bertukar kepada panggilan rangkaian QUIC antara nod (laluan dalaman lalai tanpa penyulitan + pengesahan CRC32C untuk mengurangkan beban, lintas rangkaian awam mengaktifkan penyulitan pengesahan dua hala TLS), logik peringkat atas tidak berubah.

- Potongan mengikut keperluan dan susunan peranan berasaskan direktori:

  Pelayan menyokong pemotongan modul pada masa pelayaran mengikut keperluan; pada masa larian hanya perlu meletakkan fail `.nt` yang sepadan dalam direktori konfigurasi untuk menentukan peranan mesin setempat.

  Imej yang sama boleh melancarkan nod tunggal berkuasa penuh, atau dipecahkan kepada nod storan tulen, nod saksi konsensus, nod penggabungan latar belakang, atau gerbang protokol tanpa keadaan.

## Kelebihan Seni Bina

### Mikrobasis Berketumpatan Tinggi dengan Beban Menganggur Sangat Rendah

- Bising latar sangat rendah untuk teras tunggal:

  Tapak teras berasaskan masa larian satu hentaian setiap teras yang dibangunkan sendiri [hio](https://atomgit.com/anydb/hio), memori tetap bagi teras tunggal di bawah 64 KB, penjadualan bebas kuncian dalam teras.

  Dalam perbandingan 11 mesin fizikal rentas platform dan 103 senario penanda aras, purata peningkatan prestasi ×1.4 berbanding masa larian asinkron Rust arus utama.

- Jumlah besar sambungan menganggur hampir tidak menggunakan memori:

  Di Linux, ujian sebenar menunjukkan 20,000 sambungan TCP menganggur hanya menggunakan 311.2 KiB memori timbunan, bersamaan 15 bait setiap sambungan (lihat [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Sesi yang menganggur dalam tempoh panjang akan secara automatik mengering dan tidur, serta mengembalikan memori fizikal menganggur kepada sistem pengendalian.

- Mikrobasis menganggur dengan sifar proses tetap:

  Organisasi dan pangkalan data diasingkan secara ringan dalam ruang kunci yang seragam; tiada proses berasingan atau kolam memori tetap yang diagregat untuk basis data menganggur, mesin tunggal mampu menampung jumlah besar basis data tidur.

### Pengurangan Kos Storan Secara Beransur

- Kod pembetulan tersusun bertindih dengan mampatan telus:

  Kod pembetulan tersusun dahulu menjimatkan 50% hingga lebih 58% ruang cakera keras berbanding tiga salinan tradisional, kemudian ditambah mampatan telus bertingkat `mzstd` dan LZ4, penggunaan cakera keras sebenar bagi data tersusun dan jenis teks boleh dikurangkan kepada satu perempat hingga satu per lapan daripada tiga salinan tradisional tidak mampat.

- Elak bil storan objek luaran:

  Data disimpan terus pada cakera keras milik sendiri, menjimatkan caj permintaan dan caj trafik keluar bagi storan objek awan luaran.

### Melampaui Had Satu Basis Data, Peluasan Mendataran Licin

- Permulaan sangat ringan, lonjakan jumlah tiada perpindahan basis data:

  Berbeza daripada pendekatan yang hadkan satu basis data kepada 10 GB dan penulisan titik tunggal, tapak teras AnyDB secara semula jadi berasaskan storan pecahan teragregat.

  Mikrobasis data yang dicipta dengan mudah secara automatik meluaskan merentasi pecahan dan nod apabila lonjakan trafik berlaku, tiada keperluan berhenti untuk pecahkan atau pindahkan rentas enjin.

- Penggabungan latar belakang dan pertanyaan dalam talian dipisahkan:

  Penggabungan dan pemulihan data berbeban cakera keras boleh dialihkan kepada mesin berbiaya rendah berasingan untuk dilaksanakan, menjamin keteguhan kelewatan pertanyaan di bawah serempangan tinggi.

### Satu Tapak Merangkumi Seluruh Tegak, Mengurangkan Kos Operasi dan Penyelenggaraan

- Berhenti daripada pemasangan pelbagai perkhidmatan luaran:

  Satu imej membawa secara seragam pangkalan data (termasuk carian vektor dan teks penuh), storan objek S3, serta penyelesaian nama domain, permohonan sijil automatik, e-mel, tugas bertjadwal dan masa larian fungsi tanpa pelayan yang diaktifkan mengikut keperluan.

  Tidak perlu lagi mengkonfigurasikan kekunci berulang kali antara belasan perkhidmatan awan luaran; berpusat kepada satu organisasi sahaja boleh mengautori, menetapkan had dan menarik balik secara seragam dengan satu klik.

- Perlindungan asli dan pengukuran mengikut penggunaan:

  Kawalan tamat tempoh empat tahap, kuota sumber dan pengukuran penggunaan masa nyata merangkumi semua protokol, boleh menahan tugasan yang tidak terkawal dan memudahkan pembillingan terus mengikut penggunaan sebenar.

## Panduan Pembangunan Mesin Tunggal

Imej rasmi dikeluarkan di [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), menyediakan dua senai Linux AMD64 dan ARM64, dibina berdasarkan `distroless` bukan keistimewaan.

Imej terbina dengan pelayan `anydbd`, klien `anydb` dan konfigurasi nod tunggal lalai; sekali dilancarkan, storan objek, PostgreSQL, gerbang S3 dan antara muka pengurusan serta pemantauan terus diaktifkan.

### Dilancarkan dengan Satu Perintah

Ambil imej dan lancarkan instans nod tunggal dengan pemeteraian berkekalan, gantikan kata laluan dengan kata laluan anda:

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

Port setempat yang terdedah secara lalai seperti berikut:

- `127.0.0.1:5432`: Pintu masuk protokol PostgreSQL, nama pengguna dan nama basis data lalai kedua-duanya `anydb`.
- `127.0.0.1:9000`: Pintu masuk storan objek S3, pengesahan tanda tangan SigV4 diaktifkan secara lalai.
- `127.0.0.1:9187`: Pintu masuk pengurusan operasi, menyediakan pengesanan hidup `/livez`, pengesanan kesiapan `/healthz` dan metrik pemantauan `/metrics`.

Jika ingin data dipautkan terus ke direktori hos, digalakkan memasukkan `--user` yang sepadan dengan pengguna semasa untuk elakkan kekurangan kebenaran tulis bagi bekas bukan keistimewaan (UID lalai `65532`):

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

### Semak Keadaan Kesihatan Nod

Sahkan nod sedia dan lihat keluaran metrik:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Anda juga boleh terus menjalankan perintah diagnosis terbina dalam imej untuk mengimbas timunan protokol PostgreSQL:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Sambungkan pangkalan data dan sahkan kekekalan

Imej dilengkapi klien `anydb`; walaupun host tidak memasang `psql`, anda tetap boleh mencipta jadual dan membuat pertanyaan secara langsung:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Jika mesin ini mempunyai `psql` atau penggerak PostgreSQL dalam apa jua bahasa, sambung secara kaedah standard:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Mula semula kontena, sahkan data telah kekal dalam penyimpanan segmen objek lapisan bawah:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Cuba pengurusan berbilang organisasi dan gerbang S3

Gunakan klien terbina dalam untuk mencipta organisasi dan melihat senarai organisasi:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Imbas port gerbang S3 nod yang sama. Akses laluan akar secara anonimi akan mengembalikan `403 AccessDenied` mengikut spesifikasi S3, menandakan laluan pengesahan telah berkesan:

```sh
curl -i http://127.0.0.1:9000/
```

Selepas kunci akses dikeluarkan untuk organisasi, anda boleh mengarahkan titik akhir mana-mana SDK atau alat baris perintah yang serasi S3 ke `http://127.0.0.1:9000` untuk membaca dan menulis objek dalam instans yang sama.

### Gunakan Compose untuk menyusun persekitaran pembangunan setempat

Untuk pembangunan setempat jangka panjang, disarankan menggunakan `compose.yaml` untuk mengurus kata laluan, volume data, dan pemeriksaan kesihatan:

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

Mulakan dan tunggu pemeriksaan kesihatan lulus:

```sh
docker compose up -d --wait
docker compose ps
```

Sekiranya anda perlukan penyusunan sekali klik dengan konsol web tanpa kata laluan (pgAdmin 4, DbGate, dsb.) atau persekitaran rujukan PostgreSQL asli, anda boleh terus menggunakan [repo penempatan kontena](https://github.com/anydb-run/docker) secara berasingan (cermin domestik: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Panduan penempatan kluster

Daripada mesin tunggal ke kluster, tiada keperluan untuk menukar imej atau memasukkan komponen penyelarasan luaran.

Cukup sediakan satu direktori konfigurasi [NestedText](https://nestedtext.org/) untuk setiap host dan gantungkan ke `/etc/anydb`, untuk melancarkan kluster ketersediaan tinggi tiga nod, atau lebih jauh dibahagikan kepada arkitektur pemisahan storan dan pengkomputan.

### Perancangan port dan rangkaian

Selain port luar (`5432`, `9000`, `9187`), komunikasi QUIC antara nod akan menggunakan tiga port UDP berturut-turut bermula dari `peer_listen` (lalai `9200` hingga `9202`).

Sebelum penempatan, sila pastikan pintu api rangkaian dalaman kluster membenarkan kumpulan port UDP ini.

### Senario 1: Kluster Ketersediaan Tinggi Simetri Tiga Nod

Anggap tiga host rangkaian dalaman masing-masing `10.0.0.1` (nod 1), `10.0.0.2` (nod 2), `10.0.0.3` (nod 3), membentuk konsensus saksi tiga salinan bersama kolam objek kod penghapusan `2+1`, yang membolehkan satu nod down tanpa kehilangan data dan tanpa gangguan perkhidmatan.

Ciptakan direktori konfigurasi `./conf` pada nod 1, dan tulis empat fail berikut:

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

Gunakan direktori yang sama pada nod 2 dan nod 3, hanya tukar `node_id` dan `peer_listen` dalam `node.nt` kepada `2` / `10.0.0.2:9200` dan `3` / `10.0.0.3:9200` masing-masing.

Gantungkan direktori konfigurasi dan data setempat pada setiap tiga host, dan mulakan kontena dalam mod rangkaian host:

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

Selepas semua tiga nod dimulakan, sahkan status sedia nod dan ahli konsensus saksi:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Pada ketika ini, menulis data ke port `5432` atau `9000` mana-mana nod akan secara automatik melakukan kekekalan rentas nod melalui routing pecahan dan lapisan objek; di sisi perniagaan, hubungkan penyeimbang beban lapisan empat biasa di hujung hadapan untuk menyediakan pintu masuk bersepadu kepada pihak luar.

### Senario 2: Kluster Dipisahkan Mengikut Peran (Pemisahan Storan-Komputasi)

Apabila lewah perniagaan terus meningkat, storan berkeadaan dan pintu masuk pengkomputan tanpa keadaan boleh dipisahkan untuk penempatan, dengan setiap lapisan dikembangkan atau ditekan secara bebas.

- Gerbang protokol tanpa keadaan yang berasingan (contohnya nod 4 `10.0.0.4`):

  Matikan storan setempat dan konsensus dalam `node.nt`, simpan hanya senarai routing yang mengarah ke kluster backend, dan letakkan hanya `pg.nt` atau `s3.nt` dalam direktori konfigurasi.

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

- Nod pemadatan asinkron berasingan:

  Konfigurasikan `compact.nt` pada mesin berkos rendah, jalankan `anydbd --roles compact` atau proses daemon berasingan `anydb-compactd`.

  Alihkan penggabungan LSM dan kitaran sisa keluar dari nod pertanyaan dalam talian.

- Penguatan TLS dua hala antara pusat data:

  Apabila nod berkomunikasi rentas rangkaian awam, `peer_ca_cert`, `peer_cert` dan `peer_key` yang lengkap mesti dikonfigurasi dalam segmen `tls` pada `node.nt`, untuk mengaktifkan pengesahan dua hala dan penyulitan QUIC antara nod.

- Penulisan terus NVMe telanjang Linux:

  Nod storan pengeluaran boleh menyatakan laluan peranti blok telanjang dalam `nvme_li` pada `obj.nt`.

  Untuk penginisialisasian pertama cakera telanjang kosong, identiti peranti mesti disahkan secara eksplisit melalui `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>` untuk mengelakkan penulisan silap ke cakera sistem.

### Rujukan pantas item konfigurasi

Penerangan medan biasa `node.nt`:

- `node_id`: Nombor nod yang unik dalam kluster.
- `worker_core_cnt`: Bilangan teras kerja; sistem akan mengikat gelung peristiwa bebas untuk setiap teras kerja, dan mengekalkan teras infrastruktur tambahan untuk memproses pemulihan latar belakang dan aliran perubahan.
- `pin_cpu_li`: Senarai pengikatan teras CPU pilihan (contohnya `1,2,3,4`), untuk pemisahan antara teras dalam persekitaran pengeluaran.
- `keyspace_prefix`: Prefiks logik ruang kunci yang dikongsi oleh setiap enjin.
- `data_dir`: Laluan piringan untuk segmen objek setempat dan metadata katalog.
- `admin_listen`: Alamat pendengaran untuk pemeriksaan kesihatan, metrik pemantauan, dan antara muka pengurusan.
- `peer_listen`: Alamat pendengaran saluran dalaman QUIC antara nod.
- `consensus`: Pengenalan kluster `cluster_id`, ahli konsensus `consensus_peer_li`, alamat benih `seed_li`, senarai saksi `witness_li` dan bilangan pecahan awal `shard_count`.
- `tls`: Konfigurasi keselamatan pemindahan antara klien dan nod, merangkumi `mode` (`disabled`, `allow`, `require`), `cert`, `key` serta pengesahan dua hala antara nod melalui `peer_ca_cert`, `peer_cert`, `peer_key`.
- Fail peran pilihan: Dalam direktori yang sama, `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` dan `mail.nt` boleh ditambah atau diturun mengikut keperluan.

## Binaan daripada kod sumber

Sekiranya anda perlu memotong saiz binari mengikut peran atau terlibat dalam pengembangan teras, jalankan inisialisasi dan kompilasi di direktori akar repo utama:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Contoh binaan bebas mengikut gabungan peran:

```sh
# Bina hanya tapak storan (objek, kunci-nilai, konsensus dan pemadatan)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Bina hanya gerbang PostgreSQL dan S3
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Pengesahan ruang kerja repositori tunggal, larian ujian mengikut modul dan penjelasan pembinaan luar talian, lihat [Pembinaan dan Ujian Repositori Tunggal](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Repositori Berkaitan dan Pemandangan Lanjut

- [Imej rasmi Docker Hub](https://hub.docker.com/r/anydb/anydb): Imej prapembinaan dwi-arsitektur untuk Linux AMD64 dan ARM64.
- [Orkestrasi kontena dan persekitaran pembangunan satu-klik](https://github.com/anydb-run/docker): Orkestrasi pembangunan satu-mesin dan dwi-pangkalan data, persekitaran rujukan PostgreSQL asli, dan konsol web.
- [Sistem ujian keserasian](https://atomgit.com/anydb/compat): Pengesahan keserasian hujung-ke-hujung untuk pemacu sebenar dan aplikasi kod sumber terbuka.
- [Ruang kerja penilaian prestasi](https://atomgit.com/anydb/bench): Ujian asas beban bercampur untuk YCSB, TPC-H, dan stor objek.
