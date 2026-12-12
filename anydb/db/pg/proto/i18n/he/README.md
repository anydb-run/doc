# anydb_pg_proto

מקודד-מפענח ב-Rust טהורה לפרוטוקול ה-wire של PostgreSQL v3: הודעות front-end ו-backend, ידור הדדי SCRAM-SHA-256, התאמה לפורמטים הטקסטואליים והבינאריים של `anydb_base::Datum`, וכן קידוד ופיענוח של `CopyBoth` ושל `pgoutput` v1–v4 הנדרשים להעתקה לוגית.

אינו תלוי בזמן ריצה אסינכרוני ואינו מחזיק socket. ההודעות שואבות ישירות מהבתים שהתקבלו; הקידוד נכתב ל-`WireBuf` שמיישם הקורא, כך ששכבת הרשת יכולה לכתוב ישירות לגושי שליחה מאוגמים ולמלא במקום את אורך בן-4 הבתים. פיצול וצמידת חבילות מופעלים בידי שכבת הרשת; ה-crate הזה בודק רק את מספר הבתים בכל פריים יחיד ואת מספר הפרמטרים.

OID של פרמטרי `Parse` בשאילתות מורחבות, ערכי פרמטרי `Bind` וקודי הפורמט מאוחסנים באופן inline במידות נפוצות (8 פרמטרים ו-2 קודי פורמט), ולכן לא מוקצה זיכרון heap נפרד לכל רשימה כזו בכל הודעה; רק כאשר חורגים מהקיבולת ה-inline חוזרים ל-heap.

בשלב ההפעלה נתמכות גרסאות v3.0 עד v3.2: אורך המפתח של `CancelRequest` ושל `BackendKeyData` נקרא לפי האורך בסטרימה; ב-v3.2 ניתן לשאת מפתח באורך 4 עד 256 בתים. `PG19_PARAMETER_STATUS` מגדיר את הפרמטרים הסטנדרטיים שיש להחזיר לאחר השלמת הפעלת PG 19.

## שימוש

### הודעות ופריימים

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // פרמטרי ההפעלה שואבים מ-builder; יש להשאיר אותם בחיים עד השלמת הקידוד
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // שאילתה ו-Sync הן שתי הודעות סמוכות; המפענח שואב אותן ברצף מאותו מקטע בתים
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // מספרים שלמים מורחבים משתמשים ב-OID קבוע ובפורמט בינארי big-endian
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

לדוגמה מלאה, ראו `examples/wire_round_trip.rs`.

תוצאות הפיענוח שואבות מהבתים הקלטתיים, ולכן יש לזרוק את ההודעה הקודמת לפני הפיענוח הבא.

### אימות

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // בפריסה בפועל, verifier מגיע מ-pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // nonce קבוע מקל על שחזור; השרת יכול להחליף ב-ServerExchange::random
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

לדוגמה מלאה, ראו `examples/scram_handshake.rs`.

## ממשקים

