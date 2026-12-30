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

  Berhadapan dengan mikro-pangkalan data tanpa had yang boleh dicipta pada bila-bila masa dan kekal dorman untuk jangka masa panjang, sumber perkakasan menjadi sangat terhad, menimbulkan rasa tidak berdaya.

- Tahap kerumitan operasi dan penyelenggaraan tinggi:

  Apabila kos pembangunan terus menurun, 'buat tapak web dengan satu ayat' menjadi perkara biasa.

  Membina persekitaran untuk ejen pintar dan memasang kunci merupakan kos operasi baharu.

  Pangkalan data, penyimpanan objek, domain, sijil, e-mel dan tugas terjadual, dan lain-lain.

  Pelbagai perkhidmatan berfungsi secara berasingan, kos penyelenggaraan tinggi.

- Daya berkembang terhad:

  Skema yang diwakili oleh [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) dibina atas SQLite dan penyimpanan objek, walaupun permulaan ringan, tetapi had kapasiti setiap pangkalan hanya 10 GB, dan penulisan juga terhad kepada titik tunggal secara siri.

  Sebaik sahaja aplikasi yang dicipta secara ringkas mengalami lonjakan trafik dan peningkatan data mendadak, ia segera terhujung pada had struktur kapasiti dan aliran data.

Era baharu memerlukan struktur baharu.

AnyDB terhasil untuk tujuan ini, dibina dari sifar berasaskan Rust, direka khas sebagai asas penuh stack yang menyokong basis data tanpa had untuk era kecerdasan buatan.

AnyDB = Penyimpanan objek + Pangkalan data + Masa laksana fungsi tanpa pelayan + Tugas terjadual + Pelayan e-mel + Permohonan sijil automatik + Resolusi domain + …

## Kelebihan Seni Bina

### Menyokong Basis Data Tanpa Had & Jadual Tanpa Had

Basis data tradisional, setiap kali membina satu pangkalan atau satu jadual, perlu mewujudkan direktori baharu dan beberapa fail fizikal pada sistem fail serta menyalin direktori sistem, memakan berbilang MB ruang cakera dan jumlah memori serta pemegang fail yang ketara; apabila mencecah puluhan ribu, nod akan runtuh.

Dalam AnyDB, setiap organisasi, pangkalan data dan jadual hanyalah awalan penomboran ringan dalam ruang kunci bersepadu — tiada fail fizikal dicipta, dan tiada proses berasingan atau kolam memori tetap diperuntukkan.

Membuat satu organisasi kosong atau basis data kosong hanya menambah kira-kira 1 KB meta-pada disk; membuat satu jadual kosong hanya menambah beberapa ratus bait meta-data.

Data dan meta-data dimuatkan mengikut keperluan dan dibuang secara automatik apabila kosong: walaupun berjutaan basis data dan jadual yang dicipta oleh ejen-intelegan dan berbaring terbiar dalam kluster, tanpa permintaan, kos memori hampir sifar; apabila ada permintaan, respons serta-merta.

### Satu Tapak Merangkumi Seluruh Tegak, Mengurangkan Kos Operasi dan Penyelenggaraan

Satu imej tunggal memuat kesemua keupayaan yang diperlukan untuk bahagian belakang laman web penuh, diaktifkan mengikut keperluan:

- Basis data relasi tersebar (serasi PostgreSQL, terbina dengan carian vektor dan teks penuh)
- Valkey baca-tulis kunci-nilai, skrip Lua dan replika baca-sahaja (diaktifkan mengikut keperluan)
- Penyimpanan objek serasi S3
- Masa laluan fungsi tanpa pelayan
- Tugasan berkala tersebar
- Pelayan mel
- Permohonan sijil secara automatik
- Penyelesaian nama domain berkuasa

Tidak perlu lagi mengkonfigurasikan kekunci berulang kali antara belasan perkhidmatan awan luaran; berpusat kepada satu organisasi sahaja boleh mengautori, menetapkan had dan menarik balik secara seragam dengan satu klik.

