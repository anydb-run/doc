# anydb_pg_proto

Tamamen Rust ile uygulanmış PostgreSQL v3 hat protokolü kodlama/çözme aracı: ön uç ve arka uç mesajlarını, çift yönlü SCRAM-SHA-256 el sıkışmasını, `anydb_base::Datum` ile etkileşimli metin ve ikili formatları ile mantıksal kopyalama için `CopyBoth` ve `pgoutput` v1–v4 kodlama/çözme araçlarını destekler.

Asenkron çalışma zamanı bağımlılığı yoktur ve soket sahipliğini elinde tutmaz. Mesajlar, alınan baytlar doğrudan kiralama yoluyla kullanılır; kodlama işlemi, çağıran tarafın uyguladığı `WireBuf`'a yazılır. Ağ katmanı bu verileri doğrudan havuzlanmış gönderme arabelleğine yazabilir ve dört baytlık uzunluk alanını yerinde doldurabilir. Çerçeveleme ve birleştirme ağ katmanı tarafından yönetilir; bu crate yalnızca her çerçevenin bayt sayısını ve parametre miktarını doğrular.

Genişletilmiş sorgular için `Parse` parametrelerinin OID'leri, `Bind` parametre değerleri ve format kodları yaygın boyutlar dahilinde satır içi olarak saklanır (8 parametre, 2 format kodu). Bu listeler her mesaj için yığın tahsisi gerektirmez. Yalnızca satır içi kapasite aşıldığında yığın tahsisi tetiklenir.

Başlatma aşamasında v3.0 ila v3.2 sürümleri desteklenir: `CancelRequest` ve `BackendKeyData` için anahtar uzunlukları, hat üzerindeki uzunluktan ayrıştırılır; v3.2, 4 ila 256 bayt arası anahtarları taşıyabilir. `PG19_PARAMETER_STATUS`, PG 19 başlatması tamamlandıktan sonra sunucunun bildirmesi gereken standart parametreleri listeler.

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
  // Başlatma parametreleri builder'dan kiralanır; kodlama tamamlanana kadar geçerli kalmalıdır
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ve Sync bitişik iki mesajdır; ayrıştırıcı bunları aynı bayt diliminden sırayla çıkarır
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Genişletilmiş tamsayılar sabit OID ve büyük-endian ikili format kullanır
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

Tam örnek için `examples/wire_round_trip.rs` dosyasına bakın.

Çözme sonuçları girdi baytlarından kiralandığından, bir sonraki ayrıştırma işlemine kadar bir önceki mesaj atılmalıdır.

### Kimlik Doğrulama

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Üretim ortamında doğrulayıcı pg_authid'den gelir
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Sabit nonce, tekrarlanabilirliği garanti eder; sunucu ServerExchange::random'a geçebilir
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

Tam örnek için `examples/scram_handshake.rs` dosyasına bakın.

## API

