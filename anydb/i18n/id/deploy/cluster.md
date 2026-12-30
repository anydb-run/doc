# Klaster Produksi

Beralih dari mesin tunggal ke klaster produksi tanpa perlu mengganti image atau memperkenalkan komponen koordinasi

Cukup siapkan satu direktori konfigurasi [NestedText](https://nestedtext.org/) untuk setiap host dan tempatkan di `/etc/anydb`, maka Anda dapat men-deploy kluster high-availability simetris tiga node, atau lebih lanjut memisahkannya berdasarkan peran menjadi arsitektur penyimpanan-pemrosesan terpisah.

Lingkungan produksi mendukung dua cara instalasi sekaligus: mengunduh paket biner Linux melalui GitHub Releases dan dikelola oleh systemd, atau langsung menjalankan container menggunakan image Docker resmi.

## Menginstal Biner (Disarankan untuk Bare Metal Produksi)

Contoh di bawah mengunduh arsip sesuai arsitektur dari GitHub Releases dan memverifikasi ringkasan SHA-256; ganti `VERSION` dengan nomor versi rilis yang dituju (mis. `v0.1.0`), dan ganti `ARCH` dengan `x86_64` atau `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Arsip diurai seragam ke subdirektori `anydb/` agar tidak mencemari direktori kerja saat ini; struktur internalnya sebagai berikut:

- `anydb/anydbd`: program utama sisi server
- `anydb/anydb`: klien baris perintah dan alat operasional
- `anydb/conf/`: direktori konfigurasi single-node bawaan (memuat `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: template unit layanan systemd
- `anydb/LICENSE`: lisensi open-source

Instal biner, direktori konfigurasi, dan unit layanan systemd ke jalur sistem, lalu buat direktori data:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

Di lingkungan produksi, setel `ANYDB_POSTGRESQL_PASSWORD` melalui `/etc/default/anydb` atau file override systemd (`sudo systemctl edit anydb`) untuk menghindari hardcoding kata sandi ke file unit; token manajemen tenant root `adb1` diperoleh melalui `anydb init` setelah deployment pertama.

Arti dan nilai default masing-masing field konfigurasi dapat dilihat di [Referensi Berkas Konfigurasi](./config.md).

## Perencanaan Port dan Jaringan

Selain port eksternal (`5432`, `9000`, `9187`), komunikasi QUIC antarnode akan menempati tiga port UDP berurutan mulai dari `peer_listen` (default `9200` s.d. `9202`).

Sebelum deployment, pastikan firewall jaringan internal kluster memperbolehkan rentang port UDP tersebut.

`admin_listen` menyediakan health check, metrik monitoring, dan antarmuka manajemen; di lingkungan produksi, ikatkan ke alamat internal atau localhost, jangan langsung terpapar ke internet publik.

## Skenario 1: Kluster High-Availability Simetris Tiga Node

Misalkan tiga host internal berturut-turut `10.0.0.1` (node 1), `10.0.0.2` (node 2), `10.0.0.3` (node 3) membentuk konsensus witness tiga replika dan kolam objek erasure coding `2+1`, toleran terhadap satu node down tanpa kehilangan data maupun gangguan layanan.

Buat direktori konfigurasi `./conf` di node 1, lalu tulis empat file berikut:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 10.0.0.1:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

Di node 2 dan node 3, gunakan direktori yang sama, hanya ubah `node_id`, `admin_listen`, dan `peer_listen` di `node.nt` masing-masing menjadi node 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) dan node 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Mulai layanan di ketiga host dengan salah satu cara berikut.

Cara A: Peluncuran systemd pada bare metal

Salin konfigurasi ke `/etc/anydb`, tulis kata sandi database di `/etc/default/anydb`, lalu jalankan:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Anda juga dapat memverifikasi perintah peluncuran langsung di foreground:

```sh
anydbd --conf-dir /etc/anydb
```

Cara B: Peluncuran container Docker

Di masing-masing host, mount direktori konfigurasi dan data lokal, lalu jalankan container dengan mode jaringan host:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Setelah ketiga node berhasil dimulai, verifikasi kesiapan node dan status konsensus witness:

Pertama, ambil kredensial manajemen dari token satu kali tenant root `adb1` dalam respons node, lalu jalankan kueri antarmuka manajemen berikut.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Pada tahap ini, penulisan data ke port `5432` atau `9000` di node mana pun akan otomatis dipersistensikan antarnode melalui routing sharding dan lapisan objek; di sisi bisnis, cukup hubungkan load balancer lapisan empat standar di frontend untuk menyediakan titik masuk terpadu ke eksternal.

## Skenario 2: Pemisahan Berperan Menjadi Kluster Penyimpanan-Pemrosesan Terpisah

Ketika throughput bisnis terus meningkat, Anda dapat memisahkan deployment storage berstate dan entry point komputasi stateless, dengan skala naik-turun independen per lapisan.

- Gateway protokol stateless independen (misalnya node 4 `10.0.0.4`):

  Di `node.nt`, matikan penyimpanan lokal dan konsensus, pertahankan hanya daftar routing ke kluster backend, dan letakkan hanya `pg.nt` atau `s3.nt` di direktori konfigurasi.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 10.0.0.4:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Node compacting asinkron independen:

  Konfigurasikan `compact.nt` di mesin berbiaya rendah, jalankan `anydbd --roles compact` atau daemon independen `anydb-compactd`.

  Pindahkan penggabungan LSM dan pengumpulan sampah dari node kueri online.

- Penguatan TLS mutual lintas data center:

  Saat node berkomunikasi lintas internet publik, wajib mengonfigurasi `peer_ca_cert`, `peer_cert`, dan `peer_key` secara lengkap di bagian `tls` pada `node.nt` untuk mengaktifkan autentikasi dan enkripsi mutual QUIC antarnode.

- Penulisan langsung NVMe mentah di Linux:

  Node penyimpanan produksi dapat menyatakan jalur perangkat blok mentah di `nvme_li` pada `obj.nt`.

  Untuk inisialisasi pertama kali drive mentah kosong, Anda harus menyetujui identitas perangkat secara eksplisit melalui `--roles obj --init-raw-cluster <32-digit-hex-cluster-id> --init-raw-device <major:minor:bytes>` untuk menghindari penulisan yang salah ke disk sistem.

## Langkah Berikutnya

- [Inisialisasi dan Manajemen Kredensial](./init.md): Laksanakan inisialisasi terpadu seluruh engine di node kluster melalui `admin_uds` dan `anydb init`.
- [Provisi dan Hak Akses PostgreSQL](../pg/provision.md): Koneksi database, manajemen multi-organisasi, penggunaan ekstensi bawaan, dan kueri metrik pemakaian.
- [Provisi dan Deployment Penyimpanan Objek](../storage/provision.md): Dapatkan akses key dan baca-tulis objek melalui AWS CLI atau SDK.
- [Ekspansi Online dan Operasi Penyimpanan Objek](../storage/ops.md): Prapemeriksaan, hot expansion, distribusi beban berbobot, dan graceful drain.
- [Provisi dan Deployment Runtime Fungsi](../fn/provision.md): Deploy fungsi, kelola secret, dan konfigurasi pemicu.
- [Referensi Berkas Konfigurasi](./config.md): Lihat dokumentasi lengkap semua berkas konfigurasi `.nt` dan variabel lingkungan.
- [Ringkasan Arsitektur](../arch/overview.md): Pahami desain berlapis, tata kelola multi-tenant, dan cara integrasi antar-lapis (lihat juga [Lapisan Penyimpanan Objek](../arch/storage.md) dan [Lapisan Basis Data Relasional](../arch/db.md)).
