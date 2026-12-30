# Referensi File Konfigurasi

AnyDB menggunakan konfigurasi berbasis direktori [NestedText](https://nestedtext.org/) (`.nt`); semua field divalidasi dalam mode ketat saat startup, kesalahan ejaan atau field yang tidak dikenal akan langsung menyebabkan penolakan startup.

Prioritas resolusi direktori konfigurasi: flag baris perintah `--conf-dir` > variabel lingkungan `ANYDB_CONF_DIR` > path default `/etc/anydb`.

`node.nt` di dalam direktori merupakan file wajib; file `.nt` lainnya cukup diletakkan sesuai kebutuhan untuk mengaktifkan peran yang sesuai, atau dapat dinonaktifkan secara eksplisit dengan menulis `enabled: false` di dalam file.

## Wajib: node.nt

`node.nt` mendefinisikan identitas node, alamat listen, jumlah core, keamanan transmisi, topologi konsensus, dan parameter runtime bersama.

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 127.0.0.1:9187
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

Field yang sering digunakan di level atas:

- `node_id`: pengidentifikasi node yang unik dalam kluster; `anydbd` mengharuskan bilangan bulat non-negatif, sedangkan `anydb-compactd` juga mendukung teks non-kosong.
- `worker_core_cnt`: jumlah core worker.
- `pin_cpu_li`: opsional, daftar binding core CPU yang dipisahkan koma (misalnya `"1,2,3,4"`).
- `data_dir`: direktori penyimpanan data dan metadata lokal ke disk.
- `keyspace_prefix`: prefiks isolasi ruang kunci logis yang dibagikan oleh setiap engine.
- `admin_listen`: alamat listen manajemen HTTP dan probe, menyediakan `/livez`, `/healthz`, `/metrics`, dan antarmuka manajemen; untuk lingkungan produksi disarankan mengikat ke alamat jaringan internal atau localhost.
- `admin_uds`: jalur socket Unix untuk manajemen lokal (dipakai untuk perintah inisialisasi dan pemulihan).
- `node_key`: jalur file kunci HMAC untuk penandatanganan node.
- `uds_dir`: direktori socket Unix untuk protokol lokal.
- `peer_listen`: alamat listen utama QUIC antarnode.
- `peer_listen_li`: opsional, daftar alamat listen tambahan antarnode (tidak boleh kosong atau duplikat).
- `advertise_endpoint_li`: daftar endpoint multilapisan yang diumumkan node ini ke luar (masing-masing mendukung `addr`, `net_class` opsional bernilai `private` atau `public`, `planes` opsional bernilai `control` / `data` / `bulk` / `all`, `nic_group` opsional, `weight` opsional default `100`); `endpoint_li` adalah alias versi lama, keduanya tidak boleh konflik.
- `peer_endpoint_li`: string alamat peer cluster yang dipisahkan koma.
- `shutdown_grace_ms`: jendela tunggu drainase untuk penghentian halus (milidetik).
- `kv_enabled`: mengontrol secara eksplisit apakah peran KV diaktifkan saat `--roles` tidak diberikan.
- `consensus_enabled`: mengontrol secara eksplisit apakah peran konsensus diaktifkan saat `--roles` tidak diberikan.
- `kv_peer_li`: daftar alamat peer KV yang digunakan untuk routing antarnode.
- `obj_peer_li`: daftar alamat peer penyimpanan objek yang digunakan untuk routing antarnode.

Bidang keamanan transfer `tls` (dapat diwarisi oleh modul protokol dan ditimpa sesuai kebutuhan):

- `tls.mode`: tingkat TLS, nilai `disabled`, `allow`, atau `require`; `tls_mode` di level teratas merupakan alias, keduanya tidak boleh saling bertentangan.
- `tls.cert`: path file rantai sertifikat PEM; `tls_cert` di level teratas merupakan alias.
- `tls.key`: path file kunci privat PEM; `tls_key` di level teratas merupakan alias.
- `tls.peer_ca_cert`: path file CA untuk memvalidasi rantai sertifikat, digunakan untuk TLS dua arah antar-noda QUIC.
- `tls.peer_cert`: path file rantai sertifikat yang digunakan untuk komunikasi antar-noda.
- `tls.peer_key`: path file kunci privat yang digunakan untuk komunikasi antar-noda.
- Tiga item `peer_*` di atas harus dikonfigurasi atau diabaikan secara bersamaan; tidak diperbolehkan hanya mengisi sebagian field atau membiarkannya kosong. Jika terdapat endpoint deklarasi yang dapat dijangkau dari jaringan publik dan validasi diaktifkan, ketiga item tersebut wajib diisi.

Sub-segmen konsensus dan sharding `consensus`:

- `cluster_id`: pengenal klaster unik global, tidak nol.
- `seed_li`: daftar alamat node seed yang digunakan saat klaster memulai atau bergabung.
- `witness_li`: daftar alamat node saksi (`node_id@ip:port` atau `ip:port`).
- `consensus_peer_li`: daftar anggota konsensus (`node_id@ip:port`).
- `learner`: apakah memulai sebagai learner non-voting.
- `lease_ttl_ms`: masa berlaku lease node utama (milidetik).
- `heartbeat_ms`: interval heartbeat konsensus (milidetik).
- `election_timeout_ms`: batas waktu pemilihan (milidetik).
- `shard_count`: jumlah shard saat inisialisasi bootstrap.
- `init_shard_li`: daftar nomor shard yang secara eksplisit di-host saat startup.

Sub-segmen runtime opsional lainnya:

- `storage`: berisi `data_dir` dan `peer_endpoint_li` yang dipisahkan koma.
- `autoid`: penyesuaian cache ID auto-increment, berisi `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: strategi persistensi metrik dan retensi, berisi `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Penyimpanan objek: obj.nt

Mendefinisikan path NVMe fisik lokal, pool penyimpanan erasure coding awal, serta alamat node objek jarak jauh.

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
    weight: 100
    tier: standard
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

Penjelasan field:

- `enabled`: apakah peran penyimpanan objek diaktifkan; default `true` jika file ada.
- `nvme_li`: daftar direktori NVMe fisik lokal atau perangkat blok mentah; masing-masing berisi `path` (wajib) serta opsi `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` dan `ec_m` harus diisi berpasangan atau diabaikan bersama; jika diabaikan, mewarisi parameter geometri pool penyimpanan pertama).
- `pool_li`: daftar pool penyimpanan awal; nama pool tidak boleh kosong atau duplikat, masing-masing berisi:
  - `name`: nama pool penyimpanan.
  - `ec`: rasio erasure coding `K+M` (`K >= 1`, penulisan langsung single-node adalah `1+0`); default mensyaratkan `K + M <= 32`.
  - `allow_wide_ec`: apakah memungkinkan erasure coding rasio lebar melebihi 32 shard (maksimum `K + M <= 255`).
  - `stripe_byte`: Jumlah byte unit stripe, harus lebih besar dari `0`, default `65536`.
  - `weight`: Bobot penjadwalan tulis, harus lebih besar dari `0`, default `100`.
  - `tier`: Label tingkat penyimpanan, tidak boleh kosong, default `standard`.