### הפעלה ו-front-end

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; ה-`secret` של `CancelRequest` הוא slice שאוב, והאורך מוגבל ל-4 עד 256 בתים. פרמטרי ההפעלה מספקים גישה ל-`user`, `database`, `options` ו-`application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: גרסאות הפרוטוקול; `SslRequest { direct }` מסמן חיבור TLS ישיר שבו הבית הראשון הוא כבר TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: פרמטרי משא ומתן ההפעלה של PG 19.
- `StartupParamBuilder`: מחבר זוגות פרמטרים בפורמט `name\0value`; `StartupParam` שואב מהם באמצעות iterator על הבתים.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: קובע אם התווית `p` המשותפת תועבר לפי סיסמה בטקסט רגיל/MD5 או לפי תגובת SASL.

### backend

- `BeMessage`: כל ה-`Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: כל השדות `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE בן חמישה בתים; תנאים נפוצים מסופקים כקבועים מקושרים; כוללים פג תוקף עסקה `25P04`, פג תוקף עסקה פסיבית `25P03`, נעילה לא זמינה `55P03`, פג תוקף מפגש פסיבי `57P05`, עסקה כושלת `25P02`, deadlock `40P01` ואיסור פעולה בתוך עסקה פעילה `25001`.
- `FieldDescription`: שם עמודה, OID של טבלה, מספר אטריבוט, OID של סוג, רוחב, type-modifier ופורמט; `new_array` יוצר עמודת מערך חד-ממדית, ומחזיר `None` כאשר לסוג האלמנטים אין OID של מערך.

### קידוד ומגבלות

- `WireBuf`: ממשק יעד לקידוד; `Vec<u8>` היא היישום המוגדר כברירת מחדל. שכבת הרשת יכולה ליישם אותו עבור גושי שליחה מאוגמים, וכך לכתוב הודעות ישירות לגושים אלה.
- `MAX_FRAME_LEN`: הגבול העליון המוגדר כברירת מחדל לפריים יחיד הוא 64 MiB; אורך מוגדר החורג מהגבול יידחה.
- `MAX_UNAUTH_FRAME_LEN`: הגבול העליון לפריים יחיד לפני השלמת האימות הוא 16 KiB, כדי למנוע הגדלה מופרזת של החוצץ במפגשים לא-מאומתים.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: הגבולות העליונים למספר הפרמטרים, עמודות התוצאה ואיברי המערך.
- `MAX_SASL_METHOD`: הגבול העליון למספר מנגנוני ה-SASL המודעים עליהם בבקשת אימות יחידה.
- `MAX_STARTUP_PACKET_LEN`: הגבול העליון לחבילת ההתחלה, תואם ל־10,000 בתים ב־PostgreSQL.

### סוגי OID ו־Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: מיפוי מאוחד של OID סקלריים ו־OID של מערכים, המשתמש ישירות ב־`anydb_pg_err::OidMap` וב־`SqlType`, ללא טיפול בטבלאות חוזרות של OID מערכים; `typlen` מכסה סוגים בעלי רוחב קבוע, `cstring` הוא `-2`, ו־`vector` הוא בעל אורך משתנה.
- `DynamicOidMap`: לומד OID דינמיים של צד המפרסם לפי `Type ('Y')` בזרם ההעתקה, ומאפשר חיפוש דו־כיווני לפי OID או שם סוג עבור `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ו־`vector`.
- `encode_datum_text`, `encode_datum_binary`: מספרים שלמים נכתבים באמצעות `itoa` ומספרים עשרוניים באמצעות `zmij` ישירות לזיכרון המטמון של הפלט.
- `encode_datum_typed`: מבחין לפי סוג העמודה בין קידמת הטקסט של `inet` לבין דגל ה־`is_cidr` בבנארי של `cidr`; לטקסט של `timestamptz` נוספת הסחת `+00`.
- `DecodeBuf`: פענוח טקסט ובנארי; הטקסט ומחרוזות הבתים שואבים מהקלט, ואילו `numeric`, `bytea` לאחר אסקייפ, `vector` ו־`varbit` בנארי שואבים מזיכרון מטמון פנימי.
- מכסה את `bool`, את כל רוחבי המספרים השלמים, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ו־`numeric`.
- `pg_lsn` מפוענח ל־`Uint8`, ו־`varbit` בטקסט מפוענח ל־`Text`; לשניהם אין וריאנטים נפרדים ב־`Datum`.
- `infinity` של `timestamp` ומערכים רב־ממדיים אינם בתחום ההצגה של `Datum`, ולכן מוחזרת שגיאת `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: פורמטים טקסטואליים ובנאריים של מערך חד־ממדי, קידוד איבר־איבר לפי הסוג המוכרז.
- `encode_record_binary`, `decode_record_binary`: רצף שדות בנארי של `record` מורכב אנונימי (OID 2249); העומס של כל שדה נשמר כמות שהוא לפי סוגו, וניתן לשבץ מערכים כמו `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: העברה דו־כיוונית בנארית של מערך `_record` (OID 2287); ראש המערך ואורך כל איבר מנותחים באמצעות מבנה בעל אורך קבוע.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: מבנים קבועי־אורך של `zerocopy`, המשתמשים ב־`I32`/`U32` גדול־סדר; הקידומות של מערכים ושל רשומות מורכבות אינן נחתכות עוד ידנית לפי הזזה בבתים.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: קבועי OID התקניים של `record`, `_record` ו־`unknown`; פרמטרים מסוג `unknown` מקושרים כטקסט הן בפורמט הטקסטואלי והן בפורמט הבנארי.

### SCRAM ו־MD5

- `ServerSecret`: פענוח, יצירה והוצאת `SCRAM-SHA-256$<מספר איטרציות>:<מלח>$<StoredKey>:<ServerKey>`.
- הלקוח והשרת חלים SASLprep (RFC 4013) על הסיסמה לפני PBKDF2; כאשר אינו ניתן לנרמול, הם חוזרים לבתים המקוריים, בהתאם ל־PostgreSQL.
- `ServerExchange`: בר־שלום תלת־שלבי של השרת; `client_first` מחזיר את `server-first-message`, ו־`client_final` מאמת את ההוכחה ומחזיר את `server-final-message`.
- `ClientExchange`: בר־שלום של הלקוח; `first`, `final_message`, `verify_server_final`.
- `md5_password`: יצירת תגובה בסגנון הישן של PostgreSQL: `md5(md5(password || user) || salt)`.

### העתקה לוגית

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ו־`HotStandbyFeedback` (`'h'`) בזרם `CopyBoth`; בעת הקידוד אין תגית `CopyData` חיצונית, ו־`parse` מקבל אף הוא את העומס שלה.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, וכן עסקאות בזרם ב־v2, `BeginPrepare ('b')` / דו־שלבי ב־v3 ו־`StreamAbort` מורחב ב־v4; `Prepare` ו־`StreamPrepare` בעלי אותו פריסה, שניהם פותחים ב־`flag`. החל מ־v2, בעסקאות בזרם מופיע `xid` מיד אחרי בתם התגית של `Message`/`Type`/`Relation`, וסופק `parse_in_stream`.
- `PgOutputVersion`: מ־`V1` עד `V4`; `StreamAbort` ב־v2/v3 מכיל רק `xid` ו־`subxid`, ב־v4 נוספו `abort_lsn` ו־`abort_time`; הקידוד והפענוח בוחרים בפריסה בהתאם לגרסה.
- `TupleData`, `TupleValue`, `OldTuple`: ארבעה סוגי ערכי עמודה `'n'`, `'u'`, `'t'`, `'b'` — הלוואה ללא העתקה של בייטי המסגרת.
- `PgLsn`: הצגה וניתוח תריסריים של `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` ו־`PG_EPOCH_UNIX_DAY` מספקים את סטיית העידן של 2000-01-01.
