# anydb_pg_proto

PostgreSQL v3 tel protokolü için saf Rust kodlayıcı/kod çözücü: ön ve arka uç paketleri, SCRAM-SHA-256 çift yönlü el sıkışma, `anydb_base::Datum` ile uyumlu metin ve ikili biçimler, ayrıca mantıksal kopyalama için gerekli `CopyBoth` ve `pgoutput` v1–v4 kodlama/çözme.

Asenkron çalışma zamanına bağımlı değildir, soket tutmaz. Paketler, alınan baytları doğrudan ödünç alır; kodlama, çağırıcının uyguladığı `WireBuf`'e yazılır. Ağ katmanı, havuzlanmış gönderim bloklarına doğrudan yazabilir ve dört baytlık uzunluğu yerinde geri doldurabilir. Parçalama ve paket yapışması ağ katmanının sorumluluğundadır; bu crate yalnızca tek çerçevenin bayt sayısını ve parametre sayısını doğrular.

Genişletilmiş sorgularda `Parse` parametre OID'leri, `Bind` parametre değerleri ve biçim kodları yaygın ölçeklerde doğrudan satır içi saklanır (8 parametre, 2 biçim kodu); her mesaj bu listeler için ayrı yığın belleği ayırmaz. Satır içi kapasite aşıldığında yığına geri dönülür.

Başlatma aşamasında v3.0'dan v3.2'ye destek: `CancelRequest` ve `BackendKeyData` anahtar uzunlukları tel üzerindeki uzunluğa göre ayrıştırılır; v3.2, 4 ila 256 baytlık anahtar taşıyabilir. `PG19_PARAMETER_STATUS`, PG 19 başlatması tamamlandıktan sonra geri gönderilmesi gereken standart parametreleri belirtir.

## Kullanım

### Paketler ve Çerçeveler

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Başlatma parametreleri builder'ı ödünç alır; kodlama tamamlanmadan önce canlı tutulmalıdır
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Sorgu ve Sync bitişik iki pakettir; ayrıştırıcı bunları aynı bayt bölümünden sırayla çıkarır
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Genişletilmiş tamsayılar sabit OID ve büyük uçlu ikili biçim kullanır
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

Kod çözme sonucu girdi baytlarını ödünç aldığından, bir sonraki ayrıştırmadan önce bir önceki paket atılmalıdır.

### Kimlik Doğrulama

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Gerçek dağıtımda doğrulayıcı, pg_authid'den gelir
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Tekrarlanabilirlik için sabit nonce; sunucu tarafı bunun yerine ServerExchange::random kullanabilir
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

## Arayüz

### Başlatma ve ön uç

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` içindeki `secret` bir slice referansıdır, uzunluk sınırı 4 ila 256 bayttır. Başlatma parametreleri `user`, `database`, `options` ve `application_name` erişimcilerini sağlar.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: Protokol sürüm numaraları; `SslRequest { direct }` bayrağı, ilk baytın doğrudan TLS ClientHello olduğu doğrudan TLS bağlantısını belirtir.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 başlatma müzakere parametreleri.
- `StartupParamBuilder`: `name\0value` parametre çiftlerini birleştirir; `StartupParam` baytları referansla iterasyon yapar.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: Paylaşılan `p` bayrağının düz metin/MD5 şifre olarak mı yoksa SASL yanıtı olarak mı ayrıştırılacağını seçer.

### Arka uç

- `BeMessage`: Tüm `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: Tam `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` alanları.
- `SqlState`: Beş baytlık SQLSTATE; yaygın durumlar ilgili sabitlerle sağlanır; işlem zaman aşımı `25P04`, boşta bekleme işlemi zaman aşımı `25P03`, kilit kullanılamıyor `55P03`, boşta bekleme oturum zaman aşımı `57P05`, başarısız işlem `25P02`, kilitlenme `40P01` ve aktif işlem içinde devre dışı bırakılan işlemler `25001` içerir.
- `FieldDescription`: Sütun adı, tablo OID'si, öznitelik numarası, tür OID'si, genişlik, tür belirleyicisi ve biçim; `new_array` tek boyutlu bir dizi sütunu oluşturur ve eleman türünün dizi OID'si yoksa `None` döndürür.

### Kodlama ve sınırlamalar

- `WireBuf`: Kodlama hedefi arayüzü; `Vec<u8>` varsayılan uygulamadır; ağ katmanı, havuzlanmış gönderim blokları için bunu uygulayarak mesajları doğrudan gönderim bloklarına yazabilir.
- `MAX_FRAME_LEN`: Varsayılan tek çerçeve üst sınırı 64 MiB; bildirilen uzunluk bu sınırı aşarsa reddedilir.
- `MAX_UNAUTH_FRAME_LEN`: Kimlik doğrulama tamamlanmadan önceki tek çerçeve üst sınırı 16 KiB; kimliği doğrulanmamış bağlantıların arabelleği aşırı genişletmesini önler.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: Parametre, sonuç sütunu ve dizi elemanı sayı üst sınırları.
- `MAX_SASL_METHOD`: Tek bir kimlik doğrulama isteğinde duyurulan SASL mekanizması sayısı üst sınırı.
- `MAX_STARTUP_PACKET_LEN`: Başlangıç paketi üst sınırı, PostgreSQL'in 10000 baytıyla tutarlıdır.

