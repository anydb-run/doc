# anydb_base

Jenis asas yang dikongsi di semua lapisan anydb: pengenal organisasi dan objek, bit keizinan, julat kunci, timestamp versi, jenis numerik PostgreSQL, `Datum` salinan-sifar, mikro-batch lajur, dan ralat terseragam.

Modul ini hanya bergantung kepada `anydb_int` dan tidak melibatkan sebarang operasi I/O. Modul peringkat atas menggunakannya untuk menerangkan pengasingan organisasi, sempadan ruang kunci, jenis penghantaran rangkaian, dan semantik kegagalan.

`OwnedDatum`, `SqlDecimal`, dan jenis timestamp digunakan secara serentak oleh enjin SQL, pengkodan baris `core/tuple`, dan laluan decoding `kv/tikv`. Oleh itu, dependensi desimal ketepatan tinggi dan berkaitan masa kekal dikongsi pada peringkat crate, dan tidak dibahagikan menjadi ciri berbeza mengikut dialek SQL.

## Pengukuran CPU Mengikut Permintaan

`cpu::CpuMeter` membaca jam CPU thread pada permulaan dan akhir pelaksanaan tugas asinkron. Masa tergantung semasa menunggu rangkaian dan kekunci tidak ditolak. Had CPU per panggilan untuk kumpulan lalai perkhidmatan berhost ialah 1 saat.

`UsageSlice` ialah rekod 128 bait tetap yang diserahkan teras kerja kepada pengumpul. `user_id` ialah nombor pengguna pangkalan data stabil semasa pengesahan; sifar menunjukkan tidak diatributkan. `cpu_ns` menyimpan nanosaat CPU thread, dirumuskan mengikut pengguna sebelum ditukarkan unitnya. Peranan log masuk dan kiraan diagnosis dalam unit mikosaat tidak ditolak.

## Contoh Penggunaan

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organisasi 0 dikhususkan untuk katalog sistem; organisasi perniagaan mesti bernilai bukan sifar.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Selang tertutup-kiri terbuka-kanan [prefix, strinc(prefix)); prefix semua 0xFF boleh diperluas hingga akhir ruang kunci.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Jenis numerik PostgreSQL menyokong NaN serta ketakterhinggaan positif dan negatif.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Mikro-batch lajur menyimpan lajar lebar tetap dan menggunakan bitmap berasingan untuk merakam nilai kosong.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Antara Muka

### Identiti dan Keizinan

- `OrgId`: pengenal organisasi jenis `u64`; `SYS` bersamaan 0, dikhususkan untuk katalog sistem. `check_user` akan menolak organisasi sistem.
- `DatabaseId`、`SchemaId`、`TableId`、`ColId`、`IndexId`、`RoleId`、`Oid`：pengenal pasti bagi ruang nama empat peringkat serta objek direktori.
- `RoleScope`: skop pentadbiran peranan — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Definisi ini unik di seluruh kodbase; menyediakan kaedah `to_u8` / `from_u8` untuk pengkodan dan penyahkodan meta-data.
- `StorageEpoch`: generasi storan. `advance` digunakan untuk melaksanakan pemotongan O(1) dan mengasingkan tugas yang telah luput.
- `PrivFlag`: bit keizinan yang sepadan dengan `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, dan `MAINTAIN`; menyokong operasi per-bit dan kombinasi `ALL`.

### Pelapisan Storan

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; laluan panas secara lalai ialah `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: dasar penyusunan dan penulisan bagi `Copy`; `HOT_ONLY` ialah nilai lalai tanpa kos; `is_hot_only` dan `allows_write` ialah `const fn`; `Cold` atau `ReadOnly` kedua-duanya menolak penulisan.

### Julat Kunci

- `KeyBound`: tiga jenis hujung — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: selang separa terbuka `[begin, end)`; menyediakan `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty`, dan `fingerprint`.
- `strinc`: pengikut langsung bagi prefix; prefix kosong atau prefix semua `0xFF` mengembalikan `None`.

### Versi dan ruang kekunci

