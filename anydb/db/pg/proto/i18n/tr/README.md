# anydb_pg_proto

PostgreSQL v3 kablo protokolü için saf Rust kodlayıcısı: ön uç ve arka uç mesajları, çift yönlü SCRAM-SHA-256 el sıkışması, `anydb_base::Datum` ile etkileşimli metin ve ikili biçimler ile mantıksal replikasyon için `CopyBoth` ve `pgoutput` v1–v4 kodlayıcıları.

Asenkron zamanlama birimi bağımlılığı yok, soket sahipliği yok. Mesajlar, alınan baytları doğrudan ödünç alır; kodlama, çağıran tarafın uyguladığı `WireBuf`'e yazar; ağ katmanı bunu doğrudan havuzlanmış gönderme tamponlarına yazabilir ve dört baytlık uzunluğu yerinde geri doldurabilir. Çerçeveleme ve birleştirme ağ katmanı tarafından yönetilir; bu araç yalnızca çerçeve başına bayt ve parametre sayılarını doğrular.

Genişletilmiş sorgularda, `Parse` parametre OID'leri, `Bind` parametre değerleri ve biçim kodları, yaygın boyutlara kadar (8 parametre, 2 biçim kodu) satır içi saklanır; bu listeler için mesaj başına yığın ayrımı yapılmaz. Yığın ayrımı yalnızca satır içi kapasite aşıldığında devreye girer.

Başlangıç aşaması v3.0'dan v3.2'ye kadar desteklenir: `CancelRequest` ve `BackendKeyData` anahtar uzunluğu, kablo üzerindeki uzunluktan ayrıştırılır ve v3.2, 4 ila 256 baytlık anahtarlar taşıyabilir. `PG19_PARAMETER_STATUS`, PG 19 başlangıcı tamamlandıktan sonra bir sunucunun bildirmesi gereken standart parametreleri listeler.

## Kullanım

### Mesajlar ve Çerçeveler

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Başlangıç parametreleri oluşturucudan ödünç alır; kodlama tamamlanana kadar canlı kalmalıdır
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ve Sync, bitişik iki mesajdır; ayrıştırıcı bunları aynı bayt diliminden sırayla çıkarır
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Genişletilmiş tam sayılar sabit bir OID ve büyük uca ikili biçim kullanır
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

`examples/wire_round_trip.rs` içinde tam bir örnek bulunabilir.

Çözülen sonuçlar girdi baytlarından ödünç alır; bu nedenle bir sonraki ayrıştırma yapılmadan önce önceki mesaj serbest bırakılmalıdır.

### Kimlik Doğrulama

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Üretim ortamında doğrulayıcı pg_authid'den gelir
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Sabit bir nonce işlemleri tekrarlanabilir kılar; sunucular ServerExchange::random'a geçebilir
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

`examples/scram_handshake.rs` içinde tam bir örnek bulunabilir.

## API

