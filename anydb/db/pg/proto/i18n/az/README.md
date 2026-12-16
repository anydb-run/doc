# anydb_pg_proto

PostgreSQL v3 sima protokolü üçün saf Rust kodəki: ön-uc və arxa-uc mesajları, ikitərəfli SCRAM-SHA-256 əl-səlahiyyət mübadiləsi, `anydb_base::Datum` ilə qarşılıqlı işləyən mətn və ikilik formatlar, eləcə də məntiqi təkrarlama üçün `CopyBoth` və `pgoutput` v1–v4 kodəkləri.

Asinxron işləmə mühiti asılılığı yoxdur, soket sahibliyi yoxdur. Mesajlar qəbul edilən baytları birbaşa ödünç alır; kodlaşdırma çağırıcı tərəfindən reallaşdırılan `WireBuf`-a yazılır, şəbəkə qatı isə bunu birbaşa qruplaşdırılmış göndəriş buferlərinə yaza və dörd baytlıq uzunluğu yerində əvvəlcədən doldura bilər. Çərçivə və birləşdirmə şəbəkə qatı tərəfindən həyata keçirilir; bu kreyt yalnız çərçivə başına bayt saylarını və parametr saylarını yoxlayır.

Uzadılmış sorğular üçün `Parse` parametr OID-ləri, `Bind` parametr qiyyətləri və format kodları ümumi ölçülərə qədər daxili saxlanılır (8 parametr, 2 format kodu); bu siyahılar üçün mesaj başına yığcam ayrılması aparılmır. Yığcam ayrılması yalnız daxili tutum aşındıqda baş verir.

Başlanğıc mərhələsi v3.0-dan v3.2-yə qədər dəstəklənir: `CancelRequest` və `BackendKeyData` üçün açar uzunluğu sima üzərindəki uzunluqdan təhlil edilir, v3.2 isə 4-dən 256 bayta qədər açarları daşıya bilər. `PG19_PARAMETER_STATUS` PG 19 başlanğıcının tamamlanmasından sonra serverin bildirməli olduğu standart parametrləri siyahılayır.

## İstifadə

### Mesajlar və Çərçivələr

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Başlanğıc parametrləri qurucudan ödünç götürülür; kodlaşdırma tamamlandığı qədər onlar canlı qalmalıdır
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query və Sync iki qonşu mesajdır; təhlilçi onları eyni bayt dilimindən ardıcıl şəkildə çıxarır
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Uzaqlaşdırılmış tam ədədlər sabit OID və böyük-uc ikilik formatdan istifadə edir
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

Tam nümunə üçün `examples/wire_round_trip.rs`-ə baxın.

Dekodlaşdırılmış nəticələr giriş baytlarından ödünç alır, ona görə də növbəti təhlildən əvvəl əvvəlki mesaj buraxılmalıdır.

### Autentifikasiya

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // İstehsal mühitində yoxlayıcı pg_authid-dən gəlir
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Sabit nonce nəticələri təkrarlana bilən saxlayır; serverlər ServerExchange::random-a keçə bilər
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

Tam nümunə üçün `examples/scram_handshake.rs`-ə baxın.

## API

### Başlanğıc və Ön Uç

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-dəki `secret` 4-dən 256 bayta qədər uzunluq məhdudiyyəti olan ödünç dilimdədir. Başlanğıc parametrləri `user`, `database`, `options` və `application_name` erişimcilərini təqdim edir.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokol versiya nömrələri; `SslRequest { direct }` birbaşa TLS bağlantısını əlamətləndirir, burada ilk bayt TLS ClientHello-dur.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 başlanğıc müzakirə parametrləri.
- `StartupParamBuilder`: `name\0value` parametr cütlərini birləşdirir; `StartupParam` öz bayt iteratörünü ödünç alır.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: ortaq `p` nişanın düz/MD5 şifrə kimi yoxsa SASL cavabı kimi təhlil edilib-edilməyini seçir.

### Arxa Uç

- `BeMessage`: bütün `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` mesajları.
- `ErrorResponse`: tam `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` sahələri.
- `SqlState`: beş baytlıq SQLSTATE; adətən rast gəlinən vəziyyətlər əlaqəli sabitlər şəklində mövcuddur; əməliyyatın vaxt həddi `25P04`, əməliyyatda boşda qalma vaxt həddi `25P03`, qüflün ələ keçirilməməsi `55P03`, boşda qalan sessiya vaxt həddi `57P05`, uğursuz əməliyyat `25P02`, qarşılıqlı gözləmə `40P01` və aktiv əməliyyatda qadağan olunmuş əməliyyat `25001`.
- `FieldDescription`: sütun adı, cədvəl OIDs, atribut nömrəsi, tip OIDs, eni, tip modifikatoru və format; `new_array` birölçülü massiv sütunu yaradır, element tipinin massiv OIDs-ə malik olmaması halında `None` qaytarır.

### Kodlaşdırma və Limitlər

- `WireBuf`: kodlaşdırma məqsəd interfeysi; `Vec<u8>` varsayılan tətbiqedicidir; şəbəkə qatı bu interfeysi yığılmış göndəriş buferləri üçün tətbiq edərək mesajları birbaşa buferə yazmağı bacarır.
- `MAX_FRAME_LEN`: kadr başına 64 MiB-dəfəlik varsayılan limit; bu limiti aşan elan olunmuş uzunluq rədd edilir.
- `MAX_UNAUTH_FRAME_LEN`: təsdiqlənmə tamamlanana qədər kadr başına 16 KiB limit; təsdiqlənməmiş əlaqələrin bufer istifadəsini artırmasına mane olur.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parametr sayı, nəticə sütunu sayı və massiv elementi sayı üzrə yuxarı limitlər.
- `MAX_SASL_METHOD`: tək təsdiqlənmə tələbində elan olunan SASL mexanizmlərinin sayı üzrə yuxarı limit.
- `MAX_STARTUP_PACKET_LEN`: Maksimum başlanğıc paket ölçüsü, PostgreSQL-in 10000 baytına uyğunlaşdırılır.

