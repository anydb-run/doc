# anydb_pg_proto

Pengkodean-penguraian murni Rust untuk protokol kawat PostgreSQL v3: pesan frontend dan backend, jabat tangan dua arah SCRAM-SHA-256, format teks dan biner yang terintegrasi dengan `anydb_base::Datum`, serta pengkodean-penguraian `CopyBoth` dan `pgoutput` v1–v4 untuk replikasi logis.

Tidak bergantung pada runtime asinkron dan tidak memegang socket. Pesan meminjam langsung byte yang diterima; pengodean ditulis ke `WireBuf` yang diimplementasikan pemanggil, sehingga lapisan jaringan dapat langsung menulis ke blok kirim terpool dan mengisi kembali panjang empat byte di tempat. Fragmentasi dan penggabungan paket ditangani lapisan jaringan; crate ini hanya memvalidasi jumlah byte per frame dan jumlah parameter.

OID parameter `Parse`, nilai parameter `Bind`, dan kode format untuk kueri ekstensi disimpan inline secara langsung dalam skala umum (8 parameter, 2 kode format); setiap pesan tidak mengalokasikan memori heap terpisah untuk daftar ini; fallback ke heap hanya terjadi jika kapasitas inline terlampaui.

Tahap startup mendukung v3.0 hingga v3.2: panjang kunci `CancelRequest` dan `BackendKeyData` diurai sesuai panjang di jaringan; v3.2 dapat membawa kunci 4 hingga 256 byte. `PG19_PARAMETER_STATUS` memberikan parameter standar yang harus dikirimkan kembali setelah startup PG 19 selesai.

## Penggunaan

### Pesan dan frame

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Parameter startup meminjam builder; ia harus tetap hidup sebelum pengodean selesai
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query dan Sync adalah dua pesan yang berurutan; parser mengambilnya secara berurutan dari segmen byte yang sama
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Integer ekstensi menggunakan OID tetap dan format biner big-endian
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

Contoh lengkap ada di `examples/wire_round_trip.rs`.

Hasil dekoding meminjam byte input, sehingga pesan sebelumnya harus dibuang sebelum penguraian berikutnya.

### Autentikasi

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Dalam penerapan nyata, verifier berasal dari pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // nonce tetap memudahkan reproduksi; server dapat menggantinya dengan ServerExchange::random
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

Contoh lengkap ada di `examples/scram_handshake.rs`.

## Antarmuka

### Startup dan frontend

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` pada `CancelRequest` berupa slice yang dipinjam, dengan batas panjang 4 hingga 256 byte. Parameter startup menyediakan akses ke `user`, `database`, `options`, dan `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: nomor versi protokol; `SslRequest { direct }` menandakan koneksi TLS langsung, dengan byte pertama sudah berupa TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parameter negosiasi startup PG 19.
- `StartupParamBuilder`: menggabungkan pasangan parameter `name\0value`; `StartupParam` meminjam iterasi byte-nya.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: memilih apakah penanda `p` yang dibagikan diurai sebagai kata sandi teks biasa/MD5 atau respons SASL.

### Backend

- `BeMessage`: semua `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: lengkap dengan semua bidang `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE lima byte; kondisi umum disediakan melalui konstanta terkait, termasuk timeout transaksi `25P04`, timeout transaksi idle `25P03`, kunci tidak tersedia `55P03`, timeout sesi idle `57P05`, transaksi gagal `25P02`, deadlock `40P01`, dan operasi yang dinonaktifkan dalam transaksi aktif `25001`.
- `FieldDescription`: nama kolom, OID tabel, nomor atribut, OID tipe, lebar, modifikasi tipe, dan format; `new_array` menghasilkan kolom array satu dimensi, dan mengembalikan `None` jika tipe elemennya tidak memiliki OID array.

### Pengodean dan batasan

- `WireBuf`: antarmuka tujuan pengodean; `Vec<u8>` adalah implementasi default. Lapisan jaringan dapat mengimplementasikannya untuk blok kirim terpool, sehingga pesan dapat langsung ditulis ke blok kirim.
- `MAX_FRAME_LEN`: batas default per frame adalah 64 MiB; panjang yang dinyatakan melebihi batas ini akan ditolak.
- `MAX_UNAUTH_FRAME_LEN`: batas per frame sebelum autentikasi selesai adalah 16 KiB, untuk mencegah amplifikasi buffer pada koneksi yang belum terautentikasi.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: batas atas jumlah parameter, kolom hasil, dan elemen array.
- `MAX_SASL_METHOD`: batas atas jumlah mekanisme SASL yang diumumkan dalam satu permintaan autentikasi.
- `MAX_STARTUP_PACKET_LEN`: batas atas paket startup, konsisten dengan 10.000 byte di PostgreSQL.

