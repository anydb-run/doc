# anydb_pg_repl

שכפול לוגי דו-כיווני בין PostgreSQL 19 סטנדרטי ל־TiKV.

הכיוון היוצא ממיר CDC של TiKV ל־`pgoutput` גרסאות 1–4; עֲתֵק PostgreSQL 19 ללא שינויים יכול להריץ `CREATE SUBSCRIPTION` מול `anydb` ישירות.

הכיוון הנכנס צורך מגדיר ראשי סטנדרטי, שומר על עמודות TOAST שלא שונו, ומסמן כל כתיבה כדי למנוע מצב ש־CDC היוצא יחזיר כתיבות חזרה לראשי.

## כיוון יוצא

`LsnTsoCodec` מקישו טימסטמפ אישור של TiKV לשלושה מיקומים ב־PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

המקישויות יוצרות סדר מלא על 59 הביטים התחתונים של ה־TSO. בהתחלן, `assert_commit_ts` דוחה טימסטמפים שמחוץ לחלון.

`PrimaryKeepalive.wal_end` אינו עולה על `(min_unflushed_commit_ts - 1) << 1`; דפיקות לב אינן מאשרות מעשים שעדיין לא הועברו אל העֲתֵק.

`ReplHandlerSpi` מטפלת ב־`IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT`, ו־`START_REPLICATION ... LOGICAL`. השדה `systemid` מוגדר כ־`hash64(pd_cluster_id, keyspace_id)`, ללא חשיפת זהות ה־PD.

אפשרויות ה־`streaming`, `two_phase`, ו־`messages` ב־`START_REPLICATION` עוברות כ־יש אל `StreamSetup` ואל זרם הפרסום. `streaming` דורש `proto_version` ≥ 2; `two_phase` דורש ≥ 3 וכן ש־`two_phase` הופעל בהגדרת התחנה, אחרת מוחזרת שגיאת פרוטוקול.

מצב התחנה נכתב ל־`SYS_REPL_SLOT`; אפוק ההשכרה עולה באופן מונוטוני. רכישה, האשרה ושחרור הן כולן כתיבות compare-and-put מול השורה שהתקראה לפני כן, ולכן שני עובדים לעולם לא יכולים לזכות באותו אפוק בו־זמנית; עובד ישן מקבל `LeaseFenced` ולא ידכא מיקום שכבר אושר. כל `StandbyStatusUpdate` קורא ל־PD `SetGCBarrier` עם `confirmed_commit_ts - 1` כדי להתקין מחסום GC, המזוהה באמצעות `anydb_ks{id}_slot_{id}` עם קידומת מרחב־מפתח.

`SYS_REPL_SNAPSHOT` שומר רישומים ברמת הקלאסטר של `SNAPSHOT 'export' | 'use' | 'nothing'`, כך שעובד ה־`tablesync` על כל ליבה יכול לקרוא את אותה `snapshot_ts`. בעת ייצוא snapshot נרשמת גם נקודת־ביטחון (safe point) של שירות ה־PD כדי למנוע מ־GC לאסוף את ה־`COPY` הראשוני לפני השלמתו.

## מסגרת

`ResolvedHeap` מַאחד זרמי נתונים עם אירועי `SYS_META_OBJ` / `SYS_DDL_JOB` לרצף יחיד המסודר לפי `(commit_ts, start_ts)`.

- `TRUNCATE` במצב A מנפיק `Truncate ('T')` בהתאם לחותמת ההסכמה שלו, תוך נשיאת ביטי האופציה `CASCADE` ו־`RESTART IDENTITY` של הפקודה, הקלטת טווחים ישנים שהוסרו, ודיכוי מפתח המחיקה הנדחית עבור `old_scope_id`.
- סוגים מורחבים (`i8..u128`, `vector`) שולחים `Type ('Y')` לפני `Relation ('R')` הראשון המצביע עליהם.
- `Relation` מציין רק את דגל מפתח־הפריימרי `0x01`; ערכי `NOT NULL` ו־ערכי ברירת־המחדל מסופקים על־ידי הקטלוג של השכפול.
- `OldValue` בפספוס קר נחפש ב־`commit_ts - 1`; אם עדיין חסר, מועלה שגיאה — עדכונים אינם נחשבים אי־פעם להוספות.
- רישומי ביטול בגרסה v4 נושאים 24 בתים של `abort_lsn` / `abort_time`.
- עסקאות נמשכות שורה אחרי שורה; תור השליחה נפלט בין השורות, וזרם יחיד ממיר לכל היותר 64 MiB (`ReplConfig::max_buffer_len`).

## מקלט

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

`SslMode` מקבל את `disable`, `allow`, `prefer`, `require`, `verify-ca` ו־`verify-full`.

`PgReplSubscriber` מריץ ברציפות `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, ה־`COPY` ההתחלתי, ו־`START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` מספק את מיקום ההסכמה שהושמר אחרון, שהקורא יכול לשמור ולהעביר ל־`resume_from` לאחר החלמת חיבור.

`InboundState` מיישם הודעות קולטות ל־`InboundSink`. `Origin` מקליט את מיקום המקור העליון האחרון ונצרך; `Message` נצרך ללא שינוי במצב; `BeginPrepare` פותח עסקה דו־שלבית, ו־`Prepare` מעביר את האחריות ל־`InboundSink::prepare`. בעת נפגוש עמודה מסוג `'u'`, השורה הנוכחית נקראת תחילה מ־TiKV והערך המקורי נכתב חזרה — אינו נכתב אי־פעם כ־`NULL`.

צמת ההשמרה מקבלת גם את `session_replication_role = replica`; המנוע מרחמת כל עסקה ב־`REPL_INBOUND_SOURCE = 1` המשלם, יחד עם `filter_loop` המפוצה, יוצר לולאת־אפס דו־כיוונית.

## גבול האחורי

`ReplBackend` הוא חוזה האחסון היחיד. שכבת הפריסה מממש אותו באמצעות לקוח keyspace, מטבל־קטלוג, ו־לקוח PD; `pg/repl` נמצא תחת `pg/server` ותלוי בלבד ב־`pg/spi`.

`PgReplService` מיישמת את `ReplHandlerSpi`. החיבור נשמר בצד השרת, שמערבב ומנתב פקודות SQL ופקודות שכפול בהתאם לדרישות `tablesync` של PostgreSQL 19.

## מגבלות

- דחיית פקודות שכפול פיזיות (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` על טבלאות עם `REPLICA IDENTITY NOTHING` נדחית: `pgoutput` אינו יכול לספק את קורטוב המפתח.
- `prefer` מנסה תחילה TLS וחוזר לטקסט לא מוצפן רק כאשר השרת מסרב לשדרוג; `allow` מנסה תחילה טקסט לא מוצפן ומנסה שוב עם TLS כאשר השרת דוחה את הטקסט הלא מוצפן. כשלי אימות אינם מנוסים שוב.
- המנוע מנותק מהבאקאנד; בדיקות מקצה לקצה של מתאם TiKV עם מכל PostgreSQL 19 שייכות לשכבת הפריסה והאינטגרציה.
