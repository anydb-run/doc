# anydb_usage

Menuliskan waktu CPU dan perubahan penyimpanan dari berbagai organisasi ke TiKV secara massal. Permintaan frontend hanya menyerahkan selisih ke antrean lokal. Layanan PostgreSQL dan Valkey menggunakan `UsageReceiver::into_metered`, hanya menulis rincian penagihan dan progres commit. Metrik diagnostik seperti peran login, lalu lintas jaringan, dan jumlah operasi baca-tulis disimpan di tampilan memori sisi administrator.

## Ringkasan CPU per pengguna

Mengakumulasi CPU nanodetik thread aktual per organisasi, engine, instans database, jam UTC, dan ID pengguna database. Jika beberapa koneksi, peran, dan node menggunakan ID pengguna yang sama, digabungkan. Organisasi, engine, atau instans database yang berbeda dengan ID sama dihitung terpisah. Permintaan tanpa ID pengguna terdaftar tersendiri. Permintaan sistem dan database administrasi khusus tidak ditagih.

`TiKvUsageStore::cpu_usage` membaca rentang jam penuh satu database per `UsagePeriod`, termasuk titik awal, tidak termasuk titik akhir. Satu pembacaan berpage berdasarkan rentang kunci mengambil akumulasi nanodetik semua pengguna; `None` dalam nilai pengembalian menandakan pemakaian belum teratribusi. Total seluruh database dihitung dari penjumlahan semua rincian, tanpa menyimpan atau menagih satu salinan tambahan untuk database keseluruhan. Konversi satuan hanya dilakukan saat output; dua pernyataan masing-masing 500 nanodetik berjumlah 1 mikrodetik.

`cpu_usage`, `storage_usage`, dan `database_usage` adalah antarmuka verifikasi level dasar yang menggunakan rentang dari pemanggil. Penerbitan tagihan menggunakan `confirmed_usage`, sekaligus memverifikasi progres persisten.

## Rekonsiliasi seluruh database

`TiKvUsageStore::database_usage` membaca CPU dan kapasitas dari satu snapshot TiKV yang sama. CPU hanya membaca rentang yang ditentukan. Kapasitas membaca riwayat perubahan database tersebut per pemegang dan per jam, menggunakan perubahan bersih sebelum awal periode untuk memulihkan saldo. Antar-halaman hanya mempertahankan status perhitungan pemegang saat ini dan pembacaan pengguna yang telah dirangkum.

Sebagai contoh, bulan lalu menulis 24 byte, hari pertama bulan ini tidak ada operasi apa pun, tetap terdapat penggunaan 24 byte·hari sepanjang hari. Saat pembacaan latar belakang, periode ini dihitung ulang tanpa perlu menulis catatan per jam untuk database yang tidak aktif. Perubahan historis juga digunakan untuk memulihkan saldo awal, dan harus dipertahankan lengkap sebelum catatan carry-over diperkenalkan.

Nilai pengembalian memisahkan `Share` berdasarkan ID pengguna. CPU dihitung untuk eksekutor, kapasitas untuk pemegang. Item yang belum teratribusi terdaftar tersendiri. Pemakaian baca tidak dituliskan ke TiKV; semakin banyak perubahan historis, semakin banyak pembacaan yang dibutuhkan untuk penghitungan ulang.

## Penyegaran

- `UsageCollector::flush_in` mengembalikan waktu hingga commit berikutnya. Penulisan terdaftar yang idle hanya menunggu jam UTC berikutnya, tidak memulai timer terpisah untuk setiap organisasi. Semua organisasi dalam satu kolektor berbagi satu batas waktu.
- Rincian dan progres penulisan PostgreSQL berada di `<prefix>_pg`, Valkey di `<prefix>_valkey`. Perubahan di setiap ruang kunci tujuan diurutkan per kunci dan dikirim per blok. Batch yang sudah di-commit, saat retry, melewatkan blok yang sudah selesai. Jarak retry mengambil nilai terkecil antara siklus konfigurasi dan 5 detik, tanpa perlu menunggu permintaan baru.
- Pada deployment campuran, PostgreSQL dan Valkey masing-masing merangkum pemakaian dari semua core kerja. Keduanya berbagi tampilan sisi administrator dan mencatat progres commit secara independen. Tampilan sisi administrator hanya untuk observasi, tidak boleh diinputkan ulang.

