# anydb_base

Jenis asas yang dikongsi oleh semua lapisan anydb: pengecam penyewa dan objek, bit kebenaran, julat kunci, cap versi, nilai PostgreSQL, `Datum` salinan-sifar, mikro kelompok lajur dan ralat seragam.

Ia hanya bergantung pada `anydb_int` dan tidak melakukan IO. Lapisan atas menggunakannya untuk menerangkan pengasingan penyewa, sempadan ruang kunci, jenis dalam talian dan semantik kegagalan.

`OwnedDatum`, `SqlDecimal` dan jenis cap masa digunakan serentak oleh enjin SQL, pengekodan baris `core/tuple` dan laluan penyahkodan `kv/tikv`. Oleh itu, perpuluhan berketepatan tinggi dan kebergantungan masa dikekalkan sebagai perkongsian peringkat crate, tanpa memisahkan ciri mengikut dialek SQL.

## Penggunaan

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Penyewa nombor 0 dikhaskan untuk direktori sistem; penyewa perniagaan mestilah bukan sifar.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Julat separa terbuka [prefix, strinc(prefix)); awalan 0xFF sepenuhnya dilanjutkan sehingga ke penghujung ruang kunci.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric menyokong NaN serta ketakterhinggaan positif dan negatif.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Mikro kelompok lajur menyimpan lajur lebar tetap dan menggunakan peta bit berasingan untuk merekodkan nilai kosong.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Antara muka

### Pengecam dan kebenaran

- `TenantId`: pengecam penyewa `u64`, `SYS` ialah 0 dan dikhaskan untuk direktori sistem; `check_user` menolak penyewa sistem.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: pengecam ruang nama empat peringkat dan objek direktori (`ScopeId` digunakan untuk pengasingan awalan templat kongsi Mod A, manakala `ColId` juga digunakan sebagai Fory Tag ID).
- `RoleScope`: skop pentadbiran peranan, iaitu `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`. Definisi ini unik di seluruh repositori; `to_u8` / `from_u8` disediakan untuk pengekodan dan penyahkodan metadata.
- `StorageEpoch`: generasi storan; `advance` digunakan untuk memangkas dan mengasingkan tugasan lama dalam O(1).
- `PrivFlag`: bit kebenaran `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`, yang menyokong operasi bit dan gabungan `ALL`.

### Hierarki storan

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; laluan panas secara lalai ialah `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: strategi penyalinan dan penulisan untuk hierarki; `HOT_ONLY` ialah nilai lalai tanpa kos tambahan, manakala `is_hot_only` dan `allows_write` ialah `const fn`. `Cold` atau `ReadOnly` kedua-duanya menolak penulisan.

### Julat kunci

- `KeyBound`: tiga jenis titik akhir—`Unbounded`, `Included`, `Excluded`.
- `KeyRange`: julat separa terbuka `[begin, end)`, menyediakan `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` dan `fingerprint`.
- `strinc`: susulan terdekat bagi awalan; awalan kosong atau awalan 0xFF sepenuhnya mengembalikan `None`.

### Versi dan ruang kunci

- `Tso`: Timestamp Oracle 64-bit monotonik yang diperuntukkan oleh TiKV PD (46 bit atas untuk milisaat fizikal + 18 bit bawah untuk kaunter logik), menyediakan `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: mengesahkan ID keyspace kluster 24-bit TiKV API v2 (had atas `MAX_KEYSPACE_ID = 0x00FF_FFFF`). `api_v2_prefix` menghasilkan 4 bait `[b'x', b2, b1, b0]`; `api_v2_upper_bound` memberikan sempadan atas eksklusif, dengan keyspace terakhir mengembalikan `[b'y']` untuk memadankan peraturan `end_key` TiKV yang tidak kosong.
- `KeyPrefix`: awalan kunci fizikal yang disimpan dalam timbunan tinline (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), menyediakan `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` dan `range`.
- `RootScope`: domain pengasingan akar peringkat kluster TiKV, merangkumi `Default` (`"anydb"`), `Named` (dibina oleh `named` dan disemak untuk bukan kosong serta tidak mengandungi `'/'`), dan `Id(KeyspaceId)`.

### Nilai dan jenis

- `PgNumeric`: perpuluhan terhingga berserta `NaN`, `Infinity` dan `-Infinity`; susunan mengikut PostgreSQL; menyokong penghuraian, pemformatan dan pembundaran separa menjauhi sifar.
- `SqlType`: jenis terbina dalam PostgreSQL 19, jenis lanjutan tanpa tanda dan lebar tinggi (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), serta `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` daripada MariaDB dan Oracle; `oid` / `from_oid` menyediakan pemetaan dua hala, manakala jenis lanjutan turut menyediakan pemetaan terbalik bagi OID tatasusunan.
- `OidMap`: pemetaan antara OID asli PostgreSQL dan julat lanjutan tetap `EXT_BASE`.

