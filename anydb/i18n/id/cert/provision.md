# Aktivasi dan Pengerahan

Modul otomatisasi sertifikat AnyDB dibangun di atas 'tabel status database + pemicu SQL + pemindaian terjadwal + runtime fungsi' untuk mengotomatiskan penerbitan dan perpanjangan secara menyeluruh, serta menuliskan sertifikat ke `anydb.tls_cert_store` agar dapat dimuat secara hot-load tanpa restart pada layanan email dan database.

Sumber kode modul berada di `proto/cert/`. Seluruh status alur dipersistensi di tabel database dan tidak bergantung pada memori untuk menyimpan status tugas, sehingga dapat dipulihkan secara otomatis setelah proses di-restart.

## Komposisi dan Ketergantungan

- `pg_cron`: setelah `cron.nt` diaktifkan, gunakan tugas terjadwal untuk membangkitkan pemindaian penuh secara berkala (`worker:///cert/scan`).
- Runtime fungsi: aktifkan `worker.nt`, kerahkan fungsi otomatisasi sertifikat, dan hubungkan ke database.
- Antarmuka DNS domain: mendukung pembacaan, penulisan, dan pembersihan otomatis catatan `TXT` verifikasi ACME `DNS-01` melalui API DNS cloud dari Alibaba Cloud, Huawei Cloud, dan Tencent Cloud.

## Langkah Pengerahan

1. Impor skrip inisialisasi di bawah `proto/cert/sql/` pada database target (pembuatan tabel, fungsi status, pemicu, dan tugas pemindaian terjadwal).
   - Pemicu membangkitkan fungsi melalui `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')`. Lihat detail di [Pemicu Memanggil Fungsi](../fn/trigger.md).
   - Skrip tugas terjadwal `50_cron.sql` mendaftarkan tugas pemindaian per menit:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Kerahkan fungsi otomatisasi sertifikat (`proto/cert/package/worker/`), pastikan jalur yang digunakan `anydb.invoke` dipetakan ke satu entri fungsi yang sama, dan konfigurasikan kunci fungsi sesuai [Aktivasi dan Pengerahan](../fn/provision.md) (kredensial DNS cloud dan kunci akun ACME disimpan melalui enkripsi amplop dan tidak ditulis ke paket kode).
3. Daftarkan domain yang memerlukan pengelolaan sertifikat otomatis beserta akun DNS-nya pada tabel status `cert.*`.

`proto/cert/deploy.js` telah mengemas alur impor SQL dan pengerahan fungsi di atas, dan dapat langsung digunakan sebagai referensi entri pengerahan otomatis.

## Mesin Status Penerbitan dan Pembersihan

- Penerbitan sertifikat: secara berurutan melewati pembuatan pesanan baru, menunggu tantangan DNS aktif, polling pesanan ACME, pengajuan CSR, dan penyimpanan sertifikat; saat gagal, masuk ke backoff eksponensial, setelah retry habis tulis ke `ops.err_log` dan aktifkan fungsi peringatan.
- Pembersihan tantangan DNS: catatan verifikasi secara otomatis masuk ke antrean pembersihan setelah kedaluwarsa; sebelum mengubah DNS, verifikasi dulu catatan kepemilikan untuk menghindari penghapusan salah pada catatan `TXT` yang tidak dikelola sistem ini.

## Langkah Berikutnya

- [Hot-load dan Push Multi-Target](./sync.md): pahami bagaimana sertifikat dimuat secara hot-load ke layanan email dan didorong ke CDN cloud atau target TCP.
- [Aktivasi Email dan Verifikasi Domain](../mail/provision.md): gunakan ulang sertifikat TLS yang sudah diterbitkan otomatis pada layanan email.
