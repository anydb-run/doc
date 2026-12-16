# anydb_pg_proto

Codec Rust murni untuk protokol kabel PostgreSQL v3: pesan front-end dan back-end, handshaking SCRAM-SHA-256 bidireksional, format teks dan biner yang saling beroperasi dengan `anydb_base::Datum`, serta codec `CopyBoth` dan `pgoutput` v1–v4 untuk replikasi logis.

Tidak ada dependensi runtime asinkron, tidak ada kepemilikan soket. Pesan meminjam byte yang diterima secara langsung; pengkodean menulis ke `WireBuf` yang diimplementasikan oleh pemanggil, yang dapat ditulis langsung oleh lapisan jaringan ke buffer kirim ter-pool dan mengisi ulang panjang empat byte di tempat. Framing dan penggabungan ditangani oleh lapisan jaringan; crate ini hanya memvalidasi jumlah byte per frame dan jumlah parameter.

Untuk kueri ekstensi, OID parameter `Parse`, nilai parameter `Bind`, dan kode format disimpan secara inline hingga ukuran umum (8 parameter, 2 kode format); tidak ada alokasi heap per-pesan untuk daftar ini. Alokasi heap baru aktif ketika kapasitas inline terlampaui.

Fase startup mendukung v3.0 hingga v3.2: panjang kunci untuk `CancelRequest` dan `BackendKeyData` di-parsing dari panjang di kabel, dan v3.2 dapat membawa kunci sepanjang 4 hingga 256 byte. `PG19_PARAMETER_STATUS` mendaftar parameter standar yang harus dilaporkan server setelah startup PG 19 selesai.

## Usage

### Pesan dan Frame

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Parameter startup meminjam dari builder; parameter harus tetap hidup hingga pengkodean selesai
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query dan Sync adalah dua pesan yang bersebelahan; parser mengekstraknya secara berurutan dari byte slice yang sama
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Bilangan bulat ekstensi menggunakan OID tetap dan format biner big-endian
  let mut binary = Vec::new();
  encode_datum_binary(Datum::Int128(i128::MIN), &mut binary)?;
  let mut buf = DecodeBuf::new();
  assert_eq!(
    buf.decode_binary(SqlType::Int128, &binary)?,
    Datum::Int128(i128::MIN)
  );

  Ok(())
}
```

Lihat `examples/wire_round_trip.rs` untuk contoh lengkap.

Hasil yang diurai meminjam dari byte input, sehingga pesan sebelumnya harus dibuang sebelum penguraian berikutnya.

### Autentikasi

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Dalam produksi, verifier berasal dari pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Nonce tetap membuat proses dapat direproduksi; server dapat beralih ke ServerExchange::random
  let mut server = ServerExchange::with_nonce_text(&secret, "server-nonce")?;
  let mut client = ClientExchange::with_nonce_text("alice", "pencil", "client-nonce")?;

  let client_first = client.first();
  let server_first = server.client_first(&client_first)?;
  let client_final = client.final_message(&server_first)?;
  let server_final = server.client_final(&client_final)?;
  client.verify_server_final(&server_final)?;

  Ok(())
}
```

Lihat `examples/scram_handshake.rs` untuk contoh lengkap.

## API

### Startup dan Front-End

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` dalam `CancelRequest` adalah slice yang dipinjam dengan batas panjang 4 hingga 256 byte. Parameter startup mengekspos accessor `user`, `database`, `options`, dan `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: nomor versi protokol; `SslRequest { direct }` menandai koneksi TLS langsung di mana byte pertama adalah TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parameter negosiasi startup PG 19.
- `StartupParamBuilder`: mengonkatenasi pasangan parameter `name\0value`; `StartupParam` meminjam iterasi byte-nya.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: memilih apakah penanda `p` yang dibagikan diurai sebagai password polos/MD5 atau respons SASL.

### Back-End

- `BeMessage`: all `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: seluruh field `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE lima byte; kondisi umum tersedia sebagai konstanta asosiatif; mencakup timeout transaksi `25P04`, timeout transaksi nonaktif `25P03`, lock tidak tersedia `55P03`, timeout sesi nonaktif `57P05`, transaksi gagal `25P02`, deadlock `40P01`, dan operasi tidak diizinkan dalam transaksi aktif `25001`.
- `FieldDescription`: nama kolom, OID tabel, nomor atribut, OID tipe, lebar, modifikasi tipe, dan format; `new_array` menghasilkan kolom array satu dimensi, mengembalikan `None` saat tipe elemen tidak memiliki OID array.

### Enkoding dan Batasan

