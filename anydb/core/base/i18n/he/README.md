# anydb_base

סוגי הבסיס המשותפים לכל השכבות של anydb: מזהי טננטים ואובייקטים, סימני הרשאה, טווחי מפתחות, חותמות גרסה, מספרים ב־PostgreSQL, `Datum` ללא העתקה, מקטעים זעירים בטור וטיפול אחיד בשגיאות.

הוא תלוי רק ב־`anydb_int` ואינו מבצע IO. השכבות העליונות משתמשות בו לתיאור בידוד טננטים, גבולות מרחב מפתחות, סוגים מקוונים וסמנטיקת כשל.

`OwnedDatum`, `SqlDecimal` וסוגי החותמות משמשים בו־זמנית במנוע ה־SQL, בקידוד השורות של `core/tuple` ובמסלול הפענוח של `kv/tikv`. לכן, הדקדקיות הגבוהה במספרים עשרוניים והתלות בזמן נשמרים כמשאב משותף ברמת ה־crate, ללא פיצול התכונות לפי ניב SQL.

## שימוש

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // הטננט מספר 0 שמור לספריית המערכת; טננטים עסקיים חייבים להיות שונים מאפס.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // טווח חצי־פתוח [prefix, strinc(prefix))؛ קידומת המורכבת כולה מ־0xFF משתרעת עד סוף מרחב המפתחות.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // המספרים מסוג PostgreSQL numeric תומכים ב־NaN ובאינסוף חיובי ושלילי.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // מקטעים זעירים בטור שומרים עמודות ברוחב קבוע ומשתמשים במפת סיביות נפרדת כדי לתעד ערכים ריקים.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## ממשקים

### מזהים והרשאות

- `TenantId`: מזהה טננט מסוג `u64`؛ `SYS` שווה 0 ושמור לספריית המערכת؛ `check_user` מסרב לטננטים מערכתיים.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: מזהים של ארבע רמות מרחבי שם ואובייקטים בספרייה (`ScopeId` משמש לבידוד מקדים של תבניות משותפות במצב A, ו־`ColId` משמש גם כ־Fory Tag ID).
- `RoleScope`: היקף הניהול של תפקיד — `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`؛ הגדרה ייחודית בכל המחסן؛ `to_u8` / `from_u8` משמשים לקידוד ולפענוח מטא־נתונים.
- `StorageEpoch`: דור אחסון؛ `advance` משמש לקיצוץ בזמן O(1) וליידול משימות ישנות.
- `PrivFlag`: סימני הרשאה `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`؛ תומכים בפעולות בינאריות ובשילוב `ALL`.

### היררכיית אחסון

