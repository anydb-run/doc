# anydb_pg_proto

PostgreSQL v3 protokoli uchun sof Rust asosidagi enkoder-dekoder: front-end va back-end paketlari, SCRAM-SHA-256 ikki tomonlama qo‘l siqish, `anydb_base::Datum` bilan ishlash uchun matnli va ikkilik formatlar, shuningdek mantiqiy nusxalashda zarur bo‘lgan `CopyBoth` hamda `pgoutput` v1–v4 enkoder-dekoderlari.

Asinxron runtime’ga bog‘liq emas va socket saqlamaydi. Paketlar qabul qilingan baytlardan bevosita foydalanadi; kodlash natijasi chaqiruvchi tomon tomonidan amalga oshirilgan `WireBuf`’ga yoziladi, tarmoq qatlami uni to‘plamdan olingan yuborish bloklariga bevosita yozib, o‘rnida to‘rt baytli uzunlikni to‘ldirishi mumkin. Fragmentatsiya va paketlarni yopishtirish tarmoq qatlami tomonidan boshqariladi, bu crate esa faqat bitta ramka baytlari soni hamda parametrlar sonini tekshiradi.

Kengaytirilgan so‘rovlar uchun `Parse` parametrlarining OID’lari, `Bind` parametrlarining qiymatlari va format kodlari odatdagi hajmlarda bevosita ichki joylashtirilishda saqlanadi (8 ta parametr, 2 ta format kodi); har bir xabar bu ro‘yxatlar uchun alohida dastgoh xotirasi ajratmaydi, faqat ichki sig‘imdan oshganda dastgohga o‘tiladi.

Ishga tushirish bosqichida v3.0 dan v3.2 gacha bo‘lgan versiyalar qo‘llab-quvvatlanadi: `CancelRequest` va `BackendKeyData`’dagi kalit uzunligi onlayn uzunlik bo‘yicha talqin qilinadi; v3.2 4 dan 256 baytgacha bo‘lgan kalitni olib yurishi mumkin. `PG19_PARAMETER_STATUS` PG 19 ishga tushirilishi tugagach qaytarilishi kerak bo‘lgan standart parametrlarni ko‘rsatadi.

## Ishlatish

### Paketlar va ramkalar

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Ishga tushirish parametrlari builder’dan foydalanadi; kodlash tugamasidan oldin ularni saqlab turish kerak
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // So‘rov va Sync qo‘shni ikkita paket bo‘lib, tahlilchi ularni bir xil bayt kesimidan ketma-ket olib chiqadi
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Kengaytirilgan butun sonlar doimiy OID va katta-end ikkilik formatdan foydalanadi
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

To‘liq misol `examples/wire_round_trip.rs` da keltirilgan.

Tahlil natijasi kirish baytlaridan foydalanadi, shu sababli keyingi tahlildan oldin avvalgi paketni tashlab yuborish kerak.

### Avtorizatsiya

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Amaliy joriy etishda verifier `pg_authid` dan olinadi
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Doimiy nonce takrorlanishini osonlashtiradi; server `ServerExchange::random` dan foydalanishi mumkin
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

To‘liq misol `examples/scram_handshake.rs` da keltirilgan.

## Interfeyslar

