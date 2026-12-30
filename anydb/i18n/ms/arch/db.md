# Lapisan Pangkalan Data Hubungan

Di atas lapisan storan objek, bina pangkalan data hubungan teragih yang serasi secara asli dengan PostgreSQL, mengimbangi kecairan operasi pada satu mesin dengan keupayaan penskalaan mendatar.

## Keserasian dengan PostgreSQL

- Keserasian protokol dan ekosistem secara asli:

  Serasi secara langsung dengan protokol baris PostgreSQL; sambungan lancar boleh dibuat melalui `psql` dan pemacu sedia ada bagi pelbagai bahasa tanpa perlu mengubah suai kod perniagaan.

  Menyokong transaksi penuh, pengoptimuman pertanyaan, pengubahsuaian jadual dalam talian dan replikasi logik; selain beroperasi sebagai pangkalan data utama bebas, ia juga boleh melanggan aliran replikasi logik PostgreSQL sedia ada untuk sandaran, pembahagian beban bacaan sahaja atau penghijrahan lancar.

- Plugin terbina dalam yang sedia guna:

  Kami telah menulis semula plugin PostgreSQL berikut yang biasa digunakan dalam Rust, dan membina terus

  - [pgvector](https://github.com/pgvector/pgvector): Storan vektor dan carian keserupaan, digunakan untuk memori ejen dan carian semantik.
  - [pg_cron](https://github.com/citusdata/pg_cron): Serasi dengan tugas berjadual terbina dalam pangkalan data dalam mod `cron`, melaksanakan SQL secara berkala menggunakan sintaks Cron standard.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Padanan kabur teks dan carian persamaan berdasarkan trigram.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Fungsi penyulitan dan penyahsulitan biasa seperti cincangan, penyulitan dan digest kata laluan.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Menjana pengecam unik global UUID dalam pelbagai format standard.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Jenis rentetan tidak sensitif huruf besar-kecil, biasa digunakan untuk e-mel dan nama pengguna.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Membuang tanda aksen daripada aksara pelbagai bahasa untuk memudahkan carian bersatu.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Mengira jarak suntingan rentetan dan persamaan fonetik.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Menyimpan koleksi pasangan nilai kunci ringan dalam satu lajur.

  Selain itu, enjin ini menyokong carian teks penuh bahasa Cina dan pelbagai bahasa secara asli, serta menyediakan lapisan keserasian sambungan C asli yang boleh memuatkan pemalam PostgreSQL luaran mengikut keperluan.

## Enjin nilai kunci yang dibina di atas storan objek

- Enjin teragih berorientasikan storan objek (merujuk [SlateDB](https://github.com/slatedb/slatedb)):

  Pangkalan data tradisional menulis jadual dan indeks terus sebagai sekumpulan fail tempatan, terhad oleh kapasiti satu mesin dan bilangan pemegang fail.

  AnyDB merujuk pendekatan [SlateDB](https://github.com/slatedb/slatedb), membina enjin LSM teragih terus di atas lapisan storan objek: tulisan mula-mula masuk ke log pratulis, selepas data dilimbah ke cakera terbentuk fail data tersusun tidak berubah dan manifes versi, semuanya dimendapkan ke lapisan storan objek.

  Berbanding pangkalan data teragih tiga replika tradisional (data disimpan dalam tiga replika, tiga salinan masing-masing bergabung semula secara berulang), mendarat terus di lapisan storan objek secara semula jadi mewarisi kelebihan kod pemadaman dan pemampatan telus, penggunaan cakera keras dijimatkan lebih separuh, serta menghapuskan tulisan tambahan dan pembaziran kuasa pengiraan akibat penggabungan semula berulang berbilang replika.

  Penggabungan fail data latar belakang dan pengumpulan sampah hanya perlu dijalankan sekali, malah boleh dipecahkan kepada proses berasingan `anydb-compactd` yang digunakan pada mesin murah untuk disiapkan secara tak segerak, tanpa merampas CPU dan lebar jalur cakera carian dalam talian.

- Storan objek dan enjin pangkalan data digabungkan, menjimatkan overhed panggilan jauh:

  Penyelesaian biasa di pasaran "pangkalan data tambah storan objek awan", setiap kali log dilimbah ke cakera atau data sejuk diambil semula perlu melalui HTTPS untuk memanggil perkhidmatan S3 luaran, melalui resolusi domain, jabat tangan penyulitan, pengesahan tandatangan dan penghantaran gerbang, satu permintaan biasanya memerlukan 10 hingga 50 milisaat, ekor panjang sering mencapai 50 hingga 150 milisaat ke atas, tulisan berfrekuensi tinggi juga menghasilkan bil panggilan API yang besar.

  AnyDB menyatukan storan objek dan enjin pangkalan data dalam satu sistem, memintas sepenuhnya pautan gerbang S3 luaran:

  Pada nod tunggal atau nod campuran storan-pengkomputeran, enjin pangkalan data memanggil lapisan storan objek secara terus dalam proses yang sama, sifar overhed pensirilan rangkaian, terus melalui baca-tulis NVMe tempatan, satu perjalanan pergi balik pada tahap 0.1 hingga 0.5 milisaat.

  Dalam kluster berbilang nod, walaupun baca-tulis merentas mesin, antara nod juga menggunakan komunikasi sambungan panjang binari QUIC ringan secara terus (rangkaian dalaman lalai penghantaran terus tanpa penyulitan dengan pengesahan CRC32C, merentas rangkaian awam mengaktifkan pengesahan penyulitan TLS dua hala mengikut keperluan), perjalanan pergi balik dalam LAN biasanya sekitar 0.5 hingga 2 milisaat.

  Anggaran menyeluruh, berbanding seni bina storan objek awan luaran, AnyDB pada dua laluan teras iaitu penyegerakan log transaksi ke cakera dan pengambilan semula data sejuk carian, kependaman biasanya dapat dikurangkan 10 hingga 50 kali (daripada puluhan milisaat kepada sub-milisaat atau 1 hingga 2 milisaat), pada masa yang sama menjimatkan sepenuhnya kos permintaan setiap kali storan objek luaran.

  Dalam ujian penanda aras YCSB 8 teras, kependaman median carian titik SQL hujung ke hujung kira-kira 0.13 milisaat, kependaman median beban campuran baca-tulis kira-kira 0.86 milisaat, tindak balas keseluruhan menghampiri tahap pangkalan data tempatan.

## Cache hibrid dua peringkat dan bacaan sejuk mengikut keperluan

- Cache hibrid dua peringkat memori tambah cakera tempatan (merujuk [foyer](https://github.com/foyer-rs/foyer)):

  Untuk mendapatkan kos rendah dan kapasiti tanpa had storan objek, serta kependaman rendah seperti pangkalan data tempatan, enjin merujuk [foyer](https://github.com/foyer-rs/foyer) melaksanakan cache hibrid dua peringkat tanpa kunci setiap teras.

  Peringkat pertama menggunakan cache `S3-FIFO` dalam memori, peringkat kedua menggunakan cache cakera zon NVMe tempatan, dan melalui penapis kekerapan hanya membenarkan blok data panas yang diakses berulang kali masuk ke cakera, mengelakkan imbasan jadual besar sekali-sekala mengosongkan cache panas.

  Permintaan pengambilan semula serentak bagi blok data yang sama juga digabungkan dan dinyahpendua secara automatik, mencegah kegagalan titik panas menyebabkan penembusan cache.

- Bacaan sejuk mengikut keperluan berbutir halus:

  Apabila carian sejuk tidak mengenai cache, tidak perlu memuat turun keseluruhan fail data.

  Carian titik ditarik mengikut julat tepat blok data lalai 16 KB (boleh dilaraskan 4 KB hingga 64 KB), apabila kali pertama membaca hujung fail sejuk, indeks dan penapis ditarik balik sekali gus dalam 64 KB.

  Imbasan julat pula menggabungkan blok bersebelahan secara automatik menjadi bacaan berterusan maksimum 1 MB, mengimbangi kependaman permulaan sejuk dan daya pemprosesan berjujukan.

## Pengiraan Tanpa Keadaan dan Jaminan Ketekalan

- Lapisan pengiraan tanpa keadaan, boleh diskala naik atau turun pada bila-bila masa, dan tiada beban semasa kegagalan:

  Gerbang SQL yang bertanggungjawab untuk sambungan dan pelaksanaan pertanyaan adalah sepenuhnya tanpa keadaan; tiada data berterusan disimpan secara setempat, dan nod boleh ditambah atau dikurangkan pada bila-bila masa mengikut trafik.

  Nod pengiraan kunci-nilai yang mengendalikan bacaan dan tulisan sharding juga tidak bergantung pada cakera setempat untuk menyimpan data berautoriti: penimbal tulisan memori dan cache dua peringkat hanyalah lapisan pecutan yang boleh dibuang pada bila-bila masa; nod hanya mengendalikan sharding melalui hak eksklusif dengan pajakan.

  Jika mana-mana nod pengiraan terputus bekalan kuasa secara tidak dijangka, dihentikan secara paksa, atau diluar talian, tiada penyelamatan manual atau penyalinan cakera setempat diperlukan.

  Selepas pajakan nod lama tamat (lalai 15 saat, boleh dikonfigurasikan mengikut keperluan) atau nod tersebut berhenti secara proaktif dan menyerahkan tugas, nod lain dalam kluster akan mengambil alih sharding secara automatik: pertama, nombor era ditingkatkan secara atomik pada lapisan storan objek untuk mewujudkan penghadang, menolak terus tulisan tertunda yang mungkin masih ada pada nod lama bagi mengelakkan split-brain; kemudian, senarai terkini dibaca dari storan objek dan log yang belum ditulis ke cakera dimainkan semula, membolehkan perkhidmatan dipulihkan dengan cepat.

- Jaminan ketekalan (tiada kehilangan bagi transaksi yang telah disahkan):

  Semua pengesahan transaksi dalam pangkalan data hubungan—sama ada dalam satu sharding atau merentasi sharding—mesti melalui laluan pengesahan kumpulan segerak: log pra-tulisan bagi beberapa transaksi serentak digabungkan secara berkelompok, dan hanya selepas ia ditulis secara berterusan ke lapisan storan objek dan pengesahan diterima, barulah klien dimaklumkan bahawa transaksi telah berjaya disahkan.

  Dalam kluster berbilang nod, log akan ditulis redundan ke beberapa mesin pada lapisan bawah; selagi klien menerima pengesahan `COMMIT` berjaya, data yang telah disahkan tidak akan hilang sama sekali (sifar kehilangan data), walaupun nod pengiraan terputus bekalan kuasa pada milisaat berikutnya; transaksi yang belum disahkan pula akan digulung balik secara automatik selepas pemulihan kegagalan.

  Enjin kunci-nilai lapisan bawah juga menyediakan mod tulisan berkelompok asinkron sebagai pilihan, untuk digunakan mengikut keperluan dalam senario seumpama cache yang boleh bertoleransi kehilangan data dalam jendela masa yang sangat singkat dan mengutamakan daya pemprosesan maksimum, manakala transaksi SQL standard secara lalai menjamin tulisan segerak secara ketat.

## Pelaksanaan Transaksi Teragih

- Penetapan masa tanpa pusat dan petikan berbilang versi:

  AnyDB tidak bergantung pada pelayan penetapan masa pusat yang berasingan, sekali gus mengelakkan kesesakan titik tunggal pusat dan perjalanan ulang-alik tambahan untuk mendapatkan cap masa merentasi nod.

  Setiap nod menggunakan jam logik hibrid (HLC) untuk menjana cap masa versi global yang meningkat secara monoton; semua data disimpan dalam berbilang versi berdasarkan kunci dan cap masa, dan permintaan bacaan terus membaca versi petikan yang sepadan tanpa bacaan dan tulisan saling menghalang.

- Penimbal tulisan setempat dan titik simpanan ringan:

  Perubahan semasa pelaksanaan transaksi disimpan terlebih dahulu dalam penimbal lapisan setempat dan tidak mencemari storan bawah sebelum pengesahan.

  `SAVEPOINT` bersarang dan penggulungan separa hanya membatalkan kunci yang diubah oleh subtransaksi itu sendiri; kosnya berkadar dengan jumlah perubahan subtransaksi, menjadikannya sesuai untuk logik perniagaan yang kompleks dan pengendalian pengecualian.

- Laluan pantas tanpa penyelarasan untuk satu sharding:

  Kebanyakan transaksi dalam satu pangkalan data atau satu sharding tidak perlu memulakan pengesahan dua fasa yang rumit.

  Semasa pengesahan, jika semua perubahan terletak dalam sharding yang sama, enjin akan menyemak konflik tulisan dan prasyarat secara berjujukan di dalam sharding tersebut; melalui satu tulisan log pengesahan kumpulan segerak, perubahan berkuat kuasa secara atomik, tanpa rekod status transaksi tambahan atau kos penyelarasan merentasi nod.

- Pengesahan dua fasa mengikut keperluan untuk merentasi sharding:

  Apabila satu transaksi mengubah beberapa sharding secara serentak, ia dinaik taraf secara automatik kepada pengesahan dua fasa yang menggunakan kunci utama sebagai titik pengesahan atomik tunggal:

  Fasa pertama (penyediaan): kunci niat berterusan (merekod kedudukan kunci utama dan masa luput) serta rekod tertunda ditulis secara serentak ke semua sharding yang terlibat dan ditulis ke storan; jika mana-mana sharding mengesan konflik, ia akan segera menghentikan proses dan membersihkan kunci niat.

  Fasa kedua (pengesahan atomik kunci utama): status telah disahkan dan cap masa pengesahan ditulis ke sharding yang mengandungi kunci utama dan ditulis ke storan. Sebaik sahaja langkah ini berjaya, keseluruhan transaksi teragih dianggap berkuat kuasa secara atomik; walaupun nod penyelarasan gagal pada ketika ini, permintaan yang kemudiannya menemui kunci niat tertinggal akan secara automatik menyemak status kunci utama, meneruskan pengesahan atau membersihkan kunci yang telah luput.

  Fasa ketiga (penguatkuasaan dari sharding): kunci niat di sharding lain yang terlibat ditukar kepada versi data rasmi dan rekod kunci dibersihkan secara serentak.

- Tahap pengasingan lengkap dan kunci baris pesimistik:

  Mendukung secara asli standard PostgreSQL iaitu `READ COMMITTED` (lalai, setiap pernyataan membaca petikan terkini yang telah disahkan), `REPEATABLE READ` (pengasingan petikan peringkat transaksi), serta `SERIALIZABLE` teragih (menyemak set bacaan dan era predikat semasa pengesahan untuk mengelakkan kemelencengan tulisan).

  Juga mendukung kunci baris pesimistik `SELECT ... FOR UPDATE` dan `FOR SHARE`; kemas kini baris popular yang mengalami persaingan tinggi akan beratur untuk mendapatkan kunci, mengelakkan kitaran cubaan semula optimistik yang sia-sia.

## Pangkalan Data dan Jadual Tanpa Had

Dalam PostgreSQL asli, setiap kali pangkalan data atau jadual dicipta, direktori baharu dan beberapa fail fizikal perlu dibuat dalam sistem fail serta direktori sistem disalin, yang menggunakan beberapa MB ruang cakera serta memori kekal dan pemegang fail yang ketara; penciptaan puluhan ribu daripadanya akan melumpuhkan nod.

Dalam AnyDB, setiap organisasi, pangkalan data dan jadual hanyalah awalan bernombor ringan dalam ruang kunci terurut yang seragam; semua data baris, indeks dan direktori sistem disimpan menggunakan pengekodan kunci-nilai yang seragam.

Mencipta pangkalan data dan jadual tidak mencipta fail fizikal, tidak memperuntukkan proses berasingan atau kumpulan memori tetap: mencipta organisasi atau pangkalan data kosong hanya menambah kira-kira 1 KB metadata pada cakera; mencipta jadual kosong hanya menambah beberapa ratus bait metadata struktur jadual.

Metadata dan blok data semasa operasi dimuatkan mengikut keperluan dan dibuang secara automatik apabila tidak digunakan. Walaupun terdapat berjuta-juta pangkalan data dan jadual yang telah lama tidak aktif selepas dicipta oleh ejen pintar dalam kluster, penggunaan memori hampir sifar apabila tiada permintaan; apabila permintaan tiba, ia bertindak balas serta-merta, dan apabila beban perniagaan melonjak, mekanisme sharding lapisan bawah yang sama akan melakukan penskalaan mendatar secara automatik.

## Bagaimana PostgreSQL dan Valkey Berkongsi Keupayaan Lapisan Bawah

PostgreSQL dan Valkey menggunakan protokol klien yang berbeza, tetapi berkongsi direktori penyewa, storan transaksi dan mekanisme ringkasan penggunaan. Data kedua-duanya diasingkan mengikut awalan kunci, jadi aplikasi tidak perlu melancarkan instans Valkey berasingan untuk setiap penyewa.

Pentadbir mengaktifkan sumber dalam PostgreSQL dengan memanggil `anydb.valkey_enable()`, dan menyemak kebenaran serta konfigurasi penyalinan melalui jadual sistem baca-sahaja. Aplikasi membaca dan menulis kunci-nilai melalui port Valkey, dan arahan dalam skrip menggunakan transaksi yang sama.

Protokol MariaDB dan Oracle masih dalam perancangan.

## Langkah Seterusnya

- [Masa jalan fungsi dan perkhidmatan lanjutan](./runtime.md): Ketahui tentang fungsi tanpa pelayan dalam proses yang sama, tugas berjadual dan infrastruktur bahagian belakang laman web.
- [Pengaktifan dan kebenaran PostgreSQL](../pg/provision.md): Cipta organisasi, pangkalan data, peranan dan aktifkan lanjutan terbina dalam.
- [Sambungan dan penggunaan harian](../pg/usage.md): Gunakan `psql`, pemacu bahasa, carian vektor, tugas berjadual dan pertanyaan bil.
- [Pengaktifan dan kebenaran Valkey](../valkey/provision.md)
- [Kluster dalam talian](../deploy/cluster.md): Lancarkan kluster ketersediaan tinggi tiga nod atau kluster pengasingan pengiraan-storan.