### OID Tipe dan Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: pemetaan terpadu untuk OID skalar dan OID array, langsung menggunakan kembali `anydb_pg_err::OidMap` dan `SqlType`, tanpa memelihara tabel OID array yang berulang; `typlen` mencakup tipe berlebar tetap, `cstring` bernilai `-2`, sedangkan `vector` berlebar variabel.
- `DynamicOidMap`: mempelajari OID dinamis di sisi publikasi berdasarkan `Type ('Y')` dalam aliran salinan, serta melakukan kueri dua arah berdasarkan OID atau nama tipe untuk `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, dan `vector`.
- `encode_datum_text`, `encode_datum_binary`: bilangan bulat ditulis langsung ke buffer output menggunakan `itoa`, sedangkan bilangan floating-point menggunakan `zmij`.
- `encode_datum_typed`: membedakan awalan teks dan flag `is_cidr` biner untuk `inet` dan `cidr` berdasarkan tipe kolom; untuk `timestamptz`, offset `+00` ditambahkan ke teksnya.
- `DecodeBuf`: decoding untuk format teks dan biner; format teks dan string byte meminjam input, sedangkan `numeric`, `bytea` yang telah di-escape, `vector`, serta `varbit` biner meminjam buffer internal.
- Mencakup `bool`, semua lebar bilangan bulat, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, serta `numeric`.
- `pg_lsn` didecode menjadi `Uint8`, sedangkan teks `varbit` didecode menjadi `Text`; keduanya tidak memiliki varian tersendiri dalam `Datum`.
- `infinity` pada `timestamp` serta array multidimensi di luar cakupan representasi `Datum`, sehingga mengembalikan kesalahan `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: format teks dan biner untuk array satu dimensi, setiap elemen dienkode sesuai tipe yang dideklarasikan.
- `encode_record_binary`, `decode_record_binary`: urutan field biner untuk `record` komposit anonim (OID 2249); muatan field dipertahankan apa adanya sesuai tipenya, dan dapat bersarang dengan array seperti `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: proses bolak-balik biner untuk array `_record` (OID 2287); header array dan panjang setiap elemen diurai secara seragam oleh struktur berlebar tetap.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: struktur berlevar tetap `zerocopy` yang menggunakan `I32`/`U32` big-endian; awalan untuk array dan record komposit tidak lagi diiris secara manual berdasarkan offset byte.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: konstanta OID standar untuk `record`, `_record`, dan `unknown`; parameter `unknown` diikat sebagai teks baik dalam format teks maupun biner.

### SCRAM dan MD5

- `ServerSecret`: mengurai, menghasilkan, dan mengeluarkan `SCRAM-SHA-256$<iterasi>:<garam>$<StoredKey>:<ServerKey>`.
- Klien dan server menerapkan SASLprep (RFC 4013) pada kata sandi sebelum PBKDF2; jika tidak dapat dinormalisasi, kembali ke byte asli, konsisten dengan PostgreSQL.
- `ServerExchange`: proses jabat tangan tiga langkah di sisi server; `client_first` mengembalikan `server-first-message`, sedangkan `client_final` memverifikasi bukti dan mengembalikan `server-final-message`.
- `ClientExchange`: proses jabat tangan di sisi klien; `first`, `final_message`, `verify_server_final`.
- `md5_password`: menghasilkan respons gaya lama PostgreSQL berupa `md5(md5(password || user) || salt)`.

### Salinan Logis

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), dan `HotStandbyFeedback` (`'h'`) pada aliran `CopyBoth`; saat dienkode tidak menyertakan penanda `CopyData` eksternal, dan `parse` juga menerima muatannya.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, serta transaksi streaming v2, `BeginPrepare ('b')`/dua tahap v3, dan `StreamAbort` ekstensi v4; tata letak `Prepare` dan `StreamPrepare` konsisten, keduanya dimulai dengan `flag`. Mulai v2, transaksi streaming langsung menyusul setelah byte penanda `Message`/`Type`/`Relation` dengan `xid`, dan menyediakan `parse_in_stream`.
- `PgOutputVersion`: `V1` hingga `V4`; `StreamAbort` pada v2/v3 hanya berisi `xid` dan `subxid`, sedangkan v4 menambahkan `abort_lsn` dan `abort_time`; pengodean dan penguraian harus mengikuti tata letak sesuai versi.
- `TupleData`, `TupleValue`, `OldTuple`: empat jenis nilai kolom `'n'`, `'u'`, `'t'`, `'b'` meminjam byte frame tanpa salin.
- `PgLsn`: tampilan dan parsing heksadesimal `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` memberikan offset epoch 2000-01-01.
