# anydb_pg_proto

Kodek protokol wire PostgreSQL v3 yang diimplementasikan sepenuhnya dalam Rust: mendukung pesan frontend dan backend, negosiasi SCRAM-SHA-256 dua arah, format teks dan biner yang berinteraksi dengan `anydb_base::Datum`, serta kodek `CopyBoth` dan `pgoutput` v1–v4 untuk replikasi logis.

Tidak memiliki dependensi runtime asinkron dan tidak memegang kepemilikan socket. Pesan meminjam langsung byte yang diterima; saat pengodean, data ditulis ke `WireBuf` yang diimplementasikan oleh pemanggil, sehingga lapisan jaringan dapat langsung menuliskannya ke buffer pengiriman terpool dan mengisi ulang bidang panjang empat byte di tempat. Framing dan penggabungan ditangani oleh lapisan jaringan; crate ini hanya memvalidasi jumlah byte dan jumlah parameter pada setiap frame.

Untuk kueri ekstensi, OID parameter pada `Parse`, nilai parameter pada `Bind`, dan kode format disimpan secara inline dalam ukuran yang umum (8 parameter, 2 kode format); daftar ini tidak dialokasikan di heap untuk setiap pesan. Alokasi heap hanya dipicu bila kapasitas inline terlampaui.

Pada tahap startup, didukung versi v3.0 hingga v3.2: panjang kunci untuk `CancelRequest` dan `BackendKeyData` diambil dari panjang yang diterima di kawat; v3.2 dapat menampung kunci berukuran 4 hingga 256 byte. `PG19_PARAMETER_STATUS` mencantumkan parameter standar yang harus dilaporkan server setelah startup PG 19 selesai.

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
  // Parameter startup meminjam data dari builder; data tersebut harus tetap hidup hingga pengodean selesai
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query dan Sync adalah dua pesan berurutan; parser mengekstraknya secara berurutan dari irisan byte yang sama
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

Lihat `examples/wire_round_trip.rs` untuk contoh lengkap.

Hasil dekoding meminjam byte masukan, sehingga pesan sebelumnya harus dibuang sebelum parsing berikutnya.

### Autentikasi

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Di lingkungan produksi, validator berasal dari pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // nonce yang tetap menjamin hasil yang dapat direproduksi; server dapat beralih ke ServerExchange::random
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

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` dalam `CancelRequest` berupa slice yang dipinjam, dengan panjang terbatas antara 4 hingga 256 byte. Parameter startup menyediakan akses ke `user`, `database`, `options`, dan `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: nomor versi protokol; `SslRequest { direct }` menandai koneksi TLS langsung, dengan byte pertamanya adalah TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parameter negosiasi startup PG 19.
- `StartupParamBuilder`: menggabungkan pasangan parameter `name\0value`; `StartupParam` meminjam iterator byte-nya.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: menentukan apakah token `p` yang dibagikan diurai sebagai kata sandi plaintext/MD5 atau respons SASL.

### Back-End

- `BeMessage`: mencakup semua `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: mencakup semua bidang `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE lima byte; kondisi umum disediakan dalam bentuk konstanta terkait; mencakup timeout transaksi `25P04`, timeout transaksi idle `25P03`, kunci tidak tersedia `55P03`, timeout sesi idle `57P05`, kegagalan transaksi `25P02`, deadlock `40P01`, serta operasi yang dilarang dalam transaksi aktif `25001`.
- `FieldDescription`: nama kolom, OID tabel, nomor atribut, OID tipe, lebar, modifier tipe, dan format; `new_array` menghasilkan kolom array satu dimensi, dan mengembalikan `None` bila tipe elemennya tidak memiliki OID array.

### Enkoding dan Batasan

- `WireBuf`: antarmuka tujuan pengodean; `Vec<u8>` adalah implementasi default; lapisan jaringan dapat mengimplementasikan antarmuka ini untuk buffer pengiriman terpool, sehingga pesan ditulis langsung ke buffer.
- `MAX_FRAME_LEN`: batas default per frame adalah 64 MiB; panjang yang dinyatakan melebihi batas ini akan ditolak.
- `MAX_UNAUTH_FRAME_LEN`: batas per frame sebelum autentikasi selesai adalah 16 KiB, untuk mencegah koneksi yang belum terautentikasi memperbesar penggunaan buffer.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: batas atas untuk jumlah parameter, jumlah kolom hasil, dan jumlah elemen array.
- `MAX_SASL_METHOD`: batas atas jumlah mekanisme SASL yang diumumkan dalam satu permintaan autentikasi.
- `MAX_STARTUP_PACKET_LEN`: ukuran maksimum paket startup, sesuai dengan 10000 byte di PostgreSQL.

