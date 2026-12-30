# Runtime Fungsi dan Perkhidmatan Sambaungan

Di atas asas storan objek dan pangkalan data relasional, AnyDB mengintegrasikan runtime fungsi tanpa pelayan, tugas jadual agihan, serta infrastruktur komunikasi dan nama domain yang lazim digunakan di belakang laman web, kesemuanya dalam proses yang sama.

## Lapisan Runtime Fungsi Tanpa Pelayan

Mengintegrasikan enjin sumber terbuka [workerd](https://github.com/cloudflare/workerd) oleh Cloudflare sebagai runtime fungsi tanpa pelayan, menyokong larian JavaScript dan kod WebAssembly secara langsung, membolehkan ejen dan pembangun memasang logik perniagaan terus bersebelahan dengan data.

- Sambungan terus dalam proses yang sama ke pangkalan data, storan objek dan e-mel:

  Fungsi berjalan dalam sistem perkhidmatan AnyDB yang sama; melalui pengikatan terbina dalam, boleh terus mengakses pangkalan data organisasi ini (sahaja baca atau baca-tulis), tong storan objek dan keupayaan penghantaran e-mel.

  Kod perniagaan tidak lagi perlu merangka rantaian sambungan luaran dan sekumpulan kekunci API pihak ketiga, sekaligus menjimatkan kelewatan tambahan melalui pintu gegat rangkaian luar.

  Secara serentak menyediakan pengurusan kekunci penyulitan, permintaan `fetch` piawai dan kawalan dasar rangkaian keluar.

- Penerbitan atomik dan pencetus peristiwa transaksi:

  Pakej kod diterbitkan dan ditukar secara atomik melalui manifest versi; semasa pemasangan, tetapan tugas jadual yang berkaitan diselaraskan secara automatik.

  Mekanisme pencetus peristiwa berasaskan peti keluar transaksi pangkalan data terbina dalam: semasa perniahanan menulis ke pangkalan data, peristiwa pencetus didaftarkan dalam transaksi yang sama, menjamin konsistensi ketat antara pengesahan data dan pencetus fungsi; kegagalan penghantaran akan dicuba semula secara automatik dengan undur eksponen.

- Pengasingan pelbagai penyewa dan pengawalan sumber:

  Berjalan dalam sandaran pengasingan V8, kawalan bilangan contoh serentak mengikut teras, serta had ke atas memori per contoh (lalai 64 MB) dan tamat masa setiap larian (lalai 30 saat) untuk mencegah skrip luar biasa daripada merosakkan nod.

## Lapisan Tugas Jadual

Lapisan penjadualan terpadu yang dibina di atas asas kekunci-nilai agihan; satu enjin merangkumi tugas berkala pangkalan data dan rangsangan berkala fungsi tanpa pelayan, tanpa perlu memasang sistem jadual luaran secara berasingan.

- Serasi `pg_cron` dan penjadualan rentang perkhidmatan:

  Serasi `pg_cron` 1.6 secara asli dalam pangkalan data; tugas berkala dan tugas jadual sekali sahaja boleh diurus melalui SQL piawai, dan sejarah larian boleh dipautan.

  Enjin penjadualan yang sama juga boleh mencetuskan fungsi tanpa pelayan atau aliran peristiwa secara langsung mengikut jadual, sesuai untuk pembersihan data berkala, agregat laporan menjadual dan pembangkitan agen menjadual.

- Pencegahan eksekusi duplikat terpelindar dan pemulihan sendiri:

  Keadaan penjadualan dikalkekkan dalam pecahan kunci-nilai terpelindar, digabungkan dengan pagar era pecahan dan sewa tugasan (lalai 30 saat) untuk menuntut pelaksanaan.

  Setiap tugasan yang telah sampai tempohnya hanya dituntut sekali oleh nod primer sah pada masa yang sama; jika nod pelaksanaan rosak di tengah jalan, selepas tempoh sewa tamat, nod lain akan mengambil alih secara automatik, memastikan tiada larian terlepas dan tiada eksekusi berkali-kali.

- Pembangkitan didorong peristiwa dan kawalan serangkai:

  Gelung penjadualan tidur dan bangun dengan tepat mengikut masa tamat terawal, bertindak balas segera apabila tugas baharu ditulis atau pecahan bertukar, mengelakkan pengimbasan kosong berfrekuensi tinggi yang menggunakan CPU; pada masa yang sama, hadkan jumlah serangkai maksimum bagi setiap mesin, mencegah pencetus berpusat daripada membebankan perkhidmatan hiliran.

## E-mel, Sijil dan Penyelesaian Nama Domain

Untuk senario "lancarkan tapak web lengkap dalam satu ayat", aktifkan mengikut keperluan untuk melengkapkan infrastruktur rangkaian dan komunikasi yang biasa digunakan di bahagian belakang tapak web, berkongsi sistem storan dan kebenaran pelbagai penyewa yang sama:

- Perkhidmatan e-mel: Aktifkan keupayaan penerimaan e-mel masuk dan penghantaran e-mel keluar mengikut keperluan, dan menyokong pengintegrasian dengan fungsi tanpa pelayan untuk memproses e-mel.
- Pengenalan sijil automatik: Pengesahan, penyimpanan dan pengedaran sijil TLS domain secara berpusat, memudahkan operasi HTTPS pelbagai domain.
- Penyelesaian nama domain berkuasa: Perkhidmatan penyelesaian nama domain berkuasa UDP/TCP terbina dalam, digabungkan dengan pangkalan data dan storan objek untuk penghosnan tapak secara menyeluruh.

## Langkah Seterusnya

- [Gambaran Keseluruhan Seni Bina](./overview.md): Imbas semula struktur berlapis, tadbir pelbagai penyewa dan mekanisme pengintegrasian antara lapisan.
- [Persekitaran Pembangunan](../deploy/dev.md): Lancarkan pengalaman nod tunggal dengan pantas menggunakan Docker.
- [Rujukan Fail Konfigurasi](../deploy/config.md): Lihat penerangan konfigurasi bagi `worker.nt`, `cron.nt`, `mail.nt` dan `dns.nt`.
- [Perolehan dan Pelakuran Runtime Fungsi](../fn/provision.md): Terbitan fungsi, pengkonfigurasian ungkapan jadual dan pengurusan kunci.
- [Penyelesaian Nama Domain](../dns/provision.md)：Zon berkuatkuasa, rekod dan rekod sintesis dinamik.
- [Automasi Sertifikat](../cert/provision.md)：Pengisuan dan pembaharuan automatik serta muatan panas tanpa pemulakan semula.
- [Perkhidmatan Mel](../mail/provision.md)：Pembukaan perkhidmatan mel, pengesahan nama domain dan konfigurasi akaun penghalaan.