- `Tso`: peranak timestamp monotonic meningkat 64 bit yang dihambarkan oleh TiKV PD (46 bit hujung tinggi milisaat fizikal + 18 bit hujung rendah penghitung logik); menyediakan `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: mengesahkan ID ruang kunci kluster 24 bit TiKV API v2 (had atas `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` mengeluarkan 4 bait `[b'x', b2, b1, b0]`; `api_v2_upper_bound` mengembalikan had atas eksklusif, ruang kunci terakhir mengembalikan `[b'y']` untuk mematuhi peraturan `end_key` bukan kosong TiKV.
- `KeyPrefix`: prefix kunci fizikal yang dipasung dalam tumpuan (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); menyediakan `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range`, dan `range`.
- `RootScope`: skop pengasingan akar peringkat kluster TiKV, mengandungi `Default` (`"anydb"`), `Named` (dibina melalui `named`; mengesahkan bukan kosong dan tidak mengandungi `'/'`), dan `Id(KeyspaceId)`.

### Berangka dan jenis

- `PgNumeric`: desimal terhad serta `NaN`, `Infinity`, `-Infinity`; susunan mematuhi PostgreSQL; menyokong penghuraian, pembentukan, dan pembundaran separuh menjauhi sifar.
- `SqlType`: jenis terbina dalam PostgreSQL 19, jenis unsigned dan lanjutan luas (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), serta `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` bagi MariaDB dan Oracle; `oid` / `from_oid` pertukaran dua arah, jenis lanjutan juga membawa pemetaan OID array positif/mundur.
- `OidMap`: OID asli PostgreSQL dan julat lanjutan tetap `EXT_BASE`.

### Model Data

- `Datum<'a>`: Meminjam teks, rentetan bait, dan nilai untuk penyahkodan tanpa salinan; turut termasuk `Date` (bilangan hari sejak epoch Unix), `Time` / `TimeTz` (mikro saat), `Interval`, `Vector`, `Oid`, dan `Jsonb`.
- `OwnedDatum`: Mempunyai teks, rentetan bait, dan vektor; boleh dipinjam semula sebagai `Datum`.
- Jenis PostgreSQL `interval` yang diwakili oleh tiga komponen: bulan, hari, dan mikro saat, di mana bulan dan hari merupakan kuantiti masa berasaskan kalendar, bukan nilai jeda tetap.
- Struktur baris yang menyimpan 16 nilai secara terus dalam satu `SmallVec`.
- Mengandungi penimbal lajur lebar tetap, peta bit nilai kosong, dan `SelVec` untuk pemilihan baris aktif; `SelVec` menyokong pilih semua dan topeng bit.

### Had Masa

- Lima kategori masa tamat – ungkapan, transaksi, kosong dalam transaksi, menunggu kunci, dan kosong sesi. `sqlstate` dan `message` sepadan dengan SQLSTATE dan teks mesej asal PostgreSQL 19; `is_fatal` digunakan untuk membezakan `ERROR` dan `FATAL`.
- Had atas keras yang dikenakan pada peringkat organisasi, pangkalan data, atau peranan. `strict_multi_org` memberikan nilai lalai untuk pengasingan berbilang organisasi; `0` bermakna tiada had pada peringkat tersebut. `validate_child` akan menolak tetapan anak yang lebih longgar berbanding ibu; `validate_explicit_set` akan menolak nilai yang melangkaui julat serta `0` yang ditetapkan secara eksplisit apabila ibu bukan sifar (gunakan `RESET` untuk mewarisi); `clamp_to` mengetatkan tetapan sedia ada pada masa laluan agar mematuhi had atas ibu.
- Nilai masa tamat yang diminta oleh sesi; `0` bermakna tiada permintaan, dan tiada had atas bukan sifar boleh dielakkan.
- `resolve` memilih nilai bukan sifar terkecil antara empat peringkat iaitu permintaan sesi, organisasi, pangkalan data, dan peranan; `lock_ttl_cap_ms` hanya ditentukan oleh tiga peringkat terakhir, tanpa had atas global peringkat proses.
- `resolve_conn_limit`: Memilih had atas bilangan sambungan berkesan terkecil antara peringkat organisasi, pangkalan data, dan peranan; `0` atau nilai negatif bermakna tiada had pada peringkat tersebut atau mewarisi dari peringkat atas. Jika ketiga-tiga peringkat tidak menetapkan had, `0` dikembalikan.
- Mengandungi tiga set had akhir masa `Instant` untuk ungkapan, transaksi, dan kunci; menyediakan `effective_deadline`, `remaining_ms`, `remaining_dur`, dan `expired_kind`. Apabila serentak, masa tamat kunci diutamakan; masa tamat transaksi berlaku dahulu kerana parasnya ialah `FATAL`.

### Ralat & Utiliti

- Ralat diklasifikasikan. `sqlstate` sepadan dengan SQLSTATE PostgreSQL, `is_retryable` menanda percanggahan boleh cuba semula, dan `to_pg_diag` menukarnya kepada maklumat diagnosis penghantaran rangkaian.
- Memetakan medan `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` dalam `ErrorResponse` v3 PostgreSQL; menyediakan pengkonstruksi `with_detail`, `with_hint`, `with_position`, `with_object`, dan senario ralat biasa.
- `pg_err`: Dihasilkan oleh `tool/pgErrSync.js` dari PostgreSQL 19 – 269 pemalar SQLSTATE dan 3,603 templat mesej ralat; `lookup_errmsg_sqlstate` memadankan mesej melalui fragmen literal dan mengembalikan SQLSTATE.
- `Result<T>`: Alias keputusan yang sentiasa menggunakan `Error`.
- `crc32`, `now_us`: Menyimpan jumlah semak dan jam berbutir kasar dengan ketepatan mikro saat.
