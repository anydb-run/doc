# anydb_base

סוגים יסודיים המשותפים לכל השכבות ב-anydb: מזהי ארגונים ואובייקטים, ביטי הרשאות, טווחי מפתחות, חותמות גרסה, מספרים עשרוניים של PostgreSQL, `Datum` ללא העתקה, מיקרו-חבילות עמודתיות ושגיאות מאוחדות.

הוא תלוי רק ב-`anydb_int` ואינו מבצע קלט/פלט. השכבות העליונות משתמשות בו כדי לתאר בידוד ארגונים, גבולות מרחב מפתחות, סוגי חוט וסמנטיקת כשל.

`OwnedDatum`, `SqlDecimal` וסוגי תווך־זמן נעשים בהם שימוש במקביל על ידי מנוע ה-SQL, קידוד השורות ב-`core/tuple` ונתיב הפיענוח ב-`kv/tikv`. לכן תלותיות המספרים העשרוניים בדיוק גבוה והזמן נשארות משותפות ברמת הקרט ואינן מפוצלות לפי מאפיינים לכל דיאלקט SQL.

## שימוש

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // ארגון 0 שמור לקטלוג המערכת; ארגונים עסקיים חייבים להיות שונים מאפס.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // טווח חצי-פתוח [prefix, strinc(prefix)); קידומת של 0xFF מלאה מתרחבת עד סוף מרחב המפתחות.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // מספר עשרוני של PostgreSQL תומך ב-NaN ובאינסופיות חיובית/שלילית.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // מיקרו-חבילות עמודתיות מאחסנות עמודות ברוחב קבוע ומשתמשות בביטמאפ נפרד לתעד ערכים ריקים.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## ממשק

### זהות והרשאות

- `OrgId`: מזהה ארגון מסוג `u64`; `SYS` הוא 0 ושמור לקטלוג המערכת. `check_user` דוחה את ארגון המערכת.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: מזהי מרחב־שם ובקטלוג בארבעה רבדים (`ScopeId` מספק בידוד מוביל לתבניות משותפות של Mode A; `ColId` משמש גם כמזהה תג Fory).
- `RoleSpace`: תפואה ניהולית של תפקיד — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. זוהי ההגדרה היחידה בכל המאגר; `to_u8` / `from_u8` מופיעים לקידוד ולפיענוח מטא־נתונים.
- `StorageEpoch`: דור האחסון. `advance` משמש לקיצור בעלות O(1) ולבידוד משימות מיושנות.
- `PrivFlag`: ביטי הרשאות עבור `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` ו-`MAINTAIN`, עם תמיכה בפעולות ביטים ובשילוב `ALL`.

