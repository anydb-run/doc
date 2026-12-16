# anydb_base

Jenis asas yang dikongsi merentasi semua lapisan anydb: pengecam org dan objek, bit keistimewaan, julat kunci, cap versi, nombor PostgreSQL, `Datum` salinan-sifar, kelompok mikro lajur, dan ralat bersepadu.

Ia hanya bergantung pada `anydb_int` dan tidak melakukan sebarang I/O. Lapisan atasan menggunakannya untuk menerangkan pengasingan org, sempadan ruang kunci, jenis wayar, dan semantik kegagalan.

`OwnedDatum`, `SqlDecimal`, dan jenis cap masa digunakan serentak oleh enjin SQL, pengekodan baris `core/tuple`, dan laluan nyahkod `kv/tikv`. Oleh itu, kebergantungan perpuluhan berketepatan tinggi dan masa kekal dikongsi pada peringkat peti dan tidak dipecahkan kepada ciri-ciri mengikut dialek SQL.

## Penggunaan

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Org 0 dikhaskan untuk katalog sistem; org perniagaan mestilah bukan sifar.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Julat separa terbuka [prefix, strinc(prefix)); awalan semua-0xFF diperluas ke hujung ruang kunci.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Nombor PostgreSQL menyokong NaN dan ketakterhinggaan positif/negatif.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kelompok mikro lajur menyimpan lajur lebar tetap dan menggunakan bitmap berasingan untuk merekodkan nilai null.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Antara Muka

### Identiti dan Keistimewaan

- `OrgId`: pengecam org `u64`; `SYS` ialah 0 dan dikhaskan untuk katalog sistem. `check_user` menolak org sistem.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: pengecam objek ruang nama empat peringkat dan katalog (`ScopeId` menyediakan pengasingan pendahulu untuk templat kongsi Mod A; `ColId` juga berfungsi sebagai ID Tag Fory).
- `RoleScope`: skop pentadbiran sesuatu peranan — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Ia merupakan definisi tunggal di seluruh repositori; `to_u8` / `from_u8` disediakan untuk pengekodan dan penyahkodan metadata.
- `StorageEpoch`: penjanaan storan. `advance` digunakan untuk pemangkasan O(1) dan untuk mengasingkan tugas lapuk.
- `PrivFlag`: bit keistimewaan untuk `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, dan `MAINTAIN`, dengan sokongan untuk operasi bitwise dan gabungan `ALL`.

### Pelapisan Storan

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; laluan panas ditetapkan secara lalai kepada `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: penstratifikasian dan polisi penulisan bagi `Copy`; `HOT_ONLY` ialah nilai lalai tanpa kos lebihan; `is_hot_only` dan `allows_write` ialah `const fn`; `Cold` atau `ReadOnly` kedua-duanya menolak penulisan.

### Julat kekunci

- `KeyBound`: tiga jenis hujung — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: selang separa terbuka `[begin, end)`; menyediakan `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty`, dan `fingerprint`.
- `strinc`: penerus segera bagi sebuah imbuhan; memulangkan `None` untuk imbuhan kosong atau imbuhan semua-`0xFF`.

### Versi dan ruang kekunci

