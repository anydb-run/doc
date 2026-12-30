# Gambaran Arsitektur

AnyDB mengintegrasikan protokol akses, runtime fungsi, database relasional, dan penyimpanan objek erasure code ke dalam satu basis proses, lalu memecahnya menjadi node peran yang dapat diskalakan secara independen sesuai kebutuhan.

```mermaid
flowchart TD
  subgraph app["Runtime Fungsi dan Layanan Ekstensi"]
    direction LR
    WEB["DNS / Sertifikat / Email<br>Dioaktifkan sesuai kebutuhan"]
    WK["Runtime Fungsi<br>workerd tertanam"]
    CRON["Jadwal Tugas<br>pg_cron / trigger"]
  end

  subgraph db["Lapisan Database dan Antarmuka"]
    direction LR
    PG["Protokol PostgreSQL<br>pgvector / pencarian teks penuh"]
    KV["Kunci-nilai terdistribusi dan transaksi<br>LSM / cache hybrid dua tingkat"]
    S3["Gerbang Objek S3<br>9000"]
  end

  subgraph obj["Lapisan Penyimpanan Objek"]
    direction LR
    OBJ[("Penyimpanan Objek Erasure Code<br> Kompresi berlapis / hot-scale online")]
    CON["Konsensus QuePaxa<br>Routing MementoHash"]
  end

  subgraph base["Mesin Inti Bawah"]
    direction LR
    HIO["Runtime asinkron hio<br>io_uring / binding core / hibernasi koneksi"]
    DISK["Media penyimpanan<br>Direktori lokal / NVMe mentah Linux"]
  end

  WEB --> WK
  CRON -. membangunkan .-> WK
  WK ==>|Baca-tulis SQL| PG
  WK ==>|Baca-tulis objek| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Anggota topologi .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Navigasi Dokumen Berlapis

- [Lapisan Penyimpanan Objek](./storage.md): Kompatibel dengan protokol S3, erasure code, kompresi berlapis, hot-scale, routing konsensus, dan penulisan langsung ke disk mentah.
- [Lapisan Database Relasional](./db.md): Kompatibel dengan PostgreSQL, mesin kunci-nilai berorientasi penyimpanan objek, cache dua tingkat, komputasi stateless, dan transaksi terdistribusi.
- [Runtime Fungsi dan Layanan Ekstensi](./runtime.md): Runtime fungsi `workerd` tertanam, tugas terjadwal terdistribusi, email, sertifikat, dan resolusi nama domain.

## Bagaimana Masing-masing Lapisan Terintegrasi

Berlapis tidak berarti banyak microservice saling meneruskan. AnyDB mengintegrasikan semua kemampuan menjadi satu kesatuan melalui dua mekanisme.

- Langsung dalam satu proses dan switching transparan antar-node:

  Saat deployment single-node, setiap lapisan dipanggil langsung dalam proses yang sama tanpa overhead serialisasi jaringan.

  Setelah dipecah menjadi banyak mesin, antarmuka yang sama otomatis beralih menjadi panggilan jaringan QUIC antar-node (default LAN bebas enkripsi + checksum CRC32C untuk menurunkan overhead, lintas jaringan publik mengaktifkan enkripsi dan autentikasi TLS mutual), logika lapisan atas tidak berubah.

- Pemangkasan sesuai kebutuhan dan orkestrasi peran berbasis direktori:

  Sisi server mendukung pemangkasan modul saat kompilasi sesuai kebutuhan; saat runtime cukup meletakkan file `.nt` yang sesuai di direktori konfigurasi untuk menentukan peran node lokal.

  Satu gambar yang sama dapat menjalankan node tunggal serba-kuat, atau dipecah menjadi node penyimpanan murni, node saksi konsensus, node penggabungan latar belakang, atau gerbang protokol stateless.

## Tata Kelola Multi-Tenant

Mekanisme multi-tenant yang seragam melintasi semua protokol memungkinkan organisasi dalam skala besar berbagi satu klaster secara aman.

- Isolasi ringan: ruang data dan izin dipisahkan per organisasi dan database; organisasi idle nyaris tidak menempati thread maupun memori yang tetap.
- Batas waktu dan kuota: mendukung pembatasan timeout empat tingkatan untuk organisasi, database, peran, dan sesi; kuota sumber daya PostgreSQL dan S3 diatur secara seragam.
- Pengukuran real-time: penggunaan komputasi, baca-tulis, dan penyimpanan terus dihitung per organisasi, memudahkan integrasi langsung dengan penagihan dan alokasi biaya.

## Langkah Berikutnya

- [Lapisan Penyimpanan Objek](./storage.md): Mendalami desain basis persistensi.
- [Lapisan Database Relasional](./db.md): Mendalami mekanisme transaksi terdistribusi dan cache.
- [Runtime Fungsi dan Layanan Ekstensi](./runtime.md): Mendalami runtime fungsi dan tugas terjadwal.
- [Lingkungan Pengembang](../deploy/dev.md): Menjalankan instance single-node dengan cepat di lokal menggunakan Docker.
