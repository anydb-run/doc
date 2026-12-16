# anydb_base

Tipe-tipe fundamental yang digunakan bersama di seluruh lapisan anydb: pengenal org dan objek, bit hak istimewa, rentang kunci, stempel versi, numerik PostgreSQL, `Datum` zero-copy, micro-batch kolumnar, dan kesalahan terpadu.

Crate ini hanya bergantung pada `anydb_int` dan tidak melakukan I/O. Lapisan yang lebih tinggi menggunakannya untuk mendeskripsikan isolasi org, batas keyspace, tipe wire, dan semantik kegagalan.

`OwnedDatum`, `SqlDecimal`, dan tipe timestamp digunakan bersama oleh mesin SQL, pengodean baris `core/tuple`, serta jalur dekode `kv/tikv`. Oleh karena itu, dependensi desimal presisi tinggi dan waktu tetap digunakan bersama di tingkat crate serta tidak dipisahkan menjadi fitur untuk masing-masing dialek SQL.

## Penggunaan

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Org 0 dicadangkan untuk katalog sistem; org bisnis tidak boleh bernilai nol.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Interval setengah terbuka [prefix, strinc(prefix)); awalan yang seluruhnya 0xFF meluas hingga akhir keyspace.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Numerik PostgreSQL mendukung NaN serta tak hingga positif dan negatif.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Micro-batch kolumnar menyimpan kolom dengan lebar tetap dan menggunakan bitmap terpisah untuk mencatat nilai null.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Antarmuka

### Identitas dan Hak Istimewa

- `OrgId`: pengenal org `u64`; `SYS` bernilai 0 dan dicadangkan untuk katalog sistem. `check_user` menolak org sistem.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: pengenal untuk namespace empat tingkat dan objek katalog (`ScopeId` menyediakan isolasi tingkat terdepan untuk templat bersama Mode A; `ColId` juga berfungsi sebagai ID Tag Fory).
- `RoleScope`: cakupan administratif suatu peran — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Ini merupakan definisi tunggal di seluruh repositori; `to_u8` / `from_u8` disediakan untuk pengodean dan pendekodean metadata.
- `StorageEpoch`: generasi penyimpanan. `advance` digunakan untuk pemangkasan O(1) dan mengisolasi tugas yang sudah usang.
- `PrivFlag`: bit hak istimewa untuk `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, dan `MAINTAIN`, dengan dukungan operasi bitwise dan kombinasi `ALL`.

### Pelapisan penyimpanan

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; jalur panas secara default adalah `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: penumpukan lapisan dan kebijakan penulisan untuk `Copy`; `HOT_ONLY` adalah default tanpa overhead; `is_hot_only` dan `allows_write` adalah `const fn`; `Cold` atau `ReadOnly` keduanya menolak penulisan.

### Rentang kunci

- `KeyBound`: tiga jenis titik akhir — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: interval setengah terbuka `[begin, end)`; menyediakan `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty`, dan `fingerprint`.
- `strinc`: penerus langsung dari sebuah awalan; mengembalikan `None` untuk awalan kosong atau awalan yang seluruhnya `0xFF`.

### Versi dan ruang kunci

- `Tso`: Oracle Timestamp monotonik 64-bit yang dialokasikan oleh TiKV PD (46 bit orde tinggi milidetik fisik + 18 bit orde rendah penghitung logis); menyediakan `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: memvalidasi ID ruang kunci klaster 24-bit untuk TiKV API v2 (batas atas `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` menghasilkan 4 byte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` memberikan batas atas eksklusif, mengembalikan `[b'y']` untuk ruang kunci terakhir agar sesuai dengan aturan `end_key` TiKV yang tidak kosong.
- `KeyPrefix`: awalan kunci fisik dalam tumpukan inline (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); menyediakan `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range`, dan `range`.
- `RootScope`: ruang isolasi tingkat klaster TiKV, berisi `Default` (`"anydb"`), `Named` (dibuat melalui `named`; divalidasi tidak kosong dan bebas dari `'/'`), dan `Id(KeyspaceId)`.

### Angka dan tipe

- `PgNumeric`: desimal terbatas serta `NaN`, `Infinity`, `-Infinity`; pengurutannya mengikuti PostgreSQL; mendukung penguraian, pemformatan, dan pembulatan setengah menjauhi nol.
- `SqlType`: tipe bawaan PostgreSQL 19, tipe tak bertanda dan tipe ekstensi lebar (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), serta `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` dari MariaDB dan Oracle; `oid` / `from_oid` bersifat dua arah, dan tipe ekstensi juga membawa pemetaan array-OID maju/mundur.
- `OidMap`: OID asli PostgreSQL dan rentang ekstensi tetap `EXT_BASE`.