Mengintegrasikan masa laluan fungsi tanpa pelayan, enjin basis data dan penyimpanan objek dalam satu proses yang sama, terus menghapuskan kos komunikasi antara perkhidmatan, dan memberikan peningkatan prestasi yang ketara:

- Mengelakkan kos rangkaian pelbagai lompatan dan gerbang:

  Dalam seni bina awan tradisional, fungsi yang mengakses pangkalan data perlu melalui rangkaian, jabat tangan TLS dan proksi kolam sambungan (dalam bilik pelayan yang sama biasanya 1 hingga 5 milisaat, merentasi kawasan atau melalui gerbang HTTP sering mencapai 10 hingga 30 milisaat); fungsi atau pangkalan data yang membaca/menulis ke penyimpanan objek awan pula perlu melalui HTTPS, pengesahan tandatangan dan penghantaran gerbang (satu kali 10 hingga 50 milisaat, ekor panjang sering mencapai 50 hingga 150 milisaat).

  Satu permintaan perniagaan yang mengandungi beberapa kali carian basis data dan satu hingga dua kali baca/tulis fail sahaja sudah menggunakan puluhan hingga ratusan milisaat untuk bolak-balik rangkaian antara perkhidmatan.

- Sambungan terus dalam proses, pecutan ketara dari hujung ke hujung:

  AnyDB mengintegrasikan masa laluan fungsi terbina `workerd`, enjin basis data dan penyimpanan objek dalam satu proses yang sama dan berkongsi satu set gelung peristiwa `hio`; fungsi mengakses basis data, penyimpanan objek dan pencetus peristiwa nod setempat melalui saluran dalam proses — sifar HTTP, sifar jabat tangan penyulitan tambahan, sifar pengantaran gerbang luaran.

  Dalam nod setempat, satu carian basis data dan baca/tulis objek turun ke tahap 0.1 hingga 0.5 milisaat (lintas nod kluster melalui sambungan terus QUIC dalam rangkaian dalaman pun hanya 0.5 hingga 2 milisaat).

  Berbanding seni bina berbilang perkhidmatan tradisional, kelewatan komunikasi sekali simpan dan carian basis data boleh dikurangkan 10 hingga 50 kali; untuk antara muka tipikal dan tugas ejen-intelegan yang melibatkan carian basis data bersambung, baca/tulis fail dan pencetus callback dalam satu permintaan, kelajuan respons hujung ke hujung biasanya boleh ditingkatkan 5 hingga 20 kali, kelewatan ekor panjang di bawah sajianan tinggi juga dipadatkan dengan ketara.

### Pengurangan Kos Storan Secara Beransur

- Penyimpanan objek: kod penghapusan ditambah mampatan telus berperingkat

  Berbanding tiga salinan tradisional yang memerlukan 3 kali ruang cakera keras, kod penghapusan hanya perlu 1.5 kali (kluster kecil `2+1`, `4+2`) malah 1.25 kali (kluster besar `8+2`, `16+4`); hanya melalui kaedah redundancy sahaja sudah menjimatkan 50% hingga 58% ruang atau lebih.

  Ditambah lagi mampatan telus berperingkat `mzstd` dan LZ4 yang dijayakan sepenuhnya dalam Rust, bagi objek log, JSON dan teks biasanya boleh menjimatkan lagi 50% hingga 75% (audio, video dan imej yang telah dimampatkan akan dilepasi secara automatik, tidak membazirkan keupayaan pengkomputeran).

