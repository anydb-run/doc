# anydb_pg_proto

Saf Rust'da yaratilgan PostgreSQL v3 wire protokoli kodeki: old tomon va orqa tomon xabarlarini, ikki tomonlama SCRAM-SHA-256 qo'lda bog'lanishni, `anydb_base::Datum` bilan o'zaro ishlashni ta'minlovchi matn va ikkilik formatlarni, shuningdek mantiqiy replikatsiya uchun `CopyBoth` hamda `pgoutput` v1–v4 kodeklarini qo'llab-quvvatlaydi.

Asinxron runtime bog'liqligi yo'q, socket'ni ega tutmaydi. Xabarlar qabul qilingan baytlarni to'g'ridan-to'g'ri qarz olish (borrow) qiladi; kodlash (encoding) chaqiruvchi tomon tomonidan amalga oshirilgan `WireBuf` ga yoziladi, tarmoq qatlami uni to'g'ridan-to'g'ri puilli yuborish buferiga yozib, to'rt baytli uzunlik maydonini o'rinda qayta to'ldira oladi. Kadrash (framing) va birlashtirish tarmoq qatlami tomonidan boshqariladi; ushbu crate har bir kadrning bayt soni va parametrlar sonini tekshirishdan iborat.

Kengaytirilgan so'rovlar uchun `Parse` ning parametrlar OID, `Bind` ning parametr qiymatlari va format kodlari odatiy o'lchamlar uchun ichki (inline) shaklda saqlanadi (8 ta parametr, 2 ta format kodi); bu ro'yxatlar har bir xabar uchun yig'inda (heap) joy ajratishni talab qilmaydi. Faqat ichki sig'imni oshganda yig'inda joy ajratish ishga tushadi.

Ilova boshlash (startup) bosqichi v3.0 dan v3.2 gacha qo'llab-quvvatlanadi: `CancelRequest` va `BackendKeyData` ning kalit uzunligi siml (wire) uzunligidan tahlil qilinadi, v3.2 4 dan 256 baytli kalitlarni saqlay oladi. `PG19_PARAMETER_STATUS` PG 19 ilova boshlash tugashidan so'ng server hisobot berishi kerak bo'lgan standart parametrlarni ro'yxatiga oladi.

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
  // Ilova boshlash parametrlari builder'dan qarz olinadi; kodlash yakunlanishgacha jonli qolishi shart
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query va Sync ikki qo'shni xabar; parser bir xil bayt kesimdan ketma-ket chiqaradi
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Kengaytirilgan butun sonlar bir xil OID va big-endian ikkilik formatdan foydalanadi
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

To'liq namunani ko'rish uchun `examples/wire_round_trip.rs` ga murojaat qiling.

Dekodlash natijasi kiritma baytlardan qarz olinadi (borrow), shuning uchun keyingi tahlil qilinguncha oldingi xabar tashlanishi kerak.

### Autentifikatsiya

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Ishlab chiqarish muhitida validator pg_authid'dan olinadi
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Doimiy (fixed) nonce takrorlanadigan natijalarni ta'minlaydi; server `ServerExchange::random` ga o'tishi mumkin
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

To'liq namunani ko'rish uchun `examples/scram_handshake.rs` ga murojaat qiling.

## API

