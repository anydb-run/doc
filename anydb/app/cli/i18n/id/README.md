# anydb_cli

`anydb` adalah pintu masuk baris perintah terpadu anydb: sekaligus klien interaktif PostgreSQL v3 yang diimplementasikan murni dalam Rust, dan alat operasional satu pintu untuk tenant, database, peran, replikasi, serta penagihan. Nama biner-nya adalah `anydb`, nama crate-nya adalah `anydb_cli`, secara sengaja tidak bergantung pada `app/embed`, sehingga dapat dibangun paralel dengan mesin tertanam.

Lapisan protokol secara langsung menggunakan framing dan transmisi TLS dari [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), paket startup dari [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto), SCRAM-SHA-256, serta encoding/decoding `RowDescription` dan `DataRow`. Keyspace dan perintah inspeksi diakses melalui PD HTTP API v2, tanpa perlu menjalankan runtime klien TiKV.

## Fitur

- Runtime `hio` single-core; koneksi, TLS, dan permintaan PD HTTP semuanya diselesaikan di core saat ini, tanpa status yang dibagikan antar-thread.
- `clap_args` menangani parsing baris perintah, mendukung `--version` / `--help` otomatis; setiap sub-perintah memiliki halaman bantuan yang independen.
- `serde_nt` membaca konfigurasi NestedText; prioritas tetap: baris perintah > variabel lingkungan > `.nt` > nilai default.
- Autentikasi mendukung cleartext, MD5, dan SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` dan `--no-tls` mengontrol
- Output secara seragam ditampilkan sebagai tabel yang sejajar, CSV, atau JSON; dalam JSON, nilai integer, float, dan boolean mempertahankan tipe aslinya, sedangkan sisanya dikeluarkan sebagai string.
- Ketika `42501` dikembalikan oleh server, proses akan keluar dengan kode non-nol dan mencetak HINT yang dapat ditindaklanjuti.

## Build dan Run

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Anda juga dapat langsung menjalankannya:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opsi Global

| Opsi | Deskripsi |
| --- | --- |
| `--host <HOST>` | Alamat PostgreSQL / anydbd, default `127.0.0.1` |
| `--port <PORT>` | Port, default `5432` |
| `--user <USER>` | Peran login, dapat ditulis sebagai `role@tenant` |
| `--password <PASSWORD>` | Kata sandi; jika tidak diberikan, akan membaca `PGPASSWORD` |
| `--database <DATABASE>` | Database target |
| `--tenant <TENANT>` | Tenant sesi; lebih diutamakan daripada tenant dalam `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Prefiks keyspace API v2, default `anydb` |
| `--pd <PD>` | Alamat HTTP PD, default `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Memaksa teks biasa, mengabaikan `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, default `table` |
| `--config <PATH>` | Membaca file konfigurasi `.nt` |

`--keyspace-prefix` yang diberikan secara eksplisit akan dikirim ke anydbd sebagai parameter startup `keyspace`, dan sekaligus digunakan oleh subperintah `keyspace` / `doctor` untuk mengakses PD API v2.

Perutean login diselaraskan dengan `pg/server`:

1. `--tenant` diteruskan melalui parameter startup `tenant` dan `options=-c tenant=...`.
2. `--user role@tenant` langsung menyerahkan nama peran komposit tersebut ke server untuk diurai.
3. TLS SNI menggunakan `--host`; ketika sertifikat ditimpa sesuai konvensi `<tenant>.domain`, server akan mengambil tenant berdasarkan label paling kiri.

## File Konfigurasi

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

`default_tenant_timeout` hanya berlaku sebagai cadangan `statement_timeout` ketika `tenant create` / `tenant set-timeout` tidak secara eksplisit memberikan parameter timeout apa pun. CLI tidak memberlakukan batas atas global yang kaku; batasan akhir diambil dari nilai non-nol terkecil di antara empat lapisan: tenant, database, peran, dan sesi.

## Subperintah

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` dapat diulang. Dalam mode interaktif, pernyataan diakhiri dengan `;`, sedangkan `\q`, `quit`, atau `exit` untuk keluar. `RowDescription` dan `DataRow` langsung diurai oleh lapisan protokol; mode tabel akan mengumpulkan baris untuk menghitung lebar kolom; CSV / JSON juga mendukungnya.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` secara default hanya memuat; jika tidak ada, tambahkan `--auto-create` untuk memanggil `POST /pd/api/v2/keyspaces`. `state` akan mengembalikan kode keluar non-nol jika statusnya bukan `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` menjalankan `SET anydb.tenant` pada sesi saat ini dan tidak dipertahankan setelah proses keluar; untuk perintah berikutnya, harap berikan `--tenant acme` secara eksplisit.