### Ishga tushirish va front-end

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`’ning `secret` maydoni qarzga olingan kesma bo‘lib, uzunligi 4 dan 256 baytgacha cheklanadi. Ishga tushirish parametrlari `user`, `database`, `options`, `application_name` kirish accesserlarini taqdim etadi.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokol versiya raqamlari; `SslRequest { direct }` birinchi baytning o‘zi TLS ClientHello bo‘lgan bevosita TLS ulanishini belgilaydi.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 ishga tushirish muzokarasi parametrlari.
- `StartupParamBuilder`: `name\0value` parametrlar juftlarini yig‘adi; `StartupParam` uning bayt iteratsiyasidan foydalanadi.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: umumiy `p` belgisini oddiy matn/MD5 paroli yoki SASL javobi bo‘yicha tahlil qilishni tanlaydi.

### Back-end

- `BeMessage`: barcha `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: to‘liq `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` maydonlari.
- `SqlState`: besh baytli SQLSTATE; ko‘p uchraydigan shartlar tegishli doimiy qiymatlar orqali taqdim etiladi; jumladan, tranzaksiya muddati oshgani `25P04`, befaol tranzaksiya muddati oshgani `25P03`, qulf mavjud emasligi `55P03`, befaol sessiya muddati oshgani `57P05`, muvaffaqiyatsiz tranzaksiya `25P02`, o‘lik to‘qnashuv `40P01` hamda faol tranzaksiya ichida amalni taqiqlash `25001`.
- `FieldDescription`: ustun nomi, jadval OID’i, xususiyat raqami, tur OID’i, kenglik, tur modifikatori va format; `new_array` bir o‘lchamli massiv ustunini yaratadi, element turida massiv OID’i bo‘lmasa, `None` qaytaradi.

### Kodlash va cheklovlar

- `WireBuf`: kodlash maqsadi interfeysi; `Vec<u8>` standart amalga oshirishdir; tarmoq qatlami uni to‘plamdan olingan yuborish bloklari uchun amalga oshirib, paketlarni bevosita yuborish bloklariga yozishi mumkin.
- `MAX_FRAME_LEN`: standart bitta ramka yuqori chegarasi 64 MiB; e’lon qilingan uzunlik bu chegaradan oshsa, rad etiladi.
- `MAX_UNAUTH_FRAME_LEN`: avtorizatsiya tugashidan oldingi bitta ramka yuqori chegarasi 16 KiB; bu avtorizatsiyadan o‘tmagan ulanishlarning buferlarni kattalashtirishiga yo‘l qo‘ymaydi.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parametrlar, natija ustunlari va massiv elementlari sonining yuqori chegaralari.
- `MAX_SASL_METHOD`: bitta avtorizatsiya so‘rovida e’lon qilinadigan SASL mexanizmlari sonining yuqori chegarasi.
- `MAX_STARTUP_PACKET_LEN`: ishga tushirish paketining maksimal uzunligi, PostgreSQL'dagi 10000 bayt bilan bir xil.

