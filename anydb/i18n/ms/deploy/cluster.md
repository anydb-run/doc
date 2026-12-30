# Kluster Dalam Talian

Beralih daripada komputer tunggal kepada kluster dalam talian, tanpa perlu menukar imej atau memperkenalkan komponen penyelarasan luaran.

Cukup sediakan satu direktori konfigurasi [NestedText](https://nestedtext.org/) untuk setiap hos dan letakkan di `/etc/anydb`, maka boleh pasang kluster ketersediaan tinggi simetri tiga nod, atau selanjutnya dibahagikan mengikut peranan kepada seni bina pemisahan storan dan pengiraan.

Persekitaran dalam talian menyokong dua kaedah pemasangan serentak: muat turun pakej binari Linux melalui GitHub Releases dan uruskan melalui systemd, atau terus gunakan imej Docker rasmi untuk menjalankan kontena.

## Pasang Binari (Disyorkan untuk Bare Metal Dalam Talian)

Contoh berikut memuat turun fail terpadu bagi seni bina yang sesuai daripada GitHub Releases dan mengesahkan ringkasan SHA-256, sila gantikan `VERSION` dengan nombor versi penerbitan sasaran (contohnya `v0.1.0`), dan gantikan `ARCH` dengan `x86_64` atau `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Fail terpadu diekstrak secara seragam ke subdirektori `anydb/` bagi mengelakkan pencemaran direktori kerja semasa, struktur dalaman seperti berikut:

- `anydb/anydbd`: program utama pelayan
- `anydb/anydb`: klien baris arahan dan alat operasi
- `anydb/conf/`: direktori konfigurasi lalai komputer tunggal (mengandungi `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: templat unit perkhidmatan systemd
- `anydb/LICENSE`: lesen perisian terbuka

Pasang binari, direktori konfigurasi dan unit perkhidmatan systemd ke laluan sistem, serta cipta direktori data:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

Dalam persekitaran pengeluaran, sila tetapkan `ANYDB_POSTGRESQL_PASSWORD` melalui `/etc/default/anydb` atau fail penimpaan systemd (`sudo systemctl edit anydb`), elakkan pengerasan kata laluan ke dalam fail unit; token pengurusan penyewa akar `adb1` sila dapatkan melalui `anydb init` selepas pemasangan pertama.

Makna dan nilai lalai medan bagi setiap fail konfigurasi sila rujuk [Rujukan Fail Konfigurasi](./config.md).

## Perancangan Port dan Rangkaian

Selain port luaran (`5432`, `9000`, `9187`), komunikasi QUIC antara nod akan menggunakan tiga port UDP berturutan bermula daripada `peer_listen` (lalai `9200` hingga `9202`).

Sebelum pemasangan, sila benarkan kelompok port UDP ini melalui tembok api rangkaian dalam kluster.

`admin_listen` menyediakan pemeriksaan kesihatan, metrik pemantauan dan antara muka pengurusan; dalam persekitaran dalam talian, sila ikat kepada alamat rangkaian dalam atau mesin sendiri, elakkan pendedahan terus ke internet awam.

## Senario 1: Kluster Ketersediaan Tinggi Simetri Tiga Nod

Andaikan tiga hos rangkaian dalam masing-masing ialah `10.0.0.1` (nod 1), `10.0.0.2` (nod 2), `10.0.0.3` (nod 3), bersama membentuk konsensus saksi tiga salinan dan kolam objek kod pembetulan ralat `2+1`, boleh bertahan terhadap kegagalan satu nod tanpa kehilangan data atau gangguan perkhidmatan.

Cipta direktori konfigurasi `./conf` pada nod 1, dan tulis empat fail berikut:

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

Gunakan direktori yang sama pada nod 2 dan nod 3, hanya tukar `node_id`, `admin_listen` dan `peer_listen` dalam `node.nt` masing-masing kepada nod 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) dan nod 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Tiga hos boleh mula perkhidmatan menggunakan mana-mana kaedah berikut.

Kaedah A: Permulaan systemd pada bare metal

Salin konfigurasi ke `/etc/anydb`, tulis kata laluan pangkalan data dalam `/etc/default/anydb` kemudian mula:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Boleh juga sahkan arahan permulaan secara langsung di hadapan:

```sh
anydbd --conf-dir /etc/anydb
```

Kaedah B: Permulaan kontena Docker

Pada tiga hos, gantung direktori konfigurasi dan data setempat masing-masing, mula kontena dengan mod rangkaian host:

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

Selepas semua tiga nod bermula, sahkan status kesiapsediaan nod dan status konsensus saksi:

Dapatkan kredensial pengurusan terlebih dahulu daripada token penyewa akar `adb1` sekali guna dalam respons nod, kemudian laksanakan pertanyaan antara muka pengurusan berikut.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Pada masa ini, menulis data ke port `5432` atau `9000` mana-mana nod akan selesai secara automatik melalui penghalaan pecahan dan lapisan objek untuk pengewabadian antara nod; pihak perniagaan hanya perlu sambungkan pembeban seimbang lapisan empat biasa di hadapan untuk menyediakan pintu masuk seragam secara luaran.

## Senario 2: Kluster Pemisahan Storan dan Pengiraan Mengikut Peranan

Apabila_throughput perniagaan terus meningkat, storan berkeadaan dan pintu masuk pengiraan tanpa keadaan boleh dipasang secara berasingan, dengan setiap lapisan dikembangkan atau diperkecil secara bebas.

- Gerbang protokol tanpa keadaan bebas (contohnya nod 4 `10.0.0.4`):

  Matikan storan setempat dan konsensus dalam `node.nt`, hanya simpan senarai laluan ke kluster belakang, dan letakkan hanya `pg.nt` atau `s3.nt` dalam direktori konfigurasi.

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

- Nod pemadatan tak serentak bebas:

  Konfigurasi `compact.nt` pada mesin berkos rendah, jalankan `anydbd --roles compact` atau proses penyayang bebas `anydb-compactd`.

  Pindahkan penggabungan LSM dan kitaran sisa keluar daripada nod pertanyaan dalam talian.

- Penguatan TLS dua hala merentas pusat data:

  Apabila nod berkomunikasi merentas internet awam, mesti konfigurasi `peer_ca_cert`, `peer_cert` dan `peer_key` lengkap dalam segmen `tls` pada `node.nt`, untuk mengaktifkan pengesahan dua hala dan penguat lindung QUIC antara nod.

- Penulisan langsung NVMe mentah pada Linux:

  Nod storan pengeluaran boleh nyatakan laluan peranti blok mentah dalam `nvme_li` pada `obj.nt`.

  Pengecualian pertama ke cakera mentah kosong, mesti melalui `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>` untuk menyetujui identiti peranti secara jelas, elak penulisan silap ke cakera sistem.

## Langkah Seterusnya

- [Pengecualian dan Pengurusan Kredensial](./init.md): Lengkap inisialisasi seragam semua enjin melalui `admin_uds` dan `anydb init` pada nod kluster.
- [Aktivasi dan Kewalaian PostgreSQL](../pg/provision.md): Sambung pangkalan data, urus sumber multi-organisasi, gunakan lanjutan terbina dalam dan semak penggunaan.
- [Aktivasi dan Pemasangan Stor Objek](../storage/provision.md): Dapatkan kunci akses dan baca/tulis objek melalui AWS CLI atau SDK.
- [Peluasan Dalam Talian dan Operasi Stor Objek](../storage/ops.md): Pra-semak, peluasan panas, pengaliran berat dan pengosongan elegan.
- [Aktivasi dan Pemasangan Masa Laksana Fungsi](../fn/provision.md): Pasang fungsi, urus kunci dan konfigurasikan pencetus.
- [Rujukan Fail Konfigurasi](./config.md): Lihat penerangan lengkap semua fail konfigurasi `.nt` dan pembolehubah persekitaran.
- [Gambaran Keseluruhan Seni Bina](../arch/overview.md): Fahami reka bentuk berlapis, tadbir urus pelbagai penyewa dan kaedah penggabungan antara lapisan (lihat juga [Lapisan Storan Objek](../arch/storage.md) dan [Lapisan Pangkalan Data Relasional](../arch/db.md)).
