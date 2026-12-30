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

  Menghadapi mikro-database tanpa batas yang bisa dibuat kapan saja dan lama terdormansi, kemampuan hardware terasa tak seimbang dan hanya bisa meratapi.

- Kompleksitas operasional tinggi:

  Seiring menurunnya biaya pengembangan secara terus-menerus, "satu kalimat untuk membuat sebuah situs web" telah menjadi hal biasa.

  Membangun lingkungan dan mengonfigurasi kunci untuk agen cerdas sedang menjadi biaya operasional baru.

  Database, object storage, domain, sertifikat, email, dan cron job, dan seterusnya.

  Banyak layanan berjalan terpisah, biaya pemeliharaan tinggi.

- Keterskalan terbatas:

  Solusi yang diwakili oleh [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) dibangun berdasarkan SQLite dan object storage. Meskipun ringan di awal, kapasitas maksimum per database hanya 10 GB, dan penulisan dibatasi oleh serialisasi single-point.

  Begitu aplikasi yang dibuat secara impulsif mengalami lonjakan lalu lintas dan pertumbuhan data secara drastis, dalam waktu singkat akan menabrak batas atas arsitektur kapasitas dan throughput.

Era baru membutuhkan arsitektur baru.

AnyDB lahir untuk tujuan ini: dibangun dari nol berbasis Rust, dirancang khusus untuk era kecerdasan buatan sebagai fondasi full-stack yang mendukung database tanpa batas.

AnyDB = object storage + database + runtime fungsi serverless + cron job + server email + pengajuan sertifikat otomatis + resolusi domain + …

## Keunggulan Arsitektur

### Mendukung Database dan Tabel Tanpa Batas

Database konvensional, setiap kali membuat database atau tabel, harus membuat direktori baru dan beberapa file fisik di sistem file, menyalin direktori sistem, serta mengonsumsi beberapa MB ruang disk, memori, dan file handle yang signifikan—saat mencapai puluhan ribu, node akan kewalahan.

Di AnyDB, setiap organisasi, database, dan tabel hanyalah prefix pengenal ringan dalam ruang kunci terpadu—tidak membuat file fisik, tidak pula mengalokasikan proses independen atau pool memori tetap.

Membuat organisasi atau database kosong baru hanya menambah sekitar 1 KB metadata di disk; membuat tabel kosong baru hanya menambah beberapa ratus byte metadata.

Data dan metadata dimuat sesuai kebutuhan dan otomatis dievakuasi saat menganggur: bahkan jika jutaan database dan tabel yang dibuat oleh agen AI di kluster lama terdormansi, overhead memori hampir nol saat tidak ada permintaan, dan langsung merespons saat ada permintaan.

### Satu Fondasi Mencakup Full-Stack, Menurunkan Biaya Operasional

Satu image mengintegrasikan seluruh kemampuan backend website yang lengkap, aktifkan sesuai kebutuhan:

- Database relasional terdistribusi (kompatibel dengan PostgreSQL, dilengkapi pencarian vektor dan full-text search bawaan)
- Valkey baca-tulis kunci-nilai, skrip Lua, dan replika read-only (diaktifkan sesuai kebutuhan)
- Penyimpanan objek kompatibel S3
- Runtime fungsi serverless
- Jadwal tugas terdistribusi
- Server email
- Pengajuan sertifikat otomatis
- Penguraian domain otoritatif

Tidak perlu lagi mengonfigurasi kunci di antara belasan layanan cloud eksternal; cukup berpusat pada satu organisasi untuk otorisasi terpadu, pembatasan kuota, dan pencabutan satu klik.

Mengintegrasikan runtime fungsi serverless, engine database, dan penyimpanan objek dalam satu proses yang sama secara langsung menghilangkan overhead komunikasi lintas layanan, menghasilkan peningkatan kinerja yang signifikan:

- Meniadakan overhead multi-hop jaringan dan gateway:

  Di arsitektur cloud konvensional, fungsi yang meng-query database harus melewati jaringan, handshake TLS, dan proxy pool koneksi (biasanya 1–5 ms dalam satu data center, 10–30 ms lintas zona atau melalui gateway HTTP); fungsi atau database yang membaca/menulis objek cloud juga harus melewati HTTPS, autentikasi tanda tangan, dan forward gateway (10–50 ms per operasi, ekor panjang sering mencapai 50–150 ms).

  Hanya beberapa kali query database dan satu-dua kali baca/tulis file dalam satu permintaan bisnis sudah menghabiskan puluhan hingga ratusan milidetik hanya untuk round-trip jaringan lintas layanan.

