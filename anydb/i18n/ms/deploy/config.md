# Rujukan fail konfigurasi

AnyDB menggunakan konfigurasi berdirektori [NestedText](https://nestedtext.org/) (`.nt`); semua medan disemak dalam mod ketat semasa permulaan, dan ralat ejaan atau medan yang tidak diketahui akan menyebabkan permulaan ditolak terus.

Keutamaan penghuraian direktori konfigurasi ialah: baris perintah `--conf-dir` > pemboleh ubah persekitaran `ANYDB_CONF_DIR` > laluan lalai `/etc/anydb`.

`node.nt` dalam direktori ialah fail yang wajib ada; fail `.nt` yang lain boleh diletakkan mengikut keperluan untuk mengaktifkan peranan yang sepadan, atau anda boleh menulis `enabled: false` secara eksplisit dalam fail untuk mematikannya.

## Wajib ada: node.nt

`node.nt` mentakrifkan identiti nod, alamat pendengaran, bilangan teras, keselamatan penghantaran, topologi konsensus dan parameter masa jalan yang dikongsi.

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

Medan lazim peringkat teratas:

- `node_id`: pengecam nod unik dalam kluster; `anydbd` memerlukan integer bukan negatif, manakala `anydb-compactd` juga menyokong teks bukan kosong.
- `worker_core_cnt`: bilangan teras pekerja.
- `pin_cpu_li`: pilihan, senarai teras CPU yang diikat dan dipisahkan dengan koma (contohnya `"1,2,3,4"`).
- `data_dir`: direktori untuk penyimpanan data dan metadata tempatan ke cakera.
- `keyspace_prefix`: awalan pengasingan ruang kunci logik yang dikongsi oleh setiap enjin.
- `admin_listen`: alamat pendengaran pengurusan dan prob HTTP, yang menyediakan `/livez`, `/healthz`, `/metrics` serta antara muka pengurusan; untuk persekitaran pengeluaran, disyorkan untuk mengikat pada alamat rangkaian dalaman atau hos tempatan.
- `admin_uds`: laluan soket Unix pengurusan tempatan (digunakan untuk arahan pemulaan dan pemulihan).
- `node_key`: laluan fail kunci tandatangan HMAC nod.
- `uds_dir`: direktori soket Unix protokol tempatan.
- `peer_listen`: alamat pendengaran utama QUIC antara nod.
- `peer_listen_li`: pilihan, senarai alamat pendengaran tambahan antara nod (tidak boleh kosong atau berulang).
- `advertise_endpoint_li`: senarai titik akhir pelbagai satah yang diisytiharkan oleh nod ini kepada luaran (setiap item menyokong `addr`, `net_class` pilihan dengan nilai `private` atau `public`, `planes` pilihan dengan nilai `control` / `data` / `bulk` / `all`, `nic_group` pilihan, dan `weight` pilihan dengan nilai lalai `100`); `endpoint_li` ialah alias versi lama, dan kedua-duanya tidak boleh bercanggah.
- `peer_endpoint_li`: rentetan alamat rakan sekluster yang dipisahkan dengan koma.
- `shutdown_grace_ms`: tetingkap menunggu penutupan terkawal untuk mengosongkan tugas (milisaat).
- `kv_enabled`: mengawal secara eksplisit sama ada peranan KV diaktifkan apabila `--roles` tidak dihantar.
- `consensus_enabled`: mengawal secara eksplisit sama ada peranan konsensus diaktifkan apabila `--roles` tidak dihantar.
- `kv_peer_li`: senarai alamat rakan sekluster KV yang digunakan untuk penghalaan antara nod.
- `obj_peer_li`: senarai alamat rakan sekluster storan objek yang digunakan untuk penghalaan antara nod.

Medan keselamatan penghantaran `tls` (boleh diwarisi oleh setiap modul protokol dan ditindih mengikut keperluan):

- `tls.mode`: tahap TLS, dengan nilai `disabled`, `allow` atau `require`; `tls_mode` peringkat teratas ialah alias, dan kedua-duanya tidak boleh bercanggah.
- `tls.cert`: laluan fail rantaian sijil PEM; `tls_cert` peringkat teratas ialah alias.
- `tls.key`: laluan fail kunci peribadi PEM; `tls_key` peringkat teratas ialah alias.
- `tls.peer_ca_cert`: laluan fail CA untuk mengesahkan rantaian sijil, digunakan untuk TLS dua hala QUIC antara nod.
- `tls.peer_cert`: laluan fail rantaian sijil yang digunakan untuk komunikasi antara nod ini.
- `tls.peer_key`: laluan fail kunci peribadi yang digunakan untuk komunikasi antara nod ini.
- Tiga medan `peer_*` di atas mesti dikonfigurasikan bersama atau ditinggalkan bersama; tidak dibenarkan hanya mengkonfigurasi sebahagian atau membiarkannya kosong. Apabila terdapat titik akhir yang boleh dicapai melalui rangkaian awam dan pengesahan diaktifkan, ketiga-tiganya adalah wajib.

Bahagian sub konsensus dan shard `consensus`:

- `cluster_id`: pengecam kluster unik global yang bukan sifar.
- `seed_li`: senarai alamat nod benih yang digunakan semasa memulakan atau menyertai kluster.
- `witness_li`: senarai alamat nod saksi (`node_id@ip:port` atau `ip:port`).
- `consensus_peer_li`: senarai ahli konsensus (`node_id@ip:port`).
- `learner`: sama ada untuk memulakan nod sebagai pelajar tanpa hak mengundi.
- `lease_ttl_ms`: tempoh sah pajakan nod utama (milisaat).
- `heartbeat_ms`: selang denyutan jantung konsensus (milisaat).
- `election_timeout_ms`: masa tamat tempoh pemilihan (milisaat).
- `shard_count`: bilangan shard semasa pemulaan awal.
- `init_shard_li`: senarai nombor shard yang dihoskan secara eksplisit semasa permulaan.

Bahagian sub masa jalan pilihan yang lain:

- `storage`: mengandungi `data_dir` dan `peer_endpoint_li` yang dipisahkan dengan koma.
- `autoid`: penalaan cache nombor auto-tambah, termasuk `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: strategi penulisan ke cakera dan pengekalan untuk penggunaan, termasuk `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Storan objek: obj.nt

Mentakrifkan laluan NVMe fizikal tempatan, kolam storan kod pembetulan padahan awal, dan alamat nod objek jauh.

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

Penerangan medan:

- `enabled`: sama ada peranan storan objek diaktifkan; apabila fail wujud, nilai lalainya ialah `true`.
- `nvme_li`: senarai direktori NVMe fizikal tempatan atau peranti blok mentah; setiap item mengandungi `path` yang wajib ada, serta `io_budget_cost`, `ec_k`, dan `ec_m` yang pilihan (`ec_k` dan `ec_m` mesti diisi berpasangan atau ditinggalkan bersama; jika ditinggalkan, parameter geometri kolam storan pertama akan diwarisi).
- `pool_li`: senarai kolam storan awal; nama kolam tidak boleh kosong atau berulang, dan setiap item mengandungi:
  - `name`: nama kolam storan.
  - `ec`: nisbah kod pembetulan padahan `K+M` (`K >= 1`; untuk penulisan terus pada satu mesin, gunakan `1+0`); secara lalai, `K + M <= 32` diperlukan.
  - `allow_wide_ec`: sama ada membenarkan nisbah kod pembetulan padahan yang lebih lebar daripada 32 shard (had maksimum `K + M <= 255`).
  - `stripe_byte`: Bilangan bait bagi unit jalur, mesti lebih besar daripada `0`, lalai `65536`.
  - `weight`: Pemberat penjadualan penulisan, mesti lebih besar daripada `0`, lalai `100`.
  - `tier`: Label lapisan storan, tidak boleh kosong, lalai `standard`.
- `obj_peer_li`: Senarai alamat nod storan objek jauh tambahan.

## Protokol PostgreSQL: pg.nt

Dayakan pendengaran protokol baris PostgreSQL.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Keterangan medan:

- `enabled`: Sama ada mengaktifkan gerbang PostgreSQL, lalai `true` apabila fail wujud.
- `plain_listen`: Alamat pendengaran TCP teks biasa.
- `tls_listen`: Alamat pendengaran TLS berasingan; selepas dikonfigurasikan, mod TLS yang sah mestilah `allow` atau `require` dan mesti mempunyai `cert` serta `key`.
- `uds_dir`: Menindih direktori soket Unix bagi `node.nt`.
- `tls`: Segmen tindihan TLS berasingan, mewarisi konfigurasi lalai `tls` daripada `node.nt`.
- `default_org_timeout`: Had masa tamat pernyataan lalai (milisaat).

## Gerbang storan objek S3: s3.nt

Dayakan gerbang HTTP storan objek yang serasi dengan S3.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Keterangan medan:

- `enabled`: Sama ada mengaktifkan gerbang S3, lalai `true` apabila fail wujud.
- `listen`: Alamat pendengaran HTTP S3 (alias kepada `plain_listen`, tidak boleh bercanggah jika kedua-duanya dikonfigurasikan).
- `plain_listen`: Alamat pendengaran teks biasa yang dinyatakan secara eksplisit.
- `virtual_host_domain_li`: Senarai domain mod hos maya, gerbang terbenam semasa menyokong maksimum 1 domain bukan kosong.

Medan berikut telah ditulis ke dalam definisi mod konfigurasi, tetapi gerbang S3 terbenam semasa masih belum menyokongnya; jika diisi dengan nilai bukan kosong semasa permulaan, ia akan ditolak: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (subitem termasuk `name`, `pool`, `ec`, `allow_wide_ec`).

## Pemadatan latar belakang: compact.nt

Dayakan peranan penggabungan LSM latar belakang tanpa keadaan dan pemulihan fail terasing.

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

Keterangan medan:

- `enabled`: Sama ada mengaktifkan peranan pemadatan, lalai `true` apabila fail wujud.
- `work_dir`: Pilihan, direktori sementara tempatan untuk penyusunan pemadatan sub (jika diisi, tidak boleh kosong).
- `poll_ms`: Selang kaji selia tugas (milisaat), mesti lebih besar daripada `0`, lalai `1000`.
- `heartbeat_ms`: Selang denyutan nadi pajakan (milisaat), mesti lebih besar daripada `0`, lalai `2000`.
- `lease_timeout_ms`: Masa tamat pajakan (milisaat), mesti lebih besar secara tegas daripada `heartbeat_ms`, lalai `10000`.
- `gc_grace_ms`: Tempoh toleransi selamat untuk pemulihan SST yang tamat tempoh (milisaat), mesti lebih besar daripada `0`, lalai `60000`.
- `max_job_cnt`: Bilangan tugas pemadatan serentak maksimum bagi satu pusingan, mesti lebih besar daripada `0`, lalai `4`.
- `bottommost_level`: Peringkat LSM paling bawah yang menjadi sasaran pemadatan, mesti lebih besar daripada `0`, lalai `6`.

## Masa jalan fungsi tanpa pelayan: worker.nt

Konfigurasikan pagar sumber bagi instans pengasingan fungsi tanpa pelayan.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Keterangan medan:

- `enabled`: Sama ada mengaktifkan masa jalan fungsi, lalai `true` apabila fail wujud.
- `max_workers`: Bilangan instans serentak maksimum bagi setiap teras, mesti lebih besar daripada `0`, lalai `8`.
- `mem_limit_mb`: Had memori bagi setiap instans (MiB), mesti lebih besar daripada `0`, lalai `64`.
- `timeout_ms`: Had masa tamat bagi setiap pelaksanaan (milisaat), mesti lebih besar daripada `0`, lalai `30000`.

## Tugas berjadual: cron.nt

Konfigurasikan parameter gelung penjadualan tugas teragih.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Keterangan medan:

- `enabled`: Sama ada mengaktifkan penjadual berjadual, lalai `true` apabila fail wujud.
- `tick_ms`: Langkah pemeriksaan gelung penjadualan (milisaat), mesti lebih besar daripada `0`, lalai `1000`.
- `max_concurrent`: Bilangan tugas pencetusan serentak maksimum bagi setiap instans, mesti lebih besar daripada `0`, lalai `16`.

## Resolusi domain berautoriti: dns.nt

Dayakan perkhidmatan resolusi domain berautoriti UDP/TCP terbina dalam.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Keterangan medan:

- `enabled`: Sama ada mengaktifkan perkhidmatan resolusi domain, lalai `true` apabila fail wujud.
- `listen_addr`: Alamat IP pendengaran.
- `listen_port`: Port pendengaran.
- `max_udp_payload`: Bilangan bait muatan respons UDP maksimum.
- `rrl_per_sec`: Had kadar respons (setiap saat).
- `cache_max_byte`: Had memori cache (bait).
- `soa_mname`: Nama pelayan domain utama SOA.
- `soa_rname`: Domain e-mel pentadbir SOA.
- `soa_serial`: Nombor siri SOA.
- `soa_refresh`: Selang penyegaran SOA (saat).
- `soa_retry`: Selang cubaan semula SOA (saat).
- `soa_expire`: Masa tamat SOA (saat).
- `soa_minimum`: Masa hayat minimum cache negatif SOA (saat).
- `root_base`: Awalan asas domain akar.

## Perkhidmatan e-mel: mail.nt

Dayakan antara muka HTTP untuk penerimaan e-mel masuk, penghantaran e-mel keluar dan penerusan.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Keterangan medan:

- `enabled`: Sama ada mengaktifkan perkhidmatan e-mel, lalai `true` apabila fail wujud.
- `hostname`: Nama hos e-mel yang diisytiharkan kepada luaran.
- `port_li`: Port pendengaran, menyokong satu rentetan atau senarai rentetan (alias kepada `ports`), setiap item mestilah nombor port yang sah.
- `max_msg_byte`: Bilangan bait maksimum bagi satu e-mel.
- `auth_cache_ttl_ms`: Tempoh sah cache pengesahan (milisaat).
- `auth_cache_max_byte`: Had cache pengesahan (bait).
- `outbound_concurrency`: Bilangan penghantaran keluar serentak maksimum.
- `tls_cert_path`: Laluan sijil TLS perkhidmatan e-mel.
- `tls_key_path`: Laluan kunci peribadi TLS perkhidmatan e-mel.
- `tls_enabled`: Sama ada mengaktifkan TLS (rentetan boolean).
- `mem_budget_byte`: Had bajet memori (bait).
- `max_received_hops`: Had maksimum lompatan `Received`.
- `strict_dmarc_temp_err`：Sama ada ralat sementara DMARC diproses mengikut mod ketat (rentetan Boolean).
- `fbl_local_parts`：Senarai alamat tempatan gelung maklum balas (menyokong rentetan tunggal atau senarai rentetan).
- `trusted_fbl_domains`：Senarai domain gelung maklum balas yang dipercayai (menyokong rentetan tunggal atau senarai rentetan).
- `bucket_resource_id`：Nombor sumber yang dikaitkan dengan tong simpanan.
- `forward_http_listen`：Alamat pendengaran perkhidmatan penerusan HTTP (mesti alamat soket yang sah).
- `forward_http_trust_proxy`：Sama ada penerusan HTTP mempercayai pengepala proksi songsang (rentetan Boolean).
- `public_base_url`：URL akar untuk akses awam (mesti bermula dengan `http://` atau `https://`).

## Pembolehubah persekitaran biasa

- `ANYDB_CONF_DIR`：Menentukan laluan direktori konfigurasi; berkuat kuasa apabila `--conf-dir` tidak dihantar melalui baris perintah, dan jika tidak ditetapkan, ia akan membaca `/etc/anydb` secara lalai.
- `ANYDB_POSTGRESQL_PASSWORD`：Menetapkan kata laluan lalai untuk pengguna super PostgreSQL.
- Antaramuka HTTP pengurusan tidak lagi membaca pembolehubah persekitaran token statik; sila gunakan token `adb1` yang dikeluarkan oleh `anydb init` atau `anydb recover-root`, dan hantar melalui `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