### Başlangıç ve Ön Uç

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` içindeki `secret`, 4 ile 256 bayt aralığında bir uzunluk sınırına sahip ödünç alınan bir dilimdir. Başlangıç parametreleri `user`, `database`, `options` ve `application_name` erişicilerini sunar.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokol sürüm numaraları; `SslRequest { direct }`, ilk bayt TLS ClientHello olan doğrudan TLS bağlantısını işaretler.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 başlangıç müzakere parametreleri.
- `StartupParamBuilder`: `name\0value` parametre çiftlerini birleştirir; `StartupParam` bayt yineleyicisini ödünç alır.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: ortak `p` işaretçisinin düz/MD5 parola olarak mı yoksa SASL yanıtı olarak mı ayrıştırılacağını belirler.

### Geri Uç

- `BeMessage`: tüm `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` mesajları.
- `ErrorResponse`: tam `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` alanları.
- `SqlState`: beş baytlık SQLSTATE; yaygın koşullar ilişkili sabitler olarak kullanılabilir; işlem zaman aşımı `25P04`, işlem içinde beklemede zaman aşımı `25P03`, kilit kullanılamıyor `55P03`, boşta oturum zaman aşımı `57P05`, başarısız işlem `25P02`, ölü kilitleme `40P01` ve etkin işlemde işleme izin verilmemesi `25001` içerir.
- `FieldDescription`: sütun adı, tablo OID'si, öznitelik numarası, tip OID'si, genişlik, tip değiştiricisi ve biçim; `new_array` tek boyutlu bir dizi sütunu üretir, öznitelik tipinin dizi OID'si yoksa `None` döndürür.

### Kodlama ve Sınırlar

- `WireBuf`: kodlama hedefi arayüzü; `Vec<u8>` varsayılan uygulamadır; ağ katmanı, havuzlanmış gönderi tamponları için bu arayüzü uygulayarak iletileri doğrudan tampona yazabilir.
- `MAX_FRAME_LEN`: çerçe başına varsayılan sınırlama 64 MiB'dir; bu sınırı aşan bildirilen uzunluk reddedilir.
- `MAX_UNAUTH_FRAME_LEN`: kimlik doğrulama tamamlanana kadar çerçe başına 16 KiB sınırlaması; kimliği doğrulanmamış bağlantıların tampon kullanımını artırmasını engeller.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parametre sayısı, sonuç sütun sayısı ve dizi öğe sayısına ilişkin üst sınırlar.
- `MAX_SASL_METHOD`: tek bir kimlik doğrulama isteğinde duyurulan SASL mekanizmalarının sayısına ilişkin üst sınır.
- `MAX_STARTUP_PACKET_LEN`: Maksimum başlangıç paketi boyutu, PostgreSQL'in 10000 baytıyla eşleşir.

### Tip OID'leri ve Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: skaler ve dizi OID'leri arasında birleşik eşitleme; `anydb_pg_err::OidMap` ve `SqlType` doğrudan yeniden kullanılarak ayrı bir dizi OID tablosu sürdürülmez; `typlen` sabit genişlikli tipleri kapsar, `cstring` `-2`'dir, `vector` değişken uzunluktadır.
- `DynamicOidMap`: kopyalama akışındaki `Type ('Y')` öğesine dayanarak yayınlayıcıdan dinamik OID'leri öğrenir; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ve `vector` için OID veya tip adı ile çift yönlü arama destekler.
- `encode_datum_text`, `encode_datum_binary`: tamsayılar `itoa` ile, kayan noktalı sayılar `zmij` ile doğrudan çıktı tamponuna yazılır.
- `encode_datum_typed`: sütun tipine göre `inet` ile `cidr` arasında metin öneki ve ikili `is_cidr` bayrağı ayrımı yapar; `timestamptz` metnine `+00` offset ekler.
- `DecodeBuf`: metin ve ikili çözümleme; metin ve bayt dizgileri girdiden ödünç alırken `numeric`, kaçışlı `bytea`, `vector` ve ikili `varbit` iç bir tampondan ödünç alır.
- `bool`, tüm tamsayı genişlikleri, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ve `numeric` kapsar.
- `pg_lsn` `Uint8` olarak, `varbit` metni ise `Text` olarak çözümlenir; ikisinin de `Datum` içinde özelleştirilmiş bir varyantı yoktur.
- `timestamp` için `infinity` ve çok boyutlu diziler `Datum`'un ifade edilebilir aralığının dışındadır; bir `Unsupported` hatası döndürülür.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: bir boyutlu diziler için metin ve ikili formatlar; her öge beyan edilen tipine göre kodlanır.
- `encode_record_binary`, `decode_record_binary`: anonim bileşik `record` (OID 2249) için ikili alan dizisi; alan yükleri ilgili tiplerine göre olduğu gibi korunur ve `text[]` gibi diziler iç içe geçebilir.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` dizileri (OID 2287) için ikili çift yönlü dönüş; dizi başlığı ve her öge uzunluğu sabit boyutlu bir yapı üzerinden bir biçimde ayrıştırılır.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: büyük uçlu `I32`/`U32` kullanan `zerocopy` sabit boyutlu yapılar; dizi ve bileşik-record önekleri artık bayt ofsetiyle manuel olarak dilimlenmez.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` ve `unknown` için standart OID sabitleri; `unknown` parametreleri hem metin hem ikili formatlarda metin olarak bağlanır.

### SCRAM ve MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` biçiminin ayrıştırılması, üretimi ve yayımlanması.
- Hem istemci hem sunucu, PBKDF2 öncesi şifreye SASLprep (RFC 4013) uygular; normalizasyon mümkün değilse ham baytlara geri düşülür, bu PostgreSQL ile tutarlıdır.
- `ServerExchange`: üç aşamalı sunucu tarafı el sıkışması; `client_first` `server-first-message` döndürür, `client_final` kanıtı doğrular ve `server-final-message` döndürür.
- `ClientExchange`: istemci tarafı el sıkışması; `first`, `final_message`, `verify_server_final`.
- `md5_password`: geleneksel PostgreSQL `md5(md5(password || user) || salt)` yanıtını üretir.

### Mantıksal Replikasyon

- `ReplMsg`: bir `CopyBoth` akışında `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ve `HotStandbyFeedback` (`'h'`); kodlama, dış `CopyData` işaretleyicisini atlar ve `parse` da yükü kabul eder.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ayrıca v2 akış işlemleri, v3 `BeginPrepare ('b')`/iki aşamalı ve v4-genişletilmiş `StreamAbort`; `Prepare` ve `StreamPrepare` aynı yerleşimi paylaşır, her ikisi de `flag` ile başlar. v2'den itibaren akış işlemleri `xid`'yi `Message`/`Type`/`Relation` işaret baytının hemen ardından yerleştirir ve `parse_in_stream` sağlanır.
- `PgOutputVersion`: `V1`'den `V4`'e kadar; `StreamAbort` v2/v3'te yalnızca `xid` ve `subxid` taşır, v4 `abort_lsn` ve `abort_time` ekler; kodlama ve çözümlenme, yerleşimi sürüm bazında katı şekilde seçer.
- `TupleData`, `TupleValue`, `OldTuple`: dört sütun değer türü `'n'`, `'u'`, `'t'`, `'b'` için çerçeve baytlarının kopyasız ödünç alınması.
- `PgLsn`: `X/YYYYYYYY` biçiminin onaltılık görüntülemesi ve ayrıştırılması; `PG_EPOCH_UNIX_MICRO` ve `PG_EPOCH_UNIX_DAY`, 2000-01-01 referans noktasından (epoch) ofsetler sağlar.
