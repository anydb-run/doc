# anydb_pg_repl

שכפול לוגי דו-כיווני בין PostgreSQL 19 סטנדרטי לבין TiKV.

בכיוון היוצא, TiKV CDC מומר ל־`pgoutput` v1–v4, ועותק PostgreSQL 19 שלא עבר שינוי יכול לבצע ישירות `CREATE SUBSCRIPTION` על `anydb`.

בכיוון הנכנס, הצרכן מחבר למאגר הראשי הסטנדרטי, שומר עמודות TOAST שלא השתנו ומסמן כל כתיבה, כדי למנוע מ־CDC היוצא להחזיר את הכתיבות למאגר הראשי.

## כיוון יוצא

`LsnTsoCodec` מתרגם חותמת זמן התחייבות של TiKV לשלושה מיקומי PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

ההתאמה יוצרת סדר כולל על 59 הביטים התחתונים של TSO. בעת ההפעלה, `assert_commit_ts` דוחה חותמות זמן החורגות מהחלון.

`PrimaryKeepalive.wal_end` אינו עולה על `(min_unflushed_commit_ts - 1) << 1`; אותות הלב אינם מאשרים עסקאות שטרם הועברו לעותק.

`ReplHandlerSpi` מטפל ב־`IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` וב־`START_REPLICATION ... LOGICAL`. ה־`systemid` הוא `hash64(pd_cluster_id, keyspace_id)` ואינו חושף את מזהה ה־PD.

האפשרויות `streaming`, `two_phase` ו־`messages` של `START_REPLICATION` מועברות כפי הן ל־`StreamSetup` ולזרם הפליטה. `streaming` דורש `proto_version` של לפחות 2, ו־`two_phase` דורש לפחות 3 וכן שהאפשרות `two_phase` הופעלה בעת יצירת המרווח; אחרת מוחזרת שגיאת פרוטוקול.

מצב המרווח נכתב ל־`SYS_REPL_SLOT`, ו־epoch של החכירה עולה באופן מונוטוני. קבלה, אישור ושחרור הם כולם כתיבות compare-and-put על שורה שכבר נקראה; שני עובדים אינם יכולים לזכות באותו epoch בו־זמנית. העובד הישן יקבל `LeaseFenced` ולא יחליף את המיקום שאושר. בכל `StandbyStatusUpdate` נקרא ל־`SetGCBarrier` של PD עם `confirmed_commit_ts - 1` כדי להציב מחסום GC, והמזהה הוא `anydb_ks{id}_slot_{id}` עם קידומת keyspace.

`SYS_REPL_SNAPSHOT` שומר ברמת האשכול רשומות של `SNAPSHOT 'export' | 'use' | 'nothing'`; כל עובד `tablesync` בכל ליבה יכול לקרוא את אותו `snapshot_ts`. בעת ייצוא הצילום נרשם גם נקודת בטיחות בשירות ה־PD, כדי למנוע איסוף זבל לפני השלמת ה־`COPY` הראשוני.

## מסגרות

`ResolvedHeap` מאחד את זרם הנתונים ואת אירועי `SYS_META_OBJ` / `SYS_DDL_JOB` לשורה סדרתית אחת לפי `(commit_ts, start_ts)`.

- `TRUNCATE` במצב A פולט `Truncate ('T')` בחותמת הזמן של ההתחייבות שלו, כולל סימני האפשרויות `CASCADE` ו־`RESTART IDENTITY` של הפקודה, רושם את הטווח הישן שיוצא משירות וחוסם את מפתח המחיקה המאוחרת של `old_scope_id`.
- סוגים מורחבים (`i8..u128`, `vector`) נשלחים כ־`Type ('Y')` לפני ה־`Relation ('R')` הראשון המתייחס אליהם.
- `Relation` מגדיר רק את סימן המפתח הראשי `0x01`; `NOT NULL` וערכי ברירת מחדל מסופקים על ידי ספרית העותק.
- `OldValue` שנעדר במהלך טעינה קרה נבדק מחדש ב־`commit_ts - 1`; אם עדיין נעדר, מתרחשת שגיאה, ועדכון לעולם אינו נחשב להוספה.
- רשומות ביטול ב־v4 כוללות 24 בתים של `abort_lsn` / `abort_time`.
- עסקאות מופקות שורה אחר שורה, וזיכרון ההמתנה לשליחה מתרוקן בין כל שורה; זרם יחיד יכול להחזיק עד 64 MiB (`ReplConfig::max_buffer_len`).

## כיוון נכנס

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

`SslMode` מקבל `disable`, `allow`, `prefer`, `require`, `verify-ca` ו־`verify-full`.

`PgReplSubscriber` מבצע בזה אחר זה את `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, את ה־`COPY` הראשוני ואת `START_REPLICATION ... (origin 'none', proto_version '4')`. ה־`applied_lsn` מציג את נקודת ההתחייבות האחרונה שנכתבה לדיסק; הצד הקורא יכול לשמר אותה ולהעביר אותה ל־`resume_from` לאחר התחברות מחדש.

`InboundState` מחיל את ההודעות שהתקבלו על `InboundSink`. `Origin` רושם את נקודת המקור העדכנית בצד העליון וגם צורך אותה, `Message` נצרך אך אינו משנה את המצב, `BeginPrepare` פותח עסקה דו־שלבית, ו־`Prepare` מעביר אותה ל־`InboundSink::prepare`. כאשר נתקלים בעמודה מסוג `'u'`, קודם קוראים את השורה הנוכחית ב־TiKV ואז כותבים שוב את הערך המקורי; לעולם אינם כותבים `NULL`.

כפתור הניפוז לדיסק מקבל גם `session_replication_role = replica`; המנוע מסמן כל עסקה ב־`REPL_INBOUND_SOURCE = 1`, ובשילוב עם `filter_loop` היוצא נוצר מעגל אפס דו־כיווני.

## גבולות הצד האחורי

`ReplBackend` הוא חוזה האחסון היחיד. שכבת הפרויקט מיישמת אותו באמצעות לקוחות keyspace, מטמון ספריות ולקוח PD; `pg/repl` נמצא מתחת ל־`pg/server` ותלוי רק ב־`pg/spi`.

`PgReplService` מיישם את `ReplHandlerSpi`; החיבור עדיין מוחזק על ידי השרת, והוא מנתב באופן משולב SQL והוראות שכפול בהתאם לדרישות ה־`tablesync` של PostgreSQL 19.

## מגבלות

- ההוראות להעתקה פיזית (`BASE_BACKUP`, `UPLOAD_MANIFEST`) מודחות.
- פעולת `DELETE` על טבלאות בעלות `REPLICA IDENTITY NOTHING` תידחה: `pgoutput` אינו מסוגל לספק את טופל המפתח.
- `prefer` פועל תחילה עם TLS וחוזר לטקסט רגיל רק אם השרת מסרב לשדרוג; `allow` פועל תחילה עם טקסט רגיל, וכאשר השרת מסרב לטקסט רגיל הוא מנסה שוב עם TLS. כישלון באימות לא יוביל לניסיון חוזר.
- המנוע והשרת האחורי מפוצלים זה מזה; בדיקות קצה־ל־קצה של מתאם TiKV עם מכל PostgreSQL 19 שייכות לשכבת הפריסה והאינטגרציה.
