# Muat Dinamik dan Tolakan Pelbagai Titik Hujung

Selepas pengeluaran atau pembaharuan sijil selesai, AnyDB akan mengedarkan sijil secara automatik kepada perkhidmatan dalaman dan nod tepi luaran, sekali gus mengelakkan salinan manual kunci sulit atau pemulakan semula proses dalam talian.

## Perkaitan Tanpa Pemulakan Semula Bersama Perkhidmatan E-mel

Perkhidmatan e-mel AnyDB (`465` TLS tersirat dan `587` STARTTLS tersurat) membaca sijil dan kunci sulit yang disimpan secara disulitkan terus daripada jadual sistem `anydb.tls_cert_store`:

- Selepas aliran automatik sijil melengkapkan pengeluaran atau pembaharuan, sijil terkini akan ditulis ke dalam `anydb.tls_cert_store`.
- Perkhidmatan e-mel akan memuatkan secara dinamik secara automatik setelah mengesan kemas kini versi sijil; sambungan dalam talian tidak perlu disekat dan proses tidak perlu dimulakan semula.
- Jika perlu menulis sijil secara manual atau melalui paip luaran, anda juga boleh memanggil antarmuka port pengurusan `POST /api/v1/tls-cert/upsert` (versi akan datang akan turut menyediakan fungsi SQL disulitkan, lihat [Perbahagian Pelan Kawalan dan Tolen](../deploy/control.md)).

## Pengikatan CDN Awan dan Tolakan TCP

- Pengikatan CDN: Apabila sijil ditambah atau dikemas kini, pemicu akan menjana tugas generasi baharu bagi semua pengikatan CDN yang aktif, menyokong penyegerakan sijil automatik serta pembersihan sijil awan yang tamat tempoh setiap hari untuk Aliyun CDN / ESA, Cloudflare SaaS dan Tencent EdgeOne.
- Tolakan TCP: Menyokong penghantaran sijil ke titik hujung sasaran luaran yang dikonfigurasikan; apabila sasaran diaktifkan atau sijil dikemas kini, pemicu `anydb.invoke('/cert/push')` akan membangunkan aliran tolakan secara automatik.

## Amaran dan Penyemakan Kerosakan

- Setelah tugas pengeluaran, tolakan atau pembersihan harian kehabisan percubaan semula, rekod akan ditulis ke `ops.err_log` dan pemicu `anydb.invoke('/cert/alert')` akan membangunkan fungsi amaran untuk menghantar pemberitahuan.
- Sekiranya fungsi secara sementara tidak boleh digunakan, tugas imbasan berkala `cert-scan` yang telah didaftarkan akan secara automatik mengambil alih tugas yang tertunggak setelah fungsi dipulihkan.
- Gagal yang berkaitan dengan penyampaian pemicu itu sendiri atau rekod pemutus anti-kitaran boleh disemak mengikut [Pemicu Memanggil Fungsi](../fn/trigger.md) dalam `anydb.trigger_error`.

## Langkah Seterusnya

- [Pengaktifan dan Penggandaan](./provision.md): Semak semula langkah penggandaan jadual status sijil, pemicu dan tugas berkala.
- [Pengaktifan E-mel dan Pengesahan Domain](../mail/provision.md): Gunakan sijil domain yang telah sedia secara automatik untuk mengaktifkan penghantaran dan penerimaan e-mel disulitkan.
