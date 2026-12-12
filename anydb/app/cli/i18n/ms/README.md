# anydb_cli

`anydb` ialah entri titik baris perintah bersepadu anydb: ia merupakan klien interaktif PostgreSQL v3 yang diimplementasikan secara penuh dalam Rust, sekaligus alat operasi bersepadu untuk tenant, pangkalan data, peranan, replication dan pengebilan. Nama binari ialah `anydb`, nama crate ialah `anydb_cli`, yang sengaja tidak bergantung pada `app/embed`, maka ia boleh dibina secara selari dengan enjin terbenam.

Lapis protokol terus mengguna semula pembungkusan bingkai dan penghantaran TLS dari [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), pek start, SCRAM-SHA-256 serta pengekodan/penguraian `RowDescription` dan `DataRow` dari [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Perintah keyspace dan pemeriksaan akses melalui PD HTTP API v2, tanpa memerlukan permulaan runtime klien TiKV.

## Ciri-ciri

- Runtime `hio` teras tunggal; sambungan, TLS dan permintaan PD HTTP semuanya selesai di teras semasa, tiada perkongsian keadaan rentang helai.
- `clap_args` bertanggungjawab terhadap penguraian baris perintah, menyokong `--version` / `--help` secara automatik; setiap subperintah mempunyai halaman bantuan tersendiri.
- `serde_nt` membaca konfigurasi NestedText; keutamaan tetap sebagai baris perintah > pemboleh ubah persekitaran > `.nt` > nilai lalai.
- Autentikasi menyokong teks telus, MD5 dan SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` dan `--no-tls` mengawal keselamatan penghantaran; `--no-tls` mempunyai keutamaan tertinggi.
- Keputusan diterbitkan secara bersepadu sebagai jadual selaras, CSV atau JSON; dalam JSON, nilai integer, titik apung dan bolean mengekalkan jenis asli, manakala yang lain diterbitkan sebagai rentetan.
- Apabila `42501` dikembalikan oleh pelayan, proses tamat dengan kod bukan sifar dan mencetak HINT yang boleh ditindaklanjuti.

## Pembinaan dan Pelaksanaan

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Anda juga boleh menjalankannya secara terus:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Pilihan Global

| Pilihan | Penerangan |
| --- | --- |
| `--host <HOST>` | Alamat PostgreSQL / anydbd, lalai `127.0.0.1` |
| `--port <PORT>` | Port, lalai `5432` |
| `--user <USER>` | Peranan log masuk, boleh ditulis sebagai `role@tenant` |
| `--password <PASSWORD>` | Kata laluan; jika tidak diberikan, baca dari `PGPASSWORD` |
| `--database <DATABASE>` | Pangkalan data sasaran |
| `--tenant <TENANT>` | Tenant sesian; lebihutamakan tenant dalam `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Awalan keyspace API v2, lalai `anydb` |
| `--pd <PD>` | Alamat PD HTTP, lalai `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Paksa teks telus, abaikan `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, lalai `table` |
| `--config <PATH>` | Baca fail konfigurasi `.nt` |

`--keyspace-prefix` yang diberikan secara eksplisit akan dihantar sebagai parameter start `keyspace` kepada anydbd, dan pada masa yang sama digunakan oleh subperintah `keyspace` / `doctor` untuk mengakses PD API v2.

Laluan log masuk selaras dengan `pg/server`:

1. `--tenant` dihantar melalui parameter start `tenant` dan `options=-c tenant=...`.
2. `--user role@tenant` terus menyerahkan nama peranan composit kepada pelayan untuk diuraikan.
3. TLS SNI menggunakan `--host`; apabila sijil diatasi mengikut konvensyen `<tenant>.domain`, pelayan akan mendapatkan tenant melalui label paling kiri.

## Fail Konfigurasi

Contoh konfigurasi NestedText:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` hanya digunakan sebagai salasil `statement_timeout` apabila `tenant create` / `tenant set-timeout` tidak memberikan mana-mana parameter timeout secara eksplisit. CLI tidak mengenakan mana-mana had global yang keras; had akhir ditentukan oleh nilai minimum bukan sifar merentangi empat lapisan: tenant, pangkalan data, peranan dan sesian.

## Subperintah

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` boleh diulang. Mod interaktif mengakhiri penyata dengan `;`, `\q`, `quit`, `exit` untuk keluar. `RowDescription` dan `DataRow` diurai terus oleh lapis protokol; mod jadual mengumpul baris untuk mengira lebar lajur; CSV / JSON juga disokong.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` secara lalai hanya memuatkan; jika tiada, tambah `--auto-create` untuk menggunakan `POST /pd/api/v2/keyspaces`. `state` mengembalikan kod exit bukan sifar apabila status bukan `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` melaksanakan `SET anydb.tenant` dalam sesian semasa, tidak dikekalkan selepas proses tamat; untuk perintah seterusnya, sila hantar `--tenant acme` secara eksplisit.

Parameter timeout menyokong suffix `ms`, `s`, `m`, `h`, `d`, menghasilkan `CREATE TENANT ... WITH (...)` atau `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Apabila `SET` melebihi had tenant semasa atau menetapkan had dalam tenant kepada `0`, pelayan mengembalikan `42501`; CLI memaparkannya seperti asal dan mencadangkan mengurangkan nilai atau menghubungi `TenantAdmin`. `RESET` membolehkan lapisan sub mewarisi semula had tenant.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Peranan disimpan dalam `SYS_META_ROLE` (tabel fizikal 14), dipisahkan mengikut tenant; peranan bernama sama tidak dapat dilihat dalam tenant lain. `--conn-limit` dan had timeout juga tertakluk kepada kekangan langit-langit tenant.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` melakukan penomboran halaman keyset mengikut `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), mengira cincangan XOF deterministik 256-bit (`ihash`) secara penstriman baris demi baris, dengan penggunaan memori O(1). Setiap blok membandingkan bilangan baris dan cincangan; perbezaan pertama akan mengeluarkan bilangan baris yang telah disahkan dan mengembalikan kod keluar bukan sifar. `--sslmode` / `--no-tls` berkuat kuasa pada kedua-dua hujung serentak.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Pertanyaan baca sahaja `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` dan `pg_billing_usage_daily`. `export` secara automatik bertukar kepada CSV apabila format global ialah `table`; JSON boleh dieksport dengan `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Semak secara berurutan versi PD, status keyspace API v2, bilangan Region, senarai Store (termasuk `slow_score`, jika disediakan oleh PD), serta kebolehsambungan cleartext dan respons `SSLRequest` pada port PostgreSQL. Jika pemeriksaan PD, TiKV (bilangan Region atau status Store) atau PostgreSQL gagal, serta keyspace tiada, tidak diaktifkan, Store luar talian, tanda kubur atau `slow_score` melebihi 1, kod keluar bukan sifar dikembalikan, namun hasil diagnosis tetap dikeluarkan sepenuhnya.

## Penerangan TLS

- `disable`: Hanya menghantar `StartupMessage` cleartext.
- `allow`: Mula-mula menghantar `StartupMessage` cleartext; apabila pelayan menolak (contohnya `28000`), sambung semula dan naik taraf TLS melalui `SSLRequest`. Sama seperti libpq.
- `prefer`: Mula-mula menghantar `SSLRequest`; jika pelayan menerima, naik taraf TLS; jika ditolak atau handshake gagal, kembali kepada cleartext.
- `require`: Mesti naik taraf TLS, tetapi tidak mengesahkan sijil (sama dengan semantik libpq).
- `verify-ca`: Mengesahkan rantaian sijil tetapi tidak nama hos; `verify-full`: mengesahkan kedua-dua rantaian sijil dan nama hos. Sijil akar dibaca terlebih dahulu daripada `SSL_CERT_FILE`; jika tiada, bundle sistem biasa dikesan secara berurutan (laluan Debian, RHEL, Alpine dsb.), dan akhirnya kembali kepada direktori `SSL_CERT_DIR`.

## Batasan diketahui

- `repl slot-status` mengeluarkan LSN mentah `pg_replication_slots`; kependaman hujung ke hujung `pgoutput` dan `ResolvedTs` TiKV memerlukan sambungan terus kepada runtime TiKV/CDC, CLI ini tidak mewujudkan sambungan tersebut.
- `doctor` memberikan PD, keyspace, jumlah Region, kesihatan Store (termasuk `slow_score` yang didedahkan PD) dan kebolehcapaian port PG; taburan Region dan titik panas setiap jadual memerlukan antara muka statistik PD tambahan.

## Ujian

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Liputan ujian:

- Penghuraian `clap_args`, keutamaan konfigurasi `serde_nt`, pemformatan sasaran `--sslmode` / `--no-tls` dan `role@tenant`.
- Penjanaan SQL, penghuraian tempoh, pemformatan JSON/CSV dan logik pembahagian cincangan.
- Responder PG Wire mock ringan yang dibina menggunakan pendengar `pg/net`: pengesahan cleartext dan SCRAM-SHA-256, `shell -c`, `billing current`, pengesahan asal DDL `tenant create`, serta penyampaian telus `42501`.
- `sslmode=allow` menyambung semula dan menaik taraf TLS selepas cleartext ditolak dengan `28000`; sambungan masih boleh digunakan semula selepas ralat `hash_page`.
- Simulasi titik akhir PD dan PG, mengesahkan bahawa `doctor` mengembalikan kod keluar bukan sifar apabila Store luar talian atau beban tinggi, bilangan Region tiada, atau TLS yang diperlukan ditolak.