### Model data

- `Datum<'a>`: meminjam teks, rentetan bait dan nilai untuk penyahkodan salinan-sifar; turut terdapat `Date` (hari sejak era Unix), `Time` / `TimeTz` (mikrosaat), `Interval`, `Vector`, `Oid` dan `Jsonb`.
- `OwnedDatum`: memiliki teks, rentetan bait dan vektor, yang boleh dipinjam semula sebagai `Datum`.
- `PgInterval`: perwakilan tiga bahagian bagi `interval` PostgreSQL iaitu bulan, hari dan mikrosaat; bulan dan hari merupakan kuantiti kalendar, bukan tempoh tetap.
- `RowSlice<'a>`: baris yang menyepadu 16 nilai secara dalaman dalam `SmallVec`.
- `BatchChunk`: penimbal lajur lebar tetap, bitmap nilai kosong dan pemilihan baris aktif `SelVec`; `SelVec` menyokong pemilihan semua dan topeng bit.

### Tamat masa

- `TimeoutKind`: lima jenis tamat masa—kenyataan, transaksi, masa lengang dalam transaksi, penantian kunci dan masa lengang sesi; `sqlstate` dan `message` sepadan dengan SQLSTATE dan teks asal PostgreSQL 19, manakala `is_fatal` membezakan `ERROR` daripada `FATAL`.
- `TimeoutCeiling`: had keras yang dikenakan pada mana-mana peringkat penyewa, pangkalan data atau peranan; `strict_multi_tenant` memberikan nilai lalai untuk pengasingan berbilang penyewa; `0` bermakna tiada had pada peringkat tersebut. `validate_child` menolak konfigurasi peringkat anak yang lebih longgar daripada peringkat induk, manakala `validate_explicit_set` turut menolak nilai yang melampaui had dan `0` yang ditetapkan secara eksplisit apabila peringkat induk bukan sifar (sebaliknya menggunakan `RESET` untuk mewarisi nilai), dan `clamp_to` mengetatkan konfigurasi sedia ada mengikut peringkat induk semasa masa jalan.
- `TimeoutCfg`: nilai tamat masa yang diminta oleh sesi; `0` bermakna tiada permintaan dibuat dan tidak boleh memintas sebarang had bukan sifar.
- `EffectiveTimeout`: `resolve` mengambil nilai bukan sifar terkecil daripada empat peringkat iaitu permintaan sesi, penyewa, pangkalan data dan peranan; `lock_ttl_cap_ms` hanya ditentukan oleh tiga peringkat terakhir dan tiada had global peringkat proses.
- `resolve_conn_limit`: mengambil had sambungan berkesan terkecil daripada tiga peringkat penyewa, pangkalan data dan peranan; `0` dan nombor negatif bermakna peringkat tersebut tidak dihadkan atau mewarisi nilai, dan jika ketiga-tiga peringkat tidak menetapkan had, ia mengembalikan `0`.
- `TimeoutBudget`: tiga set tarikh akhir `Instant` untuk kenyataan, transaksi dan kunci, serta menyediakan `effective_deadline`, `remaining_ms`, `remaining_dur` dan `expired_kind`; jika terdapat seri, kunci diberi keutamaan, manakala tamat masa transaksi dilaporkan dahulu kerana `FATAL` mempunyai keutamaan.

### Ralat dan alatan

- `Error`: ralat yang dikelaskan, dengan `sqlstate` memetakan SQLSTATE PostgreSQL, `is_retryable` menandakan konflik yang boleh dicuba semula, dan `to_pg_diag` menukarnya kepada diagnosis dalam talian.
- `PgDiag`: memetakan medan `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` dalam `ErrorResponse` PostgreSQL v3, serta menyediakan `with_detail`, `with_hint`, `with_position`, `with_object` dan pembina untuk ralat yang kerap berlaku.
- `pg_err`: 269 pemalar SQLSTATE dan 3603 templat ralat yang dijana daripada PostgreSQL 19 oleh `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` memadankan mesej berdasarkan cebisan literal dan mengembalikan SQLSTATE.
- `Result<T>`: alias hasil yang sentiasa menggunakan `Error`.
- `crc32`, `now_us`: semakan rekod dan jam kasar bertahap mikrosaat.