### Başlangıç ve Ön Uç

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest` içerir; `CancelRequest` içindeki `secret` bir kiralama dilimidir ve uzunluğu 4 ila 256 bayt ile sınırlıdır. Başlatma parametreleri `user`, `database`, `options` ve `application_name` erişimcilerini sunar.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: Protokol sürüm numaralarıdır; `SslRequest { direct }` doğrudan TLS bağlantısını belirtir ve ilk baytı bir TLS ClientHello'dur.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 başlangıç müzakere parametreleri.
- `StartupParamBuilder`: `name\0value` parametre çiftlerini birleştirir; `StartupParam` bu bayt yineleyicisinden kiralama yoluyla yararlanır.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: Paylaşılan `p` işaretçinin düz metin/MD5 şifresi mi yoksa SASL yanıtı olarak ayrıştırılacağını belirler.

### Geri Uç

- `BeMessage`: Tüm `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone` ve `CopyFail` mesajlarını içerir.
- `ErrorResponse`: Tam `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` alanlarını içerir.
- `SqlState`: Beş baytlık SQLSTATE'dir; yaygın durumlar ilişkili sabitler şeklinde sunulur. Bunlar arasında işlem zaman aşımı `25P04`, boşta bekleyen işlem zaman aşımı `25P03`, kilit kullanılamaz `55P03`, boşta bekleyen oturum zaman aşımı `57P05`, işlem hatası `25P02`, kilitlenme `40P01` ve aktif bir işlem sırasında izin verilmeyen işlemler `25001` bulunur.
- `FieldDescription`: Sütun adı, tablo OID'si, öznitelik numarası, tür OID'si, genişlik, tür değiştiricisi ve format içerir; `new_array` tek boyutlu bir dizi sütunu oluşturur ve eleman türünün dizi OID'si yoksa `None` döndürür.

### Kodlama ve Sınırlar

- `WireBuf`: Kodlama hedefi arayüzüdür; `Vec<u8>` varsayılan uygulamadır. Ağ katmanı, mesajları doğrudan arabelleğe yazmak için havuzlanmış gönderme arabelleği bu arayüzü uygulayabilir.
- `MAX_FRAME_LEN`: Her çerçeve için varsayılan üst sınır 64 MiB'dir; bu sınırı aşan uzunluk bildirimleri reddedilir.
- `MAX_UNAUTH_FRAME_LEN`: Kimlik doğrulama tamamlanmadan önceki her çerçeve için üst sınır 16 KiB'dir; bu, kimliği doğrulanmamış bağlantıların arabellek kullanımını şişirmesini önler.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: Parametre sayısı, sonuç sütun sayısı ve dizi eleman sayısı için üst sınırlardır.
- `MAX_SASL_METHOD`: Tek bir kimlik doğrulama
- `MAX_STARTUP_PACKET_LEN`: Başlatma paketi maksimum boyutu; PostgreSQL'deki 10000 bayt ile uyumludur.

### Tip OID'leri ve Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: Skaler ve dizi OID'leri arasında tek tip eşleme; `anydb_pg_err::OidMap` ve `SqlType` doğrudan yeniden kullanıldığından tekrarlayan dizi OID tablolarının bakımı gerekmez; `typlen` sabit uzunluklu türleri kapsar, `cstring` için `-2`, `vector` için değişken uzunluk.
- `DynamicOidMap`: Kopyalama akışındaki `Type ('Y')` üzerinden yayıncıdan dinamik OID'leri öğrenir; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ve `vector` türleri için OID veya tür adına göre çift yönlü aramayı destekler.
- `encode_datum_text`, `encode_datum_binary`: Tamsayılar `itoa` ile, kayan noktalı sayılar ise `zmij` ile doğrudan çıktı tamponuna yazılır.
- `encode_datum_typed`: Sütun türüne göre `inet` ile `cidr`'in metin öneklerini ve ikili `is_cidr` bayrağını ayırt eder; `timestamptz` metnine `+00` zaman dilimi kaymasını ekler.
- `DecodeBuf`: Metin ve ikili kod çözme işlemleri; metin ve bayt dizileri girdiden, `numeric`, kaçış karakterli `bytea`, `vector` ve ikili `varbit` ise dahili tampondan ödünç alınır.
- `bool`, tüm tamsayı genişlikleri, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ve `numeric` türlerini kapsar.
- `pg_lsn`, `Uint8` olarak kod çözülür; `varbit` metni ise `Text` olarak kod çözülür; her ikisinin de `Datum` içinde özel bir varyantı yoktur.
- `timestamp`'in `infinity` değeri ile çok boyutlu diziler, `Datum`'un ifade edebileceği aralığın dışındadır; `Unsupported` hatası döndürülür.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Tek boyutlu dizilerin metin ve ikili formatları; her eleman, bildirim türüne göre tek tek kodlanır.
- `encode_record_binary`, `decode_record_binary`: Anonim bileşik tür `record`'un (OID 2249) ikili alan dizisi; her alanın yükü türüne göre olduğu gibi korunur, `text[]` gibi diziler iç içe geçirilebilir.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` dizisinin (OID 2287) ikili ileri-geri dönüşü; dizi başlığı ve her elemanın uzunluğu, sabit boyutlu yapılar aracılığıyla tutarlı bir şekilde ayrıştırılır.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: Büyük uçlu `I32`/`U32` kullanan `zerocopy` sabit boyutlu yapılardır; dizi ve bileşik kayıt önekleri artık bayt ofsetiyle manuel olarak dilimlenmez.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` ve `unknown` için standart OID sabitleridir; `unknown` parametresi hem metin hem de ikili formatlarda metin olarak bağlanır.

### SCRAM ve MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` formatını ayrıştırır, oluşturur ve çıktı olarak verir.
- İstemci ve sunucu, PBKDF2 çalıştırmadan önce parolaya SASLprep (RFC 4013) normalleştirmesi uygular; normalleştirme başarısız olursa PostgreSQL davranışına uygun olarak orijinal baytlara geri dönülür.
- `ServerExchange`: Üç adımlı sunucu el sıkışması; `client_first` bir `server-first-message` döndürür, `client_final` ise kanıtı doğrulayarak bir `server-final-message` döndürür.
- `ClientExchange`: istemci tarafı el sıkışması; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Eski PostgreSQL'in `md5(md5(password || user) || salt)` yanıtını oluşturur.

### Mantıksal Replikasyon

- `ReplMsg`: `CopyBoth` akışındaki `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ve `HotStandbyFeedback` (`'h'`) mesajları; kodlama sırasında dış katmandaki `CopyData` işareti atılır, `parse` de bu yükü kabul eder.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate` ile v2 akışsal işlemleri, v3 `BeginPrepare ('b')`/iki aşamalı onaylamayı ve v4'e eklenen `StreamAbort`'u destekler; `Prepare` ve `StreamPrepare` aynı düzeni paylaşır ve her ikisi de `flag` ile başlar. v2'den itibaren akışsal işlemler, `xid`'i `Message`/`Type`/`Relation` işaret baytlarının hemen ardından yerleştirir ve `parse_in_stream` desteği sunar.
- `PgOutputVersion`: `V1` ile `V4` arası sürümleri kapsar; `StreamAbort` v2/v3'te yalnızca `xid` ve `subxid` taşırken, v4'te `abort_lsn` ve `abort_time` eklenir; kodlama ve kod çözme işlemleri sürüme göre düzeni kesin olarak seçer.
- `TupleData`, `TupleValue`, `OldTuple`: Dört sütun değeri türü olan `'n'`, `'u'`, `'t'` ve `'b'` için çerçeve baytlarını sıfır kopyalama ile ödünç alır.
- `PgLsn`: `X/YYYYYYYY` formatındaki onaltılık gösterimi ve ayrıştırması; `PG_EPOCH_UNIX_MICRO` ve `PG_EPOCH_UNIX_DAY` ise 2000-01-01 başlangıç noktasına göre ofsetler sağlar.