Saat antrean penuh, PostgreSQL mencoba ulang sebelum pengukuran berikutnya. Jika masih penuh saat retry, pernyataan baru ditolak agar pemanggilan embedded tidak menunggu antreannya sendiri kosong dalam tugas yang sama. Valkey mempertahankan atribusi lama saat berpindah identitas atau database, menunggu antrean tersedia sebelum mengantar. Waktu tunggu tidak dihitung sebagai CPU. Saat persistensi gagal dan rincian CPU yang menunggu penulisan mencapai ambang batas, kolektor menunda pengambilan data baru dari antrean dan mengirim ulang batch asli. Saat PostgreSQL berhenti, `finish_input` mengambil sisa data antrean sebelum commit batch terakhir. Retry batch hanya dapat memproses catatan yang masih dapat dipulihkan, tidak dapat merekam data memori yang belum di-commit sebelum proses berakhir abnormal.

## Hanya tulis pemakaian penyimpanan yang berubah

Setiap proses mengakumulasi perubahan kapasitas lokal secara independen. CPU di-commit secara massal setiap menit secara default. Saat perubahan bersih penyimpanan mencapai 128 MB, commit dilakukan di batas menit. Perubahan lainnya menunggu jam UTC berikutnya. Database tanpa perubahan tidak menghasilkan catatan. Keluar normal, flush eksplisit, dan tekanan kapasitas dapat memicu commit lebih awal.

## Deduplikasi multi-node

Deduplikasi hanya berlaku untuk retry pada batch yang sama. Dua node masing-masing mengonsumsi 5 milidetik, meskipun nilainya sama tetap dijumlahkan menjadi 10 milidetik. Dua node masing-masing menambah 80 MB, ditahan di node lokal hingga jam penuh, tanpa melakukan query lintas node untuk memeriksa apakah melebihi 128 MB.

Dua node masing-masing menambah 128 MB, total seharusnya 256 MB. TiKV membaca progres commit dan baris perubahan dalam satu transaksi batch, lalu menulis atomik setelah digabungkan. Retry timeout menggunakan ulang nomor batch asli. Blok yang sudah di-commit dilewati, blok yang bentrok dibaca ulang. Setiap penulisan harus memiliki nomor node independen; satu perubahan bisnis hanya diserahkan ke satu penulisan.

- Estimasi lokal menggunakan perubahan bersih yang dilaporkan sesi, diklasifikasikan per jam berdasarkan waktu pengumpulan. PostgreSQL mencatat data baris sementara; penghapusan indeks tidak memiliki ukuran nilai asli yang lengkap. Valkey menghitung selisih bersih berdasarkan panjang lama yang dibaca transaksi tulis; penyetelan batch kunci sama hanya menghitung nilai terakhir. Kapasitas tanpa atribusi jelas terdaftar tersendiri. Perubahan yang sudah dinetralkan sebelum pelaporan sesi tidak dapat dipulihkan.
- Jika setiap perubahan dapat diperoleh, gunakan `StorageBatch::record` untuk meneruskan pemegang, waktu commit, dan jumlah byte sebelum-sesudah perubahan. Panggil `advance` sesuai menit yang dikonfirmasi sumber, kemudian panggil `flush` kolektor. Satu set perubahan hanya menggunakan satu sumber.
- `TiKvUsageStore::storage_usage` mengembalikan kapasitas akhir dan akumulasi byte-milidetik berdasarkan kapasitas awal dan rentang jam penuh yang sudah dikonfirmasi. Query melewati periode idle, langsung menghitung berdasarkan saldo dan interval. Menambah 100 MB lalu mengosongkan setengah jam kemudian, jika kedua perubahan sudah dilaporkan, hitung 50 MB·jam.

## Menentukan apakah laporan lengkap

Setiap node di setiap engine menggunakan satu baris progres commit. Saat layanan mulai, panggil `register_writer` untuk mendaftarkan timestamp proses ini ke TiKV. Core kerja menerima permintaan bisnis setelah pendaftaran selesai. Nomor batch diincrement per ruang kunci tujuan; saat replay tidak bergantung pada urutan pemrosesan engine lain. Selama rolling release, setiap penulisan yang berjalan bersamaan memerlukan nomor node independen.

