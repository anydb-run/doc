# anydb_pg_proto

Pengekod dan penyahkod protokol talian PostgreSQL v3 dalam Rust tulen: mesej bahagian hadapan dan belakang, jabat tangan dua hala SCRAM-SHA-256, penyepaduan dengan format teks dan binari `anydb_base::Datum`, serta pengekodan dan penyahkodan `CopyBoth` dan `pgoutput` v1–v4 yang diperlukan untuk replikasi logik.

Tidak bergantung pada masa jalan asinkron, dan tidak memegang soket. Mesej meminjam terus bait yang diterima; pengekodan menulis ke `WireBuf` yang dilaksanakan oleh pemanggil, dan lapisan rangkaian boleh menulis terus ke blok penghantaran yang dipagakan serta mengisi semula panjang empat bait di tempat. Pemecahan dan penyambungan paket diuruskan oleh lapisan rangkaian; crate ini hanya mengesahkan bilangan bait dalam satu bingkai dan bilangan parameter.

OID parameter `Parse` bagi pertanyaan lanjutan, nilai parameter `Bind` dan kod format disimpan secara dalam talian untuk skala biasa (8 parameter, 2 kod format); setiap mesej tidak memperuntukkan memori timbunan secara berasingan untuk senarai ini, dan hanya beralih ke timbunan apabila kapasiti dalam talian melebihi had.

Sokongan peringkat permulaan untuk v3.0 hingga v3.2: panjang kunci `CancelRequest` dan `BackendKeyData` dianalisis mengikut panjang semasa dalam talian; v3.2 boleh membawa kunci sepanjang 4 hingga 256 bait. `PG19_PARAMETER_STATUS` memberikan parameter standard yang perlu dihantar balik selepas permulaan PG 19 selesai.

## Penggunaan

### Mesej dan Bingkai

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Parameter permulaan meminjam daripada pembina; ia mesti dikekalkan hidup sebelum pengekodan selesai
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Pertanyaan dan Sync ialah dua mesej bersebelahan; penghurai mengeluarkannya secara berturut-turut daripada segmen bait yang sama
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Integer lanjutan menggunakan OID tetap dan format binari big-endian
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

Contoh lengkap terdapat dalam `examples/wire_round_trip.rs`.

Hasil penyahkodan meminjam bait input, jadi mesej sebelumnya mesti dibuang sebelum penghuraian seterusnya.

### Pengesahan

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Dalam penggunaan sebenar, verifier diperoleh daripada pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // nonce tetap memudahkan penghasilan semula; bahagian pelayan boleh menggunakan ServerExchange::random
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

Contoh lengkap terdapat dalam `examples/scram_handshake.rs`.

## Antara Muka

### Permulaan dan Bahagian Hadapan

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` bagi `CancelRequest` ialah hirisan yang dipinjam, dengan had panjang 4 hingga 256 bait. Parameter permulaan menyediakan pengakses untuk `user`, `database`, `options`, dan `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: nombor versi protokol; `SslRequest { direct }` menandakan sambungan TLS langsung di mana bait pertama ialah TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parameter rundingan permulaan PG 19.
- `StartupParamBuilder`: menggabungkan pasangan parameter `name\0value`; `StartupParam` meminjam lelaran baitsnya.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: memilih sama ada penanda `p` yang dikongsi dianalisis sebagai kata laluan teks biasa/MD5 atau respons SASL.

### Bahagian Belakang

