# anydb_cli

`anydb` ialah titik masuk baris perintah seragam untuk anydb: ia merupakan klien interaktif Rust tulen untuk PostgreSQL v3, serta alat operasi menyeluruh untuk organisasi, pangkalan data, peranan, replikasi dan pengebilan. Fail binari ini dinamakan `anydb`, crate dinamakan `anydb_cli`, dan kebergantungan pada `app/embed` sengaja dielakkan supaya ia boleh dibina secara selari dengan enjin terbenam.

Lapisan protokol menggunakan semula format bingkai dan penghantaran TLS daripada [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), serta pengekodan/penyahkodan pakej permulaan, SCRAM-SHA-256, `RowDescription` dan `DataRow` daripada [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Ruang kunci dan arahan pemeriksaan kesihatan diakses melalui PD HTTP API v2 tanpa perlu memulakan masa jalan klien TiKV.

## Ciri-ciri

- Dalam masa jalan `hio` teras tunggal, sambungan, TLS dan permintaan PD HTTP semuanya diproses pada teras semasa, tanpa perkongsian status antara bebenang.
- `clap_args` bertanggungjawab untuk menghurai baris perintah dan menyokong penyediaan automatik `--version` / `--help`; setiap subperintah mempunyai halaman bantuan tersendiri.
- `serde_nt` digunakan untuk membaca konfigurasi NestedText; keutamaan ditetapkan seperti berikut: baris perintah > pemboleh ubah persekitaran > fail `.nt` > nilai lalai.
- Pengesahan menyokong teks biasa, MD5 dan SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` dan `--no-tls` digunakan untuk mengawal keselamatan penghantaran; `--no-tls` mempunyai keutamaan tertinggi.
- Hasilnya disatukan dalam format jadual tersusun, CSV atau JSON; dalam JSON, integer, nombor titik apung dan nilai Boolean dikekalkan dalam jenis asalnya, manakala semua nilai lain dikeluarkan sebagai rentetan.
- Apabila pelayan mengembalikan `42501`, proses akan ditamatkan dengan kod keluar bukan sifar dan mencetak petunjuk HINT yang boleh diambil tindakan.

## Bina dan Jalankan

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Anda juga boleh terus menjalankan:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Pilihan Global

| Pilihan | Penerangan |
| --- | --- |
| `--host <HOST>` | Alamat PostgreSQL / anydbd, lalai `127.0.0.1` |
| `--port <PORT>` | Port, lalai `5432` |
| `--user <USER>` | Log masuk sebagai peranan, boleh ditulis dalam bentuk `role@org` |
| `--password <PASSWORD>` | Kata laluan; jika tidak disediakan, ia akan dibaca daripada `PGPASSWORD` |
| `--database <DATABASE>` | Pangkalan data sasaran |
| `--org <ORG>` | Organisasi sesi; keutamaannya lebih tinggi daripada organisasi dalam `role@org` |
| `--keyspace-prefix <PREFIX>` | Awalan ruang kunci untuk API v2, lalai `anydb` |
| `--pd <PD>` | Alamat HTTP PD, lalai `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Paksa penggunaan penghantaran teks biasa, abaikan `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; lalai `table` |
| `--config <PATH>` | Membaca fail konfigurasi `.nt` |

`--keyspace-prefix` yang disediakan secara eksplisit akan dihantar sebagai parameter permulaan `keyspace` kepada anydbd, dan juga digunakan oleh subperintah `keyspace` / `doctor` untuk mengakses PD API v2.

Penyahurutan log masuk adalah selaras dengan `pg/server`:

1. `--org` dihantar melalui parameter permulaan `org` dan `options=-c org=...`.
2. `--user role@org` menghantar nama peranan komposit secara terus kepada pelayan untuk dinyahurai.
3. SNI TLS menggunakan `--host`; apabila sijil meliputi konvensyen `<org>.domain`, pelayan akan menganalisis org daripada label paling kiri.

## Fail Konfigurasi

Contoh konfigurasi NestedText:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` hanya digunakan sebagai nilai sandaran untuk `statement_timeout` apabila parameter masa tamat tidak dinyatakan secara eksplisit dalam `org create` / `org set-timeout`. CLI tidak menetapkan had atas global yang ketat; had yang berkuat kuasa ialah nilai bukan sifar terkecil pada peringkat organisasi, pangkalan data, peranan dan sesi.

## Subperintah

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` boleh digunakan berulang kali. Dalam mod interaktif, pernyataan diakhiri dengan `;`, manakala `\q`, `quit` atau `exit` boleh menamatkan sesi. `RowDescription` dan `DataRow` dinyahurai terus oleh lapisan protokol; mod jadual mengumpul baris untuk mengira lebar lajur; format CSV / JSON juga disokong.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` secara lalai hanya melaksanakan operasi muat; jika keyspace tidak wujud, tambah `--auto-create` untuk menghantar permintaan `POST /pd/api/v2/keyspaces`. Apabila status bukan `ENABLED`, `state` akan mengembalikan kod keluar bukan sifar.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` melaksanakan `SET anydb.org` dalam sesi semasa, tetapi tetapan ini tidak dikekalkan selepas proses ditamatkan; perintah seterusnya perlu menghantar `--org acme` secara eksplisit.

Parameter masa tamat menyokong akhiran `ms`, `s`, `m`, `h` dan `d`, lalu menjana `CREATE ORG ... WITH (...)` atau `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Apabila `SET` melebihi had organisasi semasa, atau apabila had dalaman organisasi ditetapkan kepada `0`, pelayan mengembalikan `42501`; CLI akan memaparkan ralat tersebut seperti sedia ada dan mencadangkan agar nilai dikurangkan atau menghubungi `OrgAdmin`. `RESET` akan menyebabkan lapisan sub mewarisi semula had organisasi.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Peranan disimpan dalam `SYS_META_ROLE` (jadual fizikal 14) dan diasingkan mengikut organisasi; peranan dengan nama yang sama tidak kelihatan dalam organisasi lain. `--conn-limit` dan had masa tamat juga tertakluk kepada had organisasi.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` melaksanakan pengekodan halaman set kunci melalui `ORDER BY <pk>` (iaitu `WHERE (pk...) > (last_pk...)`), lalu mengira cincangan XOF deterministik 256-bit (`ihash`) secara penstriman baris demi baris dengan memori O(1). Setiap blok membandingkan bilangan baris dan nilai cincangan; apabila perbezaan pertama ditemui, ia mengeluarkan bilangan baris yang telah disahkan dan mengembalikan kod keluar bukan sifar. `--sslmode` / `--no-tls` akan digunakan pada kedua-dua belah pihak.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Query baca sahaja terhadap `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` dan `pg_billing_usage_daily`. Apabila format global ialah `table`, `export` akan beralih secara automatik kepada CSV; gunakan `--format json` untuk mengeksport dalam format JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Periksa secara berturutan versi PD, status ruang kunci API v2, bilangan Region, senarai Store (jika PD menyediakan `slow_score`, periksalah juga), serta sambungan teks biasa dan respons `SSLRequest` pada port PostgreSQL. Apabila pengesanan PD, TiKV (bilangan Region atau status Store) atau PostgreSQL gagal, atau apabila ruang kunci tiada/dinonaktifkan, Store luar talian/dibenamkan, atau `slow_score` melebihi 1, program akan mengembalikan kod keluar bukan sifar; namun, output diagnostik yang lengkap tetap akan dijana.

## Penerangan berkaitan TLS

- `disable`: Hantar hanya `StartupMessage` teks biasa.
- `allow`: Hantar dahulu `StartupMessage` teks biasa; jika pelayan menolaknya (contohnya mengembalikan `28000`), sambung semula dan naik taraf kepada TLS melalui `SSLRequest`. Selaras dengan kelakuan libpq.
- `prefer`: Hantar dahulu `SSLRequest`; jika pelayan menerimanya, naik taraf kepada TLS, jika ditolak atau rundingan gagal, beralih semula kepada sambungan teks biasa.
- `require`: Mesti naik taraf kepada TLS, tetapi sijil tidak disahkan (selaras dengan semantik libpq).
- `verify-ca`: Sahkan rantaian sijil, tetapi tidak sahkan nama hos; `verify-full`: Sahkan kedua-dua rantaian sijil dan nama hos. Baca sijil akar daripada `SSL_CERT_FILE` terlebih dahulu; jika tidak ditemui, cuba pakej sijil sistem yang lazim secara berturutan (Debian, RHEL, Alpine dan laluan lain), dan akhirnya beralih semula kepada direktori `SSL_CERT_DIR`.

## Had yang diketahui

- Output `repl slot-status` ialah LSN mentah daripada `pg_replication_slots`; kependaman hujung ke hujung bagi `pgoutput` dan `ResolvedTs` TiKV memerlukan sambungan terus kepada masa jalanan TiKV/CDC, tetapi CLI ini tidak mewujudkan sambungan sedemikian.
- `doctor` akan melaporkan status PD, ruang kunci, jumlah Region, kesihatan Store (termasuk `slow_score` yang disediakan oleh PD), serta kebolehcapaian port PG; taburan Region peringkat jadual dan pengesanan titik panas memerlukan antara muka statistik PD tambahan.

## Ujian

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Skop liputan ujian:

- Penguraian `clap_args`, keutamaan konfigurasi `serde_nt`, `--sslmode` / `--no-tls` serta format sasaran `role@org`.
- Penjanaan SQL, penguraian tempoh, pemformatan JSON/CSV dan logik pembahagian kelompok ikut cincangan.
- Penjawab simulasi PG Wire ringan yang dibina berasaskan pendengar `pg/net`: menyokong pengesahan teks biasa dan SCRAM-SHA-256, `shell -c`, `billing current`, pengesahan telap DDL `org create` serta telapan `42501`.
- `sslmode=allow` akan menyambung semula dan naik taraf kepada TLS selepas sambungan teks biasa ditolak akibat ralat `28000`; sambungan masih boleh digunakan semula walaupun ralat `hash_page` berlaku.
- Simulasikan titik akhir PD dan PG untuk mengesahkan sama ada `doctor` mengembalikan kod keluar bukan sifar apabila Store luar talian atau terbeban, bilangan Region tiada, atau TLS yang diperlukan ditolak.
