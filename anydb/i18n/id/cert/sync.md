# Hot Loading dan Distribusi Multi-Endpoint

Setelah penerbitan atau perpanjangan sertifikat selesai, AnyDB akan secara otomatis mendistribusikan sertifikat ke layanan internal dan node edge eksternal, sehingga tidak perlu menyalin kunci privat secara manual atau mengaktifkan ulang proses produksi.

## Integrasi Tanpa Restart dengan Layanan Email

Layanan email AnyDB (`465` TLS implisit dan `587` STARTTLS eksplisit) membaca langsung sertifikat dan kunci privat yang disimpan terenkripsi dari tabel sistem `anydb.tls_cert_store`:

- Setelah alur otomasi sertifikat menyelesaikan penerbitan atau perpanjangan, sertifikat terbaru ditulis ke `anydb.tls_cert_store`.
- Layanan email mendeteksi pembaruan versi sertifikat lalu melakukan hot loading secara otomatis; koneksi produksi tidak perlu terputus dan tidak ada restart proses yang diperlukan.
- Jika perlu menulis sertifikat secara manual atau melalui pipeline eksternal, Anda juga dapat memanggil antarmuka port manajemen `POST /api/v1/tls-cert/upsert` (versi mendatang akan menyediakan fungsi SQL terenkripsi secara serentak, lihat [Pembagian Peran Control Plane dan Token](../deploy/control.md)).

## Pengikatan CDN Cloud dan Push TCP

- Pengikatan CDN: Saat sertifikat baru ditambahkan atau diperbarui, trigger akan menghasilkan tugas generasi baru untuk semua pengikatan CDN yang diaktifkan, mendukung sinkronisasi otomatis sertifikat ke Alibaba Cloud CDN / ESA, Cloudflare SaaS, dan Tencent Cloud EdgeOne, serta pembersihan sertifikat cadangan yang kedaluwarsa secara harian.
- Push TCP: Mendukung pengiriman sertifikat ke endpoint target eksternal yang telah dikonfigurasi; saat target diaktifkan atau sertifikat diperbarui, alur push akan diaktifkan secara otomatis melalui trigger `anydb.invoke('/cert/push')`.

## Alert dan Pemecahan Masalah

- Setelah tugas penerbitan, push, atau pembersihan harian kehabisan percobaan ulang, hasilnya ditulis ke `ops.err_log` dan trigger `anydb.invoke('/cert/alert')` mengaktifkan fungsi alert untuk mengirim notifikasi.
- Jika fungsi sementara tidak tersedia, tugas pemindaian terjadwal `cert-scan` yang terdaftar akan otomatis mengambil alih tugas tertunda setelah fungsi pulih.
- Catatan kegagalan yang terkait dengan pengiriman trigger itu sendiri atau mekanisme pemutus sirkuit anti-loop dapat ditelusuri melalui [Trigger Memanggil Fungsi](../fn/trigger.md) pada `anydb.trigger_error`.

## Langkah Berikutnya

- [Provisioning dan Pemasangan](./provision.md): Tinjau kembali langkah penyiapan tabel status sertifikat, trigger, dan tugas terjadwal.
- [Provisioning Email dan Verifikasi Domain](../mail/provision.md): Gunakan sertifikat domain yang telah siap otomatis untuk mengaktifkan pengiriman dan penerimaan pesan terenkripsi.