### Turlar OID'lari va Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: skalyar OID va massiv OID uchun yagona akslantirish; `anydb_pg_err::OidMap` va `SqlType` bevosita qayta ishlatiladi, takroriy massiv OID jadvali yuritilmaydi; `typlen` o'zgarmas kenglikdagi turlarni qamrab oladi, `cstring` uchun `-2`, `vector` uchun esa o'zgaruvchan uzunlik.
- `DynamicOidMap`: ko'chirish oqimidagi `Type ('Y')` orqali nashr etuvchi tomonning dinamik OID'larini o'rganadi va OID yoki tur nomi bo'yicha `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` hamda `vector` ni ikki tomonlama qidiradi.
- `encode_datum_text`, `encode_datum_binary`: butun sonlar `itoa`, suzuvchi nuqtali sonlar `zmij` yordamida bevosita chiqish buferiga yoziladi.
- `encode_datum_typed`: ustun turi asosida `inet` va `cidr` uchun matn prefiksi hamda ikkilik `is_cidr` belgisini ajratadi; `timestamptz` matniga `+00` ofseti qo'shiladi.
- `DecodeBuf`: matn va ikkilik dekodlash; matn va bayt ketma-ketliklari kirish ma'lumotlaridan, `numeric`, qayta ishlangan `bytea`, `vector` hamda ikkilik `varbit` esa ichki buferdan foydalanadi.
- `bool`, butun sonlarning barcha kengliklari, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` hamda `numeric` qamrab olinadi.
- `pg_lsn` `Uint8` sifatida dekodlanadi, `varbit` matni esa `Text` sifatida dekodlanadi; bu ikkalasining `Datum`da alohida varianti yo'q.
- `timestamp`ning `infinity` qiymati va ko'p o'lchamli massivlar `Datum` ifodasi doirasiga kirmaydi, `Unsupported` xatosi qaytariladi.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: bir o'lchamli massivlarning matn va ikkilik formatlari; har bir element e'lon qilingan turiga muvofiq kodlanadi.
- `encode_record_binary`, `decode_record_binary`: anonim murakkab `record` (OID 2249)ning ikkilik maydonlar ketma-ketligi; maydon yuklamalari o'z turlarida asl holicha saqlanadi, `text[]` kabi massivlarni ichma-ich joylashtirish mumkin.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` massivi (OID 2287)ning ikkilik formatdagi kirish-chiqish ma'lumotlari; massiv boshlig'i va har bir element uzunligi yagona o'zgarmas kenglikli tuzilma orqali tahlil qilinadi.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` asosidagi o'zgarmas kenglikli tuzilmalar; ular katta uchlilikdagi `I32`/`U32`dan foydalanadi, massivlar va murakkab yozuvlarning prefikslari endi bayt ofsetlari bo'yicha qo'lda kesib olinmaydi.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` va `unknown` uchun standart OID doimiylari; `unknown` parametri matn va ikkilik formatlarda ham matn sifatida bog'lanadi.

### SCRAM va MD5

- `ServerSecret`: `SCRAM-SHA-256$<iteratsiya_soni>:<tuz>$<StoredKey>:<ServerKey>` formatini tahlil qiladi, hosil qiladi va chiqaradi.
- Mijoz va server PBKDF2dan oldin parolga SASLprep (RFC 4013)ni qo'llaydi; standartlashtirish mumkin bo'lmasa, PostgreSQL'dagidek asl baytlarga qaytiladi.
- `ServerExchange`: server tomonining uch bosqichli qo'l siquvi; `client_first` `server-first-message`ni qaytaradi, `client_final` esa isbotni tekshirib, `server-final-message`ni qaytaradi.
- `ClientExchange`: mijoz tomonining qo'l siquvi; `first`, `final_message`, `verify_server_final`.
- `md5_password`: PostgreSQL'ning eski usuldagi `md5(md5(password || user) || salt)` javobini hosil qiladi.

### Mantiqiy ko'chirish

- `ReplMsg`: `CopyBoth` oqimidagi `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) va `HotStandbyFeedback` (`'h'`); kodlashda tashqi `CopyData` belgisi qo'shilmaydi, `parse` ham shu tarzda faqat yuklamani qabul qiladi.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, shuningdek v2 oqimli tranzaksiyalar, v3 `BeginPrepare ('b')`/ikki bosqichli tranzaksiyalar va v4 kengaytirilgan `StreamAbort`; `Prepare` va `StreamPrepare` tuzilishi bir xil bo'lib, ikkalasi ham `flag`dan boshlanadi. v2dan boshlab oqimli tranzaksiyalar `Message`/`Type`/`Relation` belgi baytlaridan keyin darhol `xid`ni taqdim etadi va `parse_in_stream` beriladi.
- `PgOutputVersion`: `V1`dan `V4`gacha; `StreamAbort` v2/v3da faqat `xid` va `subxid`ga ega, v4da esa `abort_lsn` va `abort_time` qo'shiladi; kodlash va dekodlash tuzilmani aniq versiyaga muvofiq tanlaydi.
- `TupleData`、`TupleValue`、`OldTuple`：`'n'`、`'u'`、`'t'`、`'b'` — toʻrt xil ustun qiymati nol nusxalash usulida kadr baytlarini qarzga oladi.
- `PgLsn`：`X/YYYYYYYY` oʻn oltilik koʻrinishda namoyish etish va tahlil qilish; `PG_EPOCH_UNIX_MICRO` va `PG_EPOCH_UNIX_DAY` 2000-01-01 davr boshidan siljishni bildiradi.