- `Tso`: Oracle Tera Makin Monotonik 64-bit yang dialokasikan oleh TiKV PD (46 bit milisaat fizikal berperingkat tinggi + 18 bit pengira logik berperingkat rendah); menyediakan `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: mengesahkan ID ruang kekunci kluster 24-bit untuk TiKV API v2 (had atas `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` menghasilkan 4 bait `[b'x', b2, b1, b0]`; `api_v2_upper_bound` memberikan had atas eksklusif, memulangkan `[b'y']` untuk ruang kekunci terakhir agar sepadan dengan peraturan `end_key` tidak kosong TiKV.
- `KeyPrefix`: imbuhan kekunci fizikal dalam stack sebaris (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); menyediakan `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range`, dan `range`.
- `RootScope`: skop pengasingan akar pada aras kluster TiKV, yang mengandungi `Default` (`"anydb"`), `Named` (dibina melalui `named`; disahkan tidak kosong dan bebas daripada `'/'`), dan `Id(KeyspaceId)`.

### Berangka dan jenis

- `PgNumeric`: perpuluhan terhingga termasuk `NaN`, `Infinity`, `-Infinity`; susunan mengikut PostgreSQL; menyokong analisis, pembentukatan, dan pembundaran separuh-jauh-dari-nol.
- `SqlType`: 19 jenis terbina dalaman PostgreSQL, jenis tambahan bertanda positif dan lebar (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), serta MariaDB dan Oracle `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` bersifat dua hala, dan jenis tambahan turut membawa pemetaan petak-OID hadapan/pembalikan.
- `OidMap`: OID asli PostgreSQL dan julat sambungan tetap `EXT_BASE`.

### Model Data

- `Datum<'a>`: Meminjam teks, rentang bait, dan nilai berangka untuk penyahkodan tanpa salinan; turut termasuk `Date` (hari sejak epok Unix), `Time` / `TimeTz` (mikrosaiz), `Interval`, `Vector`, `Oid`, dan `Jsonb`.
- `OwnedDatum`: Mempunyai teks, rentang bait, dan vektor, serta boleh dipinjam semula sebagai `Datum`.
- Representasi tiga komponen bagi `interval` PostgreSQL dalam bulan, hari, dan mikrosaat, di mana bulan dan hari merupakan kuantiti berasaskan kalendar dan bukannya tempoh tetap.
- Baris yang menyepadu 16 nilai dalam `SmallVec`.
- Penimbal lajur berlebar tetap, bitmap null, dan `SelVec` untuk pemilihan baris aktif; `SelVec` menyokong pilihan semua dan topeng bit.

### Had Masa

- Lima kategori had masa—pernyataan, transaksi, lengang dalam transaksi, penantian kunci, dan sesi lengang. `sqlstate` dan `message` dipetakan kepada SQLSTATE dan teks mesej asal PostgreSQL 19; `is_fatal` membezakan `ERROR` daripada `FATAL`.
- Had keras yang dikenakan pada peringkat organisasi, pangkalan data, atau peranan. `strict_multi_org` menyediakan tetapan lalai untuk pengasingan berbilang organisasi; `0` bermakna tiada had pada peringkat tersebut. `validate_child` menolak tetapan peringkat anak yang lebih longgar daripada induknya; `validate_explicit_set` menolak nilai di luar julat dan `0` yang dinyatakan secara eksplisit apabila induknya bukan sifar (gunakan `RESET` untuk mewarisi sebaliknya); `clamp_to` mengetatkan tetapan sedia ada pada masa jalanan kepada had induk.
- Nilai had masa yang diminta oleh sesi; `0` bermakna tidak diminta dan tidak boleh memintas sebarang had bukan sifar.
- `resolve` memilih nilai bukan sifar terkecil merentasi empat peringkat iaitu permintaan sesi, organisasi, pangkalan data, dan peranan; `lock_ttl_cap_ms` ditentukan semata-mata oleh tiga peringkat terakhir, tanpa had global peringkat proses.
- `resolve_conn_limit`: Memilih had sambungan berkesan terkecil antara peringkat organisasi, pangkalan data, dan peranan; `0` atau nilai negatif bermakna tiada had atau mewarisi pada peringkat tersebut. Jika tiada satu pun daripada tiga peringkat menetapkan had, ia mengembalikan `0`.
- Tiga set tarikh akhir `Instant` untuk pernyataan, transaksi, dan kunci, yang mendedahkan `effective_deadline`, `remaining_ms`, `remaining_dur`, dan `expired_kind`. Jika terdapat seri, had masa kunci diberi keutamaan; had masa transaksi didedahkan terlebih dahulu kerana ia bersifat `FATAL`.

### Ralat & Utiliti

- Ralat yang dikelaskan. `sqlstate` dipetakan kepada SQLSTATE PostgreSQL, `is_retryable` menandakan konflik yang boleh dicuba semula, dan `to_pg_diag` menukarkannya kepada diagnostik atas talian.
- Memetakan medan `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` bagi `ErrorResponse` PostgreSQL v3; menyediakan `with_detail`, `with_hint`, `with_position`, `with_object`, dan pembina untuk kes ralat lazim.
- `pg_err`: 269 pemalar SQLSTATE dan 3,603 templat mesej ralat dijana daripada PostgreSQL 19 oleh `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` memadankan mesej berdasarkan fragmen literal dan mengembalikan SQLSTATE.
- `Result<T>`: Alias hasil yang sentiasa menggunakan `Error`.
- `crc32`, `now_us`: Rekodkan checksum dan jam berbutiran kasar dengan resolusi mikrosaat.
