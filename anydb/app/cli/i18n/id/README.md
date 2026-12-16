# anydb_cli

`anydb` adalah titik masuk baris perintah terpadu untuk anydb: baik klien interaktif pure-Rust untuk PostgreSQL v3 maupun alat operasional serba-ada untuk organisasi, basis data, peran, replikasi, dan penagihan. Binari ini bernama `anydb`, krate ini bernama `anydb_cli`, dan secara sengaja menghindari ketergantungan pada `app/embed` agar dapat dibangun secara paralel dengan mesin tertanam.

Lapisan protokol secara langsung menggunakan ulang framing dan transmisi TLS dari [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), serta paket startup, SCRAM-SHA-256, enkode/demodek `RowDescription`, dan `DataRow` dari [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Perintah keyspace dan pemeriksaan kesehatan diakses melalui API HTTP PD v2 dan tidak memerlukan memulai runtime klien TiKV.

## Fitur

- Pada runtime `hio` single-core, koneksi, TLS, dan permintaan HTTP PD semuanya ditangani di core saat ini, tanpa keadaan yang dibagikan antar thread.
- `clap_args` menangani analisis baris perintah dan mendukung `--version` / `--help` otomatis; setiap subperintah memiliki halaman bantuan khusus masing-masing.
- `serde_nt` membaca konfigurasi NestedText; prioritas ditetapkan sebagai baris perintah > variabel lingkungan > `.nt` > nilai bawaan.
- Autentikasi mendukung cleartext, MD5, dan SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` dan `--no-tls` mengatur keamanan transmisi; `--no-tls` memiliki prioritas tertinggi.
- Hasil secara seragam dikeluarkan sebagai tabel sejajar, CSV, atau JSON; pada JSON, bilangan bulat, bilangan desimal, dan boolean mempertahankan tipe natifnya, sedangkan semua nilai lainnya dikeluarkan sebagai string.
- Ketika `42501` dikembalikan oleh server, proses berakhir dengan kode non-nol dan mencetak HINT yang dapat ditindaklanjuti.

## Membangun dan Menjalankan

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Anda juga dapat menjalankannya secara langsung:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opsi Global

| Opsi | Deskripsi |
| --- | --- |
| `--host <HOST>` | Alamat PostgreSQL / anydbd, bawaan `127.0.0.1` |
| `--port <PORT>` | Port, bawaan `5432` |
| `--user <USER>` | Peran login, yang dapat ditulis sebagai `role@org` |
| `--password <PASSWORD>` | Kata sandi; jika tidak diberikan, membaca `PGPASSWORD` |
| `--database <DATABASE>` | Basis data target |
| `--org <ORG>` | Org sesi; memiliki prioritas di atas org dalam `role@org` |
| `--keyspace-prefix <PREFIX>` | Awalan keyspace API v2, bawaan `anydb` |
| `--pd <PD>` | Alamat HTTP PD, bawaan `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Memaksa teks biasa, mengabaikan `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; default `table` |
| `--config <PATH>` | Membaca file konfigurasi `.nt` |

Nilai `--keyspace-prefix` yang diberikan secara eksplisit dikirim ke anydbd sebagai parameter startup `keyspace` dan sekaligus digunakan oleh subperintah `keyspace` / `doctor` untuk mengakses PD API v2.

Perutean login diselaraskan dengan `pg/server`:

1. `--org` diteruskan melalui parameter startup `org` dan `options=-c org=...`.
2. `--user role@org` meneruskan nama peran gabungan secara langsung ke server untuk resolusi.
3. SNI TLS menggunakan `--host`; ketika sertifikat menimpa konvensi `<org>.domain`, server meresolusi org dari label paling kiri.

## File Konfigurasi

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

`default_org_timeout` berfungsi sebagai cadangan untuk `statement_timeout` hanya jika tidak ada parameter timeout yang ditentukan secara eksplisit dalam `org create` / `org set-timeout`. CLI tidak memberlakukan batas keras global; batas efektif adalah nilai non-nol terkecil di antara lapisan org, database, peran, dan sesi.

## Subperintah

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` dapat diulang. Dalam mode interaktif, pernyataan diakhiri dengan `;`, dan `\q`, `quit`, atau `exit` mengakhiri sesi. `RowDescription` dan `DataRow` diparsing langsung oleh lapisan protokol; mode tabel mengumpulkan baris untuk menghitung lebar kolom; CSV / JSON juga didukung.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` secara default hanya melakukan pemuatan; jika keyspace tidak ada, tambahkan `--auto-create` untuk mengirimkan permintaan `POST /pd/api/v2/keyspaces`. `state` mengembalikan kode keluar non-nol ketika statusnya bukan `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` mengeksekusi `SET anydb.org` dalam sesi saat ini dan tidak bertahan setelah proses berakhir; perintah berikutnya harus secara eksplisit meneruskan `--org acme`.

Parameter timeout mendukung sufiks `ms`, `s`, `m`, `h`, dan `d`, lalu menghasilkan `CREATE ORG ... WITH (...)` atau `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Saat `SET` melebihi batas org saat ini atau mengatur batas intra-org menjadi `0`, server mengembalikan `42501`; CLI menampilkannya apa adanya dan menyarankan untuk menurunkan nilai tersebut atau menghubungi `OrgAdmin`. `RESET` menyebabkan lapisan anak mewarisi kembali batas org.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Peran disimpan dalam `SYS_META_ROLE` (tabel fisik 14) dan diisolasi berdasarkan org; peran dengan nama yang sama tidak terlihat di org lain. `--conn-limit` dan batas timeout juga dibatasi oleh batas atas org.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` melakukan paginasi set kunci melalui `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), menghitung aliran hash XOF deterministik 256-bit (`ihash`) secara baris demi baris dengan memori O(1). Setiap blok membandingkan jumlah baris dan hash; ketidaksesuaian pertama akan menampilkan jumlah baris yang diverifikasi dan mengembalikan kode keluar non-nol. `--sslmode` / `--no-tls` diterapkan pada kedua ujung secara bersamaan.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Kueri hanya-baca terhadap `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, dan `pg_billing_usage_daily`. `export` secara otomatis beralih ke CSV ketika format global adalah `table`; gunakan `--format json` untuk mengekspor sebagai JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Memeriksa secara berurutan versi PD, status keyspace API v2, jumlah Region, daftar Store (termasuk `slow_score` jika disediakan oleh PD), serta konektivitas plaintext dan respons `SSLRequest` pada port PostgreSQL. Kode keluar non-nol dikembalikan jika pemeriksaan PD, TiKV (jumlah Region atau status Store), atau PostgreSQL gagal, atau jika keyspace hilang atau dinonaktifkan, Store offline atau dihapus, atau `slow_score` melebihi 1; output diagnostik lengkap tetap dihasilkan.

## Catatan TLS

- `disable`: Hanya mengirimkan `StartupMessage` plaintext.
- `allow`: Pertama-tama mengirimkan `StartupMessage` plaintext; jika server menolaknya (misalnya, `28000`), terhubung kembali dan meningkatkan ke TLS melalui `SSLRequest`. Konsisten dengan libpq.
- `prefer`: Pertama-tama mengirimkan `SSLRequest`; meningkatkan ke TLS jika server menerimanya, dan kembali ke plaintext jika ditolak atau jika jabat tangan gagal.
- `require`: Peningkatan TLS wajib dilakukan, tetapi sertifikat tidak divalidasi (konsisten dengan semantik libpq).
- `verify-ca`: Memvalidasi rantai sertifikat tetapi tidak hostname; `verify-full`: memvalidasi baik rantai maupun hostname. Sertifikat root dibaca dari `SSL_CERT_FILE` terlebih dahulu; jika tidak, bundel sistem umum (Debian, RHEL, Alpine, dan jalur lainnya) diperiksa secara berurutan, dengan fallback terakhir ke direktori `SSL_CERT_DIR`.

## Keterbatasan yang diketahui

- `repl slot-status` menghasilkan LSN mentah dari `pg_replication_slots`; latensi ujung-ke-ujung untuk `pgoutput` dan `ResolvedTs` TiKV memerlukan koneksi langsung ke runtime TiKV/CDC, yang tidak dibuat oleh CLI ini.
- `doctor` melaporkan PD, keyspace, jumlah total Region, kesehatan Store (termasuk `slow_score` yang diekspos oleh PD), dan keterjangkauan port PG; distribusi Region per tabel dan deteksi hotspot memerlukan antarmuka statistik PD tambahan.

## Pengujian

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Cakupan pengujian:

- Parsing `clap_args`, prioritas konfigurasi `serde_nt`, `--sslmode` / `--no-tls`, dan pemformatan target `role@org`.
- Generasi SQL, parsing durasi, pemformatan JSON/CSV, dan logika pembagian hash.
- Penanggap Wire PG ringan yang dibangun di atas pendengar `pg/net`: autentikasi cleartext dan SCRAM-SHA-256, validasi DDL pass-through `shell -c`, `billing current`, dan `org create`, serta passthrough `42501`.
- `sslmode=allow` terhubung kembali dan meningkatkan ke TLS setelah plaintext ditolak dengan `28000`; koneksi tetap dapat digunakan kembali setelah kesalahan `hash_page`.
- Menyimulasikan endpoint PD dan PG untuk memverifikasi bahwa `doctor` mengembalikan kode keluar non-nol ketika Store sedang offline atau kelebihan beban, jumlah Region tidak tersedia, atau TLS yang diperlukan ditolak.