- `WireBuf`: antarmuka target enkoding; `Vec<u8>` adalah implementasi default; lapisan jaringan dapat mengimplementasikannya untuk buffer kirim berkolam guna menulis pesan langsung ke dalam buffer.
- `MAX_FRAME_LEN`: batas per-frame default 64 MiB; panjang yang dideklarasikan melebihi batas ini akan ditolak.
- `MAX_UNAUTH_FRAME_LEN`: batas per-frame 16 KiB sebelum autentikasi selesai, mencegah koneksi belum terautentikasi memperbesar penggunaan buffer.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: batas atas untuk jumlah parameter, jumlah kolom hasil, dan jumlah elemen array.
- `MAX_SASL_METHOD`: batas atas jumlah mekanisme SASL yang diumumkan dalam satu permintaan autentikasi.
- `MAX_STARTUP_PACKET_LEN`: Ukuran paket startup maksimum, sesuai dengan 10000 byte PostgreSQL.

### OID Tipe dan Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: pemetaan terpadu antara OID skalar dan array, secara langsung menggunakan ulang `anydb_pg_err::OidMap` dan `SqlType` tanpa memelihara tabel OID array duplikat; `typlen` mencakup tipe lebar tetap, `cstring` adalah `-2`, `vector` adalah panjang variabel.
- `DynamicOidMap`: mempelajari OID dinamis dari penerbit berdasarkan `Type ('Y')` dalam stream replikasi; mendukung penelusuran dua arah berdasarkan OID atau nama tipe untuk `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, dan `vector`.
- `encode_datum_text`, `encode_datum_binary`: bilangan bulat ditulis melalui `itoa` dan bilangan desimal melalui `zmij` langsung ke buffer output.
- `encode_datum_typed`: membedakan prefiks teks dan flag `is_cidr` biner antara `inet` dan `cidr` berdasarkan tipe kolom; menambahkan offset `+00` ke teks `timestamptz`.
- `DecodeBuf`: dekode teks dan biner; string teks dan byte meminjam dari input, sedangkan `numeric`, `bytea` yang di-escape, `vector`, dan `varbit` biner meminjam dari buffer internal.
- Mencakup `bool`, semua lebar bilangan bulat, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, dan `numeric`.
- `pg_lsn` didekodekan menjadi `Uint8` dan teks `varbit` didekodekan menjadi `Text`; keduanya tidak memiliki varian khusus di `Datum`.
- `infinity` untuk `timestamp` dan array multidimensi berada di luar jangkauan yang dapat diungkapkan oleh `Datum`; error `Unsupported` dikembalikan.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: format teks dan biner untuk array satu dimensi, mengenkod setiap elemen sesuai tipe yang dideklarasikan.
- `encode_record_binary`, `decode_record_binary`: urutan field biner untuk `record` komposit anonim (OID 2249); payload field dipertahankan apa adanya sesuai tipe masing-masing, dan array seperti `text[]` dapat bersarang.
- `encode_record_array_binary`, `decode_record_array_binary`: round-trip biner untuk array `_record` (OID 2287); header array dan panjang setiap elemen diparse secara seragam melalui struct berukuran tetap.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: struct berukuran tetap `zerocopy` yang menggunakan `I32`/`U32` big-endian; prefiks array dan record komposit tidak lagi dipotong secara manual berdasarkan offset byte.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: konstanta OID standar untuk `record`, `_record`, dan `unknown`; parameter `unknown` diikat sebagai teks dalam kedua format teks dan biner.

### SCRAM dan MD5

- `ServerSecret`: parse, generate, dan output `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Klien dan server sama-sama menerapkan SASLprep (RFC 4013) pada kata sandi sebelum PBKDF2; jika normalisasi tidak memungkinkan, kembali ke byte mentah, sesuai dengan PostgreSQL.
- `ServerExchange`: handshake tiga langkah di sisi server; `client_first` mengembalikan `server-first-message`, `client_final` memverifikasi proof dan mengembalikan `server-final-message`.
- `ClientExchange`: handshake di sisi klien; `first`, `final_message`, `verify_server_final`.
- `md5_password`: menghasilkan respons legacy PostgreSQL `md5(md5(password || user) || salt)`.

### Replikasi Logis

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), dan `HotStandbyFeedback` (`'h'`) pada stream `CopyBoth`; enkoding menghilangkan penanda `CopyData` terluar, dan `parse` juga menerima payload tersebut.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ditambah transaksi streaming v2, v3 `BeginPrepare ('b')`/dua fase, dan `StreamAbort` v4 yang diperluas; `Prepare` dan `StreamPrepare` berbagi layout yang sama, keduanya dimulai dengan `flag`. Sejak v2, transaksi streaming menempatkan `xid` tepat setelah byte penanda `Message`/`Type`/`Relation`, dan `parse_in_stream` disediakan.
- `PgOutputVersion`: dari `V1` hingga `V4`; `StreamAbort` hanya membawa `xid` dan `subxid` di v2/v3, v4 menambahkan `abort_lsn` dan `abort_time`; enkoding dan dekoding secara ketat memilih layout berdasarkan versi.
- `TupleData`, `TupleValue`, `OldTuple`: peminjaman zero-copy byte frame untuk empat tipe nilai kolom `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: tampilan dan parsing heksadesimal `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` dan `PG_EPOCH_UNIX_DAY` menyediakan offset dari epoch 2000-01-01.
