# anydb_pg_proto

PostgreSQL v3 xətt protokolünün sırf Rust-də kodlaşdırma və açma aləti: ön və arxa tərəf paketləri, SCRAM-SHA-256 qarşılıqlı əl sıxışması, `anydb_base::Datum` ilə uyğun mətn və ikili formatlar, həmçinin məntiqi kopyalama üçün tələb olunan `CopyBoth` və `pgoutput` v1–v4 kodlaşdırma-açma funksiyaları.

Asinxron işğətəyindən asılı deyil və socket saxlamır. Paketlər alınan baytlardan birbaşa istifadə edir; kodlaşdırma nəticəsi çağırıcının həyata keçirdiyi `WireBuf`-a yazılır, şəbəkə qatı isə onları birbaşa havizələnmiş göndərmə bloklarına yazaraq dörd baytlıq uzunluğu eyni yerdə yenidən doldura bilər. Parçalanma və paket yapışması şəbəkə qatı tərəfindən idarə olunur; bu crate yalnız tək çərçivənin bayt sayını və parametr sayını yoxlayır.

Genişləndirilmiş sorğuların `Parse` parametr OID-ləri, `Bind` parametr qiymətləri və format kodları adi miqyas daxilində birbaşa daxildə saxlanılır (8 parametr, 2 format kodu); hər mesaj bu siyahılar üçün ayrıca yığın yeri ayırmır, yalnız daxili tutum aşıldıqda yığına keçir.

Başlanğıc mərhələsində v3.0-dan v3.2-yə qədər versiyalar dəstəklənir: `CancelRequest` və `BackendKeyData`-nın açar uzunluğu xətt üzrə uzunluğa uyğun təhlil edilir; v3.2 4 ilə 256 bayt arası açar daşıya bilər. `PG19_PARAMETER_STATUS` PG 19 başlanğıcı tamamlandıqdan sonra geri göndərilməli standart parametrləri göstərir.

## İstifadə

### Paketlər və çərçivələr

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Başlanğıc parametrləri builder-dən istifadə edir və kodlaşdırma tamamlanana qədər canlı saxlanmalıdır
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Sorğu və Sync bitişik iki pakettir; təhlilçi onları eyni bayt seqmentindən ardıcıl olaraq çıxarır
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

Tam nümunə `examples/wire_round_trip.rs` faylında yerləşir.

Açma nəticələri giriş baytlarından istifadə etdiyinə görə növbəti təhlildən əvvəl əvvəlki paket atılmalıdır.

### Doğrulama

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Real yerləşdirmədə verifier pg_authid-dən alınır
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Sabit nonce təkrarlana bilənliyi asanlaşdırır; server ServerExchange::random-dan istifadə edə bilər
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

Tam nümunə `examples/scram_handshake.rs` faylında yerləşir.

## Arayüzlər

### Başlanğıc və ön tərəf

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-in `secret` sahəsi icarəyə alınmış dilimdir və uzunluğu 4 ilə 256 bayt arasında məhdudlaşdırılır. Başlanğıc parametrləri `user`, `database`, `options` və `application_name` girişləri təqdim edir.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokol versiyası nömrələri; `SslRequest { direct }` ilk baytın dərhal TLS ClientHello olduğu birbaşa TLS bağlantısını işarələyir.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 başlanğıc danışıqlarının parametrləri.
- `StartupParamBuilder`: `name\0value` parametr cütlərini birləşdirir; `StartupParam` onun bayt iterasiyalarından istifadə edir.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: ortaq `p` nişanının açıq mətn/MD5 parolu və ya SASL cavabı kimi təhlil edilməsini seçir.

### Arxa tərəf

