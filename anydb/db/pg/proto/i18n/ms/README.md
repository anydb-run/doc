# anydb_pg_proto

Penyahkod Rust tulen untuk protokol litar PostgreSQL v3: mesej depan dan belakang, pertukaran SCRAM-SHA-256 dua hala, format teks dan binari yang berinteroperasi dengan `anydb_base::Datum`, serta penyahkod `CopyBoth` dan `pgoutput` v1–v4 untuk replikasi logik.

Tiada dependensi runtime tak sinkron, tiada pemilikan soket. Mesej meminjam bait yang diterima secara langsung; pengkodan menulis ke `WireBuf` yang dilaksanakan oleh pemanggil, yang lapisan rangkaian boleh tulis terus ke penyangkut hantar berpasukan dan mengisi semula panjang empat bait di tempat. Pengbingkai dan penyatuan ditangani oleh lapisan rangkaian; krate ini hanya mengesahkan jumlah bait setiap bingkai dan jumlah parameter.

Untuk pertanyaan diperluas, OID parameter `Parse`, nilai parameter `Bind`, dan kod format disimpan secara dalaman sehingga saiz biasa (8 parameter, 2 kod format); tiada penugasan tumpukan per mesej dibuat untuk senarai ini. Penugasan tumpukan hanya berlaku apabila keupayaan dalaman dilampaui.

Fasa permulaan menyokong v3.0 hingga v3.2: panjang kunci untuk `CancelRequest` dan `BackendKeyData` dianalisis dari panjang pada litar, dan v3.2 boleh membawa kunci 4 hingga 256 bait. `PG19_PARAMETER_STATUS` mengemukakan senarai parameter standard yang perlu dilaporkan oleh pelayan selepas permulaan PG 19 selesai.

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
  // Parameter permulaan meminjam daripada pembina; ia mesti kekal hidup sehingga pengkodan selesai
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query dan Sync ialah dua mesej bersebelahan; penganalisis mengekstraknya secara berurutan daripada potongan bait yang sama
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Integer diperluas menggunakan OID tetap dan format binari big-endian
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

Hasil decode meminjam daripada bait input, jadi mesej sebelumnya mesti dibuang sebelum penafsiran seterusnya.

### Pengesahan

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Dalam persekitaran terbitan, penyemak datang daripada pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Nonse tetap memastikan kebolehulangan; pelayan boleh bertukar ke ServerExchange::random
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

### Pelancaran dan Hadapan

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` dalam `CancelRequest` ialah slais yang dipinjam dengan had panjang 4 hingga 256 bait. Parameter pelancaran mendedahkan pengakses `user`, `database`, `options`, dan `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: nombor versi protokol; `SslRequest { direct }` menandakan sambungan TLS langsung di mana bait pertama ialah TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parameter rundingan pelancaran PG 19.
- `StartupParamBuilder`: menggabungkan pasangan parameter `name\0value`; `StartupParam` meminjam peruncit bainya.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: memilih sama ada penanda `p` berkongsi ditafsirkan sebagai kata laluan biasa/MD5 atau respons SASL.

### Belakang

- `BeMessage`: semua `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: semua medan `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE lima pita; keadaan biasa tersedia sebagai pemalar terkait; termasuk tamat masa transaction `25P04`, tamat masa idle dalam transaction `25P03`, kunci tidak tersedia `55P03`, tamat masa sesi idle `57P05`, transaction gagal `25P02`, deadlock `40P01`, dan operasi tidak dibenarkan dalam transaction aktif `25001`.
- `FieldDescription`: nama lajur, OID jadual, nombor atribut, OID jenis, lebar, pengubah suai jenis, dan format; `new_array` menghasilkan lajur array satu dimensi, mengembalikan `None` apabila jenis elemen tiada OID array.

### Penyulitan dan Had

- `WireBuf`: antara muka sasaran penyulitan; `Vec<u8>` ialah pelaksanaan lalai; lapisan rangkaian boleh melaksanakannya untuk bufer hantar berkolokasi bagi menulis mesej terus ke dalam bufer.
- `MAX_FRAME_LEN`: had setiap bingkai lalai sebanyak 64 MiB; panjang yang diisytiharkan melebihi had ini akan ditolak.
- `MAX_UNAUTH_FRAME_LEN`: had setiap bingkai sebanyak 16 KiB sebelum pengesahan selesai, bagi mengelakkan sambungan yang belum disahkan daripada memperluaskan penggunaan bufer.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: had atas bagi bilangan parameter, bilangan lajur hasil, dan bilangan elemen array.
- `MAX_SASL_METHOD`: had atas bagi bilangan mekanisme SASL yang diiklankan dalam satu permintaan pengesahan.
- `MAX_STARTUP_PACKET_LEN`: Saiz paket pemula maksimum, sepadan dengan 10000 pita PostgreSQL.