- Basis data relasi: pengurangan kos ketara berbanding tiga salinan PostgreSQL tradisional

  PostgreSQL kebolehcapaian tinggi tradisional biasanya menggunakan pelaburan satu utama, dua pengikut, tiga salinan; data jadual, indeks dan log perlu disimpan penuh tiga salinan.

  Pada masa yang sama, secara lalai, PostgreSQL hanya mencetuskan mampatan nilai tunggal untuk medan besar melebihi 2 KB (TOAST, menggunakan `pglz` atau `lz4`); baris kecil, teks pendek dan halaman indeks dalam jadual perniagaan biasa hampir tidak dimampatkan.

  AnyDB melakukan mampatan berperingkat atas blok data secara keseluruhan untuk jadual dan indeks (lapisan panas guna LZ4, lapisan suam/sejuk guna `mzstd` dengan nisbah mampatan lebih tinggi dan menyokong kamus dikongsi), kemudian disimpan ke disk mengikut kod penghapusan (1.5 kali atau 1.25 kali), di belakang hanya perlu digabungkan sekali.

  Gabungan kecekapan mampatan dan kelebihan kod penghapusan: walaupun perniagaan berfokus pada teks besar (PostgreSQL telah mencetuskan mampatan TOAST), penggunaan cakera keras keseluruhan biasanya hanya sepertiga hingga seperlima salinan tiga tradisional; jika berfokus pada baris kecil biasa dan banyak indeks, penggunaan cakera keras bahkan boleh turun ke seperlima hingga seperseratus.

### Melampaui Had Satu Basis Data, Peluasan Mendataran Licin

- Permulaan sangat ringan, lonjakan jumlah tiada perpindahan basis data:

  Lapisan bawah AnyDB secara semula jadi dibina atas penyimpanan sebaran berpecah.

  Mikrobasis data yang dicipta dengan mudah secara automatik meluaskan merentasi pecahan dan nod apabila lonjakan trafik berlaku, tiada keperluan berhenti untuk pecahkan atau pindahkan rentas enjin.

- Lapisan pengiraan tanpa keadaan:

  Semua data kekal berakar di lapisan penyimpanan objek; nod pengiraan setempat hanya menyimpan cache pecutan yang boleh dibuang pada bila-bila masa.

  Nod pengiraan boleh ditambah atau dikurangkan mengikut trafik pada bila-bila masa; walaupun down secara tidak sengaja, tidak perlu menyelamatkan disk setempat — selepas tempahan tamat (lalai 15 saat, boleh dikonfigurasi mengikut keperluan), nod lain akan mengambil alih secara automatik, transaksi yang dihantar sifar kehilangan.

- Menyokong pengembangan panas:

  Nod penyimpanan dan kolam penyimpanan menyokong pengembangan dalam talian tanpa gangguan sepanjang proses, tanpa perlu menghentikan perkhidmatan untuk memindahkan basis data atau membina semula data lama.

  Contohnya, pada peringkat permulaan menggunakan 3 mesin untuk membina kolam penyimpanan `2+1`; apabila data meningkat dan mesin baharu ditambah, boleh terus menalup kolam baharu mengikut nisbah `8+2` yang lebih menjimatkan ruang — menaikkan berat kolam baharu sahaja dan data baharu akan mengalir secara automatik ke kolam baharu.

  Apabila perlu mengundurkan mesin lama, turunkan berat kolam lama kepada 0; di belakang akan secara automatik mengehadkan kadar pemindahan data lama ke kolam baharu dan memberi laluan kepada baca/tulis dalam talian — selepas dipindahkan sepenuhnya, kolam lama boleh ditamatkan perkhidmatannya dengan selamat.

- Penggabungan latar belakang dan pertanyaan dalam talian dipisahkan:

  Penggabungan data berat disk dan kitaran buangan boleh dipisahkan ke mesin berbiaya rendah yang berasingan dan dijalankan secara bersepenjuru, tidak merebut keupayaan pengiraan dan jalur lebar disk untuk pertanyaan dalam talian, menjamin kelewatan yang stabil di bawah sajianan tinggi.

### Masa laluan bawah dan tidur sambungan yang dibangunkan sendiri

