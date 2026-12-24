# anydb_pg_proto

Pengekod dan penyahkod protokol baris PostgreSQL v3 yang dilaksanakan sepenuhnya dalam Rust: menyokong mesej bahagian hadapan dan belakang, rundingan dwiarah SCRAM-SHA-256, format teks dan binari yang boleh beroperasi bersama `anydb_base::Datum`, serta pengekod dan penyahkod `CopyBoth` dan `pgoutput` v1–v4 untuk replikasi logik.

Tidak bergantung pada masa jalan tanpa segerak, dan tidak memegang pemilikan soket. Mesej meminjam terus bait yang diterima; pengekodan menulis ke `WireBuf` yang dilaksanakan oleh pemanggil, yang boleh ditulis terus oleh lapisan rangkaian ke penimbal penghantaran yang dikongsi dan mengisi semula medan panjang empat bait di tempat. Pembingkaian dan penggabungan dikendalikan oleh lapisan rangkaian; crate ini hanya mengesahkan bilangan bait dan bilangan parameter bagi setiap bingkai.

Untuk pertanyaan lanjutan, OID parameter bagi `Parse`, nilai parameter dan kod format bagi `Bind` disimpan secara dalam talian mengikut saiz lazim (8 parameter, 2 kod format); senarai ini tidak diperuntukkan pada timbunan bagi setiap mesej. Peruntukan timbunan hanya dicetuskan apabila kapasiti dalam talian dilebihi.

Pada peringkat permulaan, sokongan disediakan untuk v3.0 hingga v3.2: panjang kunci bagi `CancelRequest` dan `BackendKeyData` dianalisis daripada panjang semasa dalam talian; v3.2 boleh menampung kunci berukuran 4 hingga 256 bait. `PG19_PARAMETER_STATUS` menyenaraikan parameter standard yang perlu dilaporkan oleh pelayan selepas permulaan PG 19 selesai.

## Usage

### Messages and Frames

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Parameter permulaan meminjam daripada pembina; ia mesti kekal hidup sebelum pengekodan selesai
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query dan Sync ialah dua mesej bersebelahan; penghurai mengekstraknya secara berurutan daripada hirisan bait yang sama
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

Rujuk `examples/wire_round_trip.rs` untuk contoh lengkap.

Hasil penyahkodan meminjam daripada bait input, jadi mesej sebelumnya mesti dibuang sebelum penyahkodan seterusnya.

### Pengesahan

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Dalam persekitaran pengeluaran, pengesah diperoleh daripada pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // nonce tetap memastikan kebolehulangan; pelayan boleh beralih kepada ServerExchange::random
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

Rujuk `examples/scram_handshake.rs` untuk contoh lengkap.

## API

### Pelancaran dan Hadapan

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` dalam `CancelRequest` ialah hirisan pinjaman dengan had panjang 4 hingga 256 bait. Parameter permulaan mendedahkan pengakses `user`, `database`, `options` dan `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: nombor versi protokol; `SslRequest { direct }` menandakan sambungan TLS langsung, dengan bait pertamanya ialah TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parameter rundingan pelancaran PG 19.
- `StartupParamBuilder`: menggabungkan pasangan parameter `name\0value`; `StartupParam` meminjam daripada iteratonya.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: menentukan sama ada tanda `p` yang dikongsi dianalisis sebagai kata laluan teks biasa/MD5 atau respons SASL.

### Belakang

