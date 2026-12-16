# anydb_cli

`anydb` ialah titik masuk baris perintah bersepadu untuk anydb: ia berfungsi sebagai klien interaktif Rust tulen untuk PostgreSQL v3 serta alat operasi sehenti untuk organisasi, pangkalan data, peranan, replikasi, dan pengebilan. Fail binari dinamakan `anydb`, crate dinamakan `anydb_cli`, dan ia sengaja mengelak bergantung pada `app/embed` supaya boleh dibina secara selari dengan enjin terbenam.

Lapisan protokol menggunakan semula secara langsung pembingkaian dan pengangkutan TLS daripada [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), serta pek permulaan, SCRAM-SHA-256, pengekodan/penyahkodan `RowDescription` dan `DataRow` daripada [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Perintah ruang kunci dan pemeriksaan kesihatan diakses melalui API HTTP PD v2 dan tidak memerlukan permulaan masa jalan klien TiKV.

## Ciri-ciri

- Dalam masa jalan `hio` teras tunggal, sambungan, TLS, dan permintaan HTTP PD semuanya dikendalikan pada teras semasa, tanpa keadaan dikongsi merentasi bebenang.
- `clap_args` mengendalikan penghuraian baris perintah dan menyokong `--version` / `--help` automatik; setiap subperintah mempunyai halaman bantuan khusus tersendiri.
- `serde_nt` membaca konfigurasi NestedText; keutamaan ditetapkan sebagai baris perintah > pemboleh ubah persekitaran > `.nt` > nilai lalai.
- Pengesahan menyokong teks biasa, MD5, dan SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` dan `--no-tls` mengawal keselamatan pengangkutan; `--no-tls` mempunyai keutamaan tertinggi.
- Hasil dikeluarkan secara seragam sebagai jadual tersusun, CSV, atau JSON; dalam JSON, integer, nombor titik apung, dan bolean mengekalkan jenis asalnya, manakala semua nilai lain dikeluarkan sebagai rentetan.
- Apabila `42501` dikembalikan oleh pelayan, proses akan tamat dengan kod bukan sifar dan mencetak HINT yang boleh diambil tindakan.

## Bina dan Jalankan

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Anda juga boleh menjalankannya secara langsung:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Pilihan Global

| Pilihan | Penerangan |
| --- | --- |
| `--host <HOST>` | Alamat PostgreSQL / anydbd, lalai `127.0.0.1` |
| `--port <PORT>` | Port, lalai `5432` |
| `--user <USER>` | Peranan log masuk, boleh ditulis sebagai `role@org` |
| `--password <PASSWORD>` | Kata laluan; jika tidak disediakan, membaca `PGPASSWORD` |
| `--database <DATABASE>` | Pangkalan data sasaran |
| `--org <ORG>` | Organisasi sesi; mengatasi organisasi dalam `role@org` |
| `--keyspace-prefix <PREFIX>` | Awalan ruang kunci API v2, lalai `anydb` |
| `--pd <PD>` | Alamat HTTP PD, lalai `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Paksa penggunaan teks biasa, dengan mengabaikan `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; lalai `table` |
| `--config <PATH>` | Membaca fail konfigurasi `.nt` |

Nilai `--keyspace-prefix` yang diberikan secara eksplisit dihantar kepada anydbd sebagai parameter permulaan `keyspace` dan pada masa yang sama digunakan oleh subperintah `keyspace` / `doctor` untuk mengakses PD API v2.

Penghalaan log masuk diselaraskan dengan `pg/server`:

1. `--org` dihantar melalui parameter permulaan `org` dan `options=-c org=...`.
2. `--user role@org` menghantar nama peranan komposit secara terus kepada pelayan untuk diselesaikan.
3. SNI TLS menggunakan `--host`; apabila sijil mengatasi konvensyen `<org>.domain`, pelayan menyelesaikan org daripada label paling kiri.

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

`default_org_timeout` berfungsi sebagai sandaran untuk `statement_timeout` hanya apabila tiada parameter masa tamat yang dinyatakan secara eksplisit dalam `org create` / `org set-timeout`. CLI tidak mengenakan had maksimum global; had berkesan ialah nilai bukan sifar terkecil merentasi lapisan org, pangkalan data, peranan, dan sesi.

## Subperintah

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` boleh diulang. Dalam mod interaktif, pernyataan ditamatkan dengan `;`, manakala `\q`, `quit`, atau `exit` menamatkan sesi. `RowDescription` dan `DataRow` dihurai terus oleh lapisan protokol; mod jadual mengumpul baris untuk mengira lebar lajur; CSV / JSON juga disokong.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` secara lalai hanya melakukan pemuatan; jika keyspace tiada, tambah `--auto-create` untuk mengeluarkan permintaan `POST /pd/api/v2/keyspaces`. `state` mengembalikan kod keluar bukan sifar apabila keadaannya bukan `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` melaksanakan `SET anydb.org` dalam sesi semasa dan tidak kekal selepas proses tamat; perintah seterusnya perlu menyatakan `--org acme` secara eksplisit.

Parameter masa tamat menyokong akhiran `ms`, `s`, `m`, `h`, dan `d`, dan menjana `CREATE ORG ... WITH (...)` atau `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Apabila `SET` melebihi had semasa org atau menetapkan had intra-org kepada `0`, pelayan mengembalikan `42501`; CLI memaparkannya seadanya dan mencadangkan untuk menurunkan nilai tersebut atau menghubungi `OrgAdmin`. `RESET` menyebabkan lapisan anak mewarisi semula had org.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Peranan disimpan dalam `SYS_META_ROLE` (jadual fizikal 14) dan diasingkan mengikut org; peranan dengan nama yang sama tidak kelihatan dalam org lain. `--conn-limit` dan had masa tamat juga dihadkan oleh siling org.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` melaksanakan paginasi set kunci melalui `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), mengira aliran hash XOF deterministik 256-bit (`ihash`) secara strim baris demi baris dengan memori O(1). Setiap blok membandingkan bilangan baris dan hash; percanggahan pertama akan mengeluarkan bilangan baris yang telah disahkan dan mengembalikan kod keluar bukan sifar. `--sslmode` / `--no-tls` dikenakan pada kedua-dua hujung secara serentak.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Query baca sahaja terhadap `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, dan `pg_billing_usage_daily`. `export` secara automatik beralih kepada CSV apabila format global ialah `table`; gunakan `--format json` untuk mengeksport sebagai JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Memeriksa secara berurutan versi PD, status keyspace API v2, bilangan Region, senarai Store (termasuk `slow_score` jika disediakan oleh PD), serta ketersambungan teks biasa dan respons `SSLRequest` pada port PostgreSQL. Kod keluar bukan sifar dikembalikan apabila ujian PD, TiKV (bilangan Region atau status Store), atau PostgreSQL gagal, atau apabila keyspace hilang atau dilumpuhkan, Store luar talian atau telah dipadamkan, atau `slow_score` melebihi 1; output diagnostik penuh tetap dihasilkan.

## Nota TLS

- `disable`: Hanya menghantar `StartupMessage` teks biasa.
- `allow`: Mula-mula menghantar `StartupMessage` teks biasa; jika pelayan menolaknya (cth., `28000`), menyambung semula dan menaik taraf ke TLS melalui `SSLRequest`. Selaras dengan libpq.
- `prefer`: Mula-mula menghantar `SSLRequest`; menaik taraf ke TLS jika pelayan menerimanya, kembali kepada teks biasa jika ditolak atau rundingan gagal.
- `require`: Peningkatan taraf TLS adalah wajib, tetapi sijil tidak disahkan (selaras dengan semantik libpq).
- `verify-ca`: Mengesahkan rantaian sijil tetapi bukan nama hos; `verify-full`: mengesahkan kedua-dua rantaian dan nama hos. Sijil akar dibaca daripada `SSL_CERT_FILE` terlebih dahulu; jika tidak, pakej sistem biasa (Debian, RHEL, Alpine, dan laluan lain) disemak secara berurutan, dengan sandaran akhir ke direktori `SSL_CERT_DIR`.

## Kekangan yang diketahui

- `repl slot-status` mengeluarkan LSN mentah daripada `pg_replication_slots`; kependaman hujung ke hujung untuk `pgoutput` dan `ResolvedTs` TiKV memerlukan sambungan terus ke masa jalan TiKV/CDC, yang tidak diwujudkan oleh CLI ini.
- `doctor` melaporkan PD, keyspace, jumlah bilangan Region, kesihatan Store (termasuk `slow_score` yang didedahkan oleh PD), dan kebolehcapaian port PG; taburan Region bagi setiap jadual dan pengesanan titik panas memerlukan antara muka statistik PD tambahan.

## Ujian

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Liputan ujian:

- Pengesanan `clap_args`, keutamaan konfigurasi `serde_nt`, `--sslmode` / `--no-tls`, dan pemformatan sasaran `role@org`.
- Penghasilan SQL, pengesanan tempoh, pemformatan JSON/CSV, dan logik pembahagian cebikan hash.
- Penjawab PG Wire ringan yang dibina berasaskan pendengar `pg/net`: pengesahan teks biasa dan SCRAM-SHA-256, `shell -c`, pengesahan laluan terus DDL `billing current` dan `org create`, serta laluan terus `42501`.
- `sslmode=allow` menyambung semula dan menaik taraf ke TLS selepas teks biasa ditolak dengan `28000`; sambungan kekal boleh digunakan semula selepas ralat `hash_page`.
- Menyimulasikan titik akhir PD dan PG untuk mengesahkan bahawa `doctor` mengembalikan kod keluar bukan sifar apabila Store luar talian atau terlebih beban, bilangan Rantau hilang, atau TLS yang diperlukan ditolak.