- Koneksi langsung dalam proses, percepatan end-to-end yang signifikan:

  AnyDB mengintegrasikan runtime fungsi `workerd` tertanam, engine database, dan penyimpanan objek dalam proses yang sama serta berbagi satu event loop `hio`—fungsi mengakses database, penyimpanan objek, dan event trigger di node yang sama berjalan langsung melalui kanal in-proses: nol HTTP, nol handshake enkripsi tambahan, nol forward gateway eksternal.

  Query database dan baca/tulis objek sekali dalam satu node turun ke level 0,1–0,5 ms (lintas node dalam kluster via QUIC direct di jaringan internal pun hanya 0,5–2 ms).

  Dibandingkan arsitektur multi-layanan tradisional, latensi komunikasi penyimpanan dan query sekali dapat dikurangi 10–50 kali; untuk antarmuka dan tugas agen tipikal yang menjalankan beberapa query beruntun, baca/tulis file, dan memicu callback dalam satu permintaan, kecepatan respons end-to-end umumnya meningkat 5–20 kali, dan ekor latensi di bawah konkurensi tinggi juga menyempit drastis.

### Biaya Penyimpanan Turun Signifikan

- Penyimpanan Objek: Erasure Coding Plus Kompresi Transparan Bertingkat

  Dibanding tiga replika tradisional yang memerlukan 3× ruang hard disk, erasure coding hanya butuh 1,5× (kluster kecil `2+1`, `4+2`) bahkan 1,25× (kluster besar `8+2`, `16+4`)—hanya dari skema redundansi saja sudah menghemat 50%–58% atau lebih ruang.

  Dengan tambahan kompresi transparan bertingkat `mzstd` (implementasi murni Rust) dan LZ4, objek log, JSON, dan teks biasanya bisa dihemat lagi 50%–75% (media audio/vidio dan gambar yang sudah terkompresi otomatis dilewati tanpa membuang daya komputasi).

- Database Relasional: Penghematan Biaya Signifikan dibanding Tiga Replika PostgreSQL Konvensional

  PostgreSQL high-availability konvensional umumnya menggunakan topologi tiga replika (satu primary, dua rep replika)—data tabel, indeks, dan log semuanya disimpan tiga kali.

  Selain itu, PostgreSQL secara default hanya memicu kompresi nilai tunggal (TOAST, menggunakan `pglz` atau `lz4`) untuk kolom yang melebihi 2 KB; baris-baris kecil, teks pendek, dan halaman indeks di tabel bisnis umum hampir tidak dikompresikan sama sekali.

  AnyDB melakukan kompresi bertingkat secara utuh berdasarkan blok data pada tabel dan indeks (lapisan hot memakai LZ4, lapisan warm/cold memakai `mzstd` dengan rasio kompresi lebih tinggi dan mendukung dictionary bersama), lalu ditulis ke disk menggunakan erasure coding (1,5× atau 1,25×); di backend pun hanya perlu sekali merge.

  Menggabungkan keunggulan rasio kompresi dan erasure coding: bahkan jika beban kerja didominasi teks besar (yang sudah memicu kompresi TOAST di PostgreSQL), total penggunaan hard disk umumnya hanya sepertiga hingga seperlima dari tiga replika konvensional; jika didominasi baris kecil dan banyak indeks, penggunaan hard disk bahkan bisa turun ke seperlima hingga sepersepuluh.

### Melewati Batas Single Database, Skal Horisontal Mulus

- Mulai sangat ringan, lonjakan trafik tanpa migrasi database:

  AnyDB secara arsitektural dibangun di atas penyimpanan shard terdistribusi.

  Mikro-database yang dibuat secara kasual akan berekspansi otomatis melampaui shard dan node saat trafik melonjak, tanpa perlu downtime untuk splitting atau migrasi lintas engine.

- Lapisan komputasi stateless:

  Seluruh data persisten disimpan di lapisan penyimpanan objek; node komputasi lokal hanya menyimpan cache percepatan yang bisa dibuang kapan saja.

  Node komputasi dapat ditambah/dikurangi kapan saja sesuai beban trafik; bahkan jika crash tak terduga, tidak perlu menyelamatkan disk lokal—setelah lease (default 15 detik, dapat dikonfigurasi) kadaluarsa, node lain otomatis mengambil alih, dengan nol kehilangan transaksi yang sudah ter-commit.

