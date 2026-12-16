# anydb_pg_proto

קודק Rust טהור לפרוטוקול הקו PostgreSQL v3: הודעות front-end ו־back-end, מלאפ־יד SCRAM-SHA-256 דו־כיווני, פורמטים טקסטואליים ו־בינאריים המשולבים עם `anydb_base::Datum`, וקודקים `CopyBoth` ו־`pgoutput` בגרסאות v1–v4 לרפליקציה לוגית.

ללא תלות ב־async runtime, ללא אחיזה בשקת. ההודעות מלוות את הבייטים שהתקבלו ישירות; הקידוד כותב ל־`WireBuf` שממומש על ידי הקורא, אשר שכבת הרשת יכולה לכתוב בו ישירות ל־pooled send buffers ולהשלים את אורך ארבעת הבייטים במקום. פריימינג ואיחוד מטפלים בהם שכבת הרשת; קרייט זה מאמת בלבד את ספירת הבייטים לפריים ואת ספירת הפרמטרים.

בשאיפות מורחבות, OIDs של פרמטרים ב־`Parse`, ערכי פרמטרים ב־`Bind`, וקודי פורמט נשמרים inline עד גודלים שכיחים (8 פרמטרים, 2 קודי פורמט); לא מתבצעת אלוקציה ב־heap לכל רשימה בהודעה. אלוקציה ב־heap מתרחשת רק כשקיבולת ה־inline נעלמת.

שלב ההתחלה תומך מ־v3.0 ועד v3.2: אורך המפתח ל־`CancelRequest` ול־`BackendKeyData` נפרס מגודל ה־on-wire, ו־v3.2 יכול לשאת מפתחות באורך 4 עד 256 בייטים. `PG19_PARAMETER_STATUS` מפרט את הפרמטרים הסטנדרטיים ששרת אמור לדווח עליהם לאחר השלמת התחלת PG 19.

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
  // פרמטרי התחלה מלווים מה־builder; עליהם להישאר חיים עד שהקידוד הושלם
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ו־Sync הן שתי הודעות סמוכות; הפרסר חולץ אותן בסדר מה־byte slice זהה
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // מספרים מורחבים משתמשים ב־OID קבוע ובפורמט בינארי big-endian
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

ראו `examples/wire_round_trip.rs` לדוגמה מלאה.

תוצאות הפרשור משאילות מבייטים הכניסה, לכן יש להשמיט את ההודעה הקודמת לפני פירוש ההודעה הבאה.

### אימות

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // בייצור, המאייד מגיע מ-pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // נונס קבוע שומר על שחזוריות; שרתים יכולים להחליף ל-ServerExchange::random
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

ראו `examples/scram_handshake.rs` לדוגמה מלאה.

## ממשק תכנות