- `BeMessage`: merangkumi semua `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: medan `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` yang lengkap.
- `SqlState`: SQLSTATE lima bait; keadaan lazim disediakan sebagai pemalar berkaitan; termasuk tamat masa transaksi `25P04`, tamat masa transaksi lengang `25P03`, kunci tidak tersedia `55P03`, tamat masa sesi lengang `57P05`, kegagalan transaksi `25P02`, kebuntuan `40P01`, serta operasi yang dilarang dalam transaksi aktif `25001`.
- `FieldDescription`: nama lajur, OID jadual, nombor atribut, OID jenis, lebar, pengubah suai jenis dan format; `new_array` menjana lajur tatasusunan satu dimensi, dan mengembalikan `None` apabila jenis elemen tidak mempunyai OID tatasusunan.

### Penyulitan dan Had

- `WireBuf`: antara muka sasaran pengekodan; `Vec<u8>` ialah pelaksanaan lalai; lapisan rangkaian boleh melaksanakan antara muka ini untuk penimbal penghantaran yang dikongsi, lalu menulis mesej terus ke dalam penimbal.
- `MAX_FRAME_LEN`: had lalai bagi setiap bingkai ialah 64 MiB; panjang yang diisytiharkan melebihi had ini akan ditolak.
- `MAX_UNAUTH_FRAME_LEN`: had bagi setiap bingkai sebelum pengesahan selesai ialah 16 KiB, untuk mengelakkan sambungan yang belum disahkan daripada mengembangkan penggunaan penimbal.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: had atas bagi bilangan parameter, bilangan lajur hasil dan bilangan elemen tatasusunan.
- `MAX_SASL_METHOD`: had atas bagi bilangan mekanisme SASL yang diumumkan dalam satu permintaan pengesahan.
- `MAX_STARTUP_PACKET_LEN`: saiz maksimum pek permulaan, selaras dengan 10000 bait PostgreSQL.

### OID Jenis dan Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: pemetaan seragam antara OID skalar dan tatasusunan, menggunakan semula `anydb_pg_err::OidMap` dan `SqlType` secara langsung tanpa perlu menyelenggara jadual OID tatasusunan yang berulang; `typlen` mengatasi jenis panjang tetap, `cstring` ialah `-2`, dan `vector` ialah panjang berubah-ubah.
- `DynamicOidMap`: mengaji OID dinamik daripada penerbit berdasarkan `Type ('Y')` dalam aliran replikasi; menyokong carian dua hala bagi `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` dan `vector` mengikut OID atau nama jenis.
- `encode_datum_text`, `encode_datum_binary`: integer ditulis terus ke penimbal keluaran melalui `itoa`, dan nombor titik terapai melalui `zmij`.
- `encode_datum_typed`: membezakan awalan teks `inet` dan `cidr` serta bendera `is_cidr` binari mengikut jenis lajur; menambah susut `+00` untuk teks `timestamptz`.
- `DecodeBuf`: pembongkaran teks dan binari; teks dan rentetan byte dipinjam daripada input, manakala `numeric`, `bytea` dalam bentuk elakan, `vector` dan `varbit` binari dipinjam daripada penimbal dalaman.
- Mencakupi `bool`, semua lebar integer, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` serta `numeric`.
- `pg_lsn` dibongkar sebagai `Uint8`, `varbit` teks dibongkar sebagai `Text`; kedua-duanya tidak mempunyai varian khusus dalam `Datum`.
- `infinity` bagi `timestamp` serta array berbilang dimensi mengatasi julat yang boleh diungkapkan oleh `Datum`; ralat `Unsupported` akan dikembalikan.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: format teks dan binari untuk array satu dimensi, dikodkan satu demi satu mengikut jenis yang diisytihar bagi setiap elemen.
- `encode_record_binary`, `decode_record_binary`: jujukan medan binari bagi jenis gubahan anonim `record` (OID 2249); muatan setiap medan disimpan mengikut jenisnya apa adanya, dan array seperti `text[]` boleh disarangkan.
- `encode_record_array_binary`, `decode_record_array_binary`: pusingan dua hala binari untuk array `_record` (OID 2287); kepala array dan panjang setiap elemen dihuraikan secara seragam melalui struktur saiz tetap.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: struktur saiz tetap `zerocopy` yang menggunakan endian besar `I32`/`U32`; awalan array dan rekod gubahan tidak lagi diiris secara manual melalui anjakan byte.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: pemalar OID piawai bagi `record`, `_record` dan `unknown`; argumen `unknown` diikat sebagai teks dalam format teks dan binari.

### SCRAM dan MD5

- `ServerSecret`: menghuraikan, menjana dan mengeluarkan `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Klien dan pelayan sama-sama menggunakan normalisasi SASLprep (RFC 4013) terhadap kata laluan sebelum melaksanakan PBKDF2; jika tidak dapat dinormalisasi, ia kembali kepada byte asal, selaras dengan tingkah laku PostgreSQL.
- `ServerExchange`: jabat tangan pelayan tiga langkah; `client_first` mengembalikan `server-first-message`, `client_final` memvalidasi bukti dan mengembalikan `server-final-message`.
- `ClientExchange`: jabat tangan sisi klien; `first`, `final_message`, `verify_server_final`.
- `md5_password`: menjana respons `md5(md5(password || user) || salt)` versi lama PostgreSQL.

### Repikasi Logikal

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) dan `HotStandbyFeedback` (`'h'`) pada aliran `CopyBoth`; penanda `CopyData` luaran disingkirkan semasa pengkodan, dan `parse` turut menerima muatan tersebut.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, serta transaksi aliran v2, `BeginPrepare ('b')`/commit dua fasa v3 dan `StreamAbort` yang diperluaskan pada v4; `Prepare` dan `StreamPrepare` berkongsi susunan yang sama, kedua-duanya bermula dengan `flag`. Bermula v2, transaksi aliran meletakkan `xid` terus selepas bit penanda `Message`/`Type`/`Relation`, dan menyediakan `parse_in_stream`.
- `PgOutputVersion`: `V1` hingga `V4`; `StreamAbort` pada v2/v3 hanya membawa `xid` dan `subxid`, v4 menambah `abort_lsn` dan `abort_time`; pengkodan dan pembongkaran memilih susunan mengikut versi secara ketat.
- `TupleData`, `TupleValue`, `OldTuple`: melakukan pinjaman sifar salinan terhadap byte bingkai bagi empat jenis nilai lajur `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: paparan dan penghuraian heksa bagi `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` dan `PG_EPOCH_UNIX_DAY` menyediakan susut relatif kepada epoch 2000-01-01.