- Mendukung hot scaling:

  Node penyimpanan dan pool penyimpanan mendukung ekstensi online tanpa downtime—tidak perlu shutdown, migrasi database, atau rekonstruksi data lama.

  Misalnya, saat awal menggunakan 3 mesin untuk membangun pool penyimpanan `2+1`, setelah data bertumbuh dan menambah mesin baru, Anda bisa langsung mem-mount pool baru dengan rasio `8+2` yang lebih hemat ruang—cukup naikkan bobot pool baru agar data yang datang otomatis mengalir ke pool tersebut.

  Jika perlu mengundurkan mesin lama, turunkan bobot pool lama menjadi 0; backend secara otomatis akan membatasi laju untuk memindahkan data lama ke pool baru sambil memberi jalan bagi baca/tulis online, dan setelah selesai pool lama dapat dipensiunkan dengan aman.

- Pemisahan merge latar dan kueri online:

  Operasi merge data dan garbage collection yang berat di disk dapat dipisahkan ke mesin murah independen yang berjalan asinkron—tidak merebut daya komputasi atau bandwidth disk dari query online, sehingga latensi tetap stabil di bawah konkurensi tinggi.

### Runtime In-house dan Hibernasi Koneksi

- Runtime asinkron dan pustaka jaringan in-house:

  Berlapis di atas [hio](https://atomgit.com/anydb/hio) yang dikembangkan sendiri, mencakup secara lengkap penjadwalan asinkron, I/O file, serta stack jaringan TCP, UDP, TLS, HTTP, dan QUIC. Di Linux, `io_uring` diaktifkan secara default dengan kompatibilitas otomatis ke `epoll`.

  Adopsi arsitektur satu thread per core: worker thread terikat satu-ke-satu dengan core CPU, setiap core memiliki event loop dan pool memori eksklusif, sehingga menghilangkan kontesi lock lintas core dan konteks switch pada jalur hot.

  Dalam perbandingan 11 perangkat keras lintas platform dan 103 skenario benchmark, rata-rata akselerasi ×1,4 dibanding runtime asinkron Rust yang umum digunakan.

- Jutaan koneksi idle hampir tidak memakan memori:

  Pengujian di Linux menunjukkan 20.000 koneksi TCP idle hanya mengonsumsi 311,2 KiB memori heap, setara 15 byte per koneksi.

  Setelah koneksi idle, sistem melepaskan buffer baca/tulis dan konteks eksekusinya, menyisakan hanya penanda kecil pada port pendengar—tidak lagi menguras memori secara sia-sia.

  Untuk koneksi yang lama tidak aktif, status sesi dikemas lebih rapat secara terpusat; memori fisik yang kosong akan dirapikan secara berkala dan dikembalikan ke sistem operasi.

  Saat klien mengirim permintaan baru, sistem langsung membangunkan dan memulihkan konteks—tanpa dampak yang dirasakan oleh aplikasi bisnis.

## Coba Cepat

Jalankan instance single-node dengan volume persisten hanya dengan satu perintah Docker (ganti kata sandi dengan password Anda):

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

Untuk pengembangan lokal, health check, dan orkestrasi Compose, lihat [Lingkungan Pengembangan](./deploy/dev.md); instalasi binari bare-metal produksi dan kluster high-availability, lihat [Kluster Produksi](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` hanya digunakan untuk mengatur kata sandi default PostgreSQL; jika Anda perlu menginisialisasi kunci akses penyimpanan objek S3 secara bersamaan, silakan lihat [Inisialisasi dan Manajemen Kredensial](./deploy/init.md).

## Navigasi Dokumentasi

- [Tinjauan Arsitektur](./arch/overview.md): penentuan posisi berlapis full-stack, tata kelola multi-tenant, dan mekanisme integrasi antar lapisan dalam satu proses.
- [Lapisan Penyimpanan Objek](./arch/storage.md): kompatibilitas protokol S3, erasure code, kompresi berlapis, penambahan kapasitas secara panas, perutean konsensus, dan penulisan langsung ke disk mentah.
- [Lapisan Database Relasional](./arch/db.md): kompatibilitas PostgreSQL, mesin key-value untuk penyimpanan berorientasi objek, cache dua tingkat, komputasi stateless, dan transaksi terdistribusi.
- [Waktu Jalan Fungsi dan Layanan Ekstensi](./arch/runtime.md): waktu jalan fungsi `workerd` yang tertanam, tugas terjadwal terdistribusi, email, sertifikat, dan resolusi nama domain.
- [Lingkungan Pengembangan](./deploy/dev.md): startup cepat satu node dengan Docker, verifikasi persistensi, manajemen multi-organisasi, dan orkestrasi Compose.
- [Klaster Produksi](./deploy/cluster.md): paket instalasi biner Linux dan penerapan systemd, ketersediaan tinggi tiga node, serta klaster dengan pemisahan penyimpanan dan komputasi.
- [Inisialisasi dan Manajemen Kredensial](./deploy/init.md): kata sandi untuk satu mesin, inisialisasi semua mesin (kunci PostgreSQL dan S3), serta pemulihan administrator root.
- [Pembagian tugas control plane dan token](./deploy/control.md): Pembagian tugas antara basis data dan antarmuka HTTP, otorisasi peran bawaan, dan model token terpadu.
- [Aktivasi dan Izin PostgreSQL](./pg/provision.md): manajemen multi-organisasi dan multi-database, otorisasi peran, serta ekstensi bawaan.
- [Provisioning dan otorisasi Valkey](./valkey/provision.md), mencakup [koneksi dan baca-tulis](./valkey/usage.md), [eksekusi skrip Lua](./valkey/lua.md), [replika read-only](./valkey/replica.md), dan [kueri penggunaan](./valkey/metering.md).
- [Aktivasi dan Penerapan Penyimpanan Objek](./storage/provision.md): pool penyimpanan, kunci akses, akses klien, dan penambahan kapasitas secara online.
- [Aktivasi dan Penerapan Waktu Jalan Fungsi](./fn/provision.md): merilis fungsi, pemanggilan pemicu, dan pengikatan dalam proses.
- [Referensi Konfigurasi](./deploy/config.md): penjelasan lengkap file `node.nt`, file `.nt` untuk setiap peran opsional, serta variabel lingkungan.
- [Resolusi Nama Domain](./dns/provision.md): zona otoritatif dan record, serta pembuatan record email secara dinamis.
- [Otomatisasi Sertifikat](./cert/provision.md): penerbitan dan perpanjangan otomatis melalui ACME, pemuatan panas, serta pengiriman ke beberapa endpoint.
- [Layanan Email](./mail/provision.md): mengaktifkan domain email, DKIM, perutean dan penerusan, serta akun pengirim email.

## Bangun dari kode sumber

Jika Anda ingin mengurangi ukuran biner berdasarkan peran atau berpartisipasi dalam pengembangan kernel, Anda dapat langsung mengklon repositori sumber terbuka `anydb` untuk membangunnya (pasang terlebih dahulu toolchain Rust dan [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Ambil workerd versi terkunci secara independen (diperlukan untuk menyelesaikan dependensi ruang kerja aplikasi)
./sync.js

# Bangun server (anydbd) dan alat baris perintah (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Pembuatan default sudah mencakup kemampuan PostgreSQL, S3, penyimpanan objek, key-value terdistribusi, konsensus, tugas terjadwal, resolusi nama domain, dan email, sehingga tidak perlu menginstal Bazel. Jika Anda ingin menyertakan waktu jalan fungsi serverless (`workerd`), instal Bazel lalu aktifkan fitur `worker_workerd`.

Contoh build terpisah berdasarkan peran:

```sh
# Hanya bangun fondasi penyimpanan (object, key-value, konsensus, dan compaction)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Hanya bangun gateway PostgreSQL dan S3
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Jika Anda ingin berpartisipasi dalam pengembangan dan menjalankan suite pengujian, jalankan `./init.sh` untuk menginstal skrip pengembangan bersama, lalu jalankan `./test.sh`; sebelum membangun, Anda juga dapat menggunakan `./sync.js --dry-run` untuk memeriksa direktori ruang kerja terlebih dahulu. Untuk informasi lebih lanjut tentang verifikasi ruang kerja, pengujian berdasarkan modul, dan pembuatan luring, lihat [Pembuatan dan Pengujian dalam Satu Repositori](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Repositori Terkait dan Bacaan Lanjutan

- [Citra Resmi Docker Hub](https://hub.docker.com/r/anydb/anydb): Citra prebuilt arsitektur ganda Linux AMD64 dan ARM64.
- [Orkestrasi Container dan Lingkungan Pengembangan Sekali Klik](https://github.com/anydb-run/docker): Orkestrasi pengembangan node tunggal dan basis data ganda, lingkungan pembanding PostgreSQL native, dan konsol web.
- [Suite Uji Kompatibilitas](https://atomgit.com/anydb/compat): Verifikasi kompatibilitas end-to-end untuk driver riil dan aplikasi open source.
- [Workspace Penilaian Performa](https://atomgit.com/anydb/bench): Uji benchmark beban campuran YCSB, TPC-H, dan penyimpanan objek.
