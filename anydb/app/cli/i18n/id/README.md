# anydb_cli

`anydb` adalah antarmuka baris perintah terpadu untuk anydb: ia merupakan klien interaktif Rust murni untuk PostgreSQL v3, sekaligus alat operasional untuk mengelola organisasi, database, peran, replikasi, dan penagihan. File biner ini dinamai `anydb`, crate-nya dinamai `anydb_cli`, dan sengaja dibuat tanpa bergantung pada `app/embed` agar dapat dibangun secara paralel dengan mesin tertanam.

Lapisan protokol secara langsung menggunakan kembali format frame dan transmisi TLS dari [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), serta pengodean/penguraian paket startup, SCRAM-SHA-256, `RowDescription`, dan `DataRow` dari [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto).

## Fitur

- Di bawah runtime `hio` single-core, koneksi dan negosiasi TLS keduanya diproses pada core yang sama, tanpa ada status yang dibagikan antar thread.
- `clap_args` menangani parsing perintah baris dan menyediakan `--version` / `--help` secara otomatis; setiap sub-perintah memiliki halaman bantuan tersendiri.
- `serde_nt` digunakan untuk membaca konfigurasi NestedText; prioritasnya tetap: perintah baris > variabel lingkungan > file `.nt` > nilai default.
- Otentikasi mendukung plaintext, MD5, dan SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` dan `--no-tls` digunakan untuk mengontrol keamanan transmisi; di antaranya, `--no-tls` memiliki prioritas tertinggi.
- Hasil selalu dioutput dalam format tabel selaras, CSV, atau JSON; pada JSON, bilangan bulat, floating-point, dan nilai boolean tetap mempertahankan tipe natifnya, sedangkan semua nilai lainnya dioutput sebagai string.
- Ketika server mengembalikan `42501`, proses akan berakhir dengan exit code non-nol dan mencetak satu baris HINT yang actionable.

## Membangun dan Menjalankan

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Anda juga dapat menjalankannya secara langsung dengan:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opsi Global

- `--host <HOST>`: alamat PostgreSQL / anydbd, default `127.0.0.1`
- `--port <PORT>`: port, default `5432`
- `--user <USER>`: peran login, dapat ditulis dalam format `role@org`
- `--password <PASSWORD>`: kata sandi; jika tidak disediakan, akan dibaca dari `PGPASSWORD`
- `--database <DATABASE>`: database target
- `--org <ORG>`: organisasi sesi; prioritasnya lebih tinggi daripada organisasi dalam `role@org`
- `--keyspace-prefix <PREFIX>`: awalan keyspace yang digunakan bersama oleh semua mesin, default `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: memaksa penggunaan transmisi teks biasa dan mengabaikan `sslmode`
- `--format <FORMAT>`: `table`, `json`, `csv`; default `table`
- `--config <PATH>`: membaca file konfigurasi `.nt`

`--keyspace-prefix` yang disediakan secara eksplisit akan diteruskan ke anydbd sebagai parameter startup `keyspace`.

Perutean login konsisten dengan `pg/server`:

1. `--org` diteruskan melalui parameter startup `org` dan `options=-c org=...`.
2. `--user role@org` meneruskan nama peran gabungan secara langsung ke server untuk diurai.
3. TLS SNI menggunakan `--host`; ketika sertifikat mencakup konvensi `<org>.domain`, server akan mengekstrak org dari label paling kiri.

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
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` hanya menjadi nilai cadangan untuk `statement_timeout` ketika parameter timeout tidak ditentukan secara eksplisit dalam `org create` / `org set-timeout`. CLI tidak menetapkan batas atas global yang kaku; batasan yang benar-benar berlaku adalah nilai non-nol terkecil di setiap tingkatan: org, database, peran, dan sesi.

## Subperintah

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` dapat digunakan berulang kali. Dalam mode interaktif, pernyataan diakhiri dengan `;`, sedangkan `\q`, `quit`, atau `exit` dapat mengakhiri sesi. `RowDescription` dan `DataRow` diurai langsung oleh lapisan protokol; mode tabel mengumpulkan baris untuk menghitung lebar kolom; format CSV / JSON juga didukung.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` akan menjalankan `SET anydb.org` dalam sesi saat ini, tetapi pengaturan ini tidak akan dipertahankan setelah proses keluar; perintah berikutnya harus secara eksplisit meneruskan `--org acme`.

Parameter timeout mendukung sufiks `ms`, `s`, `m`, `h`, dan `d`, lalu menghasilkan `CREATE ORG ... WITH (...)` atau `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Ketika `SET` melebihi batas atas organisasi saat ini, atau ketika batas atas internal organisasi diatur ke `0`, server mengembalikan `42501`; CLI akan menampilkan kesalahan tersebut apa adanya, dan menyarankan untuk menurunkan nilainya atau menghubungi `OrgAdmin`. `RESET` akan membuat subtingkatan kembali mewarisi batas atas organisasi.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Peran disimpan dalam `SYS_META_ROLE`（tabel fisik 14）dan diisolasi berdasarkan organisasi; peran dengan nama yang sama tidak terlihat di organisasi lain. `--conn-limit` dan batas atas timeout juga tunduk pada batas atas organisasi.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` melakukan paginasi set kunci melalui `ORDER BY <pk>`（yaitu `WHERE (pk...) > (last_pk...)`），lalu menghitung hash XOF deterministik 256-bit（`ihash`）secara streaming baris demi baris dengan memori O(1). Setiap blok membandingkan jumlah baris dan nilai hash; saat perbedaan pertama kali ditemukan, jumlah baris yang telah diverifikasi ditampilkan dan kode keluar non-nol dikembalikan. `--sslmode` / `--no-tls` diterapkan pada kedua sisi secara bersamaan.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Kueri hanya-baca untuk `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, dan `pg_billing_usage_daily`. Saat format global adalah `table`, `export` secara otomatis beralih ke CSV; gunakan `--format json` untuk mengekspor dalam format JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Menampilkan awalan keyspace yang dikonfigurasi dan mesin yang dipilih (`--engine`), serta memeriksa konektivitas teks biasa dan respons `SSLRequest` pada port PostgreSQL saat `pg` diaktifkan. Jika nilai `--engine` tidak sah, deteksi PostgreSQL gagal atau habis waktu, atau TLS yang diminta ditolak, perintah akan mengembalikan kode keluar non-nol; output diagnostik lengkap tetap akan dihasilkan.

## Catatan terkait TLS

- `disable`: Hanya mengirimkan `StartupMessage` dalam teks biasa.
- `allow`: Pertama-tama mengirimkan `StartupMessage` dalam teks biasa; jika server menolaknya (misalnya mengembalikan `28000`), koneksi akan dibuat ulang dan ditingkatkan ke TLS melalui `SSLRequest`. Perilakunya konsisten dengan libpq.
- `prefer`: Pertama-tama mengirimkan `SSLRequest`; jika server menerimanya, koneksi akan ditingkatkan ke TLS, sedangkan jika ditolak atau proses jabat tangan gagal, koneksi akan beralih kembali ke teks biasa.
- `require`: Wajib meningkatkan ke TLS, tetapi tidak memverifikasi sertifikat (semantiknya konsisten dengan libpq).
- `verify-ca`: Memverifikasi rantai sertifikat, tetapi tidak memverifikasi nama host; `verify-full`: Memverifikasi rantai sertifikat sekaligus nama host. Pertama, sertifikat root dibaca dari `SSL_CERT_FILE`; jika tidak ditemukan, program akan mencoba paket sertifikat sistem yang umum (Debian, RHEL, Alpine, dan jalur lainnya) secara berurutan, lalu akhirnya beralih ke direktori `SSL_CERT_DIR`.

## Batasan yang diketahui

- `repl slot-status` menampilkan LSN mentah dari `pg_replication_slots`; latensi ujung-ke-ujung untuk `pgoutput` dan garis air replikasi perlu diperiksa langsung dari runtime replikasi server.
- `doctor` memeriksa keterjangkauan node, negosiasi TLS, dan konfigurasi sakelar mesin, tetapi tidak menyediakan informasi distribusi sharding tingkat tabel.

## Pengujian

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Cakupan pengujian:

- Parsing `clap_args`, prioritas konfigurasi `serde_nt`, `--sslmode` / `--no-tls`, serta format target `role@org`.
- Logika pembuatan SQL, parsing durasi, format JSON/CSV, dan pembagian berdasarkan hash.
- Simulator respons PG Wire ringan yang dibangun berdasarkan pendengar `pg/net`: mendukung autentikasi teks biasa dan SCRAM-SHA-256, `shell -c`, `billing current`, verifikasi penyaluran DDL `org create`, serta penyaluran `42501`.
- `sslmode=allow` akan membuat koneksi ulang dan meningkatkannya ke TLS setelah koneksi teks biasa ditolak karena kesalahan `28000`; koneksi masih dapat digunakan kembali meskipun terjadi kesalahan `hash_page`.
- Menyimulasikan endpoint TCP PostgreSQL dan `SSLRequest` untuk memverifikasi apakah `doctor` mengembalikan kode keluar non-nol ketika port tidak dapat dijangkau atau TLS yang diminta ditolak.