- `BeMessage`: bütün `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: tam `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` sahələri.
- `SqlState`: beş baytlıq SQLSTATE; geniş istifadə olunan hallar əlaqəli sabitlər vasitəsilə təqdim edilir: əməliyyat vaxtı bitməsi `25P04`, boş əməliyyat vaxtı bitməsi `25P03`, kilidin mövcud olmaması `55P03`, boş sessiya vaxtı bitməsi `57P05`, uğursuz əməliyyat `25P02`, bloklama `40P01` və fəal əməliyyat daxilində əməliyyatın qadağan edilməsi `25001`.
- `FieldDescription`: sütun adı, cədvəl OID-si, atribut nömrəsi, tip OID-si, eni, tip modifikatoru və format; `new_array` birölçülü massiv sütun yaradır və element tipinin massiv OID-si olmadıqda `None` qaytarır.

### Kodlaşdırma və məhdudiyyətlər

- `WireBuf`: kodlaşdırma hədəfi arayüzü; `Vec<u8>` standart həyata keçirmədir; şəbəkə qatı onu havizələnmiş göndərmə blokları üçün həyata keçirərək paketləri birbaşa göndərmə bloklarına yaza bilər.
- `MAX_FRAME_LEN`: standart olaraq tək çərçivənin yuxarı həddi 64 MiB-dir; elan olunan uzunluq bu həddi aşdıqda rədd edilir.
- `MAX_UNAUTH_FRAME_LEN`: doğrulama tamamlanana qədər tək çərçivənin yuxarı həddi 16 KiB-dir; bu, doğrulanmamış bağlantıların buferləri şişirməsinin qarşısını alır.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parametr, nəticə sütunu və massiv elementlərinin sayına dair yuxarı hədlər.
- `MAX_SASL_METHOD`: bir doğrulama sorğusunda elan edilə bilən SASL mexanizmlərinin sayına dair yuxarı hədd.
- `MAX_STARTUP_PACKET_LEN`: başlanğıc paketinin maksimum həddi, PostgreSQL-dəki 10000 baytla eynidir.

### Növ OID-ləri və Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: skalyar OID-lər ilə massiv OID-lərinin vahid xəritələndirilməsi; `anydb_pg_err::OidMap` və `SqlType` birbaşa yenidən istifadə olunur, təkrar massiv OID cədvəlləri saxlanılmır; `typlen` sabit enli növləri əhatə edir, `cstring` üçün `-2`, `vector` üçün isə dəyişən enlidir.
- `DynamicOidMap`: kopyalama axınındakı `Type ('Y')` əsasında yayımlayan tərəfin dinamik OID-lərini öyrənir; OID və ya növ adına görə `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` və `vector` növlərini iki istiqamətdə axtarır.
- `encode_datum_text`, `encode_datum_binary`: tam sayları `itoa`, üzən nöqtəli sayları isə `zmij` vasitəsilə birbaşa çıxış buferinə yazır.
- `encode_datum_typed`: sütun növünə görə `inet` və `cidr` üçün mətn prefikslərini və ikili `is_cidr` bayrağını fərqləndirir; `timestamptz` mətninə `+00` ofseti əlavə edir.
- `DecodeBuf`: mətn və ikili formatların dekodlaşdırılması; mətn və bayt zəncirləri girişdən, `numeric`, qaçış işarələri əlavə edilmiş `bytea`, `vector` və ikili `varbit` isə daxili buferdən istifadə edir.
- `bool`, bütün tam say enləri, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` və `numeric` növlərini əhatə edir.
- `pg_lsn` `Uint8` kimi deşifr edilir, `varbit` mətni `Text` kimi deşifr edilir; ikisinin də `Datum`-da müstəqil variantı yoxdur.
- `timestamp`-ın `infinity` dəyəri və çoxölçülü massivlər `Datum` ifadə dairəsinə daxil deyil, `Unsupported` xətası qaytarılır.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: birölçülü massivlərin mətn və ikili formatları; elementlər bəyan olunan tiplərə uyğun olaraq ayrıca kodlaşdırılır.
- `encode_record_binary`, `decode_record_binary`: anonim mürəkkəb `record` (OID 2249) üçün ikili sahə ardıcıllığı; sahə yükləri öz tiplərinə uyğun olaraq olduğu kimi saxlanılır, `text[]` kimi massivləri daxili qala bilər.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` massivinin (OID 2287) ikili formatda göndərilməsi və alınması; massiv başlığı və hər elementin uzunluğu birləşdirilmiş şəkildə sabitölçülü struktur vasitəsilə təhlil edilir.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` sabitölçülü strukturlar; böyük-uc `I32`/`U32` istifadə olunur, massivlərin və mürəkkəb qeydlərin ön hissələri artıq əl ilə bayt ofseti əsasında dilimlənmir.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` və `unknown` üçün standart OID sabitləri; `unknown` parametri həm mətn, həm də ikili formatlarda mətn kimi bağlanır.

### SCRAM və MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterasiya_sayı>:<duz>$<StoredKey>:<ServerKey>`-in təhlili, yaradılması və çıxarılması.
- Müştəri və server PBKDF2-dən əvvəl parolə SASLprep (RFC 4013) tətbiq edir; normallaşdırma mümkün olmadıqda ilkin baytlara qayıdılır, bu PostgreSQL ilə uyğunudur.
- `ServerExchange`: server tərəfinin üç mərhələli əl sıxışması; `client_first` `server-first-message` qaytarır, `client_final` isə sübutu yoxlayaraq `server-final-message` qaytarır.
- `ClientExchange`: müştəri tərəfinin əl sıxışması; `first`, `final_message`, `verify_server_final`.
- `md5_password`: PostgreSQL-in köhnə `md5(md5(password || user) || salt)` cavabını yaradır.

### Lojik replikasiya

- `ReplMsg`: `CopyBoth` axınındakı `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) və `HotStandbyFeedback` (`'h'`); kodlaşdırma zamanı xarici `CopyData` nişanı əlavə edilmir, `parse` də yalnız onların yükünü qəbul edir.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, həmçinin v2 axınla idarə olunan əməliyyatlar, v3 `BeginPrepare ('b')`/iki mərhələli əməliyyatlar və v4 genişləndirilmiş `StreamAbort`; `Prepare` və `StreamPrepare` eyni struktura malikdir, hər ikisi `flag` ilə başlayır. v2-dən etibarən axınla idarə olunan əməliyyatlar `Message`/`Type`/`Relation` nişan baytlarından dərhal sonra `xid` gətirir və `parse_in_stream` təqdim olunur.
- `PgOutputVersion`: `V1`-dən `V4`-ə qədər; `StreamAbort` v2/v3-də yalnız `xid` və `subxid` ehtiva edir, v4-də `abort_lsn` və `abort_time` əlavə olunur; kodlaşdırma və deşifrə strukturu dəqiq olaraq versiyaya uyğun seçilir.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` dörd növ sütun dəyəri sıfır kopya ilə çərçivə baytlarını borclanır.
- `PgLsn`: `X/YYYYYYYY` altılıq formatda göstərilmə və təhlil; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` 2000-01-01 epoxası üçün ofseti verir.