- Masa laluan asinkron dan pustaka rangkaian yang dibangunkan sendiri:

  Lapisan bawah dibina di atas [hio](https://atomgit.com/anydb/hio) yang dibangunkan sendiri, meliputi sepenuhnya jadual asinkron, I/O fail serta tumpukan rangkaian TCP, UDP, TLS, HTTP dan QUIC; di atas Linux secara lalai mengaktifkan `io_uring` dan secara automatik serasi dengan `epoll`.

  Menggunakan seni bina satu benang setiap teras, benang kerja diikat satu ke satu dengan teras CPU, setiap teras memiliki gelung peristiwa dan kolam memori berasingan secara eksklusif, menghapuskan persaingan kunci antara teras dan pertukaran konteks pada laluan panas.

  Dalam perbandingan 11 mesin fizikal rentas platform dan 103 senario penanda aras, purata peningkatan prestasi ×1.4 berbanding masa larian asinkron Rust arus utama.

- Jumlah besar sambungan menganggur hampir tidak menggunakan memori:

  Ujian sebenar di Linux menunjukkan 20,000 sambungan TCP kosong hanya menggunakan 311.2 KiB memori tumpuk, bersamaan 15 bait per sambungan.

  Apabila sambungan menjadi kosong, sistem akan membebaskan cache baca/tulis dan konteks eksekusinya, hanya meninggalkan penanda kecil yang memantau port, tidak lagi membazirkan memori.

  Sambungan yang tidak aktif untuk masa yang lama, keadaan sesinya akan dipadatkan dan dibungkus secara berpusat; memori fizikal yang terbebas akan disusun dan dikembalikan kepada sistem pengendalian secara berkala.

  Apabila hantar baharu dihantar oleh klien, sistem akan mengaktifkan dan memulihkan keadaan serta-merta, tanpa gangguan kepada perniagaan.

## Cuba segera

Gunakan satu perintah Docker untuk memulakan kesatuan nod tunggal dengan volume kekal (gantikan kata laluan dengan kata laluan anda):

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

Untuk pembangunan setempat, semakan kesihatan dan penyusunan Compose yang lebih lanjut, lihat [Persekitaran Pembangunan](./deploy/dev.md); untuk pemasangan binari telanji pada peranti produksi dan kluster kebolehcapaian tinggi, lihat [Kluster Dalam Talian](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` hanya digunakan untuk menetapkan kata laluan PostgreSQL lalai; jika anda perlu memulakan kunci akses storan objek S3 pada masa yang sama, sila rujuk [Pemulaan dan Pengurusan Kredensial](./deploy/init.md).

## Navigasi Dokumentasi

- [Gambaran Keseluruhan Seni Bina](./arch/overview.md): kedudukan lapisan tumpukan penuh, tadbir urus berbilang penyewa, dan mekanisme penyepaduan antara lapisan dalam proses yang sama.
- [Lapisan Storan Objek](./arch/storage.md): keserasian protokol S3, kod pemadaman, pemampatan berperingkat, pengembangan panas, penghalaan konsensus, dan penulisan terus ke cakera mentah.
- [Lapisan Pangkalan Data Hubungan](./arch/db.md): keserasian PostgreSQL, enjin kunci-nilai berorientasikan objek, cache dua peringkat, pengiraan tanpa keadaan, dan transaksi teragih.
- [Masa Jalan Fungsi dan Perkhidmatan Lanjutan](./arch/runtime.md): masa jalan fungsi `workerd` terbenam, tugas berjadual teragih, e-mel, sijil, dan penyelesaian nama domain.
- [Persekitaran Pembangunan](./deploy/dev.md): permulaan pantas nod tunggal Docker, pengesahan pemeliharaan data, pengurusan berbilang organisasi, dan orkestrasi Compose.
- [Kluster Dalam Talian](./deploy/cluster.md): pakej pemasangan binari Linux dan penggunaan systemd, ketersediaan tinggi tiga nod, serta kluster pengasingan storan dan pengiraan.
- [Pemulaan dan Pengurusan Kredensial](./deploy/init.md): kata laluan nod tunggal, pemulaan semua enjin (PostgreSQL dan S3), serta pemulihan pentadbir root.
- [Pembahagian tugas muka kawalan dan token](./deploy/control.md): pembahagian tugas antara pangkalan data dan antara muka HTTP, kebenaran peranan asli serta model token bersepadu.
- [Pengaktifan dan Kebenaran PostgreSQL](./pg/provision.md): pengurusan berbilang organisasi dan pangkalan data, pemberian kebenaran peranan, serta sambungan terbina dalam.
- [Pengaktifan dan kebenaran Valkey](./valkey/provision.md), termasuk [sambungan dan baca-tulis](./valkey/usage.md), [menjalankan skrip Lua](./valkey/lua.md), [replika baca-sahaja](./valkey/replica.md) dan [semakan penggunaan](./valkey/metering.md).
- [Pengaktifan dan Penggunaan Storan Objek](./storage/provision.md): kolam storan, kunci akses, penyertaan klien, dan pengembangan dalam talian.
- [Pengaktifan dan Penggunaan Masa Jalan Fungsi](./fn/provision.md): penerbitan fungsi, panggilan pencetus, dan pengikatan dalam proses.
- [Rujukan Fail Konfigurasi](./deploy/config.md): penjelasan lengkap fail `node.nt` dan fail `.nt` bagi setiap peranan pilihan, serta pemboleh ubah persekitaran.
- [Penyelesaian Nama Domain](./dns/provision.md): zon dan rekod berautoriti, serta rekod sintesis dinamik e-mel.
- [Automasi Sijil](./cert/provision.md): pengeluaran dan pembaharuan automatik ACME, pemuatan panas, serta penolakan ke pelbagai hujung.
- [Perkhidmatan E-mel](./mail/provision.md): pengaktifan nama domain e-mel, DKIM, penghalaan dan penerusan, serta akaun penghantaran e-mel.

## Binaan daripada kod sumber

Jika anda perlu mengurangkan saiz binari mengikut peranan atau menyertai pembangunan teras, anda boleh terus mengklon repositori sumber terbuka `anydb` untuk membina (pasang dahulu rantaian alat Rust dan [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Tarik workerd versi terkunci secara berasingan (diperlukan untuk menyelesaikan kebergantungan ruang kerja aplikasi)
./sync.js

# Bina bahagian pelayan (anydbd) dan alat baris perintah (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Binaan lalai sudah merangkumi keupayaan PostgreSQL, S3, storan objek, kunci-nilai teragih, konsensus, tugas berjadual, penyelesaian nama domain, dan e-mel, tanpa memerlukan pemasangan Bazel. Jika anda ingin menyepadukan masa jalan fungsi tanpa pelayan (`workerd`) sekali gus, pasang Bazel kemudian aktifkan ciri `worker_workerd`.

Contoh binaan bebas mengikut gabungan peran:

```sh
# Bina hanya tapak storan (objek, kunci-nilai, konsensus dan pemadatan)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Bina hanya gerbang PostgreSQL dan S3
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Jika anda ingin menyertai pembangunan dan menjalankan suite ujian, laksanakan `./init.sh` untuk memasang skrip pembangunan kongsi, kemudian jalankan `./test.sh`; sebelum membina, anda juga boleh menggunakan `./sync.js --dry-run` untuk memeriksa direktori ruang kerja terlebih dahulu. Untuk maklumat lanjut mengenai pengesahan ruang kerja, ujian mengikut modul, dan binaan luar talian, rujuk [Binaan dan Ujian Repositori Tunggal](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Repositori Berkaitan dan Pemandangan Lanjut

- [Imej rasmi Docker Hub](https://hub.docker.com/r/anydb/anydb): Imej prapembinaan dwi-arsitektur untuk Linux AMD64 dan ARM64.
- [Orkestrasi kontena dan persekitaran pembangunan satu-klik](https://github.com/anydb-run/docker): Orkestrasi pembangunan satu-mesin dan dwi-pangkalan data, persekitaran rujukan PostgreSQL asli, dan konsol web.
- [Sistem ujian keserasian](https://atomgit.com/anydb/compat): Pengesahan keserasian hujung-ke-hujung untuk pemacu sebenar dan aplikasi kod sumber terbuka.
- [Ruang kerja penilaian prestasi](https://atomgit.com/anydb/bench): Ujian asas beban bercampur untuk YCSB, TPC-H, dan stor objek.
