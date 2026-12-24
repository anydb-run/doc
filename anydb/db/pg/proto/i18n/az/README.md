# anydb_pg_proto

Tamamilə Rust dilində həyata keçirilmiş PostgreSQL v3 xətt protokolu kodlayıcısı və dekodlayıcısı: ön və arxa tərəf mesajlarını, ikitərəfli SCRAM-SHA-256 əl sıxışmasını, `anydb_base::Datum` ilə qarşılıqlı işləyən mətn və ikili formatları, həmçinin məntiqi kopyalama üçün `CopyBoth` və `pgoutput` v1–v4 kodlayıcılarını dəstəkləyir.

Asinkron işləmə zamanı asılılıqları yoxdur və socket-in mülkiyyətini saxlamır. Mesajlar qəbul edilmiş baytlardan birbaşa borclanır; kodlama zamanı çıxış çağırışçının həyata keçirdiyi `WireBuf` interfeysinə yazılır, şəbəkə təbəqəsi isə bunu birbaşa buferlənmiş göndərmə buferinə yazaraq dörd baytlıq uzunluq sahəsini yerində doldura bilər. Çərçivələmə və birləşdirməni şəbəkə təbəqəsi idarə edir; bu crate yalnız hər çərçivənin bayt sayını və parametrlərin sayını yoxlayır.

Genişləndirilmiş sorğular üçün `Parse` parametrlərinin OID-ləri, `Bind` parametrlərinin qiymətləri və format kodları adi ölçülər daxilində daxili şəkildə saxlanılır (8 parametr, 2 format kodu); bu siyahılar hər mesaj üçün yığımda ayrılmır. Yalnız daxili tutum aşdıqda yığımda ayırma baş verir.

Başlanğıc mərhələsində v3.0-dan v3.2-yə qədər versiyalar dəstəklənir: `CancelRequest` və `BackendKeyData` üçün açar uzunluğu onlayn uzunluqdan təhlil edilir; v3.2 4 ilə 256 bayt arasında açar daşıya bilər. `PG19_PARAMETER_STATUS` PG 19 başlanğıcı tamamlandıqdan sonra serverin bildirməli olduğu standart parametrləri sadalayır.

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
  // Başlanğıc parametrləri builder-dən borclanır; kodlama tamamlanana qədər onların mövcud qalması lazımdır
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query və Sync ardıcıl iki mesajdır; təhlilçi onları eyni bayt dilimindən ardıcıl şəkildə çıxarır
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Genişləndirilmiş tam ədədlər sabit OID və böyük-uc ikili formatdan istifadə edir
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

Tam nümunə üçün `examples/wire_round_trip.rs` faylına baxın.

Dekodlama nəticələri giriş baytlarından borclanır, buna görə növbəti təhlildən əvvəl əvvəlki mesaj ləğv edilməlidir.

### Autentifikasiya

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // İstehsal mühitində yoxlayıcı pg_authid-dən gəlir
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Sabit nonce təkrarlanabilirliyi təmin edir; server ServerExchange::random-a keçə bilər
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

Tam nümunə üçün `examples/scram_handshake.rs` faylına baxın.

## API

