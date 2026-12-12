# anydb_base

Tipe dasar yang digunakan bersama oleh semua lapisan anydb: pengidentifikasi tenant dan objek, bit izin, rentang kunci, stempel versi, tipe numerik PostgreSQL, `Datum` tanpa salinan, mikro-batch berkolom, serta penanganan kesalahan terpadu.

Hanya bergantung pada `anydb_int` dan tidak melakukan IO. Lapisan atas menggunakannya untuk mendeskripsikan isolasi tenant, batas ruang kunci, tipe daring, dan semantik kegagalan.

`OwnedDatum`, `SqlDecimal`, dan tipe stempel waktu digunakan secara bersamaan oleh mesin SQL, pengodean baris `core/tuple`, dan jalur dekode `kv/tikv`, sehingga dependensi desimal presisi tinggi dan waktu tetap dibagikan di tingkat crate, tanpa memisahkan fitur berdasarkan dialek SQL.

## Penggunaan

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Tenant nomor 0 dicadangkan untuk direktori sistem; tenant bisnis harus bernilai non-nol.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Rentang semi-terbuka [prefix, strinc(prefix)); awalan dengan semua bit 0xFF diperluas hingga akhir ruang kunci.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Tipe numeric PostgreSQL mendukung NaN serta positif dan negatif tak hingga.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Mikro-batch berkolom menyimpan kolom berlebar tetap dan menggunakan bitmap terpisah untuk mencatat nilai kosong.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Antarmuka

### Pengidentifikasi dan Izin

- `TenantId`: `u64` pengidentifikasi tenant, `SYS` bernilai 0 dan dicadangkan untuk direktori sistem; `check_user` menolak tenant sistem.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: pengidentifikasi ruang nama empat tingkat dan objek direktori (`ScopeId` digunakan untuk isolasi awalan templat bersama Mode A, `ColId` juga berfungsi sebagai Fory Tag ID).
- `RoleScope`: cakupan administratif peran, `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`, definisi unik di seluruh gudang kode, `to_u8` / `from_u8` digunakan untuk enkode dan dekode metadata.
- `StorageEpoch`: generasi penyimpanan, `advance` digunakan untuk pemotongan O(1) dan isolasi tugas lama.
- `PrivFlag`: bit izin `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`, mendukung operasi bitwise dan kombinasi `ALL`.

### Hierarki Penyimpanan

- `StorageTier`: `Hot`, `Hybrid`, `Cold`, jalur panas secara default `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: strategi penyalinan dan penulisan bertingkat `Copy`, `HOT_ONLY` adalah nilai default tanpa biaya tambahan, `is_hot_only` dan `allows_write` adalah `const fn`; `Cold` atau `ReadOnly` keduanya menolak penulisan.

### Rentang Kunci

- `KeyBound`: tiga jenis titik akhir `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: rentang setengah terbuka `[begin, end)`, menyediakan `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` dan `fingerprint`.
- `strinc`: penerus langsung dari awalan; awalan kosong atau awalan seluruhnya `0xFF` mengembalikan `None`.

### Versi dan Ruang Kunci

- `Tso`: Timestamp Oracle 64-bit monotonik yang dialokasikan oleh TiKV PD (46 bit atas milidetik fisik + 18 bit bawah penghitung logis), menyediakan `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: memvalidasi keyspace ID klaster 24-bit TiKV API v2 (batas atas `MAX_KEYSPACE_ID = 0x00FF_FFFF`), `api_v2_prefix` menghasilkan 4 byte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` memberikan batas atas eksklusif, keyspace terakhir mengembalikan `[b'y']` agar sesuai aturan `end_key` TiKV yang tidak kosong.
- `KeyPrefix`: awalan kunci fisik yang disimpan inline di tumpukan (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), menyediakan `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` dan `range`.
- `RootScope`: domain isolasi akar tingkat klaster TiKV, berisi `Default` (`"anydb"`), `Named` (dibangun dengan `named` dan memvalidasi tidak kosong serta tidak mengandung `'/'`) dan `Id(KeyspaceId)`.

### Nilai dan Tipe

