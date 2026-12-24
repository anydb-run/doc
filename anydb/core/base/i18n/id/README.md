# anydb_base

Tipe dasar yang digunakan bersama oleh semua lapisan anydb: pengidentifikasi organisasi dan objek, bit izin, rentang kunci, stempel waktu versi, tipe numerik PostgreSQL, `Datum` zero-copy, mikro-batch berbasis kolom, serta penanganan kesalahan terpadu.

Modul ini hanya bergantung pada `anydb_int` dan tidak melibatkan operasi I/O apa pun. Modul lapisan atas menggunakannya untuk mendeskripsikan isolasi organisasi, batas ruang kunci, tipe transmisi jaringan, serta semantik kegagalan.

`OwnedDatum`, `SqlDecimal`, dan tipe stempel waktu digunakan secara bersamaan oleh mesin SQL, pengodean baris `core/tuple`, serta jalur dekode `kv/tikv`. Oleh karena itu, dependensi terkait desimal presisi tinggi dan waktu tetap dibagikan di tingkat crate, tanpa dipisahkan menjadi fitur yang berbeda berdasarkan dialek SQL.

## Pengukuran CPU berdasarkan permintaan

`cpu::CpuMeter` membaca jam CPU thread saat tugas asinkron mulai dan selesai dieksekusi. Waktu yang dihabiskan untuk menunggu jaringan dan kunci tidak dihitung. Batas waktu CPU per panggilan untuk grup default layanan terkelola adalah 1 detik.

`UsageSlice` adalah catatan berukuran tetap 128 byte yang diserahkan oleh core kerja ke kolektor. `user_id` adalah nomor pengguna database yang stabil saat autentikasi; nilai nol berarti tidak dimiliki. `cpu_ns` menyimpan nanodetik CPU thread, yang kemudian dijumlahkan per pengguna lalu dikonversi. Peran yang masuk serta hitungan diagnostik dalam satuan mikrodetik tidak ikut dihitung.

## Contoh penggunaan

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organisasi 0 dicadangkan untuk direktori sistem; organisasi bisnis harus bernilai non-nol.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Rentang tertutup di kiri dan terbuka di kanan [prefix, strinc(prefix)); awalan dengan semua 0xFF dapat diperluas hingga akhir ruang kunci.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Tipe numerik PostgreSQL mendukung NaN serta tak hingga positif dan negatif.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Mikro-batch berbasis kolom menyimpan kolom dengan lebar tetap dan menggunakan bitmap terpisah untuk mencatat nilai null.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Antarmuka

### Identitas dan izin

- `OrgId`: pengidentifikasi organisasi bertipe `u64`; `SYS` bernilai 0 dan dicadangkan untuk direktori sistem. `check_user` akan menolak organisasi sistem.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: pengidentifikasi ruang nama empat tingkat dan objek direktori.
- `RoleScope`: cakupan manajemen peran — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Definisi ini unik di seluruh basis kode; menyediakan metode `to_u8` / `from_u8` untuk pengodean dan pendekodean metadata.
- `StorageEpoch`: generasi penyimpanan. `advance` digunakan untuk memotong secara O(1) dan mengisolasi tugas yang sudah kedaluwarsa.
- `PrivFlag`: bit izin yang sesuai dengan `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, dan `MAINTAIN`; mendukung operasi bitwise serta kombinasi `ALL`.

### Pelapisan penyimpanan

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; jalur panas secara default adalah `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: kebijakan penempatan lapisan dan penulisan untuk `Copy`; `HOT_ONLY` adalah nilai default tanpa biaya tambahan; `is_hot_only` dan `allows_write` adalah `const fn`; `Cold` atau `ReadOnly` sama-sama menolak penulisan.

### Rentang kunci

- `KeyBound`: tiga jenis titik akhir — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: rentang semi-terbuka `[begin, end)`; menyediakan `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty`, dan `fingerprint`.
- `strinc`: pengikut langsung dari awalan; awalan kosong atau awalan dengan semua `0xFF` mengembalikan `None`.

### Versi dan ruang kunci

- `Tso`: orakel stempel waktu 64 bit monoton meningkat yang dialokasikan oleh TiKV PD (46 bit atas untuk milidetik fisik + 18 bit bawah untuk penghitung logis); menyediakan `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: ID ruang kunci klaster 24 bit untuk validasi TiKV API v2 (batas atas `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` menghasilkan 4 byte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` mengembalikan batas atas eksklusif, dengan ruang kunci terakhir menghasilkan `[b'y']` agar sesuai aturan `end_key` TiKV yang tidak boleh kosong.
- `KeyPrefix`: awalan kunci fisik yang di-inline di stack (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); menyediakan `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range`, dan `range`.
- `RootScope`: cakupan isolasi akar tingkat klaster TiKV, yang mencakup `Default` (`"anydb"`), `Named` (dibuat melalui `named`; memvalidasi bahwa nilai tidak kosong dan tidak mengandung `'/'`), serta `Id(KeyspaceId)`.