- `BeMessage`: semua `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: medan `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` yang lengkap.
- `SqlState`: SQLSTATE lima bait; keadaan biasa disediakan melalui pemalar berkaitan; termasuk tamat masa transaksi `25P04`, tamat masa transaksi lengang `25P03`, kunci tidak tersedia `55P03`, tamat masa sesi lengang `57P05`, transaksi gagal `25P02`, kebuntuan `40P01`, dan operasi yang dilumpuhkan dalam transaksi aktif `25001`.
- `FieldDescription`: nama lajur, OID jadual, nombor atribut, OID jenis, lebar, pengubah suai jenis dan format; `new_array` menjana lajur tatasusunan satu dimensi, dan mengembalikan `None` apabila jenis elemen tidak mempunyai OID tatasusunan.

### Pengekodan dan Had

- `WireBuf`: antara muka sasaran pengekodan; `Vec<u8>` ialah pelaksanaan lalai; lapisan rangkaian boleh melaksanakannya untuk blok penghantaran yang dipagakan, supaya mesej boleh ditulis terus ke blok penghantaran.
- `MAX_FRAME_LEN`: had lalai untuk satu bingkai ialah 64 MiB; panjang yang diisytiharkan melebihi had ini akan ditolak.
- `MAX_UNAUTH_FRAME_LEN`: had untuk satu bingkai sebelum pengesahan selesai ialah 16 KiB, bagi mengelakkan sambungan yang belum disahkan daripada membesarkan penimbal.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: had atas untuk bilangan parameter, lajur hasil dan elemen tatasusunan.
- `MAX_SASL_METHOD`: had atas bagi bilangan mekanisme SASL yang diumumkan dalam satu permintaan pengesahan.
- `MAX_STARTUP_PACKET_LEN`: had maksimum paket permulaan, selaras dengan 10000 bait PostgreSQL.

### Jenis OID dan Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: pemetaan seragam bagi OID skalar dan OID tatasusunan, menggunakan semula `anydb_pg_err::OidMap` dan `SqlType` secara langsung tanpa menyelenggara jadual OID tatasusunan yang berulang; `typlen` meliputi jenis lebar tetap, `cstring` ialah `-2`, manakala `vector` ialah panjang berubah-ubah.
- `DynamicOidMap`: mempelajari OID dinamik pihak penerbit berdasarkan `Type ('Y')` dalam aliran salinan, dan membuat pertanyaan dua hala bagi `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` serta `vector` berdasarkan OID atau nama jenis.
- `encode_datum_text`, `encode_datum_binary`: integer ditulis terus ke penimbal output menggunakan `itoa`, manakala nombor titik apung menggunakan `zmij`.
- `encode_datum_typed`: membezakan awalan teks dan tanda `is_cidr` binari bagi `inet` dan `cidr` mengikut jenis lajur; menambah ofset `+00` pada teks `timestamptz`.
- `DecodeBuf`: penyahkodan teks dan binari; teks dan rentetan bait meminjam input, manakala `numeric`, `bytea` yang telah dielakkan, `vector` dan `varbit` binari meminjam penimbal dalaman.
- Meliputi `bool`, semua lebar integer, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` dan `numeric`.
- `pg_lsn` dinyahkod sebagai `Uint8`, manakala teks `varbit` dinyahkod sebagai `Text`; kedua-duanya tidak mempunyai varian tersendiri dalam `Datum`.
- `infinity` bagi `timestamp` dan tatasusunan berbilang dimensi tidak termasuk dalam julat perwakilan `Datum`, lalu mengembalikan ralat `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: format teks dan binari bagi tatasusunan satu dimensi, dengan setiap unsur dikodkan mengikut jenis yang diisytiharkan.
- `encode_record_binary`, `decode_record_binary`: jujukan medan binari bagi `record` komposit tanpa nama (OID 2249), dengan muatan medan dikekalkan seadanya mengikut jenis masing-masing, dan boleh bersarang dengan tatasusunan seperti `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: proses dua hala binari bagi tatasusunan `_record` (OID 2287), dengan pengepala tatasusunan dan panjang setiap unsur dihurai secara seragam oleh struktur panjang tetap.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: struktur panjang tetap `zerocopy` yang menggunakan `I32`/`U32` big-endian; awalan tatasusunan dan rekod komposit tidak lagi dihiris secara manual berdasarkan ofset bait.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: pemalar OID standard bagi `record`, `_record` dan `unknown`; parameter `unknown` diikat sebagai teks dalam kedua-dua format teks dan binari.

### SCRAM dan MD5

- `ServerSecret`: menghurai, menjana dan mengeluarkan `SCRAM-SHA-256$<bilangan lelaran>:<garam>$<StoredKey>:<ServerKey>`.
- Pihak klien dan pelayan menggunakan SASLprep (RFC 4013) pada kata laluan sebelum PBKDF2; apabila penormalan tidak dapat dilakukan, ia kembali kepada bait asal, selaras dengan PostgreSQL.
- `ServerExchange`: proses jabat tangan tiga langkah pihak pelayan; `client_first` mengembalikan `server-first-message`, manakala `client_final` mengesahkan bukti dan mengembalikan `server-final-message`.
- `ClientExchange`: proses jabat tangan pihak klien; `first`, `final_message`, `verify_server_final`.
- `md5_password`: menjana respons gaya lama PostgreSQL `md5(md5(password || user) || salt)`.

### Salinan logik

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) dan `HotStandbyFeedback` (`'h'`) pada aliran `CopyBoth`; semasa pengekodan, ia tidak disertakan dengan penanda `CopyData` luaran, dan `parse` juga menerima muatannya.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, serta transaksi penstriman v2, `BeginPrepare ('b')`/dua fasa v3 dan `StreamAbort` lanjutan v4; susun atur `Prepare` dan `StreamPrepare` adalah sama, kedua-duanya bermula dengan `flag`. Mulai v2, transaksi penstriman menyusul selepas bait penanda `Message`/`Type`/`Relation` dengan `xid`, dan menyediakan `parse_in_stream`.
- `PgOutputVersion`: `V1` hingga `V4`; `StreamAbort` dalam v2/v3 hanya mengandungi `xid` dan `subxid`, manakala v4 menambah `abort_lsn` dan `abort_time`; pengekodan dan penyahkodan memilih susun atur secara ketat mengikut versi.
- `TupleData`、`TupleValue`、`OldTuple`: empat jenis nilai lajur `'n'`、`'u'`、`'t'`、`'b'` meminjam bait bingkai secara sifar-salinan.
- `PgLsn`: paparan dan penghuraian heksadesimal `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO`、`PG_EPOCH_UNIX_DAY` memberikan ofset epok 2000-01-01.