### שכבות אחסון

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; הנתיב החם מוגדר ברירת מחדל ל-`Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: שכבה ומדיניות כתיבה עבור `Copy`; `HOT_ONLY` היא ברירת המחדל ללא עלות נוספת; `is_hot_only` ו-`allows_write` הן `const fn`; `Cold` או `ReadOnly` — שניהם דוחים כתיבה.

### טווחי מפתחות

- `KeyBound`: שלושה סוגי קצוות — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: רווח חצי-פתוח `[begin, end)`; מספק `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` ו-`fingerprint`.
- `strinc`: היורש המיידי של קידומת; מחזיר `None` עבור קידומת ריקה או קידומת המורכבת כולה מ-`0xFF`.

### גרסה ומרחב מפתחות

- `Tso`: אורקל תווך זמן חד-כיווני בן 64 סיביות, המוקצה על ידי TiKV PD (46 סיביות עליונות של מילישניות פיזיות + 18 סיביות תחתונות של סופר לוגי); מספק `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: מאמת את מזהה מרחב המפתחות של האשכול בן 24 הסיביות עבור TiKV API v2 (הגבול העליון `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` מפיק 4 בתים `[b'x', b2, b1, b0]`; `api_v2_upper_bound` מספק את הגבול העליון הבלתי-כולל, ומחזיר `[b'y']` עבור מרחב המפתחות האחרון כדי להתאים לכלל ה-`end_key` הלא-ריק של TiKV.
- `KeyPrefix`: קידומת מפתח פיזית בערימה מקוונת (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); מספק `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` ו-`range`.
- `RootScope`: היקף בידוד שורש ברמת אשכול TiKV, הכולל `Default` (`"anydb"`), `Named` (הנוצר באמצעות `named`; מאומת כלא-ריק וללא `'/'`), ו-`Id(KeyspaceId)`.

### מספרים וסוגים

- `PgNumeric`: מספרים עשרוניים סופיים לצד `NaN`, `Infinity`, `-Infinity`; הסדר עוקב אחר PostgreSQL; תומך בניתוח, בפורמט ובעיגול החוצה מאפס.
- `SqlType`: סוגים מובנים של PostgreSQL 19, סוגים נרחבים וחסרי סימן (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), וכן `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` של MariaDB ו-Oracle; `oid` / `from_oid` הן דו-כיווניות, והסוגים המורחבים כוללים גם מיפויי מזהי-מערכים קדימה ואחורה.
- `OidMap`: מפת מזהי OID מקוריים של PostgreSQL וטווח ההרחבה הקבוע `EXT_BASE`.

### מודל נתונים

- `Datum<'a>`: שואב טקסט, מחרוזות בתים וערכים מספריים לצורך פירוק ללא העתקה; כולל גם `Date` (ימים מאז תקופת Unix), `Time` / `TimeTz` (מיקרושניות), `Interval`, `Vector`, `Oid` ו-`Jsonb`.
- `OwnedDatum`: מחזיק בטקסט, במחרוזות בתים ובמערכים, וניתן לשאוב אותו מחדש כ-`Datum`.
- `PgInterval`: ייצוג תלת־מרכיבי של `interval` ב־PostgreSQL בחודשים, ימים ומיקרושניות, כאשר חודשים וימים הם כמויות מבוססות לוח־שנה ולא משכי־זמן קבועים.
- `RowSlice<'a>`: שורה המטמיעה 16 ערכים בתוך `SmallVec`.
- `BatchChunk`: בופר עמודה ברוחב קבוע, מפתת־ביט לא־ערך, ו־`SelVec` לבחירת שורות פעילות; `SelVec` תומך בבחירת־הכול ובמסכת־סיביות.

### תום־מועד

- `TimeoutKind`: חמש קטגוריות תום־מועד—פקודה, עסקה, חוסר־פעילות בתוך עסקה, המתנה לנעילה וחוסר־פעילות במשתמש. `sqlstate` ו־`message` ממפים את SQLSTATE ואת טקסט ההודעה המקורית של PostgreSQL 19; `is_fatal` מבדיל בין `ERROR` ל־`FATAL`.
- `TimeoutCeiling`: תקרה קשיחה המוטלת ברמת הארגון, המסד־נתונים או התפקיד. `strict_multi_org` מספקת את ברירת־המחדל לבידוד בין־ארגוני; `0` משמעו שאין הגבלה ברמה זו. `validate_child` דוחה הגדרה ברמת ילד רופפת מזו של ההורה; `validate_explicit_set` דוחה הן ערכים מחוץ־לטווח והן `0` מפורש כאשר ההורה אינו אפס (על־מנת לרשת יש להשתמש ב־`RESET`); `clamp_to` מחמיר בזמן־ריצה את ההגדרות הקיימות לתקרת ההורה.
- `TimeoutCfg`: ערך תום־המועד שביקש המשתמש; `0` משמעו שלא בוקש ואינו יכול לעקוף תקרה שאינה אפס.
- `EffectiveTimeout`: `resolve` בוחרת את הערך הקטן ביותר שאינו אפס מתוך ארבע רמות: בקשת המשתמש, הארגון, המסד־נתונים והתפקיד; `lock_ttl_cap_ms` נקבע על־ידי שלוש הרמות האחרונות בלבד, ללא תקרה גלובלית ברמת התהליך.
- `resolve_conn_limit`: בוחרת את תקרת החיבורים האפקטיבית הקטנה ביותר מתוך רמות הארגון, המסד־נתונים והתפקיד; `0` או ערך שלילי משמעו ללא הגבלה או רישה ברמה זו. אם אף אחת משלוש הרמות אינה מגבילה, החזרה `0`.
- `TimeoutBudget`: שלוש קבוצות מועדים קצובים מסוג `Instant` לפקודות, עסקאות ונעילות, החושפות `effective_deadline`, `remaining_ms`, `remaining_dur` ו־`expired_kind`. במקרה של שוויון, תום־המועד של נעילות מקבל עדיפות; תום־המועד של עסקאות מוצג ראשון משום שהוא `FATAL`.

### שגיאות וכלים־עזר

- `Error`: שגיאות מסונפסות. `sqlstate` ממפה את SQLSTATE של PostgreSQL, `is_retryable` מסמן התנגשויות הניתנות לחזרה, ו־`to_pg_diag` ממיר לאבחון על־החוברת.
- `PgDiag`: ממפה את שדות ה־`C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` של `ErrorResponse` גרסה 3 של PostgreSQL; מספק `with_detail`, `with_hint`, `with_position`, `with_object` וקונסטרוקטורים למקרי שגיאה נפוצים.
- `pg_err`: 269 קבועי SQLSTATE ו-3,603 תבניות הודעות שגיאה שנוצרו מ-PostgreSQL 19 באמצעות `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` מתאים הודעות לפי רסיסים מילוליים ומחזיר את SQLSTATE.
- `Result<T>`: כינוי תוצאה שתמיד משתמש ב-`Error`.
- `crc32`, `now_us`: רישום סיכומי בדיקה ושעון גס ברזולוציית מיקרושניות.