### Ishga tushirish va Old qism

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` dagi `secret` qarz olingan (borrowed) kesim bo'lib, uzunligi 4 dan 256 baytga cheklangan. Ilova boshlash parametrlari `user`, `database`, `options` va `application_name` aksesorsini ochib beradi.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokol versiya raqamlari; `SslRequest { direct }` to'g'ridan-to'g'ri TLS ulanishni belgilaydi, uning birinchi bayti TLS ClientHello bo'ladi.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 ishga tushirish muzokaralari parametrlari.
- `StartupParamBuilder`: `name\0value` parametrlar juftliklarini qo'shib biriktiradi; `StartupParam` uning bayt iteratori qarz olinadi (borrow).
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: umumiy `p` belgisi aniq (plain)/MD5 parol yoki SASL javob sifatida tahlil qilinadiganini yoki yo'qligini belgilaydi.

### Orqa qism

- `BeMessage`: barcha `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` ni o'z ichiga oladi.
- `ErrorResponse`: to'liq `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` maydonlari.
- `SqlState`: besh baytli SQLSTATE; odatiy holatlar bog'langan doimiy (associated constant) shaklida taqdim etiladi; jumladan operatsiya vaqtda tanish `25P04`, bo'sh (idle) operatsiya vaqtda tanish `25P03`, qulflar mavjud emas `55P03`, bo'sh (idle) sessiya vaqtda tanish `57P05`, operatsiya muvaffaqiyatsizligi `25P02`, o'zaro bog'liqlik (deadlock) `40P01`, hamda faol operatsiyada taqiqlangan amallar `25001`.
- `FieldDescription`: ustun nomi, jadval OID, xususiyat raqami, tur OID, kengligi, tur modifikatori va format; `new_array` bir o'lchamli massiv ustunini yaratadi, agar element turining massiv OID bo'lmasa `None` qaytaradi.

### Kodlash va Cheklovlar

- `WireBuf`: kodlash (encoding) uchun maqsad interfeysi; `Vec<u8>` default amalga oshiruvchi; tarmoq qatlami puilli yuborish buferi uchun ushbu interfeysni amalga oshirib, xabarlarni to'g'ridan-to'g'ri buferga yozishiga imkon beradi.
- `MAX_FRAME_LEN`: har bir kadr uchun default yuqori chegarasi 64 MiB; shu chegarani oshadigan e'lon qilingan uzunlik rad etiladi.
- `MAX_UNAUTH_FRAME_LEN`: autentifikatsiya yakunlanishgacha har bir kadr uchun yuqori chegara 16 KiB, autentifikatsiya qilinmagan ulanishlarning bufer ishlatishini kattalashtirishdan himoyalanish uchun.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parametrlar soni, natija ustunlari soni va massiv elementlari soni yuqori chegaralari.
- `MAX_SASL_METHOD`: yagona autentifikatsiya so'rovida e'lon qilingan SASL mexanizmlari soni yuqori chegarasi.
- `MAX_STARTUP_PACKET_LEN`: ilova boshlash paketi maksimal o'lchami, PostgreSQL'ning 10000 bayti bilan mos.

### Tur OID'lari va Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: skolyar va massiv OID lar orasidagi bitta (unified) chizmasi (mapping), to'g'ridan-to'g'ri `anydb_pg_err::OidMap` va `SqlType` dan qayta foydalaniladi, takroriy massiv OID jadvali yuritish shart emas; `typlen` o'zgarma (fixed-length) turlarini qamrab oladi, `cstring` uchun `-2`, `vector` uchun o'zgaruvchan (variable-length).
- `DynamicOidMap`: репликация оқимидаги `Type ('Y')` хабарига асосланиб, паблишердан динамик OIDларни олади; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ва `vector` учун OID ёки тип номи бўйича икки томонлама қидирувни қўллаб-қувватлайди.
- `encode_datum_text`, `encode_datum_binary`: бутун сонлар `itoa` орқали, сузиб келувчи нуқтали сонлар эса `zmij` орқали бевосита чиқиш буферига ёзилади.
- `encode_datum_typed`: устун типига қараб `inet` ва `cidr`нинг матн префикслари билан иккилик `is_cidr` белгисини ажратади; `timestamptz` матнига `+00` офсетини қўшади.
- `DecodeBuf`: матн ва иккилик форматларни декодлайди; матн ва байт қаторлари кириш маълумотларидан, `numeric`, эскейп қилинган `bytea`, `vector` ва иккилик `varbit` эса ички буфердан қарзга олинади.
- `bool`, бутун сонларнинг барча кенгликлари, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ва `numeric`ни қамраб олади.
- `pg_lsn` `Uint8`га, `varbit` матни эса `Text`га декодланади; иккаласи ҳам `Datum`да ўзига хос вариантга эга эмас.
- `timestamp`нинг `infinity` қиймати ҳамда кўп ўлчамли массивлар `Datum`нинг ифодалаш имконияти chegarasidan ошиб кетади; `Unsupported` хатоси қайтарилади.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: бир ўлчамли массивларнинг матн ва иккилик форматлари, ҳар бир элемент ўз декларацияланган типига мувофиқ алоҳида кодланади.
- `encode_record_binary`, `decode_record_binary`: аноним композит тип `record` (OID 2249)нинг иккилик майдонлар кетма-кетлиги; ҳар бир майдон юки ўз типига мувофиқ ўзгаришсиз сақланади, `text[]` каби массивлар ичма-ич жойлаштирилиши мумкин.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` массивининг (OID 2287) иккилик форматдаги кириш-чиқиши; массив сарлавҳаси ва ҳар бир элементнинг узунлиги бир хил ўлчамли структура орқали бир текис таҳлил қилинади.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: катта-эндли `I32`/`U32`дан фойдаланувчи `zerocopy` бир хил ўлчамли структуралар; массив ва композит `record` префикслари энди байт офсети орқали қўlda кесиб олинмайди.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` ва `unknown` учун стандарт OID константалари; `unknown` параметри матн ва иккилик форматларда ҳам матнга боғланади.

### SCRAM va MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` форматини таҳлил қилади, ҳосил қилади ва чиқаради.
- клиент ва сервер PBKDF2ни ижро этишдан олдин паролга SASLprep (RFC 4013) нормаллаштиришини қўллайди; нормаллаштириш мумкин бўлмаса, PostgreSQL хатти-ҳаракатига мувофиқ дастлабки байтларга қайтилади.
- `ServerExchange`: уч босқичли сервер қўл алышиш протоколи; `client_first` `server-first-message`ни қайтаради, `client_final` эса исботни текшириб, `server-final-message`ни қайтаради.
- `ClientExchange`: mijoz tomonida qo'lda bo'lish; `first`, `final_message`, `verify_server_final`.
- `md5_password`: эски PostgreSQLнинг `md5(md5(password || user) || salt)` жавобини ҳосил қилади.