Setiap jam penuh, `flush_metered` memproses data yang sudah mengantre terlebih dahulu; progres diperbarui setelah semua blok di-commit. Meskipun node tersebut tidak memiliki pemakaian, hanya baris ini yang diperbarui. Kolektor mengonfirmasi berdasarkan selisih yang dikirim. CPU yang masuk setelah periode ditutup dialokasikan ke jam yang belum ditutup; estimasi kapasitas dicatat berdasarkan waktu pengumpulan. Perubahan yang belum diserahkan atau sudah dinetralkan tidak dapat dipulihkan.

`source_progress` mengembalikan nomor node dan status. Jam adalah batas yang tidak termasuk dalam rentang yang sudah dikonfirmasi.

- `Starting` berarti nomor node sudah terdaftar dan sedang memverifikasi waktu konfirmasi masing-masing node engine ini. Saat ini tidak boleh menulis pemakaian. Jika verifikasi gagal, retry dengan nomor node yang sama; tidak akan menghasilkan gap secara tiba-tiba.
- `Active` berarti penulisan sudah diizinkan. Setelah node terputus, progres berhenti di posisi konfirmasi terakhir.
- `Closed` menandakan pengiriman penutupan telah selesai. Jika masih ada sisi penulisan, tidak perlu menunggu node yang sudah ditutup. Ketika semuanya telah ditutup, paling banyak membaca jam bulat terakhir yang terkonfirmasi.
- `Gap` menandakan pengambilalihan anomali, penutupan yang belum dikosongkan, atau catatan kapasitas hilang. Pengumpulan data dapat dilanjutkan, namun memulai ulang tidak akan secara otomatis menghilangkan celah tersebut.
- `Unknown` menandakan adanya penulisan yang belum terdaftar. Jika tidak ada catatan pendaftaran apa pun atau terdapat sumber yang tidak diketahui, konfirmasi akan ditolak.

`confirmed_usage` membaca seluruh node mesin dan penggunaan satu basis data dalam snapshot TiKV yang sama. Waktu konfirmasi diambil dari nilai terkecil antara node aktif dan node yang kekurangan pelaporan. Node yang sedang dalam proses pendaftaran hanya dapat membatasi waktu ini, dan tidak dapat secara mandiri membuktikan bahwa penggunaannya nol. Celah pada satu node akan menghalangi semua organisasi di mesin yang sama untuk mempublikasikan periode berikutnya. Saat melakukan investigasi, periksa terlebih dahulu nomor node, waktu, dan rincian asli; pertahankan progres pengiriman; serta jeda penyelesaian untuk periode yang terdampak. Perbaikan celah dan konfirmasi ulang belum terhubung.

Kali ini format biner untuk progres pengiriman telah disesuaikan. Uji coba prototipe menggunakan ruang kunci pengujian kosong. Pembacaan format lama akan menghasilkan kesalahan; baris progres tidak dapat langsung dihapus lalu batch lama diputar ulang.

Data memori yang belum dikirim, pengumpulan peristiwa yang sama secara berulang oleh beberapa node, serta pemutaran ulang dengan nomor batch yang berbeda setelah memulai ulang, semuanya memerlukan kalibrasi dari sisi upstream. Data perkiraan tidak langsung digunakan untuk penyelesaian.

## Contoh pembacaan

`examples/read_cpu.rs` mendemonstrasikan cara backend tepercaya membaca satu interval yang telah dikonfirmasi. Contoh ini hanya membaca ruang kunci yang sudah ada dan tidak membuat sumber daya. Pengguna downstream harus melakukan kueri melalui antarmuka tagihan baca-saja yang telah diberi otorisasi, dan tidak boleh mendistribusikan kredensial TiKV.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Output pertama-tama menampilkan progres node yang diawali dengan `source`, kemudian setiap baris secara berurutan menampilkan nomor pengguna basis data dan nanodetik CPU. Nomor pengguna nol menandakan tidak berafiliasi. Nomor jam dihitung mulai dari era Unix; waktu konfirmasi dalam contoh perlu diganti dengan batas waktu aktual saat seluruh laporan dari sumber telah diterima lengkap.