### Tür OID ve Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: Skaler OID ile dizi OID'nin birleşik eşlemesi; doğrudan `anydb_pg_err::OidMap` ve `SqlType` yeniden kullanılır, tekrarlayan bir dizi OID tablosu tutulmaz. `typlen` sabit genişlikli türleri kapsar, `cstring` `-2`, `vector` değişken uzunluktur.
- `DynamicOidMap`: Kopyalama akışındaki `Type ('Y')` üzerinden yayıncı tarafının dinamik OID'lerini öğrenir; OID veya tür adı üzerinden `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ve `vector` için çift yönlü sorgulama yapar.
- `encode_datum_text`, `encode_datum_binary`: Tamsayılar `itoa`, kayan noktalılar `zmij` ile doğrudan çıktı tamponuna yazılır.
- `encode_datum_typed`: Sütun türüne göre `inet` ile `cidr`'in metin öneki ve ikili `is_cidr` bayrağı ayrılır; `timestamptz` metnine `+00` ofseti eklenir.
- `DecodeBuf`: Metin ve ikili çözümleme; metin ve bayt dizgileri girdiyi ödünç alır, `numeric`, kaçışı yapılmış `bytea`, `vector` ve ikili `varbit` iç tamponu ödünç alır.
- `bool`, tüm tamsayı genişlikleri, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ve `numeric` kapsanır.
- `pg_lsn` `Uint8` olarak, `varbit` metni `Text` olarak çözümlenir; ikisinin de `Datum` içinde bağımsız bir varyantı yoktur.
- `timestamp`'ın `infinity` değeri ve çok boyutlu diziler `Datum` ifade aralığının dışındadır; `Unsupported` hatası döner.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Bir boyutlu dizilerin metin ve ikili biç
- `encode_record_binary`, `decode_record_binary`: Anonim kompozit `record` (OID 2249) için ikili alan dizileri; alan yükleri kendi türlerine göre olduğu gibi korunur, `text[]` gibi diziler iç içe geçirilebilir.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` dizisi (OID 2287) için ikili gidiş-dönüş; dizi başlığı ve her elemanın uzunluğu, sabit uzunluklu yapılar tarafından ayrıştırılır.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` sabit uzunluklu yapılar; büyük uçlu `I32`/`U32` kullanılır, dizilerin ve kompozit kayıtların önekleri artık elle bayt ofsetine göre dilimlenmez.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` ve `unknown` için standart OID sabitleri; `unknown` parametresi hem metin hem de ikili biçimde metin olarak bağlanır.

### SCRAM ve MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterasyon_sayısı>:<tuz>$<StoredKey>:<ServerKey>` biçiminin ayrıştırılması, oluşturulması ve dışa aktarılması.
- İstemci ve sunucu, PBKDF2 öncesinde parolaya SASLprep (RFC 4013) uygular; normalleştirilemediğinde orijinal baytlara geri dönülür, PostgreSQL ile tutarlıdır.
- `ServerExchange`: Sunucu tarafında üç adımlı el sıkışma; `client_first` bir `server-first-message` döndürür, `client_final` kanıtı doğrulayıp `server-final-message` döndürür.
- `ClientExchange`: İstemci el sıkışması; `first`, `final_message`, `verify_server_final`.
- `md5_password`: PostgreSQL'in eski biçimdeki `md5(md5(password || user) || salt)` yanıtını oluşturur.

### Mantıksal kopyalama

- `ReplMsg`: `CopyBoth` akışındaki `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ve `HotStandbyFeedback` (`'h'`); kodlama sırasında dış katman `CopyData` işareti bulunmaz, `parse` de aynı şekilde yükünü alır.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate` ile v2 akış işlemleri, v3 `BeginPrepare ('b')`/iki aşamalı işlem ve v4 genişletmesi `StreamAbort`; `Prepare` ve `StreamPrepare` düzenleri aynıdır, her ikisi de `flag` ile başlar. v2'den itibaren akış işlemleri `Message`/`Type`/`Relation` etiket baytlarını hemen ardından `xid` ile takip eder ve `parse_in_stream` sağlanır.
- `PgOutputVersion`: `V1` ila `V4`; `StreamAbort` v2/v3'te yalnızca `xid` ve `subxid` içerir, v4'te `abort_lsn` ve `abort_time` eklenir; kodlama-kod çözme, düzeni sürüme göre kesin olarak seçer.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` olmak üzere dört sütun değeri, çerçeve baytlarını sıfır kopyalamayla ödünç alır.
- `PgLsn`: `X/YYYYYYYY` onaltılık gösterimi ve ayrıştırma; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` 2000-01-01 başlangıç zamanı sapmasını belirtir.