### OID Jenis dan Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: pemetaan seragam antara OID skalar dan OID array, terus menggunakan semula `anydb_pg_err::OidMap` dan `SqlType` tanpa mengekalkan jadual OID array berganda; `typlen` merangkumi jenis lebar tetap, `cstring` ialah `-2`, `vector` ialah panjang boleh ubah.
- `DynamicOidMap`: mempelajari OID dinamik daripada penerbit berdasarkan `Type ('Y')` dalam aliran replikasi; menyokong carian dua hala mengikut OID atau nama jenis untuk `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, dan `vector`.
- `encode_datum_text`, `encode_datum_binary`: integer ditulis melalui `itoa` dan nilai float melalui `zmij` terus ke dalam penimbal keluaran.
- `encode_datum_typed`: membezakan awalan teks dan bendera `is_cidr` binari antara `inet` dan `cidr` berdasarkan jenis lajur; menambah offset `+00` kepada teks `timestamptz`.
- `DecodeBuf`: penyahkodan teks dan binari; rentetan teks dan bait meminjam dari input, manakala `numeric`, `bytea` yang dielak, `vector`, dan `varbit` binari meminjam dari penimbal dalaman.
- Merangkumi `bool`, semua lebar integer, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, dan `numeric`.
- `pg_lsn` disyahkod kepada `Uint8` dan teks `varbit` disyahkod kepada `Text`; kedua-duanya tidak mempunyai varian khusus dalam `Datum`.
- `infinity` untuk `timestamp` dan array berdimensi berbilang berada di luar julat yang boleh dinyatakan oleh `Datum`; ralat `Unsupported` akan dikembalikan.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: format teks dan binari untuk array satu dimensi, mengenkod setiap unsur mengikut jenisnya yang diisytiharkan.
- `encode_record_binary`, `decode_record_binary`: jujukan medan binari untuk `record` komposit tanpa nama (OID 2249); muatan medan dikekalkan seperti asal mengikut jenis masing-masing, dan array seperti `text[]` boleh bersarang.
- `encode_record_array_binary`, `decode_record_array_binary`: pusingan binari untuk array `_record` (OID 2287); pengepala array dan panjang setiap unsur dianalisis secara seragam melalui struktur saiz tetap.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: struktur saiz tetap `zerocopy` menggunakan `I32`/`U32` big-endian; awalan array dan rekod komposit tidak lagi dihiris secara manual mengikut offset bait.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: pemalar OID piawai untuk `record`, `_record`, dan `unknown`; parameter `unknown` diikat sebagai teks dalam format teks dan binari.

### SCRAM dan MD5

- `ServerSecret`: analisis sintaks, jana, danbitkan `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Kedua-dua klien dan pelayan melaksanakan SASLprep (RFC 4013) terhadap kata laluan sebelum PBKDF2; jika penormalaan tidak mungkin, kembali kepada bait mentah, selaras dengan PostgreSQL.
- `ServerExchange`: jabat tangan sisi pelayan tiga langkah; `client_first` mengembalikan `server-first-message`, `client_final` mengesahkan pembuktian dan mengembalikan `server-final-message`.
- `ClientExchange`: jabat tangan sisi klien; `first`, `final_message`, `verify_server_final`.
- `md5_password`: menghasilkan respons legacy PostgreSQL `md5(md5(password || user) || salt)`.

### Repikasi Logikal

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), dan `HotStandbyFeedback` (`'h'`) pada aliran `CopyBoth`; penkodan mengecualikan penanda `CopyData` luaran, dan `parse` turut menerima beban data.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, serta transaksi strim v2, fasa dua v3 `BeginPrepare ('b')`, dan `StreamAbort` v4 yang diperluaskan; `Prepare` dan `StreamPrepare` berkongsi susun atur yang sama, kedua-duanya bermula dengan `flag`. Dari v2 ke atas, transaksi strim meletakkan `xid` terus selepas byte penanda `Message`/`Type`/`Relation`, dan `parse_in_stream` disediakan.
- `PgOutputVersion`: `V1` hingga `V4`; `StreamAbort` mengandungi hanya `xid` dan `subxid` dalam v2/v3, v4 menambah `abort_lsn` dan `abort_time`; penkodan dan penguraian memilih susun atur secara ketat mengikut versi.
- `TupleData`, `TupleValue`, `OldTuple`: peminjaman byte frame tanpa salinan untuk empat jenis nilai lajur `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: paparan dan penguraian hexadecimal bagi `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` dan `PG_EPOCH_UNIX_DAY` memberi pelarasan dari epoch 2000-01-01.
