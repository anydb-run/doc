# Pengaktifan dan Pemasangan

Modul automasi sijil AnyDB berdasarkan 'jadual keadaan pangkalan data + pencetus SQL + pengimbasan berjadual + masa laksana fungsi' melaksanakan penandatanganan dan lanjutan automatik sepenuhnya, serta menulis sijil ke dalam `anydb.tls_cert_store` untuk muatan panas tanpa penghidupan semula pada perkhidmatan e-mel dan pangkalan data.

Kod sumber modul terletak di `proto/cert/`, keadaan proses sepenuhnya dipertabalkan dalam jadual pangkalan data, tidak bergantung pada memori untuk menyimpan keadaan tugasan, dan boleh dipulihkan secara automatik selepas proses dihidupkan semula.

## Komponen dan Ketergantungan

- `pg_cron`: Setelah `cron.nt` diaktifkan, gunakan tugasan berjadual untuk meransang pengimbasan penuh secara berkala (`worker:///cert/scan`).
- Masa laksana fungsi: Aktifkan `worker.nt`, pasang fungsi automasi sijil dan hubungkan pangkalan data.
- Antara muka DNS domain: Menyokong pembacaan, penulisan dan pembersihan rekod `TXT` pengesahan ACME `DNS-01` secara automatik melalui API DNS awan Alibaba Cloud, Huawei Cloud, dan Tencent Cloud.

## Langkah Pemasangan

1. Importkan skrip penginisialian di bawah `proto/cert/sql/` ke dalam pangkalan data sasaran (pembinaan jadual, fungsi keadaan, pencetus dan tugasan pengimbasan berjadual).
   - Pencetus meransang fungsi melalui `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')`, lihat [Pencetus Memanggil Fungsi](../fn/trigger.md).
   - Skrip tugasan berjadual `50_cron.sql` akan mendaftarkan tugasan pengimbasan setiap minit:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Pasang fungsi automasi sijil (`proto/cert/package/worker/`), pastikan laluan yang digunakan oleh `anydb.invoke` dipetakan ke pintu masuk fungsi yang sama, dan konfigurasi kunci fungsi mengikut [Pengaktifan dan Pemasangan](../fn/provision.md) (kredensial DNS awan dan kunci akaun ACME disimpan melalui penganjiran sampul, tidak ditulis dalam pek kod).
3. Daftarkan domain yang memerlukan pengurusan sijil automatik dan akaun DNS yang sepadan dalam jadual keadaan `cert.*`.

`proto/cert/deploy.js` telah membungkus proses import SQL dan pemasangan fungsi di atas, dan boleh terus dirujuk sebagai titik masuk pemasangan automatik.

## Mesin Keadaan Penandatanganan dan Pembersihan

- Penandatanganan sijil: Melalui peringkat baru order, menunggu cabaran DNS berkuat kuasa, pengulangan order ACME, hantar CSR dan simpan sijil; apabila gagal, masuk ke undur eksponen, setelah percubaan habis, tulis ke `ops.err_log` dan rangsangkan fungsi amaran.
- Pembersihan cabaran DNS: Rekod pengesahan secara automatik masuk ke barisan pembersihan apabila tamat tempoh; sebelum memodifikasi DNS, semak rekod pemilikan dahulu untuk mengelakkan pemadaman salah rekod `TXT` yang tidak diuruskan oleh sistem ini.

## Langkah Seterusnya

- [Muatan Panas dan Penambahan ke Pelbagai Hujung](./sync.md): Fahami cara sijil dimuatkan secara panas ke perkhidmatan e-mel serta dihantar ke CDN awan atau sasaran TCP.
- [Pengaktifan E-mel dan Pengesahan Domain](../mail/provision.md): Gunakan semula sijil TLS yang telah ditandatangani secara automatik dalam perkhidmatan e-mel.