- `StorageTier`: `Hot`, `Hybrid`, `Cold`؛ המסלול החם ברירת המחדל `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: היררכיית ההעתקה ומדיניות הכתיבה של `Copy`؛ `HOT_ONLY` היא ברירת המחדל ללא עלות؛ `is_hot_only` ו־`allows_write` הן `const fn`؛ `Cold` או `ReadOnly` — שניהם מסרבים כתיבה.

### טווחי מפתחות

- `KeyBound`: שלושה סוגי קצוות — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: טווח חצי־פתוח `[begin, end)`؛ מספק `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` ו־`fingerprint`.
- `strinc`: המפתח הבא מיד לאחר הקידומת؛ קידומת ריקה או קידומת המורכבת כולה מ־`0xFF` מחזירה `None`.

### גרסאות ומרחב מפתחות

- `Tso`: אורקל תזמון חד־כיווני בן 64 סיביות המוקצה על־ידי TiKV PD (46 סיביות עליונות למילישניות פיזיות + 18 סיביות תחתונות למספרה לוגית)؛ מספק `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: מזהה keyspace של אשכול ב־24 סיביות לאימות TiKV API v2 (הגבול העליון `MAX_KEYSPACE_ID = 0x00FF_FFFF`)؛ `api_v2_prefix` מוציא 4 בתים `[b'x', b2, b1, b0]`؛ `api_v2_upper_bound` נותן גבול עליון בלעדי؛ ה־keyspace האחרון מחזיר `[b'y']` כדי להתאים לכלל TiKV של `end_key` שאינו ריק.
- `KeyPrefix`: קידומת מפתח פיזית המאוחסנת בצורה מוטמעת במחסן (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`)؛ מספק `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` ו־`range`.
- `RootScope`: תחום בידוד שורש ברמת אשכול TiKV, הכולל `Default` (`"anydb"`), `Named` (נבנה באמצעות `named` ומאמת שאינו ריק ואינו מכיל `'/'`) ו־`Id(KeyspaceId)`.

### מספרים וסוגים

- `PgNumeric`: מספרים עשרוניים מוגבלים לצד `NaN`, `Infinity` ו־`-Infinity`； הסידור עוקב אחר PostgreSQL؛ תומך בניתוח, בפורמט ובעיגול חצי־מרוחק מאפס.
- `SqlType`: סוגים מובנים של PostgreSQL 19, סוגים מורחבים ללא סימן וברוחב גבוה (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), וכן `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` של MariaDB ו־Oracle؛ `oid` / `from_oid` — מיפוי דו־כיווני؛ סוגים מורחבים מספקים גם מיפוי ישיר והפוך של מזהי מערכים.
- `OidMap`: מפת OID מקורית של PostgreSQL וטווח הרחבה קבוע `EXT_BASE`.

### מודל נתונים

- `Datum<'a>`: הלין של טקסט, בתים ומספרים, לפענוח ללא העתקה； כולל גם `Date` (ימים מתקופת Unix), `Time` / `TimeTz` (מיקרושניות), `Interval`, `Vector`, `Oid` ו־`Jsonb`.
- `OwnedDatum`: בעלות על טקסט, בתים ומערכים, עם אפשרות להלווה מחדש כ־`Datum`.
- `PgInterval`: ייצוג משולש של `interval` ב־PostgreSQL — חודשים, ימים ומיקרושניות؛ החודשים והימים הם גדלים לוחיים ולא פרקי זמן קבועים.
- `RowSlice<'a>`: שורה המוטמעת בתוך `SmallVec` וכוללת 16 ערכים.
- `BatchChunk`: ממשק זמני לעמודות ברוחב קבוע, מפת סיביות לערכים ריקים ו־`SelVec` לבחירת שורות פעילות; `SelVec` תומך בבחירה מלאה ובמסכות סיביות.

### פג תוקף

- `TimeoutKind`: חמישה סוגי פג תוקף: לפקודה, לעסקה, לחוסר פעילות בתוך עסקה, להמתנה לנעילה ולחוסר פעילות במושב. `sqlstate` ו־`message` תואמים ל־SQLSTATE ולטקסט המקורי של PostgreSQL 19, ו־`is_fatal` מבדיל בין `ERROR` ל־`FATAL`.
- `TimeoutCeiling`: גבול עליון מחייב שיכול להיות מוגדר ברמת הלקוח, מסד הנתונים או התפקיד. `strict_multi_tenant` קובע את הערך המוגדר מראש לבידול בין לקוחות רבים; `0` משמעו שאין הגבלה ברמה זו. `validate_child` דוחה תצורה ברמה ילדה שהיא מקלה יותר מן הרמה האב, ו־`validate_explicit_set` דוחה גם ערכים החורגים מהגבול וגם `0` מוגדר במפורש כאשר הרמה האב אינה אפס (ובמקום זאת משתמשים ב־`RESET` כדי לרשת את הערך). `clamp_to` מכווץ בזמן הרצה תצורה קיימת בהתאם לרמה האב.
- `TimeoutCfg`: ערכי פג התוקף שביקש המושב; `0` משמעו שלא התבקש פג תוקף, ואין אפשרות לעקוף כל גבול עליון שאינו אפס.
- `EffectiveTimeout`: `resolve` בוחר את הערך הקטן ביותר שאינו אפס מבין הבקשה של המושב והרמות של הלקוח, מסד הנתונים והתפקיד. `lock_ttl_cap_ms` נקבע אך ורק על ידי שלוש הרמות האחרונות, ואין גבול עליון גלובלי ברמת התהליך.
- `resolve_conn_limit`: בוחר את הגבול התקף הנמוך ביותר מבין שלוש הרמות של הלקוח, מסד הנתונים והתפקיד. `0` ומספרים שליליים משמעם שאין הגבלה ברמה זו או שיש לרשת את הערך; אם אף אחת משלוש הרמות אינה מגדירה גבול, מוחזר `0`.
- `TimeoutBudget`: שלוש קבוצות של זמני פקיעה מסוג `Instant` לפקודות, לעסקאות ולנעילות. הוא מספק את `effective_deadline`, `remaining_ms`, `remaining_dur` ו־`expired_kind`; במקרה של שוויון יש לנעילות עדיפות, ופג תוקף של עסקאה מדווח תחילה משום שהוא מסווג כ־`FATAL`.

### שגיאות וכלים

- `Error`: שגיאה מסווגת; `sqlstate` מתאים ל־SQLSTATE של PostgreSQL, `is_retryable` מסמן התנגשויות שניתן לנסות שוב, ו־`to_pg_diag` ממיר אותן לנתונים אבחוניים מקוונים.
- `PgDiag`: מתאים את השדות `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` של `ErrorResponse` בגרסה v3 של PostgreSQL, ומספק את `with_detail`, `with_hint`, `with_position`, `with_object` וכן בוני מקרים לשגיאות נפוצות.
- `pg_err`: 269 קבועי SQLSTATE ו־3603 תבניות שגיאות שנוצרו על ידי `tool/pgErrSync.js` מתוך PostgreSQL 19; `lookup_errmsg_sqlstate` מתאים את המסר לפי קטעים מילוליים ומחזיר את SQLSTATE המתאים.
- `Result<T>`: שם נרדף לתוצאה שתמיד משתמשת ב־`Error`.
- `crc32`, `now_us`: סיכום בדיקת תקפות ומונה זמן בגסות של מיקרושניות.