### OID Tipe dan Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: pemetaan terpadu antara OID skalar dan array, yang langsung menggunakan `anydb_pg_err::OidMap` dan `SqlType` sehingga tidak perlu memelihara tabel OID array yang berulang; `typlen` menimpa tipe berukuran tetap, `cstring` bernilai `-2`, dan `vector` berukuran variabel.
- `DynamicOidMap`: Mempelajari OID dinamis dari penerbit berdasarkan `Type ('Y')` dalam aliran replikasi; mendukung pencarian dua arah berdasarkan OID atau nama tipe untuk `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, dan `vector`.
- `encode_datum_text`, `encode_datum_binary`: Bilangan bulat ditulis langsung ke buffer output melalui `itoa`, sedangkan bilangan floating-point melalui `zmij`.
- `encode_datum_typed`: Membedakan awalan teks `inet` dan `cidr` serta flag biner `is_cidr` berdasarkan tipe kolom; menambahkan offset `+00` pada teks `timestamptz`.
- `DecodeBuf`: Dekode teks dan biner; teks dan string byte dipinjam dari input, sedangkan `numeric`, `bytea` yang di-escape, `vector`, dan `varbit` biner dipinjam dari buffer internal.
- Meliputi `bool`, semua lebar bilangan bulat, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, serta `numeric`.
- `pg_lsn` didekode menjadi `Uint8`, sedangkan teks `varbit` didekode menjadi `Text`; keduanya tidak memiliki varian khusus dalam `Datum`.
- `infinity` pada `timestamp` serta array multidimensi berada di luar jangkauan yang dapat direpresentasikan oleh `Datum`; akan mengembalikan kesalahan `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Format teks dan biner untuk array satu dimensi, dikodekan satu per satu sesuai tipe deklarasi setiap elemen.
- `encode_record_binary`, `decode_record_binary`: Urutan field biner untuk tipe komposit anonim `record` (OID 2249); muatan setiap field dipertahankan apa adanya sesuai tipenya, dan array seperti `text[]` dapat bersarang.
- `encode_record_array_binary`, `decode_record_array_binary`: Proses bolak-balik biner untuk array `_record` (OID 2287); header array dan panjang setiap elemen diurai secara seragam melalui struktur berukuran tetap.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: Struktur `zerocopy` berukuran tetap yang menggunakan `I32`/`U32` big-endian; awalan array dan rekaman komposit tidak lagi diiris secara manual melalui offset byte.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Konstanta OID standar untuk `record`, `_record`, dan `unknown`; parameter `unknown` diikat sebagai teks baik dalam format teks maupun biner.

### SCRAM dan MD5

- `ServerSecret`: Mengurai, menghasilkan, dan mengeluarkan `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Klien dan server sama-sama menerapkan normalisasi SASLprep (RFC 4013) pada kata sandi sebelum menjalankan PBKDF2; jika normalisasi tidak dapat dilakukan, akan beralih ke byte mentah, sesuai perilaku PostgreSQL.
- `ServerExchange`: Proses jabat tangan tiga langkah di sisi server; `client_first` mengembalikan `server-first-message`, sedangkan `client_final` memverifikasi bukti dan mengembalikan `server-final-message`.
- `ClientExchange`: handshake di sisi klien; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Menghasilkan respons `md5(md5(password || user) || salt)` milik PostgreSQL versi lama.

### Replikasi Logis

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), dan `HotStandbyFeedback` (`'h'`) pada aliran `CopyBoth`; saat pengodean, penanda `CopyData` lapisan luar dihilangkan, dan `parse` juga menerima muatan tersebut.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, serta transaksi streaming v2, `BeginPrepare ('b')`/penyerahan dua tahap v3, dan `StreamAbort` yang diperluas pada v4; `Prepare` dan `StreamPrepare` berbagi tata letak yang sama dan sama-sama dimulai dengan `flag`. Sejak v2, transaksi streaming menempatkan `xid` tepat setelah byte penanda `Message`/`Type`/`Relation`, serta menyediakan `parse_in_stream`.
- `PgOutputVersion`: `V1` hingga `V4`; `StreamAbort` pada v2/v3 hanya membawa `xid` dan `subxid`, sedangkan v4 menambahkan `abort_lsn` dan `abort_time`; pengodean dan pendekodean memilih tata letak secara ketat berdasarkan versi.
- `TupleData`, `TupleValue`, `OldTuple`: Meminjam byte frame untuk empat tipe nilai kolom `'n'`, `'u'`, `'t'`, dan `'b'` tanpa penyalinan.
- `PgLsn`: Tampilan dan penguraian heksadesimal `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` dan `PG_EPOCH_UNIX_DAY` menyediakan offset relatif terhadap era 2000-01-01.