Parameter timeout mendukung sufiks `ms`, `s`, `m`, `h`, `d`, dan menghasilkan `CREATE TENANT ... WITH (...)` atau `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` yang melebihi batas atas tenant saat ini atau yang mengatur batas atas dalam tenant menjadi `0` akan menyebabkan server mengembalikan `42501`; CLI akan menampilkannya apa adanya dan menyarankan untuk menurunkan nilainya atau menghubungi `TenantAdmin`. `RESET` membuat lapisan bawah kembali mewarisi batas atas tenant.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Peran disimpan dalam `SYS_META_ROLE` (tabel fisik 14) dan diisolasi berdasarkan tenant; peran dengan nama yang sama tidak terlihat di tenant lain. `--conn-limit` dan batas atas timeout juga tunduk pada batasan tenant.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` melakukan paginasi keyset berdasarkan `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), menghitung hash XOF deterministik 256 bit (`ihash`) secara streaming per baris, dengan penggunaan memori O(1). Setiap blok membandingkan jumlah baris dan hash; perbedaan pertama akan menampilkan jumlah baris yang telah diverifikasi dan mengembalikan kode keluar non-nol. `--sslmode` / `--no-tls` berlaku untuk kedua sisi secara bersamaan.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Menjalankan kueri hanya-baca `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, dan `pg_billing_usage_daily`. Saat format global adalah `table`, `export` secara otomatis beralih ke CSV; gunakan `--format json` untuk mengekspor JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Secara berurutan memeriksa versi PD, status keyspace API v2, jumlah Region, daftar Store (termasuk `slow_score`, jika disediakan PD), serta konektivitas teks biasa dan respons `SSLRequest` pada port PostgreSQL. Kegagalan deteksi PD, TiKV (jumlah Region atau status Store), atau PostgreSQL, serta keyspace yang hilang, tidak diaktifkan, Store luring, tombstone, atau `slow_score` lebih tinggi dari 1 akan mengembalikan kode keluar non-nol; hasil diagnostik tetap ditampilkan secara lengkap.

## Catatan TLS

- `disable`: Hanya mengirim `StartupMessage` dalam teks biasa.
- `allow`: Pertama-tama mengirim `StartupMessage` dalam teks biasa; jika server menolak (misalnya `28000`), terhubung kembali dan meningkatkan ke TLS melalui `SSLRequest`. Konsisten dengan libpq.
- `prefer`: Pertama-tama mengirim `SSLRequest`; jika server menerimanya, tingkatkan ke TLS. Jika ditolak atau negosiasi gagal, kembali ke teks biasa.
- `require`: Wajib meningkatkan ke TLS, tetapi tidak memverifikasi sertifikat (semantik konsisten dengan libpq).
- `verify-ca`: Memverifikasi rantai sertifikat tetapi tidak memverifikasi nama host; `verify-full`: Memverifikasi rantai sertifikat sekaligus nama host. Sertifikat root lebih dulu membaca `SSL_CERT_FILE`, jika tidak ada, secara berurutan mencari bundle sistem yang umum (path Debian, RHEL, Alpine, dll.), dan terakhir kembali ke direktori `SSL_CERT_DIR`.

## Batas yang diketahui

- Output `repl slot-status` menampilkan LSN mentah dari `pg_replication_slots`; latensi ujung-ke-ujung `pgoutput` dan `ResolvedTs` TiKV memerlukan koneksi langsung ke runtime TiKV/CDC, yang tidak dibuat oleh CLI ini.
- `doctor` memberikan informasi tentang PD, keyspace, jumlah total Region, kesehatan Store (termasuk `slow_score` yang diekspos PD), dan keterjangkauan port PG; distribusi Region per tabel dan hotspot memerlukan antarmuka statistik PD tambahan.

## Pengujian

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Cakupan pengujian:

- Parsing `clap_args`, prioritas konfigurasi `serde_nt`, format target `--sslmode` / `--no-tls` dan `role@tenant`.
- Generator SQL, parsing durasi, format JSON/CSV, dan logika chunking hash.
- Responder PG Wire mock ringan yang dibangun menggunakan listener `pg/net`: autentikasi cleartext dan SCRAM-SHA-256, `shell -c`, `billing current`, verifikasi DDL `tenant create` secara mentah, serta proksi `42501`.
- `sslmode=allow` terhubung kembali dan meningkatkan ke TLS setelah teks biasa ditolak dengan `28000`; koneksi tetap dapat digunakan kembali setelah terjadi kesalahan pada `hash_page`.
- Menyimulasikan endpoint PD dan PG untuk memverifikasi bahwa `doctor` mengembalikan kode keluar non-nol saat Store luring atau beban tinggi, jumlah Region hilang, atau TLS yang wajib ditolak.
