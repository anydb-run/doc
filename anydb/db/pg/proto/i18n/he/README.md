# anydb_pg_proto

ממיר קידוד/פירוק לפרוטוקול השדרה (wire) של PostgreSQL v3, מיושם כולו ב-Rust: תומך בהודעות צד קדמי וצד אחורי, בידוד SCRAM-SHA-256 דו-כיווני, בתצורות טקסט ובינאריות הפועלות עם `anydb_base::Datum`, וכן בממירי קידוד/פירוק `CopyBoth` ו-`pgoutput` v1–v4 לשכפול לוגי.

אין תלות בזמן ריצה א-סנכרוני, ואין אחיזת בעלות בסוקט. ההודעות שואבות ישירות את הבתים שהתקבלו; הקידוד נכתב ל-`WireBuf` שמיישם הצד הקורא, וניתן לשכבת הרשת לכתוב אותו ישירות לזיכרון מטמון משותף לשליחה ולמלא שם במקום את שדה האורך בן ארבעת הבתים. פירוק למסגרות ומיזוגן נעשים על ידי שכבת הרשת; הקרייט הזה מאמת רק את מספר הבתים ומספר הפרמטרים בכל מסגרת.

לשאילתות מורחבות, ה-OID של פרמטרי `Parse`, ערכי הפרמטרים והקודים של התצורה ב-`Bind` מאוחסנים באופן מקושר בגדלים נפוצים (8 פרמטרים ו-2 קודי תצורה); רשימות אלו אינן מקצות זיכרון בערימה עבור כל הודעה. הקצאה בערימה מתבצעת רק כשנעלמים מהקיבולת המקושרת.

שלב ההפעלה תומך בגרסאות v3.0 עד v3.2: אורך המפתח ב-`CancelRequest` וב-`BackendKeyData` נגזר מניתוח האורך ברשת; v3.2 מאפשר מפתח באורך 4 עד 256 בתים. `PG19_PARAMETER_STATUS` מציגה את הפרמטרים הסטנדרטיים שעליהם לדווח השרת לאחר השלמת הפעלת PG 19.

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
  // פרמטרי ההפעלה שואבים מה-builder; עליהם להישאר קיימים עד השלמת הקידוד
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ו-Sync הן שתי הודעות סמוכות; המנתח שואב אותן ברצף מאותו נתח בתים
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // מספרים שלמים מורחבים משתמשים ב-OID קבוע ובתצורה בינארית big-endian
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

תוצאות הפירוק שואבות מהבתים שנכנסו, ולכן יש לפנות את ההודעה הקודמת לפני הפירוק הבא.

### אימות

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // בסביבת ייצור, המאמת מגיע מ-pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // nonce קבוע מבטיח שחזוריות; השרת יכול לעבור ל-ServerExchange::random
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

## API

### אתחול וקצה לקוח

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; ב-`CancelRequest`, `secret` הוא נתח שאוב, באורך מוגבל ל-4 עד 256 בתים. פרמטרי ההפעלה חושפים גישה ל-`user`, `database`, `options` ו-`application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: מספרי גרסת הפרוטוקול; `SslRequest { direct }` מסמן חיבור TLS ישיר, ובראשו TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: פרמטרי משא ומתן התחלה של PG 19.
- `StartupParamBuilder`: מחבר זוגות פרמטרים בפורמט `name\0value`; `StartupParam` שואב מאיטרטור הבתים שלהם.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: קובע אם שדה ה-`p` המשותף יפורש כסיסמה בטקסט רגיל/MD5 או כתגובה SASL.

### קצה שרת

- `BeMessage`: כולל את כל `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone` ו-`CopyFail`.
- `ErrorResponse`: כולל את כל השדות `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE בן חמישה בתים; מצבים נפוצים מסופקים כתבניות קבועות קשורות; כוללים פג תוקף עסקה `25P04`, פג תוקף עסקה מנוחה `25P03`, נעילה לא זמינה `55P03`, פג תוקף מפגש מנוח `57P05`, כישלון עסקה `25P02`, מנע מת `40P01`, ופעולה אסורה בעסקה פעילה `25001`.
- `FieldDescription`: שם עמודה, OID של טבלה, מספר מאפיין, OID של סוג, רוחב, מתווה סוג ותצורה; `new_array` יוצרת עמודת מערך חד-ממדית ומחזירה `None` כאשר לסוג האלמנט אין OID של מערך.

### קידוד וגבולות

- `WireBuf`: ממשק יעד לקידוד; `Vec<u8>` היא היישום ברירת המחדל; שכבת הרשת יכולה ליישם אותו עבור זיכרון מטמון משותף לשליחה, וכן לכתוב הודעות ישירות אליו.
- `MAX_FRAME_LEN`: הגבול המרבי ברירת המחדל לכל מסגרת הוא 64 MiB; אורך מוצהר החורג מגבול זה יידחה.
- `MAX_UNAUTH_FRAME_LEN`: הגבול המרבי לכל מסגרת לפני השלמת האימות הוא 16 KiB, כדי למנוע מחיבורים שאינם מאומתים להגדיל את השימוש בזיכרון המטמון.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: הגבולות המרביים למספר הפרמטרים, למספר עמודות התוצאה ולמספר איברי המערך.
- `MAX_SASL_METHOD`: הגבול המרבי למספר מנגנוני ה-SASL המודיעים עליהם בבקשת אימות יחידה.
- `MAX_STARTUP_PACKET_LEN`: הגודל המרבי של חבילת ההפעלה, התואם ל-10000 הבתים של PostgreSQL.

