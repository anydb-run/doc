# anydb_pg_proto

PostgreSQL v3 sim protokol uchun toza Rustda yozilgan kodek: old qism va orqa qism xabarlari, ikki tomonlama SCRAM-SHA-256 qo'l silkitish, `anydb_base::Datum` bilan o'zaro islohotlashadigan matn va ikkilik formatlar, shuningdek mantiqiy replikatsiya uchun `CopyBoth` va `pgoutput` v1–v4 kodeklari.

Async runtime bog'liqligi va socket egallanishi yo'q. Xabarlar qabul qilingan baytlarni to'g'ridan-to'gir qo'llaydi; kodlash chaqiruvchi tomonda amalga oshirilgan `WireBuf`ga yoziladi, tarmoq qatlami esa uni havlda joylashtirilgan yuborish buferlariga to'g'ridan-to'gir yozish va to'rt bayt uzunlikni joyida qayta to'ldirish imkoniga ega. Fremlash va birlashtirish tarmoq qatlami tomonidan boshqariladi; ushbu kreyt har bir fremdagi bayt va parametrlar sonini tekshirishdan boshqa hech narsa qilmaydi.

Kengaytirilgan so'rovlar uchun `Parse` parametrlari OIDlari, `Bind` parametrlari qiymatlari va format kodlari odatiy o'lchamlargacha (8 ta parametrlar, 2 ta format kod) inline shaklda saqlanadi; ushbu ro'yxatlar uchun har bir xabar bo'yicha heap ajratmasi amalga oshirilmaydi. Heap ajratmasi faqat inline sig'imi oshib ketganda faollashadi.

Ishga tushish bosqichi v3.0 dan v3.2 gacha versiyalarni qo'llaydi: `CancelRequest` va `BackendKeyData` uchun kalit uzunligi simdagi uzunlikdan tahlil qilinadi, v3.2 esa 4 dan 256 baytgacha bo'lgan kalitlarni olib bora oladi. `PG19_PARAMETER_STATUS` PG 19 ishga tushishi yakunlanganidan keyin server xabar berishi shart bo'lgan standart parametrlar ro'yxatini ko'rsatadi.

## Ishlatish

### Xabarlar va fremlar

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Ishga tushish parametrlari builder'dan qo'llanadi; kodlash tugashgacha ular hayotda bo'lishi shart
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query va Sync — bu ikkita qo'shni xabar; tahlilchi ularni bir xil bayt kesimidan ketma-ket ajratib oladi
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Kengaytirilgan butun sonlar doimiy OID va katta-bitli (big-endian) ikkilik formatdan foydalanadi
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

Kamillik misol uchun `examples/wire_round_trip.rs` faylini koʻring.

Dekodlangan natijalar kiritma baytlardan qarzlanadi, shuning uchun keyingi tahlildan oldin oldinagi xabar tashlab ketilishi shart.

### Autentifikatsiya

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Ishlab chiqarishda tasdiqlagich pg_authid dan keladi
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Doimiy nonce natijalarni takrorlash mumkin qiladi; serverlar ServerExchange::random ga o'ta oladi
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

Kamillik misol uchun `examples/scram_handshake.rs` faylini koʻring.

## API

### Ishga tushirish va Old qism

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`dagi `secret` 4 dan 256 bayt gacha uzunlikka ega qarzlangan boʻlakdir. Ishga tushirish parametrlari `user`, `database`, `options` va `application_name` aksessorlarini ochib beradi.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokol versiya raqamlari; `SslRequest { direct }` birinchi bayt TLS ClientHello boʻlgan toʻgʻridan-toʻgʻri TLS ulanishni belgilaydi.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 ishga tushirish muzokaralari parametrlari.
- `StartupParamBuilder`: `name\0value` parametr juftliklarini qoʻshadi; `StartupParam` oʻz bayt iteratordan qarzlanadi.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: oʻrtiq `p` belgisi oddiy/MD5 parol yoki SASL javobi sifatida tahlil qilinadimi tanlaydi.

### Orqa qism

- `BeMessage`: barcha `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: to'liq `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` maydonlari.
- `SqlState`: besh bitlik SQLSTATE; ommabop holatlar assotsiatsion doimiylar sifatida mavjud; qo'shilgan holatlar: tranzaksiya muddati o'tishi `25P04`, tranzaksiya ichida bo's qolish muddati o'tishi `25P03`, qulf mavjud emas `55P03`, sessiya bo's qolish muddati o'tishi `57P05`, muvaffaqiyatsiz tranzaksiya `25P02`, o'zaro bloklanish `40P01` va faol tranzaksiyada amal taqiqlangan `25001`.
- `FieldDescription`: ustun nomi, jadval OID, atribut raqami, tur OID, kenglik, tur modifikatori va format; `new_array` bir o'lchovli massiv ustunini hosil qiladi, element turining massiv OID'i bo'lmasa `None` qaytaradi.

### Kodlash va Cheklovlar

- `WireBuf`: kodlash maqsad interfeysi; `Vec<u8>` standart implementatsiya; tarmoq qatlami puflangan yuborish buferlari uchun uni implementatsiya qilib, xabarlarni to'g'ridan-to'g'ri bufferga yozish mumkin.
- `MAX_FRAME_LEN`: standart kadr uchun 64 MiB cheklovi; ushbu cheklovdan oshib ketgan e'lon qilingan uzunlik rad etiladi.
- `MAX_UNAUTH_FRAME_LEN`: autentifikatsiya yakunlanmagunga qadar kadr uchun 16 KiB cheklovi, tasdiqlanmagan ulanishlarning bufferni ko'paytirib ishlatishining oldini oladi.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parametr soni, natija ustunlari soni va massiv elementlari soni yuqori chegara qiymatlari.
- `MAX_SASL_METHOD`: bir autentifikatsiya so'rovida e'lon qilinadigan SASL mexanizmlari sonining yuqori chegarasi.
- `MAX_STARTUP_PACKET_LEN`: maksimal ishga tushiruv paket o'lchami, PostgreSQL'ning 10000 baytiga mos keladi.