- `obj_peer_li`: Daftar alamat node penyimpanan objek jarak jauh tambahan.

## Protokol PostgreSQL: pg.nt

Mengaktifkan listening protokol wire PostgreSQL.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Keterangan field:

- `enabled`: Apakah gateway PostgreSQL diaktifkan, default `true` jika file ada.
- `plain_listen`: Alamat listening TCP plaintext.
- `tls_listen`: Alamat listening TLS independen; setelah dikonfigurasi, mode TLS efektif harus `allow` atau `require` serta memiliki `cert` dan `key`.
- `uds_dir`: Direktori socket Unix yang menimpa `node.nt`.
- `tls`: Segmen override TLS independen, diwarisi dari konfigurasi default `tls` pada `node.nt`.
- `default_org_timeout`: Batas atas timeout statement default (

## Gateway Penyimpanan Objek S3: s3.nt

Mengaktifkan gateway HTTP penyimpanan objek yang kompatibel dengan S3.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Keterangan field:

- `enabled`: Apakah gateway S3 diaktifkan, default `true` saat file ada.
- `listen`: Alamat listening HTTP S3 (alias dari `plain_listen`, tidak boleh konfliktif jika keduanya dikonfigurasi).
- `plain_listen`: Alamat listening plaintext eksplisit.
- `virtual_host_domain_li`: Daftar nama domain dalam mode virtual host. Gateway tertanam saat ini mendukung paling banyak 1 nama domain yang tidak kosong.

Field berikut telah didefinisikan dalam skema konfigurasi, namun gateway S3 tertanam saat ini belum mendukungnya; jika diisi nilai non-kosong saat startup, akan ditolak: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (sub-item meliputi `name`, `pool`, `ec`, `allow_wide_ec`).

## Kompaksi Latar Belakang: compact.nt

Aktifkan peran stateless untuk kompaksi LSM latar belakang dan pemulihan file yatim.

```nt
enabled: true
work_dir: /var/lib/anydb/compact
poll_ms: 1000
heartbeat_ms: 2000
lease_timeout_ms: 10000
gc_grace_ms: 60000
max_job_cnt: 4
bottommost_level: 6
```

Deskripsi field:

- `enabled`: Apakah peran kompaksi diaktifkan. Jika file ada, nilai default `true`.
- `work_dir`: Opsional, direktori sementara untuk pengurutan sub-kompaksi lokal (tidak boleh kosong jika diisi).
- `poll_ms`: Interval polling tugas (milidetik), harus lebih besar dari `0`, default `1000`.
- `heartbeat_ms`: Interval heartbeat sewa (milidetik), harus lebih besar dari `0`, default `2000`.
- `lease_timeout_ms`: Waktu kedaluwarsa sewa (milidetik), harus lebih besar dari `heartbeat_ms`, default `10000`.
- `gc_grace_ms`: Periode tenggang penghapusan aman SST kedaluwarsa (milidetik), harus lebih besar dari `0`, default `60000`.
- `max_job_cnt`: Jumlah maksimum tugas kompaksi paralel per siklus, harus lebih besar dari `0`, default `4`.
- `bottommost_level`: Level LSM terendah sebagai target kompaksi, harus lebih besar dari `0`, default `6`.

## Runtime Fungsi Serverless: worker.nt

Konfigurasi pengaman sumber daya untuk instance terisolasi fungsi serverless.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Deskripsi field:

- `enabled`: Apakah runtime fungsi diaktifkan. Jika file ada, nilai default `true`.
- `max_workers`: Jumlah maksimum instance paralel per inti, harus lebih besar dari `0`, default `8`.
- `mem_limit_mb`: Batas memori per instance (MiB), harus lebih besar dari `0`, default `64`.
- `timeout_ms`: Batas waktu kedaluwarsa per eksekusi (milidetik), harus lebih besar dari `0`, default `30000`.

## Tugas Terjadwal: cron.nt

Konfigurasi parameter siklus penjadwalan tugas terjadwal terdistribusi.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Deskripsi field:

- `enabled`: Apakah penjadwal terdistribusi diaktifkan. Jika file ada, nilai default `true`.
- `tick_ms`: Langkah pemeriksaan siklus penjadwalan (milidetik), harus lebih besar dari `0`, default `1000`.
- `max_concurrent`: Jumlah maksimum tugas yang dipicu secara paralel per instance, harus lebih besar dari `0`, default `16`.

## Penyelesaian Nama Domain Otoritatif: dns.nt

Aktifkan layanan penyelesaian nama domain otoritatif bawaan UDP/TCP.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Penjelasan field:

- `enabled`: Apakah layanan resolusi nama domain diaktifkan, secara default `true` saat file ada.
- `listen_addr`: Alamat IP yang didengarkan.
- `listen_port`: Port yang didengarkan.
- `max_udp_payload`: Jumlah byte maksimum payload respons UDP.
- `rrl_per_sec`: Pembatasan laju respons (per detik).
- `cache_max_byte`: Batas atas memori cache (byte).
- `soa_mname`: Nama server domain utama SOA.
- `soa_rname`: Domain email administrator SOA.
- `soa_serial`: Nomor serial SOA.
- `soa_refresh`: Interval refresh SOA (detik).
- `soa_retry`: Interval retry SOA (detik).
- `soa_expire`: Waktu kedaluwarsa SOA (detik).
- `soa_minimum`: Waktu hidup minimum cache negatif SOA (detik).
- `root_base`: Prefix dasar domain root.

## Layanan email: mail.nt

Mengaktifkan antarmuka HTTP untuk penerimaan email masuk, pengiriman email keluar, dan transfer.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Penjelasan field:

- `enabled`: Apakah layanan email diaktifkan, secara default `true` saat file ada.
- `hostname`: Nama host email yang diumumkan ke luar.
- `port_li`: Port yang didengarkan, mendukung satu string atau daftar string (alias `ports`), setiap item harus berupa nomor port yang valid.
- `max_msg_byte`: Jumlah byte maksimum per email.
- `auth_cache_ttl_ms`: Masa berlaku cache autentikasi (milidetik).
- `auth_cache_max_byte`: Batas atas cache autentikasi (byte).
- `outbound_concurrency`: Jumlah konkurensi maksimum pengiriman keluar.
- `tls_cert_path`: Path sertifikat TLS layanan email.
- `tls_key_path`: Path kunci privat TLS layanan email.
- `tls_enabled`: Apakah TLS diaktifkan (string boolean).
- `mem_budget_byte`: Batas atas anggaran memori (byte).
- `max_received_hops`: Batas atas jumlah hop maksimum `Received`.
- `strict_dmarc_temp_err`: Apakah error sementara DMARC diperlakukan sesuai mode ketat (string Boolean).
- `fbl_local_parts`: Daftar alamat lokal Feedback Loop (mendukung string tunggal atau daftar string).
- `trusted_fbl_domains`: Daftar nama domain Feedback Loop yang dipercaya (mendukung string tunggal atau daftar string).
- `bucket_resource_id`: Nomor sumber yang terkait bucket penyimpanan.
- `forward_http_listen`: Alamat listening layanan forwarding HTTP (harus berupa alamat socket yang valid).
- `forward_http_trust_proxy`: Apakah forwarding HTTP mempercayai header reverse proxy (string Boolean).
- `public_base_url`: URL root untuk akses eksternal (harus diawali dengan `http://` atau `https://`).

## Variabel lingkungan yang umum digunakan

- `ANYDB_CONF_DIR`: Menentukan path direktori konfigurasi; berlaku saat `--conf-dir` tidak diberikan melalui baris perintah, jika tidak diset maka default membaca `/etc/anydb`.
- `ANYDB_POSTGRESQL_PASSWORD`: Mengatur kata sandi pengguna super PostgreSQL default.
- Antarmuka HTTP manajemen tidak lagi membaca variabel lingkungan token statis; gunakan token `adb1` yang diterbitkan oleh `anydb init` atau `anydb recover-root`, dan masukkan melalui `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
