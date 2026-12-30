# anydb_usage

Tulis secara bersekala masa CPU dan perubahan storan bagi organisasi yang berbeza ke dalam TiKV. Permintaan hhadapan hanya menyerahkan nilai tambah kepada barisan tempatan. Perkhidmatan PostgreSQL dan Valkey menggunakan `UsageReceiver::into_metered`, hanya menulis butiran penagihan dan kemajuan pengesahan. Metrik diagnostik seperti peranan log masuk, trafik rangkaian, dan bilangan baca/tulis dikekalkan dalam paparan memori sisi pentadbiran.

## Ringkasan CPU mengikut pengguna

Kumpul nanosa CPU thread sebenar mengikut organisasi, enjin, contoh pangkalan data, jam UTC, dan nombor pengguna pangkalan data. Gabungkan apabila beberapa sambungan, peranan, dan nod menggunakan nombor pengguna yang sama. Organisasi berbeza, enjin berbeza, atau contoh pangkalan data berbeza dengan nombor yang sama adalah berasingan. Permintaan tanpa nombor pengguna terikat disenaraikan berasingan. Permintaan sistem dan pangkalan data pengurusan khusus tidak ditagih.

`TiKvUsageStore::cpu_usage` membaca julat jam penuh bagi satu pangkalan data mengikut `UsagePeriod`, termasuk titik awal, tidak termasuk titik akhir. Satu bacaan berhalaman julat kekunci mengambil nanosa terkumpul semua pengguna; `None` dalam nilai pulangan menunjukkan penggunaan yang tidak diatribusikan. Jumlah keseluruhan pangkalan data ialah hasil tambah semua butiran, tanpa penyimpanan atau penagihan tambahan bagi pangkalan data keseluruhan. Unit ditukarkan hanya pada masa output; dua ungkapan masing-masing 500 nanosa berjumlah 1 mikrosaat.

`cpu_usage`, `storage_usage`, dan `database_usage` adalah antaramuka pengesahan lapisan asas, menggunakan julat yang diberikan oleh pihak pemanggil. Bilangan dikeluarkan menggunakan `confirmed_usage`, sambil mengesahkan kemajuan keabadian.

## Pengesahan keseluruhan pangkalan data

`TiKvUsageStore::database_usage` membaca CPU dan kapasiti menggunakan snapshot TiKV yang sama. CPU hanya membaca julat yang ditentukan. Kapasiti membaca sejarah perubahan pangkalan data tersebut secara berhalaman mengikut pemegang dan jam, menggunakan perubahan bersih sebelum awal tempoh untuk memulakan baki. Lintasan halaman hanya mengekalkan status pengiraan pemegang semasa dan bacaan pengguna yang telah diringkaskan.

Sebagai contoh, 24 bait ditulis pada bulan lalu, tiada operasi pada hari pertama bulan ini, tetapi masih terdapat penggunaan 24 bait·hari sepanjang hari. Masa ini dikira semula semasa pembacaan latar belakang, tanpa perlu menulis rekod berjam-jam bagi pangkalan data yang rehat. Perubahan sejarah juga digunakan untuk memulakan baki awal tempoh dan hendak dikekalkan sepenuhnya sebelum rekod pembawaan diperkenalkan.

Nilai pulangan membezakan `Share` mengikut nombor pengguna. CPU diatribusikan kepada pelaksana, kapasiti diatribusikan kepada pemegang. Item yang tidak diatribusikan disenaraikan berasingan. Penggunaan bacaan tidak ditulis ke dalam TiKV; lebih banyak perubahan sejarah, lebih banyak bacaan diperlukan untuk pengiraan semula.

## Flush

- `UsageCollector::flush_in` mengembalikan masa sehingga pengesahan seterusnya. Apabila pihak penulisan berdaftar dalam keadaan rehat, ia hanya menunggu jam UTC bulat seterusnya, tanpa melancarkan pemasa berasingan untuk setiap organisasi. Semua organisasi dalam pengumpul yang sama berkongsi satu saat tamat.
- Butiran dan kemajuan penulisan PostgreSQL berada di `<prefix>_pg`, Valkey di `<prefix>_valkey`. Perubahan dalam setiap ruang kekunci sasaran disusun mengikut kekunci dan dihantar secara berpotongan. Potongan yang sudah dihantar dilangkau semasa percubaan semula. Selang percubaan mengambil nilai yang lebih kecil antara kitaran konfigurasi dan 5 saat, tanpa perlu menunggu permintaan baharu.
- Dalam pengedaran bercampur, PostgreSQL dan Valkey masing-masing meringkaskan penggunaan semua teras kerja. Kedua-dua berkongsi paparan sisi pentadbiran dan merakam kemajuan pengesahan secara berasingan. Paparan sisi pentadbiran hanya untuk pemerhatian, tidak boleh dicatat semula.