### Mantiiqiy replikatsiya

- `ReplMsg`: `CopyBoth` оқимидаги `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ва `HotStandbyFeedback` (`'h'`); кодлашда ташқи `CopyData` белгиси ташлаб юборилади, `parse` ҳам шу юкни қабул қилади.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, шунингдек, v2 оқимли транзакциялари, v3даги `BeginPrepare ('b')`/икки босқичли тақдимот ва v4да қўшилган `StreamAbort`; `Prepare` ва `StreamPrepare` бир хил жойлашувга эга бўлиб, иккаласи ҳам `flag`дан бошланади. v2дан бошлаб оқимли транзакциялар `xid`ни `Message`/`Type`/`Relation` белгиси байтларидан кейин жойлаштиради ва `parse_in_stream`ни тақдим этади.
- `PgOutputVersion`: `V1`дан `V4`гача; `StreamAbort` v2/v3да фақат `xid` ва `subxid`ни, v4да эса `abort_lsn` ва `abort_time`ни ҳам олади; кодлаш ва декодлаш жойлашувни версияга қараб қатъий танлайди.
- `TupleData`, `TupleValue`, `OldTuple`: тўртта устун қиймати тури — `'n'`, `'u'`, `'t'` ва `'b'` — учун кадр байтларини нол-кўчирмасдан қарзга олади.
- `PgLsn`: `X/YYYYYYYY` шаклидаги ўн оллик кўринишни таҳлил қилади ва шакллантиради; `PG_EPOCH_UNIX_MICRO` ва `PG_EPOCH_UNIX_DAY` 2000-01-01 даврига нисбатан офсетларни тақдим этади.