### Başlanğıc və Ön Uç

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` daxilindəki `secret` borclanmış dilimdir və uzunluğu 4 ilə 256 bayt arasında məhdudlaşdırılır. Başlanğıc parametrləri `user`, `database`, `options` və `application_name` girişlərini təqdim edir.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokol versiyası nömrələri; `SslRequest { direct }` birbaşa TLS bağlantısını işarələyir və onun ilk baytı TLS ClientHello-dur.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 başlanğıc müzakirə parametrləri.
- `StartupParamBuilder`: `name\0value` parametr cütlərini birləşdirir; `StartupParam` onun bayt iteratorundan borclanır.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: paylaşılan `p` nişanının açıq mətn/MD5 parolu və ya SASL cavabı kimi təhlil olunmasını müəyyənləşdirir.

### Arxa Uç

- `BeMessage`: bütün `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` mesajlarını ehtiva edir.
- `ErrorResponse`: tam `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` sahələri.
- `SqlState`: beş baytlıq SQLSTATE; yaygın hallar əlaqəli sabitlər şəklində təqdim olunur; bunlara əməliyyatın müddəti bitmiş `25P04`, boş əməliyyatın müddəti bitmiş `25P03`, kilidin mövcud olmaması `55P03`, boş sessiyanın müddəti bitmiş `57P05`, əməliyyatın uğursuzluğu `25P02`, bloklama `40P01` və fəal əməliyyatda icazə verilməyən əməliyyat `25001` daxildir.
- `FieldDescription`: sütun adı, cədvəl OID-si, xüsusiyyət nömrəsi, tip OID-si, eni, tip modifikatoru və format; `new_array` birölçülü massiv sütun yaradır, element tipinin massiv OID-si olmadıqda `None` qaytarır.

### Kodlaşdırma və Limitlər

- `WireBuf`: kodlama hədəfi interfeysi; `Vec<u8>` standart həyata keçirmədir; şəbəkə təbəqəsi bu interfeysi buferlənmiş göndərmə buferi üçün həyata keçirərək mesajları birbaşa buferə yaza bilər.
- `MAX_FRAME_LEN`: hər çərçivə üçün standart yuxarı hədd 64 MiB-dir; bu həddi aşan elan olunan uzunluqlar rədd edilir.
- `MAX_UNAUTH_FRAME_LEN`: autentifikasiya tamamlanana qədər hər çərçivə üçün yuxarı hədd 16 KiB-dir; bu, autentifikasiya olunmamış bağlantıların bufer istifadəsini artırmamasını təmin edir.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parametr sayı, nəticə sütunlarının sayı və massiv elementlərinin sayı üçün yuxarı hədlər.
- `MAX_SASL_METHOD`: bir autentifikasiya sorğusunda elan edilə bilən SASL mexanizmlərinin maksimum sayı.
- `MAX_STARTUP_PACKET_LEN`: başlanğıc paketinin maksimum ölçüsü; PostgreSQL-in 10000 bayt limitinə uyğundur.

### Tip OIDs-ləri və Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: skalyar və massiv OID-ləri arasında vahid uyğunlaşdırma; `anydb_pg_err::OidMap` və `SqlType` birbaşa təkrar istifadə olunur, massiv OID-lərinin təkrar cədvəllərini saxlamağa ehtiyac yoxdur; `typlen` sabit uzunluqlu tipləri əvəz edir, `cstring` `-2`, `vector` isə dəyişən uzunluqlu deməkdir.
- `DynamicOidMap`: Kopyalama axınındakı `Type ('Y')` əsasında yayımlayıcıdan dinamik OID-ləri öyrənir; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` və `vector` növləri üçün OID və ya növ adına görə ikitərəfli axtarışı dəstəkləyir.
- `encode_datum_text`, `encode_datum_binary`: Bütöv ədədlər `itoa` vasitəsilə,floating-point ədədlər isə `zmij` vasitəsilə birbaşa çıxış buferinə yazılır.
- `encode_datum_typed`: Sütun növünə əsasən `inet` və `cidr` üçün mətn prefikslərini, həmçinin `is_cidr` ikili bayrağını fərqləndirir; `timestamptz` mətninə `+00` ofsetini əlavə edir.
- `DecodeBuf`: Mətn və ikili formatların dekodlanmasını həyata keçirir; mətn və bayt ardıcıllıqları girişdən, `numeric`, qaçış formasında `bytea`, `vector` və ikili `varbit` isə daxili buferdən borc götürülür.
- `bool`, bütün bütöv ədəd genişlikləri, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` və `numeric` növlərini əhatə edir.
- `pg_lsn` `Uint8` kimi dekodlanır, `varbit` mətni isə `Text` kimi dekodlanır; hər ikisi üçün `Datum`-da ayrıca variant yoxdur.
- `timestamp` üçün `infinity` və çoxölçülü massivlər `Datum`-ın ifadə imkanlarından kənardır; bu halda `Unsupported` xətası qaytarılır.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Birölçülü massivlərin mətn və ikili formatlarıdır; hər bir element elan edildiyi növlə uyğun olaraq kodlaşdırılır.
- `encode_record_binary`, `decode_record_binary`: Anonim `record` mürəkkəb növünün (OID 2249) ikili sahə ardıcıllığını emal edir; hər sahənin yükü öz növü üzrə olduğu kimi saxlanılır, `text[]` kimi massivlər isə daxil daxil edilə bilər.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` massivinin (OID 2287) ikili formatda daxil-çıxışını emal edir; massiv başlığı və hər elementin uzunluğu sabit ölçülü strukturlar vasitəsilə vahid şəkildə təhlil olunur.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: Böyük-uc `I32`/`U32` istifadə edən `zerocopy` sabit ölçülü strukturlardır; massivlərin və mürəkkəb qeydlərin prefiksləri artıq bayt ofsetləri ilə əl ilə kəsilmir.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` və `unknown` üçün standart OID sabitləridir; `unknown` parametri həm mətn, həm də ikili formatlarda mətnə bağlanır.

### SCRAM və MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` formatını təhlil edir, yaradır və çıxışa verir.
- Müştəri və server PBKDF2-ni icra etməzdən əvvəl parolu SASLprep (RFC 4013) ilə normalaşdırır; normalaşdırma mümkün deyilsə, PostgreSQL-in davranışına uyğun olaraq ilkin baytlara qayıdır.
- `ServerExchange`: Üç mərhələli server əl sıxışmasıdır; `client_first` `server-first-message` qaytarır, `client_final` isə sübutu yoxlayaraq `server-final-message` qaytarır.
- `ClientExchange`: müştəri tərəfin əl-salamlaşması; `first`, `final_message`, `verify_server_final`.
- `md5_password`: PostgreSQL-in köhnə versiyaları üçün `md5(md5(password || user) || salt)` cavabını yaradır.