- `PgNumeric`: desimal terbatas dengan `NaN`, `Infinity`, `-Infinity`, pengurutan mengikuti PostgreSQL; mendukung parsing, pemformatan, dan pembulatan setengah menjauhi nol.
- `SqlType`: tipe bawaan PostgreSQL 19, tipe tak bertanda dan ekstensi lebar-bit tinggi (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), serta `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` dari MariaDB dan Oracle; pemetaan dua arah `oid` / `from_oid`, tipe ekstensi juga menyediakan pemetaan langsung dan terbalik untuk OID array.
- `OidMap`: OID asli PostgreSQL dan rentang ekstensi tetap `EXT_BASE`.

### Model Data

- `Datum<'a>`: meminjam teks, byte string, dan nilai numerik, mendekode tanpa salinan; selain itu `Date` (hari sejak era Unix), `Time` / `TimeTz` (mikrodetik), `Interval`, `Vector`, `Oid` dan `Jsonb`.
- `OwnedDatum`: memiliki teks, byte string, dan vektor, dapat dipinjamkan kembali sebagai `Datum`.
- `PgInterval`: representasi tiga bagian `interval` PostgreSQL: bulan, hari, dan mikrodetik; bulan dan hari adalah besaran kalender, bukan durasi tetap.
- `RowSlice<'a>`: baris berisi 16 nilai inline dalam `SmallVec`.
- `BatchChunk`: buffer kolom fixed-width, bitmap null, dan pemilihan baris aktif `SelVec`; `SelVec` mendukung seleksi total dan bitmask.

### Time habis

- `TimeoutKind`: lima jenis time habis—pernyataan, transaksi, idle dalam transaksi, penantian kunci, dan idle sesi—dengan `sqlstate` dan `message` yang sesuai SQLSTATE dan teks asli PostgreSQL 19; `is_fatal` membedakan `ERROR` dan `FATAL`.
- `TimeoutCeiling`: batas keras yang diterapkan pada tingkat tenant, database, atau role; `strict_multi_tenant` memberikan nilai default untuk isolasi multi-tenant; `0` berarti tingkat tersebut tanpa batas. `validate_child` menolak konfigurasi anak yang lebih longgar dari tingkat induk, `validate_explicit_set` menolak nilai di luar batas dan `0` eksplisit (gunakan `RESET` untuk mewarisi) ketika tingkat induk bukan nol, `clamp_to` memperketat konfigurasi yang ada sesuai tingkat induk pada runtime.
- `TimeoutCfg`: nilai time habis yang diminta oleh sesi; `0` berarti tidak diminta, dan tidak dapat melewati batas non-nol mana pun.
- `EffectiveTimeout`: `resolve` mengambil nilai non-nol terkecil dari permintaan sesi dan empat tingkat—tenant, database, role; `lock_ttl_cap_ms` hanya ditentukan oleh tiga tingkat terakhir, tidak ada batas global level proses.
- `resolve_conn_limit`: mengambil batas koneksi efektif terkecil dari tiga tingkat—tenant, database, role; `0` dan nilai negatif berarti tingkat tersebut tanpa batas atau diwariskan; jika ketiga tingkat tanpa batas, kembalikan `0`.
- `TimeoutBudget`: tiga set batas waktu `Instant` untuk pernyataan, transaksi, dan kunci; menyediakan `effective_deadline`, `remaining_ms`, `remaining_dur`, dan `expired_kind`; saat seri, kunci lebih diutamakan; time habis transaksi dilaporkan lebih dulu karena bersifat `FATAL`.

### Kesalahan dan utilitas

- `Error`: kesalahan terklasifikasi; `sqlstate` memetakan SQLSTATE PostgreSQL, `is_retryable` menandai konflik yang dapat dicoba ulang, `to_pg_diag` mengubah menjadi diagnostik online.
- `PgDiag`: memetakan field `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` pada `ErrorResponse` PostgreSQL v3; menyediakan `with_detail`, `with_hint`, `with_position`, `with_object`, dan konstruktor pesan kesalahan berfrekuensi tinggi.
- `pg_err`: 269 konstanta SQLSTATE dan 3603 template pesan kesalahan yang dihasilkan oleh `tool/pgErrSync.js` dari PostgreSQL 19; `lookup_errmsg_sqlstate` mencocokkan pesan berdasarkan fragmen literal dan mengembalikan SQLSTATE.
- `Result<T>`: alias hasil yang secara tetap menggunakan `Error`.
- `crc32`, `now_us`: validasi catatan dan clock bergranularitas mikro-detik.
