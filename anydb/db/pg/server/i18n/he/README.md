# anydb_pg_server

מכונת המצבים של הפגישות ב-PostgreSQL 19 של anydb: אימות והתחברות, ניתוב פרוטוקולי SQL ושחזור, חמש קטגוריות פג תוקף, והשהיית חיבורים מנומנמים.

## בעיה מהי פותרת

`pg/net` אחראי רק לקבלה ושליחת בתים ולחיבוק TLS, והמנוע חושף רק ממשקי SQL וריפוי; בין השניים חסרה שכבת מכונת מצבי מפרמט. קריינט זה משלים את השכבה: הוא מפרש את `StartupMessage` לבקשת התחברות, מבצע אימות SCRAM-SHA-256 דרך נתיב הארגון, ולאחר מכן מפנה את הודעות המשך לפי תחביר ל־`SqlSessionSpi` או `ReplHandlerSpi`.

הפגישה נשארת תמיד בליבת `hio` שקיבלה את החיבור. בזמן הרצה אין נעילות בין ליבות, פעולות אטומיות או מצב פגישה משותף; חיבורים מנומנמים אינם שומרים אפילו משימות או תזמורות.

## ארכיטקטורה

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> מטא־דאטה של ארגון, בסיס דאטה ותפקיד
      |
      +-- SqlSessionSpi      שאילתות פשוטות, שאילתות מורחבות, ביצוע וביטול עסקאות
      +-- ReplHandlerSpi     פקודות replication=database וזרמי CopyBoth
```

`Server<S, R, A>` גנרי על שלושת ה-SPI: `S` מבצע SQL, `R` מטפל בשחזור, ו-`A` מנתח את מטא-הנתונים של ההתחברות ובודק את מכסת החיבורים. בנוסף, `SessionOpenSpi` יוצר את מופעי `S` ו-`R` לאחר אימות מוצלח.

`Server::stat()` מחזיר את `ServerStat` של הליבה הנוכחית; `active()` מציין את מספר הפגישות הרשומות ו-`idle()` את מספר החיבורים המנומנמים. שניהם סופרים מסוג `Cell`, והצד המנהל באותו reactor יכול לקרוא בהם ישירות.

## השבתה חלקה

לאחר שהפרעה של `stop` מתבצעת, משימת הקליטה נעצרת, ו-`Server::run` פועל לפי הסדר הבא:

1. לוקח כל חיבור מהטבלה של החיבורים המנומנמים, שולח `FATAL 57P01` (`terminating connection due to administrator command`), ואז סוגר ומשחרר את המסלול;
2. מחכה עד שהפגישות הפעילות יסיימו במשך `ServerCfg::shutdown_grace` (ברירת מחדל: 30 שניות);
3. לאחר פג תוקף, קורא ל-`CancelRegistry::abort_all` עבור הפגישות שעדיין רשומות, כדי לגרום למבצע לבטל את העסקה;
4. כאשר פגישה מחכה בין שני פריימים, היא גם מאזינה לאותות ביטול; לפיכך, השבתה או ביטול יכולים לעורר את פעולת הקריאה ולבצע ביטול עסקה תחילה. פגישות שעדיין חסומות מבוטלות באמצעות ידית המשימה, כדי להבטיח שההשבתה לא תמתין לנצח.

## שימוש

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// נבנה פעם אחת לכל ליבה; CancelCfg אופציונלי, משמש ל-CancelRequest בין ליבות.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_org: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // ה-listener נקשר על ידי הקורא באמצעות הגדרות net; ראו examples והבדיקות האינטגרציה.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` הופך `Disabled` ל-"ללא תעודת אבטחה, `SSLRequest` מקבל תגובה `N`"; דוחה את דחיית `Require` לשלב חבילת ההפעלה, כך שניתן להחזיר ללקוח `28000` במקום לנתק את החיבור מיד.

## הפעלה והתחברות

`StartupMessage` תומך ב־`user`, `database`, `options`, `org` וב־`replication=database`.

הגרסה הראשית חייבת להיות 3; אם הגרסה המשנית גבוהה מ-3.2, היא יורדת ל-3.2 ושולחת תחילה `NegotiateProtocolVersion`. פרמטרי הפעלה לא מוכרים שמתחילים ב-`_pq_.` נמסרים גם כן באמצעות המסר הזה, כך שהלקוח יכול לקבוע אילו הרחבות פרוטוקול לא התקבלו.

מקור הארגון נפתר לפי סדר עדיפויות:

1. TLS SNI של `<org>.domain`;
2. `options -c org=...` או `-c anydb.org=...`;
3. שם תפקיד מורכב `<role>@<org>`;
4. ארגון ברירת המחדל של תצורת יחיד ארגוני או הפצה מוטבעת.

`EngineAuthSpi` מחזיר לפי `(org_id, name)` תפקידים, בסיסי דאטה ומגבלות יציאה בידוד ארגוני; לאחר מכן בודק `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)`, ועבור חריגה מחזיר `53300`.

אימות נעשה תמיד ב־SCRAM-SHA-256, והמאפיין המכריע מגיע מ־`OrgRole.credential` של התפקיד. כאשר `rolvaliduntil` של התפקיד (`OrgRole.valid_until_us`) פג, הדחייה היא גם עם `28P01`, והלקוח אינו יכול להבחין בין שגיאת סיסמה לניגור אימות. בהצלחה נשלחים לפי סדר PG 19: `server_version=19.0`, `server_version_num=190000`, קידוד, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` ו־`is_superuser`, ואחר כך `BackendKeyData` וה־`ReadyForQuery` הראשון.

`SessionIdentity` נכתב פעם אחת בזמן האימות, ומושתף בין הפגישות הפעילות לבין המנומנמות באמצעות `Rc<SessionIdentity>`; שם מסד הנתונים שבו הוא שם חשום (bare), תואם ל-`pg_database.datname` שבמאגר.

## פרוטוקול השאילתות

שאילתות פשוטות נחלקות לפי סימני נקודה-פסיק ברמה העליונה; החלוקה משתמשת במנתח המילים של `anydb_parser`, ולכן סימני נקודה-פסיק בתוך מרכאות, ציטוטי דולר, הערות או מחרוזות עם בריחה אינם נחלקים בטעות. שגיאה באיזו פסקה מביאה לעצירת ביצוע שאר הפסקאות.

שאילתות מורחבות תומכות ב-`Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` וב-`Sync`. לאחר שגיאה, המסרים מתועדים עד ל-`Sync`; כאשר `Execute` מגיע ל-`max_row`, הוא מחזיר `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` מחזיר `25001` מחוץ לבלוק עסקה, ואילו בתוך בלוק עסקה הוא מעביר את השאילתה למבצע כדי לקשר אותה לסקראנה של המכל כולו.

## ניתוב לשחזור

חיבור `replication=database` אינו מועבר כולו לשכבת השכפול. כל מקטע שאילתה פשוט נבדק תחילה אם הוא פקודת שכפול: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` וכד' נכנסים ל־`ReplHandlerSpi`, והיתר נשארים SQL. באותו חיבור ניתן לבצע ברצף `BEGIN`, `COPY ... TO STDOUT` ו־`START_REPLICATION`, בהתאם ל־`CreateSubscription` ול־tablesync של PG 19.

הזרם המוחזר מ־`START_REPLICATION` מקודד לפי `CopyBothResponse`, `CopyData`, `CopyDone` ו־`CommandComplete`, ובמקביל נקראים `StandbyStatusUpdate` הנשלחים מצד המנוי.

## פג תוקף

חמישת ה־GUC מחושבים באמצעות `EffectiveTimeout::resolve(session, org, database, role)`, בכל שכבה נבחר הערך הלא־אפסי הקטן ביותר. `0` מציין רק שהשכבה לא מוגדרת, ואינו מאפשר לבטל מגבלה עליונה של שכבה גבוהה יותר; אין גג ריצה גלובלי.

| GUC | SQLSTATE | רמה |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, נמדד רק במהלך המתנה בפועל לנעילה; כאשר פג תוקף בו־זמנית עם statement, הוא מקבל עדיפות |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

פג תוקף, ביטול וניתוק מופעלים תחילה את `AbortToken`, ולאחר מכן נקרא `abort_and_rollback()` לשחרור נעילות פסימיסטיות ועסקאות שלא נסגרו.

מגבלות הארגון, בסיס הדאטה והתפקיד נכתבות בעת ההתחברות ל־`SessionIdentity` שאינו ניתן לשינוי; לאחר כל `SET` מתבצע חישוב מחדש על פי המגבלאות. חיבור מאומת שמבקש להעלות מגבלת מטא־דאטה שנופסה בהמשך נדרש להתחבר שוב.

המושב חושף גם `anydb.on_conflict_defer_autoid` (ברירת מחדל `on`), המעונה על־ידי `SET`, `SHOW` ו־`RESET`.

## חיבורים פנויים

מושב מתייבש כאשר הוא במצב `ReadyForQuery('I')` ומרזבי הקריאה והכתיבה ריקים:

- הסוקט ו־`PgIdleSession` הדחוס נשמרים יחד ב־`anydb_net::IdleConnPool`; מבנה זה מוגבל ל־112 בתים, מידע האימות משותף באמצעות `Rc<SessionIdentity>` ללא העתקת הזהות;
- חיבור פנוי אינו שומר משימות מפעיל, שעונים או רישומי ביטול פעילים; ב־`IdleCancel` נשמרים רק מקור הביטול ומפתח באורך קבוע;
- `GucDelta` ו־`PrepTable` נשמרים ב־`Box` לפי דרישה; במצב שינה עמוקה הם מקודדים ל־`DehydratedOverlay`, ומופענחים מחדש בעת השחזור;
- פעם בשנייה מתבצעת סריקה גסה המפעילה את `idle_session_timeout`; בעת התאמה, החיבור מוחזר ונשלח `FATAL 57P05`;
- כאשר החיבור נעשה שוב קריא, הוא נלקח מחדש מאוסף החיבורים הפנויים, המפעיל נפתח מחדש, ה־GUC וה־prepared statements המכוונים משוחזרים, ולאחר מכן מעבדים את המסרים. מסלולי ההחזרה והסגירה ממשיכים להשתמש ב־`StreamCfg` של המאזין, ולא חוזרים להגדרות ברירת המחדל.

לסוקט מקומי אין מסלול השבתה, ולכן `ServerCfg.idle_park` מושבת אוטומטית עבורו, והמושב נשאר פעיל.

## ביטול

חיבור פעיל שומר ב־`CancelRegistry` את ה־MAC באורך קבוע של המפתח. פרוטוקול 3.0 משתמש במפתח של 4 בתים, ופרוטוקול 3.2 משתמש במפתח של 16 בתים שנגזר ממנו; כל האימותים מתבצעים בזמן קבוע.

חיבור פנוי אינו שומר פריט ב־`CancelRegistry`, אלא רק פריט השבתה המכיל מקור ביטול ומפתח באורך קבוע: כאשר `CancelRequest` מגיע, המפתח נגזר מחדש לפי `pid`, `conn_epoch` וגרסת הפרוטוקול, ואז נערכת השוואה. הביטול מועבר דרך `CancelHub` לליבה שאליה שייך החיבור ומעיר את ה־statement המתין; חיבור פנוי מקבל `57014` בסריקה הבאה ונסגר.

## אבטחת העברה

- `Disabled`: ללא תעודה, `SSLRequest` מחזיר `N`, ומקבל טקסט רגיל.
- `Allow`: אותו מאזין מקבל בו־זמנית טקסט רגיל ו־TLS, ותומך בהתחלת TLS ישירה של PG 17 עם תו `0x16` ובהורדת עומס TLS דרך הליבה.
- `Require`: הפעלה במשטרה פשוטה מחזירה `28000`; גם `require_tls` של הארגון מחזיר `28000`.

SNI נמסר על ידי צד השילוב של העברת הדאטה בעת `serve_conn`. האודקטור הנוכחי של `pg/net` אינו חושף SNI; נקודת הכניסה בייצור משתמשת בארגון ברירת המחדל או ב־`options`/שם תפקיד מורכב להשלמת הניתוב; הבדיקות מזריקות SNI ישירות לכיסוי סדר העדיפויות.

## מבחנים

המבחנים האינטגרטיביים משתמשים בחיבורי TCP ו־TLS אמיתיים דרך loopback, ומיישמים מפעילים מדומים לשלושת ה־SPI:

- התחלה, גל פרמטרים, `user@org`, `options`, SNI, SCRAM ו־`28P01`;
- עצירה בעת שגיאה בשאילתות מרובות, שדות `ErrorResponse` מלאים, מצב `'E'` של שאילתות מורחבות ושחזור באמצעות `Sync`, ו־`PortalSuspended`;
- ערבוב של SQL ופקודות שכפול באותו חיבור עם `replication=database`;
- חמישת יציאות, מגבלת ארגון וקיפאום דרך ערך אפסי, סגירת FATAL;
- שני מסלולי `CancelRequest` — פעיל ופנוי, מפתח שגוי, ו־3.0 ו־3.2;
- השבתה/החזרה של `IdleTcpSet`, שחזור GUC ו־prepared statements, וקידוד עמודת השינה העמוקה;
- שדרוג TLS, TLS ישיר, ו־`Disabled` מחזיר `N`.

הרצה:

```text
cargo nextest run -p anydb_pg_server
```