Apabila barisan penuh, PostgreSQL mencuba semula sebelum pengukuran seterusnya. Jika masih penuh semasa percubaan semula, ungkapan baharu ditolak untuk mengelak pihak pemanggil terbenam menunggu barisan kosong dalam tugas yang sama. Valkey mengekalkan atribusi lama apabila menukar identiti atau pangkalan data, dan menunggu sehingga ruang tersedia di barisan sebelum menghantar. Masa tunggu tidak dikira ke dalam CPU. Apabila kegagalan keabadian dan butiran CPU yang menunggu ditulis mencapai ambang, pengumpul menangguhkan pengambilan data baharu dari barisan dan menghantar semula mengikut batch asal. Semasa penghentian PostgreSQL, `finish_input` digunakan untuk mengambil data baki dalam barisan, kemudian batch terakhir dihantar. Percubaan semula batch hanya boleh memproses rekod yang masih boleh dipulihkan; data memori yang belum dihantar sebelum proses tamat secara tidak normal tidak boleh dijumpai semula.

## Hanya tulis penggunaan storan yang berubah

Setiap proses mengumpul perubahan kapasiti tempatan secara berasingan. CPU secara lalai dihantar secara bersekala setiap minit. Apabila perubahan bersih storan mencapai 128 MB, penghantaran dilakukan di sempadan minit. Perubahan lain menunggu jam UTC bulat seterusnya. Pangkalan data tanpa perubahan tidak menjana rekod. Penamatan normal, flush eksplisit, dan tekanan kapasiti boleh mencetuskan penghantaran awal.

## Penyingkiran duplikat berbilang nod

Penyingkiran duplikat hanya untuk percubaan semula dalam batch yang sama. Dua nod masing-masing menggunakan 5 milisaat; walaupun nilainya sama, jumlah keseluruhan ialah 10 milisaat. Dua nod masing-masing menambah 80 MB, dikekalkan di nod masing-masing dan dihantar pada jam bulat, tanpa menyemak rentas nod untuk menentukan sama ada melebihi 128 MB.

Dua nod masing-masing menambah 128 MB; jumlah keseluruhan sepatutnya 256 MB. TiKV dalam transaksi yang sama membaca secara bersekala kemajuan pengesahan dan baris perubahan, menggabungkan kemudian menulis secara atomik. Percubaan semula saat tamat menggunakan semula nombor batch asal. Potongan yang telah dihantar dilangkau; potongan yang bertentang dibaca semula. Setiap pihak penulisan mesti mempunyai nombor nod berasingan, dan satu perubahan perniagaan hanya dihantar kepada satu pihak penulisan.

- Anggaran tempatan mengikuti perubahan bersih yang dilaporkan oleh sesi dan dimasukkan ke dalam jam mengikut masa pengumpulan. PostgreSQL sementara mengira data baris; pemadaman indeks tiada saiz nilai asal yang lengkap. Penimpaan renteng Valkey mengira perbezaan bersih berdasarkan panjang lama yang dibaca oleh transaksi tulis; tetapan bersekala bagi kekunci bernama sama hanya kira nilai terakhir. Kapasiti yang atribusinya tidak diketahui disenaraikan berasingan. Perubahan yang telah diimbangi sebelum laporan sesi tidak boleh dipulihkan.
- Apabila setiap perubahan boleh diperoleh, gunakan `StorageBatch::record` untuk menyerahkan pemegang, masa pengesahan, dan bilangan bait sebelum serta selepas perubahan. Panggil `advance` mengikut minit yang disahkan oleh sumber, kemudian panggil `flush` pengumpul. Satu set perubahan hanya memilih satu sumber.
- `TiKvUsageStore::storage_usage` mengembalikan kapasiti akhir dan bait-milisaat terkumpul berdasarkan kapasiti awal tempoh dan julat jam penuh yang disahkan. Kuestion melewati tempoh rehat dan mengira secara terus mengikut baki dan jarak. Jika 100 MB ditambah kemudian dikosongkan dalam setengah jam, dan kedua-dua perubahan telah dilaporkan, kiraan ialah 50 MB·jam.

## Penentuan kelengkapan laporan