### OIDs סוגים ו-Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: מיפוי אחיד בין OID של סוגים סקלריים ל-OID של מערכים, המשתמש ישירות ב-`anydb_pg_err::OidMap` וב-`SqlType` ללא צורך לתחזק טבלאות חוזרות של OID מערכים; `typlen` מטפל בסוגים בעלי אורך קבוע, `cstring` הוא `-2` ו-`vector` הוא בעל אורך משתנה.
- `DynamicOidMap`: לומד OID דינמי מהמפרסם על בסיס `Type ('Y')` בזרם ההעתקה; תומך בחיפוש דו־כיווני של `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ו־`vector` לפי OID או שם סוג.
- `encode_datum_text`, `encode_datum_binary`: מספרים שלמים נכתבים ישירות למחסון היציאה באמצעות `itoa`, ומספרים עם שבר עשרוני באמצעות `zmij`.
- `encode_datum_typed`: מבחין בין `inet` ל־`cidr` לפי סוג העמודה – קידומת טקסט ודגל `is_cidr` ביינרי; מוסיף היזון `+00` לטקסט `timestamptz`.
- `DecodeBuf`: פיענוח טקסט ובינרי; טקסט ומחרוזות בתים מושאלים מהקלט, ואילו `numeric`, `bytea` מוסתר, `vector` ו־`varbit` ביינרי מושאלים ממחסון פנימי.
- כולל `bool`, כל רוחבי המספרים השלמים, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ו־`numeric`.
- `pg_lsn` מפוענח ל־`Uint8`, `varbit` טקסט מפוענח ל־`Text`; לשני האלה אין וריאנט ייעודי ב־`Datum`.
- `infinity` ב־`timestamp` ומערכים רב־ממדיים נמצאים מחוץ לטווח הפרסומ של `Datum`; יוחזר שגיאת `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: פורמט טקסט ובינרי למערך חד־ממדי, קידוד לפי סוג המוצהר של כל אלמנט בנפרד.
- `encode_record_binary`, `decode_record_binary`: רצף שדות ביינרי לסוג המרוכב האנונימי `record` (OID 2249); תכולת כל שדה נשמרת כפי שהיא לפי סוגה, ומערכים כגון `text[]` ניתנים לקינון.
- `encode_record_array_binary`, `decode_record_array_binary`: מעבר בינרי הלוך־וחזור של מערך `_record` (OID 2287); כותרת המערך ואורך כל אלמנט מפוענחים באופן אחיד באמצעות מבנים בגודל קבוע.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: מבנים בגודל קבוע ב־`zerocopy` עם `I32`/`U32` בסדר בתים גדול; הקידומות של מערכים ורשומות מרוכבות אינן נחתכות עוד ידנית בהזזת בתים.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: קבועי OID סטנדרטיים ל־`record`, `_record` ו־`unknown`; פרמטר `unknown` מקושר לטקסט גם בפורמט טקסט וגם ביינרי.

### SCRAM ו־MD5

- `ServerSecret`: פיענוח, יצירה והדפסה של `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- גם הלקוח וגם השרת מיישמים נרמול SASLprep (RFC 4013) על הסיסמה לפני اجرای PBKDF2; אם הנרמול אינו ניתן לביצוע, חוזרים לבתים המקוריים, בהתאם להתנהגות PostgreSQL.
- `ServerExchange`: מנעול שרת בשלושה שלבים; `client_first` מחזיר `server-first-message`, ו־`client_final` מאמת את ההוכחה ומחזיר `server-final-message`.
- `ClientExchange`: לידוק צד־לקוח; `first`, `final_message`, `verify_server_final`.
- `md5_password`: יצירת תגובת `md5(md5(password || user) || salt)` בסגנון PostgreSQL לגרסאות הקודמות.

### שכפול לוגי

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ו־`HotStandbyFeedback` (`'h'`) על זרם `CopyBoth`; בזמן קידוד מושמט תג `CopyData` חיצוני, ו־`parse` מקבל גם כן את התכולה הזו.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, וכן עסקאות זרם ב־v2, `BeginPrepare ('b')`/המסירה הדו־שלבית ב־v3 ו־`StreamAbort` הרחבה ב־v4; `Prepare` ו־`StreamPrepare` שותפים באותו פריקדון, שניהם פותחים ב־`flag`. החל מ־v2, עסקאות זרם מציבות את `xid` מיד אחרי תגי `Message`/`Type`/`Relation`, וזמינה פונקציית `parse_in_stream`.
- `PgOutputVersion`: מ־`V1` עד `V4`; `StreamAbort` ב־v2/v3 נושא רק `xid` ו־`subxid`, וב־v4 נוספו `abort_lsn` ו־`abort_time`; קידוד ופיענוח בוחרים את הפרקדון בהתאם לגרסה בצורה מדויקת.
- `TupleData`, `TupleValue`, `OldTuple`: השאלה ללא העתקה של בתים של פריימים עבור ארבעת סוגי ערכי־עמודה: `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: תצוגה ופיענוח של `X/YYYYYYYY` בבסיס 16; `PG_EPOCH_UNIX_MICRO` ו־`PG_EPOCH_UNIX_DAY` מספקים היזון יחסי ל־2000-01-01.