### Model data

- `Datum<'a>`: meminjam teks, string byte, dan nilai numerik untuk penguraian tanpa salinan; juga mencakup `Date` (hari sejak epoch Unix), `Time` / `TimeTz` (mikrodetik), `Interval`, `Vector`, `Oid`, dan `Jsonb`.
- `OwnedDatum`: memiliki teks, string byte, dan vektor, serta dapat dipinjam ulang sebagai `Datum`.
- `PgInterval`: Representasi tiga komponen dari `interval` PostgreSQL dalam bulan, hari, dan mikrodetik, di mana bulan dan hari merupakan kuantitas berbasis kalender, bukan durasi tetap.
- `RowSlice<'a>`: Baris yang menyematkan 16 nilai di dalam `SmallVec`.
- `BatchChunk`: Buffer kolom berlebar tetap, bitmap null, dan `SelVec` untuk pemilihan baris aktif; `SelVec` mendukung pemilihan semua baris dan bitmask.

### Waktu Habis

- `TimeoutKind`: Lima kategori waktu habis—pernyataan, transaksi, menganggur dalam transaksi, penantian kunci, dan sesi menganggur. `sqlstate` dan `message` dipetakan ke SQLSTATE dan teks pesan asli PostgreSQL 19; `is_fatal` membedakan `ERROR` dari `FATAL`.
- `TimeoutCeiling`: Batas atas tegas yang diberlakukan di tingkat organisasi, database, atau peran. `strict_multi_org` menyediakan nilai default untuk isolasi multi-organisasi; `0` berarti tidak ada batas di tingkat tersebut. `validate_child` menolak pengaturan tingkat anak yang lebih longgar daripada induknya; `validate_explicit_set` menolak nilai di luar rentang maupun `0` eksplisit ketika induknya bernilai bukan nol (gunakan `RESET` untuk mewarisi sebagai gantinya); `clamp_to` memperketat pengaturan yang ada saat runtime ke batas atas induknya.
- `TimeoutCfg`: Nilai waktu habis yang diminta oleh sesi; `0` berarti tidak diminta dan tidak dapat melewati batas atas mana pun yang bukan nol.
- `EffectiveTimeout`: `resolve` memilih nilai terkecil yang bukan nol dari empat tingkatan—permintaan sesi, organisasi, database, dan peran; `lock_ttl_cap_ms` hanya ditentukan oleh tiga tingkatan terakhir, tanpa batas global di tingkat proses.
- `resolve_conn_limit`: Memilih batas koneksi efektif terkecil di antara tingkatan organisasi, database, dan peran; `0` atau nilai negatif berarti tidak ada batas atau mewarisi di tingkatan tersebut. Jika tidak ada dari ketiga tingkatan yang menetapkan batas, mengembalikan `0`.
- `TimeoutBudget`: Tiga set batas waktu `Instant` untuk pernyataan, transaksi, dan kunci, yang menyediakan `effective_deadline`, `remaining_ms`, `remaining_dur`, dan `expired_kind`. Jika terjadi seri, waktu habis kunci diprioritaskan; waktu habis transaksi ditampilkan lebih dulu karena bersifat `FATAL`.

### Kesalahan & Utilitas

- `Error`: Kesalahan yang dikategorikan. `sqlstate` dipetakan ke SQLSTATE PostgreSQL, `is_retryable` menandai konflik yang dapat dicoba ulang, dan `to_pg_diag` mengubahnya menjadi diagnostik yang dikirim melalui jaringan.
- `PgDiag`: Memetakan bidang `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` dari `ErrorResponse` PostgreSQL v3; menyediakan `with_detail`, `with_hint`, `with_position`, `with_object`, serta konstruktor untuk kasus-kasus kesalahan umum.
- `pg_err`: 269 konstanta SQLSTATE dan 3,603 templat pesan kesalahan yang dihasilkan dari PostgreSQL 19 oleh `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` mencocokkan pesan berdasarkan fragmen literal dan mengembalikan SQLSTATE.
- `Result<T>`: Alias hasil yang selalu menggunakan `Error`.
- `crc32`, `now_us`: Merekam checksum dan jam bergranularitas kasar dengan resolusi mikrodetik.