### Angka dan tipe

- `PgNumeric`: desimal terbatas serta `NaN`, `Infinity`, dan `-Infinity`; pengurutannya mengikuti PostgreSQL; mendukung parsing, pemformatan, serta pembulatan setengah menjauhi nol.
- `SqlType`: tipe bawaan PostgreSQL 19, tipe tak bertanda, dan tipe ekstensi luas (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), serta `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` dari MariaDB dan Oracle; `oid` / `from_oid` dapat saling dikonversi; tipe ekstensi juga membawa pemetaan OID array maju dan mundur.
- `OidMap`: OID asli PostgreSQL serta rentang ekstensi tetap `EXT_BASE`.

### Model data

- `Datum<'a>`: mengimplementasikan dekode zero-copy dengan meminjam teks, byte string, dan nilai numerik; juga mencakup `Date` (jumlah hari sejak era Unix), `Time` / `TimeTz` (mikrodetik), `Interval`, `Vector`, `Oid`, dan `Jsonb`.
- `OwnedDatum`: memiliki teks, byte string, dan vektor; dapat dipinjam ulang sebagai `Datum`.
- Tipe `interval` PostgreSQL yang direpresentasikan oleh tiga komponen: bulan, hari, dan mikrodetik, di mana bulan dan hari adalah besaran waktu berbasis kalender, bukan nilai numerik berdurasi tetap.
- Struktur baris yang meng-inline 16 nilai secara langsung dalam satu `SmallVec`.
- Berisi buffer kolom berlebar tetap, bitmap nilai null, serta `SelVec` untuk pemilihan baris aktif; `SelVec` mendukung pemilihan semua baris dan bitmask.

### Waktu Habis

- Lima kategori timeout—pernyataan, transaksi, idle dalam transaksi, penantian kunci, dan idle sesi. `sqlstate` dan `message` sesuai SQLSTATE dan teks pesan mentah PostgreSQL 19; `is_fatal` digunakan untuk membedakan `ERROR` dan `FATAL`.
- Batas atas paksa yang diterapkan pada tingkat organisasi, database, atau peran. `strict_multi_org` menyediakan nilai default untuk isolasi multi-organisasi; `0` berarti tidak ada batasan pada tingkat tersebut. `validate_child` menolak pengaturan anak yang lebih longgar daripada induknya; `validate_explicit_set` menolak nilai di luar rentang serta `0` yang diatur secara eksplisit saat induknya bukan nol (gunakan `RESET` jika perlu mewarisi); `clamp_to` memperketat pengaturan yang ada saat runtime agar sesuai dengan batas atas induknya.
- Nilai timeout yang diminta oleh sesi; `0` berarti tidak diminta, dan tidak dapat melewati batas atas non-nol apa pun.
- `resolve` memilih nilai non-nol terkecil dari empat tingkat: permintaan sesi, organisasi, database, dan peran; `lock_ttl_cap_ms` hanya ditentukan oleh tiga tingkat terakhir dan tidak menetapkan batas atas global tingkat proses.
- `resolve_conn_limit`: memilih batas atas jumlah koneksi valid terkecil dari tingkat organisasi, database, dan peran; `0` atau nilai negatif berarti tidak ada batasan pada tingkat tersebut atau mewarisi dari induknya. Jika ketiga tingkat tidak menetapkan batasan, maka mengembalikan `0`.
- Berisi tiga kelompok batas waktu `Instant` untuk pernyataan, transaksi, dan kunci, serta menyediakan `effective_deadline`, `remaining_ms`, `remaining_dur`, dan `expired_kind`. Jika terjadi bentrokan, timeout kunci diprioritaskan; timeout transaksi terpicu lebih dulu karena tingkatnya adalah `FATAL`.

### Kesalahan & Utilitas

- Klasifikasi kesalahan. `sqlstate` sesuai SQLSTATE PostgreSQL, `is_retryable` menandai konflik yang dapat dicoba ulang, dan `to_pg_diag` mengubahnya menjadi informasi diagnostik transmisi jaringan.
- Memetakan field `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` dalam `ErrorResponse` PostgreSQL v3; menyediakan `with_detail`, `with_hint`, `with_position`, `with_object`, serta konstruktor untuk skenario kesalahan umum.
- `pg_err`: 269 konstanta SQLSTATE dan 3.603 templat pesan kesalahan yang dihasilkan dari PostgreSQL 19 oleh `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` mencocokkan pesan melalui potongan literal dan mengembalikan SQLSTATE.
- `Result<T>`: alias hasil yang selalu menggunakan `Error`.
- `crc32`, `now_us`: mencatat checksum dan clock kasar dengan presisi mikrodetik.
