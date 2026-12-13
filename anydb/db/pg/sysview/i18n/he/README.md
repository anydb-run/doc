# anydb_sysview

הספרייה המערכתית הווירטואלית של PostgreSQL 19: מרכיבה בזמן אמת את `pg_catalog` ואת `information_schema`, ללא כתיבה לדיסק, ללא העתקה, ללא המתנה לסנכרון.

היא פותרת את בעיית התנפחות טבלאות המערכת בתרחישי ריבוי משכירים: מיליון טבלאות אינן יוצרות מיליון שורות בספרייה הפיזית, והאובייקטים שהלקוח רואה תמיד תואמים לספרייה הנוכחית.

## סריקה

`VirtualSysTableScan` מפיקה שורות בזרם לפי בלוקים. בזמן איטרציה צריכת הזיכרון נשארת קבועה; הפסדים מסוג `oid = X`, `attrelid = X` או `(relnamespace, relname)` מנותחים כחיפוש נקודתי אחד ב־`SYS_META_OID`, ללא סריקה של כל מרחב השמות.

```rust
use anydb_base::{DatabaseId, RoleId, TenantId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    TenantId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "tenant_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

`RoleScope` של `SessionAuth` קובע את טווח הנראות הפיזית: תפקיד ברמת מסד הנתונים רואה רק את מסד הנתונים הנוכחי, מנהל משכיר רואה את כל המשכיר, ומשתמש עליון ברמת האשכול רואה בין משכירים. הבידול בין משכירים אינו תלוי ב־`WHERE` של SQL.

המילון הסטטי מיוצר בשלב התקנון: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` ועוד; שאילתות אינן מקצות זיכרון בערימה.

## כיסוי הספרייה

- הספרייה המרכזית כוללת את התפתחות העמודות ב־PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` המשקף את מתג אבטחת השורות של הטבלה, `pg_attribute.attgenerated`, וכן `tableoid` ו־`xmin` המשתמעים.
- ה־OID של רצפים, הגבלות, ערכים ברירת מחדל, מדיניות ומפעילים מוקצים מאותה טבלת הקצאה ברמת הצילום לפי סדר קבוע: זרע FNV-1a עם גישוש לינארי, תוך שמירה מראש על ה־OID שכבר נשמרו; מספר אובייקטים לא יחזרו על עצמם.
- `pg_roles`, `pg_user`, `pg_authid` ו־`pg_db_role_setting` מורכבים מספריית תפקידי המשכיר: הגבלת החיבורים, תקופת התוקף ודגלי ההרשאות נלקחים ממטא־הנתונים של התפקיד; תקופות ההמתנה של מסד הנתונים והתפקיד מוצגות כשורות הגדרה נפרדות. כאשר מקור הנתונים לא מספק מטא־נתוני תפקיד, מערכת החזרה חוזרת לתפקיד של המושב עצמו.
- `pg_database.datconnlimit` משקף את הגבלת החיבורים של מסד הנתונים; `0` (הירושה/ללא הגבלה) מותאם ל־`-1`.
- תצוגות הניטור מכסות את לוח המחוונים ואת עץ האובייקטים של pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` ועוד. `rolbypassrls` משקף את התכונה האמיתית `BYPASSRLS` של התפקיד; עבור משתמשים עליונים חוזרים לערך אמת.
- `information_schema` מלאה: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` ועוד.
- `pg_trigger` יוצרת שורות מפעיל פנימיות מתוך מפתחות חיצוניים; `pg_policy`/`pg_policies` מציגה את פקודות המדיניות, את מצב ההקלה או ההגבלה ואת רשימת התפקידים; `pg_policies.schemaname` מנותח לפי הסכמה שאליה שייכת הטבלה. `information_schema.triggers` ו־`information_schema.sequences` מורכבים בזמן אמת מספריית הטבלאות והרצפים.

## תצוגות חיוב

`pg_stat_tenant_usage` (9001) עד `pg_billing_current` (9005) הן תצוגות וירטואליות לקריאה בלבד, ללא שטח אחסון למשכיר.

`storage_byte_sec` משתמש ב־`u128` ובהעברה מאוחרת: מסדי נתונים ריקים אינם כותבים פחיות ריקות; בעת קריאה משתמשים בגודל ההיגיוני הנוכחי כפול מספר השניות שחלפו. `pg_stat_tenant_usage` מאגד את כל מסדי הנתונים הנראים באותו משכיר לשורה אחת; `storage_gb_month` ו־`storage_gib_month` של `pg_billing_current` מחושבים גם הם על בסיס שניות־הבתים לאחר ההעברה.

## פונקציות מערכת

`SysFuncEval` מעריך את `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, פונקציות הרשאות ותיאור ועוד. תיאורי מפעילים, כללים וחלוקה נחטפים לפי OID באמצעות השיטות האפשריות של `MetaSource`; חיפושי אינדקסים והגבלות מכסים את טווח הנראות של המושב (מנהלי משכירים ומשתמשים עליונים ברמת האשכול יכולים לחפש בין מסדי נתונים), ואם אין נתונים מוחזרת שגיאת "לא נמצא". `pg_get_viewdef` מקבל גם את ה־OID של התצוגה; `pg_database_size` מחפש במסד הנתונים הנראה כרגע וכולל את בתרי האינדקס. שינויים של `set_config` נראים באותו מושב.