### Məntiqi Repikasiya

- `ReplMsg`: `CopyBoth` axınındakı `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) və `HotStandbyFeedback` (`'h'`) mesajlarıdır; kodlaşdırma zamanı xarici `CopyData` nişanı buraxılır, `parse` də eyni yükü qəbul edir.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, həmçinin v2 axınla idarə olunan əməliyyatlar, v3 `BeginPrepare ('b')`/iki mərhələli təsdiqləmə və v4 genişləndirmələrindəki `StreamAbort` mesajlarıdır; `Prepare` və `StreamPrepare` eyni strukturdan istifadə edir və hər ikisi `flag` ilə başlayır. v2-dən etibarən axınla idarə olunan əməliyyatlar `xid`-i `Message`/`Type`/`Relation` nişan baytlarından dərhal sonra yerləşdirir və `parse_in_stream` təmin edir.
- `PgOutputVersion`: `V1`-dən `V4`-ə qədər versiyaları əhatə edir; `StreamAbort` v2/v3-də yalnız `xid` və `subxid` daşıyır, v4-də isə `abort_lsn` və `abort_time` əlavə olunur; kodlaşdırma və dekodlama strukturu dəqiq versiyaya uyğun seçir.
- `TupleData`, `TupleValue`, `OldTuple`: Dörd sütun dəyər növü olan `'n'`, `'u'`, `'t'` və `'b'` üçün çərçivə baytlarından sıfır kopyalama ilə borc götürür.
- `PgLsn`: `X/YYYYYYYY` formatında onaltılıq göstəricini və təhlilini həyata keçirir; `PG_EPOCH_UNIX_MICRO` və `PG_EPOCH_UNIX_DAY` 2000-01-01 erasından olan ofsetləri təmin edir.
