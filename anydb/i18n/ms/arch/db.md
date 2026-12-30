# Lapisan Pangkalan Data Hubungan

Di atas lapisan storan objek, bina pangkalan data hubungan teragih yang serasi secara asli dengan PostgreSQL, menggabungkan rekabentuk ringan mesin tunggal dengan keupayaan penskalaan mendatar.

## Serasi dengan PostgreSQL

- Keserasian protokol dan ekosistem secara asli:

  Serasi terus dengan protokol talian PostgreSQL; boleh disambungkan secara lancar melalui `psql` dan driver sedia ada dalam pelbagai bahasa, tanpa perlu menulis semula kod perniagaan.

  Menyokong transaksi penuh, pengoptimuman pertanyaan, pembaharuan skema dalam talian dan replikasi logik; selain beroperasi sebagai pangkalan utama bebas, ia juga boleh melanggan aliran replikasi logik PostgreSQL sedia ada untuk sandaran, pengalihan beban hanya-baca, atau pemigresan lancar.

- Plugin terbina yang boleh terus digunakan:

  Kami menulis semula plugin PostgreSQL biasa berikut dalam Rust dan membina terus ke dalam enjin, tanpa perlu memasang perpustakaan dinamik luar; jalankan `CREATE EXTENSION` untuk mengaktifkannya:

  - [pgvector](https://github.com/pgvector/pgvector): Storan vektor dan carian keserupaan, digunakan untuk memori ejen dan carian semantik.
  - [pg_cron](https://github.com/citusdata/pg_cron): Kerja berjadual terbina dalam pangkalan data, menjalankan SQL secara berkala menggunakan sintaks Cron piawai.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Padanan teks kabur dan carian keserupaan berdasarkan trigram.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Fungsi kriptografi biasa termasuk hash, penyulitan, dan ringkasan kriptografi.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Menghasilkan UUID pengenalan global unik dalam pelbagai format piawai.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Jenis rentetan yang mengabaikan huruf besar/kecil, biasa digunakan untuk e-mel dan nama pengguna.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Menghilangkan tanda suar pada aksara pelbagai bahasa, memudahkan carian seragam.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Mengira jarak sunting rentetan dan tahap keserupaan sebutan.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Menyimpan set pasangan kekunci-nilai ringan dalam satu lajur.

  Tambahan lagi, enjin menyokong carian penuh dalam bahasa Cina dan pelbagai bahasa secara asli, serta menyediakan lapisan keserasian peluasan C asli yang membolehkan pemuatan plugin PostgreSQL luaran mengikut keperluan.

## Enjin Kunci-Nilai yang Dibina di Atas Storan Objek

- Enjin teragih yang berorientasi ke storan objek (rujukan [SlateDB](https://github.com/slatedb/slatedb)):

  Pangkalan data tradisional secara langsung menulis jadual dan indeks sebagai sekumpulan fail tempatan, terhad kepada kapasiti mesin tunggal dan bilangan pemegang fail.

  AnyDB merujuk pendekatan [SlateDB](https://github.com/slatedb/slatedb), membina enjin LSM teragih terus di atas lapisan storan objek: penulisan terlebih dahulu direkodkan dalam log pra-tulisan, selepas data di-flush ke cakera ia membentuk fail data bersekuens tidak boleh diubahsuai dan senarai versi, kesemuanya disimpan di lapisan storan objek.

  Berbanding pangkalan data teragih tiga salinan tradisional (data disimpan dalam tiga salinan, masing-masing menggabungkan secara berasingan), penempatan langsung di lapisan storan objek secara semula jadi mewarisi kelebihan kod pembaikan ralat dan mampatan telus, menjimatkan lebih daripada separuh ruang cakera, serta menghapuskan pembaziran penulisan dan kuasa pengiraan akibat penggabungan berlipat antara salinan.

  Penggabungan fail data latar dan pengumpulan sampah cukup dijalankan sekali, dan boleh dipecahkan kepada proses bebas `anydb-compactd` yang dilesakan pada mesin murah untuk diselesaikan secara tak sinkron, tanpa merebut CPU dan jalur lebar cakera untuk pertanyaan dalam talian.

- Pengintegrasian storan objek dan enjin pangkalan data, menjimatkan kos panggilan jauh:

  Pelan umum di pasaran "pangkalan data plus storan objek awan" memerlukan setiap log direkodkan ke cakera atau data sejuk ditarik semula melalui HTTPS kepada perkhidmatan S3 luaran, melalui resolusi nama domain, pertukaran genggam kriptografi, pengesahan tandatangan, dan penerusan gerbang; setiap permintaan biasanya mengambil 10 hingga 50 milisaat, dengan ekor panjang selalunya mencecah 50 hingga 150 milisaat atau lebih, dan penulisan frekuensi tinggi turut menghasilkan bilan panggilan API yang ketara.

  AnyDB menyatukan storan objek dan enjin pangkalan data ke dalam satu sistem, sepenuhnya mengelak litar gerbang S3 luaran:

  Pada mesin tunggal atau nod pencampuran storan dan pengiraan, enjin pangkalan data memanggil lapisan storan objek secara langsung dalam proses yang sama, sifar kos siri jala-jala, terus membaca dan menulis melalui NVMe tempatan, dengan satu pusingan pergi-balik pada tahap 0.1 hingga 0.5 milisaat.

  Dalam kluster berbilang nod, walaupun membaca dan menulis merentasi mesin, nod berkomunikasi melalui sambungan panjang binari ringan QUIC secara langsung (dalam rangkaian dalaman, penghantaran terus tanpa penyulitan secara lalai dengan pengesahan CRC32C; merentasi rangkaian awan, pengesahan kriptografi TLS dua hala boleh diaktifkan mengikut keperluan); pusingan pergi-balik dalam rangkaian tempatan biasanya sekitar 0.5 hingga 2 milisaat.

  Anggaran keseluruhan, berbanding seni bina storan objek awan luaran, pada dua laluan teras iaitu penyegerakan log transaksi ke cakera dan penarikan semula data sejuk, latensi AnyDB biasanya boleh dikurangkan 10 hingga 50 kali (dari beberapa puluh milisaat kepada sub-milisaat atau 1 hingga 2 milisaat), serta sepenuhnya menjimatkan kos permintaan mengikut guna storan objek luaran.

  Dalam ujian sebenar penanda aras YCSB 8 teras, latensi median pertanyaan titik SQL dari hujung ke hujung adalah sekitar 0.13 milisaat, latensi median beban baca-tulis campuran sekitar 0.86 milisaat, dan respons keseluruhan mendekati tahap pangkalan data tempatan.

## Cache Campuran Dua Peringkat dan Baca Sejuk Mengikut Keperluan

- Cache campuran dua peringkat memori dan cakera tempatan (rujukan [foyer](https://github.com/foyer-rs/foyer)):

  Bagi memiliki kos rendah dan kapasiti tidak terhad storan objek serta latensi rendah seperti pangkalan data tempatan, enjin merujuk [foyer](https://github.com/foyer-rs/foyer) dan melaksanakan cache campuran dua peringkat tanpa kuncian per teras.

  Peringkat pertama menggunakan cache `S3-FIFO` dalam memori, peringkat kedua menggunakan cache cakera kawasan NVMe tempatan, dan melalui penapis frekuensi hanya membolehkan blok data suam yang berulang kali diakses ditulis ke cakera, mengelakkan pemindaan jadual besar sesekali membasmi cache panas.

  Permintaan penarikan semula serentak bagi blok data yang sama turut digabungkan dan ditiadakan duplikatnya secara automatik, mencegah penembusan cache apabila kekunci panas gagal.

- Baca sejuk berbutir halus mengikut keperluan:

  Apabila pertanyaan sejuk tidak menemui cache, tidak perlu memuat turun keseluruhan fail data.

  Persoalan titik menarik julat tepat mengikut blok data 16 KB secara lalai (boleh disesuaikan 4 KB hingga 64 KB), dan pada bacaan pertama hujung fail sejuk, indeks dan penapis ditarik semula secara serentak dalam 64 KB.

  Pindaan julat menggabungkan blok bersebelahan secara automatik menjadi bacaan bersambung sehingga 1 MB, menyeimbangkan latensi permulaan sejuk dengan throughput bersekuens.

## Pengiraan Tanpa Keadaan dan Jaminan Keabadian

- Lapisan komputasi bebas keadaan, boleh diperluas atau dikurangkan pada bila-bila masa, dan gangguan tidak membebankan:

  Gerbang SQL yang bertanggungjawab untuk penyambungan dan pelaksanaan pertanyaan sepenuhnya bebas keadaan, tiada data kekal disimpan setempat, dan nod boleh ditambah atau dikurangkan mengikut trafik pada bila-bila masa.

  Nod komputasi berpasangan kunci yang membawa bacaan dan tulisan pecahan juga tidak bergantung pada cakera setempat untuk menyimpan data berwibawa: penapis tulis memori dan dua peringkat storan sementara hanyalah lapisan pecajuan yang boleh dibuang pada bila-bila masa, dan nod hanya melayani pecahan melalui hak eksklusif bersewa.

  Apabila mana-mana nod komputasi kehilangan kuasa secara tidak sengaja, dimatikan, atau diturunkan terus, tiada penyelamatan manual atau salinan cakera setempat diperlukan.

  Apabila sewa nod lama tamat tempoh (lalai 15 saat, boleh dikonfigurasi mengikut keperluan) atau setelah penghentian aktif untuk pengalihan, nod lain dalam kelompok akan mengambil alih pecahan secara automatik: pertama, tingkatkan nombor era secara atomik di lapisan storan objek untuk membina pagar, terus tolak tulisan tertangguh yang mungkin masih berbaki daripada nod lama bagi mencegah pecah otak; kemudian, baca senarai terkini dari storan objek dan main semula log yang belum disimpan ke cakera, maka perkhidmatan boleh dipulihkan dengan pantas.

- Jaminan kekekalan (sifar kehilangan bagi transaksi yang telah dkmit):

  Semua pengkmitan transaksi dalam pangkalan data relasi—sama ada pecahan tunggal atau rentas pecahan—dipaksa melalui laluan pengkmitan kelompok bersepadu: log prapenulisan bagi beberapa transaksi serentak digabungkan menjadi kelompok, dan harus menunggu penulisan kekal ke lapisan storan objek serta menerima pengesahan sebelum mengembalikan maklumbalas pengkmitan berjaya kepada klien.

  Dalam kelompok berbilang nod, log akan melalui penulisan ke cakera dengan redundansi berbilang mesin di lapisan bawah; selagi klien menerima `COMMIT` berjaya, walaupun nod komputasi kehilangan kuasa pada milisaat seterusnya, data yang telah dkmit tidak akan hilang sama sekali (sifar kehilangan data), dan transaksi yang belum dkmit akan dipulangkan secara automatik selepas pemulihan gangguan.

  Enjin berpasangan kunci di lapisan bawah juga mengekalkan mod penulisan kelompok tidak bersepadu yang boleh dipilih, untuk senario jenis kepekatan yang boleh toleransi kehilangan data dalam tetingkap yang sangat singkat dan mengejar keluaran maksimum, manakala transaksi SQL piawai secara lalai menjamin penulisan bersepadu secara ketat.

## Pelaksanaan Transaksi Terdistribusi

- Tiada pusat perkhidmatan waktu dan snapshot berbilang versi:

  AnyDB tidak bergantung pada pelayan pusat perkhidmatan waktu yang berasingan, mengelakkan botol leher titik tunggal pusat dan pusingan tambahan untuk mendapatkan tanda waktu merentasi nod.

  Setiap nod menggunakan jam logik kacukan (HLC) untuk menjana tanda waktu versi global yang meningkat secara monotonik, semua data disimpan dalam berbilang versi berdasarkan kunci ditambah tanda waktu, permintaan bacaan membaca terus versi snapshot yang sepadan, dan bacaan serta tulisan tidak menghalang antara satu sama lain.

- Penapis tulis setempat dan titik simpan ringkas:

  Pindaan semasa pelaksanaan transaksi terlebih dahulu disimpan dalam lapisan lipatan setempat, tidak mencemarkan storan di lapisan bawah sebelum pengkmitan.

  `SAVEPOINT` tersarang dan pengembalian tempatan hanya membatalkan kunci yang dpinda oleh transaksi anak itu sendiri, kos berkadar terus dengan jumlah pindaan transaksi anak, sesuai untuk logik perniagaan kompleks dan rawatan pengecualian.

- Laluan pantas sifar penyelarasan bagi pecahan tunggal:

  Sebahagian besar transaksi pangkalan tunggal atau pecahan tunggal tidak memerlukan pelancaran pengkmitan dua fasa yang kompleks.

  Semasa pengkmitan, jika semua pindaan berada dalam pecahan yang sama, enjin terus memaklum secara beruntun konflik tulisan dan prasyarat di dalam pecahan, dan melalui satu penulisan log pengkmitan kelompok bersepadu sahaja ia berkesan secara atomik, tiada rekod keadaan transaksi tambahan, dan tiada kos penyelarasan merentasi nod.

- Pengkmitan dua fasa rentas pecahan mengikut keperluan:

  Apabila satu transaksi pada masa yang sama mendera beberapa pecahan, ia dinaikkan secara automatik kepada pengkmitan dua fasa dengan kunci utama sebagai titik pengkmitan atomik tunggal:

  Fasa pertama (persediaan): tulis kekunci niat kekal (merekodkan kedudukan kunci utama dan masa tamat tempoh) dan rekod tertangguh secara serentak ke semua pecahan yang terlibat dan simpan ke cakera secara bersepadu; jika mana-mana pecahan mengesan konflik, hentikan serta-merta dan bersihkan kekunci niat.

  Fasa kedua (pengkmitan atomik kunci utama): tulis keadaan telah dkmit dan tanda waktu pengkmitan ke pecahan yang mengandungi kunci utama dan simpan ke cakera secara bersepadu. Sebaik sahaja langkah ini berjaya, keseluruhan transaksi terdistribusi dianggap berkesan secara atomik; walaupun nod penyelarasan runtuh pada saat itu, permintaan seterusnya yang membaca kekunci niat yang masih berbaki akan secara automatik menginterogasi status kunci utama, meneruskan pengkmitan atau membersihkan kekunci yang telah tamat tempoh.

  Fasa ketiga (pengaktifan dari pecahan): tukar kekunci niat pada pecahan lain yang terlibat kepada versi data rasmi secara serentak dan bersihkan rekod kekunci.

- Tahap pengasingan penuh dan kekunci baris pesimis:

  Menyokong secara asli piawaian PostgreSQL `READ COMMITTED` (lalai, setiap pernyataan membaca snapshot terkini yang telah dkmit), `REPEATABLE READ` (pengasingan snapshot pada peringkat transaksi) serta `SERIALIZABLE` terdistribusi (memerikseti set bacaan dan era predikat semasa pengkmitan, mencegah kecondongan tulisan).

  Menyokong juga kekunci baris pesimis `SELECT ... FOR UPDATE` dan `FOR SHARE`, kemas kini baris titik panas bersaingan tinggi terus di barisan untuk dikunci, mengelakkan percubaan semula optimis yang tidak berkesan.

## Pangkalan Data Tanpa Hujung dan Jadual Tanpa Hujung

PostgreSQL asli setiap kali membuat pangkalan atau jadual baharu, perlu mencipta direktori baharu, beberapa fail fizikal dan menyalin direktori sistem dalam sistem fail, menggunakan berbilang MB cakera dan memori serta pemegang fail yang ketara, dan jika dibina sehingga puluhan ribu, nod akan runtuh.

Dalam AnyDB, setiap organisasi, pangkalan data dan jadual hanyalah awalan nombor ringan dalam ruang kunci teratur seragam, semua data baris, indeks dan direktori sistem disimpan dengan pengkodan berpasangan kunci seragam.

Pembuatan pangkalan data dan jadual tidak membentuk fail fizikal, tidak menugaskan proses bebas atau kolam memori tetap: menghidupkan organisasi kosong atau pangkalan data kosong hanya menambah kira-kira 1 KB metadata pada cakera; membuat jadual kosong hanya menambah beberapa ratus bait metadata struktur jadual.

Metadata dan blok data semasa operasi dimuatkan mengikut keperluan dan dibuang secara automatik apabila menganggur. Walaupun terdapat jutaan pangkalan data dan jadual yang dicipta oleh ejen pintar dan telah berhiburan dalam tempoh panjang dalam kelompok, penggunaan memori hampir sifar apabila tiada permintaan, dan bila ada permintaan ia bertindak balas serta-merta; apabila jumlah perniagaan memuncak, mekanisme pecahan di lapisan bawah yang sama akan memperluaskan secara mendatar secara automatik.

## Perancangan Jangka Panjang

Ke hadapan, sokongan protokol Valkey, MariaDB dan Oracle akan diperluaskan di atas tapak yang sama.

Ini bukan sekadar memasukkan beberapa pangkalan data ke dalam proses yang sama, malah berpunca daripada reka bentuk peleraian di lapisan bawah:

- Peleraian protokol dan pelaksanaan storan:

  Storan objek, berpasangan kunci transaksi terdistribusi, indeks, carian teks penuh serta rancangan dan pelaksanar query SQL am, semuanya dpeleraikan daripada protokol rangkaian pangkalan data khusus.

  Untuk menyambungkan protokol pangkalan data baharu, cukup melaksanakan penyesuaian protokol rangkaian dan dialek sintaks yang sepadan, terus menggunakan semula teras storan dan pelaksanaan yang telah terbukti.

- Pengasingan multi-penyewa dan ruang kunci seragam:

  Penjejakan rangkaian, pengasingan organisasi, pengesahan kebenaran dan pengukuran penggunaan masa nyata telah diabstrakkan mengikut jenis enjin sejak awal reka bentuk, protokol yang berbeza menyimpan data menggunakan awalan ruang kunci yang berbeza, tidak saling mengganggu.

  Apabila pelbagai protokol pangkalan data diaktifkan pada masa hadapan, masih cukup mengekalkan satu kelompok storan dan sistem operasi penyelenggaraan yang sama, tanpa perlu penyebaran dan sandaran berasingan untuk setiap pangkalan data.

## Langkah Seterusnya

- [Masa Pelaksanaan Fungsi dan Perkhidmatan Pengembangan](./runtime.md): Ketahui fungsi tanpa pelayan dalam proses yang sama, kerja berjadual dan infrastruktur belakang tapak web.
- [Pembukaan PostgreSQL dan Kebenaran](../pg/provision.md): Cipta organisasi, pangkalan data, watak dan aktifkan peluasan terbina dalam.
- [Penyambungan dan Penggunaan Harian](../pg/usage.md): Gunakan `psql`, pemacu bahasa, carian vektor, kerja berjadual dan pertanyaan bil.
- [Kelompok Dalam Talian](../deploy/cluster.md): Terapkan kelompok ketersediaan tinggi tiga nod atau kelompok pemisahan storan dan komputasi.