### Tip OIDs-ləri və Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: skalyar və massiv OIDs-ləri arasında birləşdirilmiş əsaslandırma, dublikat massiv OID cədvəli saxlamadan birbaşa `anydb_pg_err::OidMap` və `SqlType`-dən istifadə edir; `typlen` sabit enli tipləri əhatə edir, `cstring` `-2`, `vector` isə dəyişən uzunluqludur.
- `DynamicOidMap`: replikasiya axınındakı `Type ('Y')` əsasında nəşrdəndən dinamik OID-ləri öyrənir; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` və `vector` üçün OID və ya ad növü üzrə iki istiqamətli axtarmanı dəstəkləyir.
- `encode_datum_text`, `encode_datum_binary`: tamlar `itoa`, kommali ədədlər isə `zmij` vasitəsilə birbaşa çıxış buferinə yazılır.
- `encode_datum_typed`: sütun növünə əsasən `inet` və `cidr` arasında mətn prefiksinin və binary `is_cidr` bayrağının fərqi qoyulur; `timestamptz` mətninə `+00` ofseti əlavə olunur.
- `DecodeBuf`: mətn və binary dekodlaşdırma; mətn və bayt zəncirləri girişdən ödünç alınır, `numeric`, escape edilmiş `bytea`, `vector` və binary `varbit` isə daxili buferdən ödünç alınır.
- `bool`, bütün tam ədəd genişlikləri, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` və `numeric`-i əhatə edir.
- `pg_lsn` `Uint8`-ə, `varbit` mətni isə `Text`-ə dekodlaşdırılır; ikisinin də `Datum`-da özünəməxsus variantı yoxdur.
- `timestamp` üçün `infinity` və köpəhallı massivlər `Datum`-ın ifadə oluna bilən diapazonundan kənarıdadır; `Unsupported` xətası qaytarılır.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: bir ölçülü massıvr üçün mətn və binary formatları; hər element elan olunmuş növünə uyğun kodlaşdırılır.
- `encode_record_binary`, `decode_record_binary`: anionim mürəkkəb `record` (OID 2249) üçün binary sahə ardıcıllığı; sahə yükləmələri müvafiq növlərinə uyğun olduğu kimi saxlanılır və `text[]` kimi massıvr daxildə qeyri-sıra (nested) yerləşdirilə bilər.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` massıvr üçün binary tam dövr (OID 2287); massiv sarlovhası və hər elementin uzunluğu sabit ölçülü strukturla bərabərşəklə təhlil olunur.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` sabit ölçülü strukturlar, big-endian `I32`/`U32` istifadə edir; massiv və mürəkkəb-record prefiksləri artıq bayt ofseti ilə əl ilə kəsmir.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` və `unknown` üçün standart OID konstantları; `unknown` parametrləri həm mətn, həm də binary formatda mətn kimi əlaqələndirilir.

### SCRAM və MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`-in təhlili, generasiya edilməsi və çıxarılması.
- Həm müştəri, həm də server şifrəyə PBKDF2-dən əvvəl SASLprep (RFC 4013)-ı tətbiq edir; normalaşdırma mümkün olmadıqda, PostgreSQL ilə uyğun şəkildə hamı baytlara keçilir.
- `ServerExchange`: üç addımlı server tərəfin əl-salamlaşması; `client_first` `server-first-message` qaytarır, `client_final` sübutu yoxlayır və `server-final-message` qaytarır.
- `ClientExchange`: müştəri tərəfin əl-salamlaşması; `first`, `final_message`, `verify_server_final`.
- `md5_password`: köhnə PostgreSQL `md5(md5(password || user) || salt)` cavabını yaradır.

### Məntiqi Repikasiya

- `ReplMsg`: `CopyBoth` axını üzərində `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) və `HotStandbyFeedback` (`'h'`); kodlaşdırma xarici `CopyData` işarəsini atır və `parse` eyni şəkildə yükləməni qəbul edir.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, əlavə olaraq v2 axın transaksyaları, v3 `BeginPrepare ('b')`/iki mərhələli, və v4-də genişləndirilmiş `StreamAbort`; `Prepare` və `StreamPrepare` eyni düzülüşü bölüşür, hər ikisi `flag`-la başlayır. v2-dən etibarən axın transaksyaları `Message`/`Type`/`Relation` işarə bitindən dərhal sonra `xid`-i yerləşdirir və `parse_in_stream` təqdim olunur.
- `PgOutputVersion`: `V1`-dən `V4`-ə; `StreamAbort` v2/v3-də yalnız `xid` və `subxid` daşıyır, v4 `abort_lsn` və `abort_time` əlavə edir; kodlaşdırma və açma versiya üzrə düzülüşü qatı seçir.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` kimi dörd sütun qiymət tipi üçün kadr baytlarının sıfır-kopya ödənməsi.
- `PgLsn`: `X/YYYYYYYY`-in onaltılıq göstərişi və təhlili; `PG_EPOCH_UNIX_MICRO` və `PG_EPOCH_UNIX_DAY` 2000-01-01 epoxundan ofsetləri təqdim edir.
