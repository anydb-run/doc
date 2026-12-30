# Gambaran Keseluruhan Seni Bina

AnyDB menyepadukan penyambungan protokol, runtime fungsi, pangkalan data relasi dan storan objek kod penghapusan dalam satu tapak proses yang sama, dengan pemisahan mengikut keperluan menjadi nod peranan yang boleh diperbesarkan secara bebas.

```mermaid
flowchart TD
  subgraph app["Runtime Fungsi dan Perkhidmatan Pengembangan"]
    direction LR
    WEB["DNS / Sijil / E-mel<br>Didupaktifkan mengikut keperluan"]
    WK["Runtime Fungsi<br>workerd terbina dalam"]
    CRON["Tugasan Bertetap<br>pg_cron / pencetus"]
  end

  subgraph db["Lapisan Pangkalan Data dan Antara Muka"]
    direction LR
    PG["Protokol PostgreSQL<br>pgvector / carian teks penuh"]
    KV["Kunci-nilai dan transaksi teragih<br>LSM / stor kitaran hibrid dua tahap"]
    S3["Gerbang Objek S3<br>9000"]
  end

  subgraph obj["Lapisan Storan Objek"]
    direction LR
    OBJ[("Storan objek kod penghapusan<br>Mampatan berstrata / pengbesaran hangat dalam talian")]
    CON["Konsensus QuePaxa<br>Pengarahan MementoHash"]
  end

  subgraph base["Enjin Dasar"]
    direction LR
    HIO["Runtime asinkron hio<br>io_uring / penguncian teras / hibernasi sambungan"]
    DISK["Medium storan<br>Direktori tempatan / NVMe mentah Linux"]
  end

  WEB --> WK
  CRON -. bangkitkan .-> WK
  WK ==>|Baca/tulis SQL| PG
  WK ==>|Baca/tulis objek| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. ahli topologi .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Navigasi Dokumen Berstrata

- [Lapisan Storan Objek](./storage.md)：Serasi protokol S3, kod penghapusan, mampatan berstrata, pengbesaran hangat, pengarahan konsensus dan penulisan terus ke cakera mentah.
- [Lapisan Pangkalan Data Relasi](./db.md)：Serasi PostgreSQL, enjin kunci-nilai berorientasikan storan objek, stor kitaran dua tahap, pengiraan tanpa keadaan dan transaksi teragih.
- [Runtime Fungsi dan Perkhidmatan Pengembangan](./runtime.md)：Runtime fungsi `workerd` terbina dalam, tugasan bertetap teragih, e-mel, sijil dan analisis nama domain.

## Cara Setiap Lapisan Disepadukan

Pembahagian berstrata tidak bermaksud pelbagai set perkhidmatan mikro saling mengalihkan. AnyDB menyepadukan semua keupayaan menjadi satu keseluruhan melalui dua mekanisme.

- Panggilan langsung dalam proses yang sama dan pertukaran lutsinar antara nod：

  Dalam penyahpakaian peranti tunggal, setiap lapisan dipanggil secara langsung dalam proses yang sama tanpa kos siri rangkaian.

  Setelah dipecahkan kepada beberapa buah mesin, set antara muka yang sama secara automatik beralih kepada panggilan rangkaian QUIC antara nod (tanpa pengekodan lalai dalam rangkaian dalaman + pengesahan CRC32C untuk mengurangkan kos, penyahkodan dan pengesahan TLS dua hala diaktifkan merentas rangkaian awam), logik peringkat atas tidak berubah.

- Pemotongan mengikut keperluan dan penyusunan peranan berasaskan direktori：

  Perkhidmatan pelayan menyokong pemotongan modul pada waktu pemarkaian mengikut keperluan; pada waktu laluan, hanya meletakkan fail `` `.nt` `` yang sepadan dalam direktori konfigurasi sudah memadai untuk menentukan peranan mesin setempat.

  Imej yang sama boleh memulakan nod tunggal serba lengkap, atau dipecahkan menjadi nod storan tulen, nod saksi konsensus, nod penggabungan latar belakang, atau gerbang protokol tanpa keadaan.

## Pentadbiran Pelbagai Penyewa

Mekanisme pelbagai penyewa yang bersepadu merentas semua protokol, membolehkan organisasi dalam bilangan besar berkongsi satu set kluster secara selamat.

- Pemisahan ringan：Ruang data dan kebenaran dipisahkan mengikut organisasi dan pangkalan data; organisasi kosong hampir tidak menggunakan benang mahu pun memori kekal.
- Had masa dan kuota：Menyokong had masa empat tahap iaitu organisasi, pangkalan data, peranan dan sesi; mengawal selia kuota sumber PostgreSQL dan S3 secara bersepadu.
- Pengukuran masa nyata：Mengumpul kira-kira pengiraan, baca/tulis dan penggunaan storan secara berterusan mengikut organisasi, memudahkan penyambungan langsung kepada penagihan dan pembahagian kos.

## Langkah Seterusnya

- [Lapisan Storan Objek](./storage.md)：Fahami secara mendalam reka bentuk tapak kekal.
- [Lapisan Pangkalan Data Relasi](./db.md)：Fahami secara mendalam mekanisma transaksi teragih dan stor kitaran.
- [Runtime Fungsi dan Perkhidmatan Pengembangan](./runtime.md)：Fahami secara mendalam runtime fungsi dan tugasan bertetap.
- [Persekitaran Pembangunan](../deploy/dev.md)：Lancarkan dengan pantas satu instans nod tunggal di mesin setempat menggunakan Docker.