### אתחול וקצה לקוח

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; השדה `secret` ב-`CancelRequest` הוא חיתוך מושאל עם הגבלת אורך של 4 עד 256 בתים. פרמטרי ההתחלה חושפים גישה ל-`user`, `database`, `options` ו-`application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: מספרי גרסת הפרוטוקול; `SslRequest { direct }` מסמן חיבור TLS ישיר שבו הבית הראשון הוא TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: פרמטרי משא ומתן התחלה של PG 19.
- `StartupParamBuilder`: מחבר זוגות פרמטרים של `name\0value`; `StartupParam` משאיל את מונה הבית שלו.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: קובע האם סימון ה-`p` השותף נפרש כסיסמה רגילה/MD5 או כתגובת SASL.

### קצה שרת

- `BeMessage`: כל: `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: שדות מלאים של `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE באורך חמישה תווים; תנאים נפוצים זמינים כקבועים מותאמים (associated constants); כולל עיתוי עסקה `25P04`, עיתוי המתנה בתוך עסקה `25P03`, נעיל לא זמין `55P03`, עיתוי סשן פסיבי `57P05`, עסקה כושלת `25P02`, סתירה (deadlock) `40P01`, ופעולה אסורה בעסקה פעילה `25001`.
- `FieldDescription`: שם עמודה, OID טבלה, מונה שדה, OID סוג, רוחב, מופע סוג, ופורמט; `new_array` מייצר עמודה במערך חד-ממדי, ומחזיר `None` כאשר לסוג האלמנט אין OID מערך.

### קידוד וגבולות

- `WireBuf`: ממשק יעד לקידוד; `Vec<u8>` הוא ההתאמה ברירת המחדל; שכבת הרשת יכולה להממש אותו עבור מרווחי שליחה מנוהלים (pooled send buffers) כדי לכתוב הודעות ישירות אל המרווח.
- `MAX_FRAME_LEN`: מגבלת פריים ברירת המחדל של 64 MiB; אורך מוצהר העולה על הגבילה יידחה.
- `MAX_UNAUTH_FRAME_LEN`: מגבלת פריים של 16 KiB לפני השלמת הזיהוי, למניעת הגברה של שימוש במרווחי זיכרון על ידי חיבורים ללא זיהוי.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: גבולות עליונים על מספר פרמטרים, מספר עמודות תוצאה, ומספר אלמני מערך.
- `MAX_SASL_METHOD`: גבילה עליונה למספר מנגנוני SASL המוצעים בבקשת זיהוי יחידה.
- `MAX_STARTUP_PACKET_LEN`: גודל חבילת הפעלה (startup packet) מקסימלי, תואם ל-10000 בתים ב-PostgreSQL.

### OIDs סוגים ו-Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: מיפוי מאוחד בין OIDs של סוגים בסיסיים (scalar) וסוגי מערכות, המחדיש ישירות את `anydb_pg_err::OidMap` ו-`SqlType` ללא תחזוקת טבלת OIDs של מערכות כפולה; `typlen` מכסה סוגים בעומק קבוע, `cstring` הוא `-2`, ו-`vector` הוא בעל אורך משתנה.
- `DynamicOidMap`: לומד OIDs דינמיים מהמופרס (publisher) על בסיס `Type ('Y')` בזרם הרפליקציה; תומך בחיפוש דו-כיווני לפי OID או שם סוג עבור `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, ו-`vector`.
- `encode_datum_text`, `encode_datum_binary`: מספרים שלמים נכתבים באמצעות `itoa` ושברים באמצעות `zmij` ישירות למתח הפלט.
- `encode_datum_typed`: מבחין בין הקידומת הטקסטואלית ובין דגל `is_cidr` הבינארי של `inet` ו־`cidr` בהתאם לסוג העמודה; מוסיף הזזה `+00` לטקסט של `timestamptz`.
- `DecodeBuf`: פיענוח טקסטואלי ובינארי; מחרוזות טקסט ומחרוזות בתים נשאילות מהקלט, בעוד ש־`numeric`, `bytea` מוצפן, `vector` ו־`varbit` בינארי נשאילים ממיתח פנימי.
- כולל `bool`, כל רוחבי המספרים השלמים, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ו־`numeric`.
- `pg_lsn` מפוענח ל־`Uint8` וטקסט של `varbit` מפוענח ל־`Text`; לשניין אין וריאנט ייעודי ב־`Datum`.
- `infinity` עבור `timestamp` ומערכים רב־ממדיים נמצאים מעבר לטווח הביטוי של `Datum`; מוחזר שגיאת `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: פורמטים טקסטואליים ובינאריים למערכים חד־ממדיים, כשכל רכיב מקודן בהתאם לסוגו המוגדר.
- `encode_record_binary`, `decode_record_binary`: רצף שדות בינארי עבור `record` מרוכב אנונימי (OID 2249); תגובות השדות נשמרות כמות שהן לפי סוגן, ומערכים כמו `text[]` יכולים להיות מקוננים.
- `encode_record_array_binary`, `decode_record_array_binary`: מסלול הלוך־חזור בינארי למערכי `_record` (OID 2287); כותרת המערך ואורך כל רכיב נקראים באופן אחיד באמצעות סטרקט בעל גודל קבוע.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: סטרקטים בעלי גודל קבוע בגישת `zerocopy` המשתמשים ב־`I32`/`U32` בתבנית big-endian; הקידמות של מערכים ורשומות מרוכבות אינן עוד נקטעות ידנית לפי סימן בתים.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: קבועי OID סטנדרטיים עבור `record`, `_record` ו־`unknown`; פרמטרים מסוג `unknown` נקשרים כטקסט הן בפורמט הטקסטואלי והן בבינארי.

### SCRAM ו־MD5

- `ServerSecret`: פירוש, יצירה והפקה של `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- גם הלקוח וגם השרת יוצרים SASLprep (RFC 4013) על הסיסמה לפני PBKDF2; אם לא ניתן לבצע נרמול, נעשה שימוש בסימן הבתים הגסים, בהתאם למדיניות PostgreSQL.
- `ServerExchange`: לידוק צד־שרת בתלת־שלבים; `client_first` מחזיר `server-first-message`, ו־`client_final` מאמת את ההוכחה ומחזיר `server-final-message`.
- `ClientExchange`: לידוק צד־לקוח; `first`, `final_message`, `verify_server_final`.
- `md5_password`: יוצר את תשובת ה-PostgreSQL המיושנת `md5(md5(password || user) || salt)`.

### שכפול לוגי

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), ו-`HotStandbyFeedback` (`'h'`) על זרם `CopyBoth`; הקידוד שותה את סמן `CopyData` החיצוני, ו-`parse` מקבלת גם כן את תכולת ההודעה.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, וכן תהליכי זרימה ב-v2, `BeginPrepare ('b')`/שני-שלבים ב-v3, ו-`StreamAbort` מורחב ב-v4; `Prepare` ו-`StreamPrepare` משתפים את אותו סידור, שניהם מתחילים ב-`flag`. מ-v2 ואילך, תהליכי זרימה מציבים את `xid` מיד אחרי סמן הבייט של `Message`/`Type`/`Relation`, ו-`parse_in_stream` מופיע בהיצע.
- `PgOutputVersion`: `V1` עד `V4`; `StreamAbort` נושא רק `xid` ו-`subxid` ב-v2/v3, ב-v4 נוספים `abort_lsn` ו-`abort_time`; הקידוד והפיעוד בוחרים את הסידור לפי הגרסה בצורה מחמירה.
- `TupleData`, `TupleValue`, `OldTuple`: הלוואה ללא העתקה של בתים מסגרה עבור ארבעת סוגי ערכי העמודות `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: תצוגה וניתוח להקסדצימלי של `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` ו-`PG_EPOCH_UNIX_DAY` מספקים הסרקות ממוקד האפס 2000-01-01.