Setiap nod bagi setiap enjin menggunakan semula satu baris kemajuan pengesahan. Semasa permulaan perkhidmatan, panggil `register_writer` untuk mendaftar timestamp proses ini ke TiKV. Teras kerja menerima permintaan perniagaan selepas pendaftaran selesai. Nombor batch bertambah secara berasingan mengikut ruang kekunci sasaran; semasa permainan semula, tiada dependensi terhadap urutan proses enjin lain. Semasa penerbitan berputar, setiap pihak penulisan yang berjalan serentak memerlukan nombor nod berasingan.

Pada setiap jam bulat, `flush_metered` memproses data berbarisan dahulu, dan kemajuan dikemas kini hanya selepas semua potongan dihantar. Walaupun nod tersebut tiada penggunaan, hanya baris ini yang dikemas kini. Pengumpul mengesahkan mengikut nilai tambah yang dihantar. CPU yang dihantar selepas tempoh sudah ditutup dimasukkan ke dalam jam yang belum ditutup; anggaran kapasiti dicatat pada masa pengumpulan. Perubahan yang belum diserahkan atau telah diimbangi tidak boleh dipulihkan.

`source_progress` mengembalikan nombor nod dan status. Jam ialah nilai tamat yang tidak termasuk dalam julat yang telah disahkan.

- `Starting` menunjukkan nombor nod telah didaftarkan dan masa pengesahan setiap nod bagi enjin tersebut sedang disemak. Penggunaan tidak boleh ditulis pada peringkat ini. Kegagalan semakan boleh dicuba semula dengan nombor nod yang sama; tiada jurang yang timbul secara tiba-tiba.
- `Active` menunjukkan penulisan dibenarkan. Selepas nod terputus, kemajuan kekal pada kedudukan pengesahan terakhir.
- `Closed` menunjukkan bahawa penghentian telah dihantar sepenuhnya. Jika masih ada pihak penulisan, tidak perlu menunggu nod yang telah ditutup. Apabila semua telah ditutup, baca maksimum sehingga tanda jam terakhir yang disahkan.
- `Gap` menunjukkan pengambilalihan luar biasa, penghentian yang tidak dikosongkan, atau rekod kapasiti yang hilang. Pengumpulan boleh diteruskan; pengaktifan semula tidak akan menghapus jurang secara automatik.
- `Unknown` menunjukkan terdapat penulisan yang tidak didaftarkan. Jika tiada rekod pendaftaran atau terdapat sumber yang tidak dikenali, pengesahan akan ditolak.

`confirmed_usage` membaca penggunaan semua nod dan penggunaan pangkalan data tunggal bagi enjin tersebut dalam snap TiKV yang sama. Masa pengesahan diambil sebagai nilai minimum antara nod aktif dan nod yang tidak melaporkan. Nod yang terdaftar hanya boleh mengehadkan masa ini dan tidak boleh membuktikan secara bersendirian bahawa penggunaan adalah sifar. Jurang pada satu nod akan menghalang semua organisasi di bawah enjin yang sama daripada menerbitkan tempoh seterusnya. Semasa menyiasat, semak nombor nod, masa, dan butiran asal terlebih dahulu, kekalkan kemajuan penghantaran, dan tangguhkan penyelesaian bagi tempoh yang terjejas. Pembaikan jurang dan pengesahan semula masih belum disambungkan.

Format binari kemajuan penghantaran telah disesuaikan kali ini. Pengujian serba-padu prototaip menggunakan ruang kekunci ujian kosong. Membaca format lama akan menghasilkan ralat; baris kemajuan tidak boleh terus dipadam untuk memainkan semula batch lama.

Data memori yang belum dihantar, pengumpulan berulang peristiwa yang sama oleh beberapa nod, dan pengaktifan semula dengan nombor batch baharu semuanya memerlukan pengekalan hulu. Data anggaran tidak diselesaikan secara langsung.

## Contoh Pengebacaan

`examples/read_cpu.rs` menunjukkan cara belakang yang dipercayai membaca julat yang telah disahkan. Contoh ini hanya membaca ruang kekunci yang sedia ada dan tidak mewujudkan sumber. Pengguna hilir seharusnya membuat pertanyaan melalui antara muka pengebilan baca sahaja yang telah dibenarkan dan tidak mengedar keizinan TiKV.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Keluaran terlebih dahulu senaraikan kemajuan nod yang bermula dengan `source`, diikuti setiap baris mengandungi nombor pengguna pangkalan data dan nanosaat CPU secara berurutan. Nombor pengguna sifar menunjukkan tidak ditugaskan. Penomboran jam bermula dari epoch Unix; masa pengesahan dalam contoh perlu digantikan dengan masa tamat sebenar yang telah dilaporkan sepenuhnya oleh sumber.
