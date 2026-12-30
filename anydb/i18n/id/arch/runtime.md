# Runtime Fungsi dan Layanan Ekstensi

Di atas fondasi penyimpanan objek dan database relasional, AnyDB mengintegrasikan runtime fungsi serverless, tugas terjadwal terdistribusi, serta infrastruktur komunikasi dan nama domain yang umum di backend website dalam satu proses yang sama.

## Lapisan Runtime Fungsi Serverless

Mengintegrasikan engine open-source Cloudflare [workerd](https://github.com/cloudflare/workerd) sebagai runtime fungsi serverless, mendukung eksekusi langsung kode JavaScript dan WebAssembly, memungkinkan agen dan pengembang menempatkan logika bisnis langsung di samping data.

- Koneksi langsung dalam proses yang sama ke database, penyimpanan objek, dan email:

  Fungsi berjalan di dalam sistem layanan AnyDB yang sama, dan melalui binding bawaan dapat langsung mengakses database organisasi (hanya-baca atau baca-tulis), bucket penyimpanan objek, serta kemampuan pengiriman email.

  Kode bisnis tidak perlu lagi merangkai string koneksi eksternal dan tumpukan kunci API pihak ketiga, serta menghilangkan latensi tambahan melintasi gerbang jaringan eksternal.

  Juga menyediakan manajemen kunci enkripsi, permintaan `fetch` standar, dan pengendalian kebijakan jaringan keluar.

- Publikasi atomik dan pemicu peristiwa transaksi:

  Paket kode dipublikasikan dan dibalik secara atomik berdasarkan daftar versi; saat deployment, konfigurasi tugas terjadwal terkait disinkronkan secara otomatis.

  Mekanisme pemicu peristiwa bawaan berbasis outbox transaksi database: saat bisnis menulis ke database, peristiwa pemicu didaftarkan dalam transaksi yang sama, memastikan konsistensi ketat antara komitmen data dan pemicuan fungsi; kegagalan pengiriman diulang otomatis dengan backoff eksponensial.

- Isolasi multi-tenant dan pengaman sumber daya:

  Berjalan di atas sandbox isolasi V8, mengontrol jumlah instance konkuren per core, serta membatasi memori per instance (default 64 MB) dan timeout eksekusi tunggal (default 30 detik) untuk mencegah skrip anomali yang melumpuhkan node.

## Lapisan Tugas Terjadwal

Lapisan penjadwalan terpadu yang dibangun di atas fondasi key-value terdistribusi; satu mesin secara bersamaan mencakup tugas periodik database dan bangun terjadwal fungsi serverless, tanpa perlu deployment sistem penjadwal eksternal secara terpisah.

- Kompatibel dengan `pg_cron` dan penjadwalan lintas layanan:

  Kompatibel secara native dengan `pg_cron` 1.6 di dalam database; tugas periodik dan tugas terjadwal sekali jalan dapat dikelola dengan SQL standar, serta riwayat eksekusi dapat dikueri.

  Mesin penjadwal yang sama juga dapat memicu fungsi serverless atau alur peristiwa sesuai jadwal, cocok untuk pembersihan data berkala, kompilasi laporan terjadwal, serta bangun terjadwal agen.

- Pencegahan eksekusi ganda terdistribusi dan pemulihan kegagalan otomatis:

  Status penjadwalan dipersistenkan di shard key-value terdistribusi, dikombinasikan dengan epoch fence shard dan lease tugas (default 30 detik) untuk klaim eksekusi.

  Setiap tugas yang jatuh tempo hanya diklaim sekali oleh node master sah pada titik waktu yang sama; jika node eksekusi mati di tengah jalan, setelah lease kadaluarsa node lain secara otomatis mengambil alih, sehingga tidak ada tugas yang terlewat maupun dieksekusi ganda.

- Bangun berdasar peristiwa dan pengendalian konkurensi:

  Loop penjadwalan tertidur dan terbangun secara presisi sesuai waktu kedaluwarsa tercepat, serta merespons segera saat penulisan tugas baru atau perpindahan shard, guna menghindari konsumsi CPU akibat polling kosong berfrekuensi tinggi; di saat yang sama, jumlah konkurensi maksimum per mesin dibatasi untuk mencegah pemicu terpusat yang melumpuhkan sistem hilir.

## Email, Sertifikat, dan Resolusi Domain

Dikembangkan untuk skenario "peluncuran situs web lengkap dalam satu kalimat", cukup diaktifkan sesuai kebutuhan untuk melengkapi infrastruktur jaringan dan komunikasi yang umum digunakan di backend situs web, dengan berbagi sistem penyimpanan dan hak akses multi-tenant yang sama:

- Layanan email: kemampuan penerimaan email masuk dan pengiriman email keluar dapat diaktifkan sesuai kebutuhan, serta didukung integrasi dengan fungsi serverless untuk pemrosesan email.
- Otomatisasi sertifikasi: validasi, penyimpanan, dan distribusi sertifikat TLS domain secara terpusat untuk menyederhanakan operasional HTTPS multi-domain.
- Resolusi domain otoritatif: layanan resolusi domain otoritatif UDP/TCP bawaan yang bekerja bersama basis data dan penyimpanan objek untuk menyelesaikan hosting situs secara terpadu.

## Langkah Berikutnya

- [Ringkasan Arsitektur](./overview.md): meninjau struktur berlapis, tata kelola multi-tenant, dan mekanisme integrasi antar-lapis.
- [Lingkungan Pengembangan](../deploy/dev.md): peluncuran cepat node tunggal menggunakan Docker untuk pengalaman langsung.
- [Referensi Konfigurasi](../deploy/config.md): lihat dokumentasi konfigurasi `worker.nt`, `cron.nt`, `mail.nt`, dan `dns.nt`.
- [Provisioning dan Deployment Runtime Fungsi](../fn/provision.md): penerbitan fungsi, konfigurasi ekspresi penjadwalan, dan manajemen kunci.
- [Resolusi Domain](../dns/provision.md): zona otoritatif, record, dan record sintesis dinamis.
- [Otomatisasi Sertifikat](../cert/provision.md): penerbitan dan perpanjangan otomatis serta hot-reload tanpa restart.
- [Layanan Email](../mail/provision.md): aktivasi layanan email, verifikasi domain, dan konfigurasi akun routing.