### Tur OID'lari va Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: skalyar va massiv OID'lari o'rtasidagi birlashgan xaritalash, takroran massiv OID jadvalini saqlamasdan `anydb_pg_err::OidMap` va `SqlType`'ni to'g'ridan-to'g'ri qayta ishlatadi; `typlen` o'zgarmas kenglikdagi turlarni qamrab oladi, `cstring` `-2`, `vector` o'zgaruvchan uzunlikdagi.
- `DynamicOidMap`: replikatsiya oqimida `Type ('Y')` asosida nashr qiluvchidan dinamik OID'larni o'rganadi; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` va `vector` uchun OID yoki tur nomi bo'yicha ikki tomonlama qidiruvni qo'llab-quvvatlaydi.
- `encode_datum_text`, `encode_datum_binary`: butun sonlar `itoa` orqali, suzuvchi nuqtali sonlar esa `zmij` orqali to'g'ridan-to'g'ri chiqish buferiga yoziladi.
- `encode_datum_typed`: ustun turi asosida `inet` va `cidr` orasida matnli prefiks va ikkilik `is_cidr` bayrog'ini farqlaydi; `timestamptz` matniga `+00` ofsetini qo'shadi.
- `DecodeBuf`: matn va ikkilik koddan chiqarish; matn va bayt qatorlari kirish ma'lumotlaridan qarzlanadi, `numeric`, yechilgan `bytea`, `vector` va ikkilik `varbit` esa ichki buferdan qarzlanadi.
- `bool`, barcha butun sonlar kengliklari, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` va `numeric` turlarini qamrab oladi.
- `pg_lsn` `Uint8` ga, `varbit` matni esa `Text` ga koddan chiqariladi; ikkalasida ham `Datum` da maxsus variant mavjud emas.
- `timestamp` uchun `infinity` va ko'p o'lchamli massivlar `Datum` ifodalanish chegarasidan tashqarida; `Unsupported` xato qaytariladi.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: bir o'lchovli massivlar uchun matn va ikkilik formatlar, har bir element e'lon qilingan turi bo'yicha kodlanadi.
- `encode_record_binary`, `decode_record_binary`: anons kompozit `record` (OID 2249) uchun ikkilik maydonlar ketma-ketligi; maydon yuklamalari mos turlari bo'yicha o'zgarishsiz saqlanadi, `text[]` kabi massivlar esa ichki darajada joylashishi mumkin.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` massivlar uchun (OID 2287) ikkilik round-trip; massiv sarlavhasi va har bir element uzunligi bir xil o'lchamli struktura orqali yechiladi.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: katta-endian `I32`/`U32` dan foydalanadigan `zerocopy` o'zgarmas o'lchamli strukturalar; massiv va kompozit-record prefikslari endi bayt ofseti bo'yicha qo'lda kesilmaydi.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` va `unknown` uchun standart OID doimiylari; `unknown` parametrlar matn va ikkilik formatlarda ham matn sifatida bog'lanadi.

### SCRAM va MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` ni tahlil qilish, yaratish va chiqarish.
- Mijoz va server ikkalasi ham PBKDF2 dan oldin parolga SASLprep (RFC 4013) qo'llaydi; normalizatsiya imkoni bo'lmasa, xom baytlarga qaytiladi, bu PostgreSQL bilan mos.
- `ServerExchange`: server tomonida uch bosqichli qo'lda bo'lish; `client_first` `server-first-message` ni qaytaradi, `client_final` isbotni tekshiradi va `server-final-message` ni qaytaradi.
- `ClientExchange`: mijoz tomonida qo'lda bo'lish; `first`, `final_message`, `verify_server_final`.
- `md5_password`: eski PostgreSQL `md5(md5(password || user) || salt)` javobini hosil qiladi.

### Mantiiqiy replikatsiya

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) va `HotStandbyFeedback` (`'h'`) `CopyBoth` oqimida; kodlash tashqi `CopyData` belgisini tashlaydi, `parse` ham yukni qabul qiladi.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, shuningdek v2 oqimli tranzaksiyalar, v3 `BeginPrepare ('b')`/ikki bosqichli va v4-kengaytirilgan `StreamAbort`; `Prepare` va `StreamPrepare` bir xil joylashuvni baham koʻradilar, ikkalasi ham `flag` bilan boshlanadi. v2 dan boshlab, oqimli tranzaksiyalar `xid` ni `Message`/`Type`/`Relation` belgi bitidan darhol keyin joylashtiradi va `parse_in_stream` taqdim etilgan.
- `PgOutputVersion`: `V1` dan `V4` gacha; `StreamAbort` v2/v3 da faqat `xid` va `subxid` ni oʻzida tashiydi, v4 `abort_lsn` va `abort_time` ni qoʻshadi; kodlash va dekodlash har bir versiya uchun joylashuvni qatʼiy tanlaydi.
- `TupleData`, `TupleValue`, `OldTuple`: toʻrt ustun qiymat turi `'n'`, `'u'`, `'t'`, `'b'` uchun nusxasiz kadr baytlaridan foydalanish.
- `PgLsn`: `X/YYYYYYYY` ning oʻn oltilik koʻrinishi va tahlili; `PG_EPOCH_UNIX_MICRO` va `PG_EPOCH_UNIX_DAY` 2000-01-01 epoch dan siljishlarni taqdim etadi.
