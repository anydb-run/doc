# anydb_pg_server

מכונת המצבים של הפגישות ב-PostgreSQL 19 של anydb: אימות והתחברות, ניתוב פרוטוקולי SQL ושחזור, חמש קטגוריות פג תוקף, והשהיית חיבורים מנומנמים.

## בעיה מהי פותרת

`pg/net` אחראי רק לשליחה וקבלה של בתים ולחיבוק TLS; המנוע חושף רק ממשקי SQL ושחזור, וביניהם חסרה שכבת מכונת מצבים לפרוטוקול. ה-crate הזה משלים את השכבה: הוא מנתח `StartupMessage` לבקשת התחברות, משלים אימות SCRAM-SHA-256 דרך ניתוב טננטים, ואז מפנה את המסרים הבאים לפי התחביר ל-`SqlSessionSpi` או ל-`ReplHandlerSpi`.

הפגישה נשארת תמיד בליבת `hio` שקיבלה את החיבור. בזמן הרצה אין נעילות בין ליבות, פעולות אטומיות או מצב פגישה משותף; חיבורים מנומנמים אינם שומרים אפילו משימות או תזמורות.

## ארכיטקטורה

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> מטא-נתונים של טננטים, מסדי נתונים ותפקידים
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
    default_tenant: Some("acme".into()),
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

`StartupMessage` תומך ב-`user`, `database`, `options`, `tenant` וב-`replication=database`.

הגרסה הראשית חייבת להיות 3; אם הגרסה המשנית גבוהה מ-3.2, היא יורדת ל-3.2 ושולחת תחילה `NegotiateProtocolVersion`. פרמטרי הפעלה לא מוכרים שמתחילים ב-`_pq_.` נמסרים גם כן באמצעות המסר הזה, כך שהלקוח יכול לקבוע אילו הרחבות פרוטוקול לא התקבלו.

מקורות הטננט נפתרים לפי סדר עדיפויות:

1. `<tenant>.domain` מ-TLS SNI;
2. `options -c tenant=...` או `-c anydb.tenant=...`;
3. שם תפקיד מורכב בפורמט `<role>@<tenant>`;
4. הטננט ברירת המחדל של תצורת טננט יחיד או פריסת embedded.

`EngineAuthSpi` מחזיר לפי `(tenant_id, name)` את התפקיד, מסד הנתונים ורף פג התוקף המבודדים של הטננט; לאחר מכן הוא בודק את `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)` ומחזיר `53300` אם המכסה חואה.

האימות משתמש תמיד ב-SCRAM-SHA-256, והצ'אלנג' נלקח מ-`TenantRole.credential` של התפקיד. אם `rolvaliduntil` של התפקיד (`TenantRole.valid_until_us`) פג, האימות נדחה גם הוא באמצעות `28P01`; הלקוח אינו יכול להבחין לפי כך בין סיסמה שגויה לבין תעודה שפג תוקפה. לאחר הצלחה, לפי סדר PG 19 נשלחים `server_version=19.0`, `server_version_num=190000`, הקידוד, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` ו-`is_superuser`; לאחר מכן נשלחים `BackendKeyData` ו-`ReadyForQuery` הראשון.

`SessionIdentity` נכתב פעם אחת בזמן האימות, ומושתף בין הפגישות הפעילות לבין המנומנמות באמצעות `Rc<SessionIdentity>`; שם מסד הנתונים שבו הוא שם חשום (bare), תואם ל-`pg_database.datname` שבמאגר.

## פרוטוקול השאילתות

שאילתות פשוטות נחלקות לפי סימני נקודה-פסיק ברמה העליונה; החלוקה משתמשת במנתח המילים של `anydb_parser`, ולכן סימני נקודה-פסיק בתוך מרכאות, ציטוטי דולר, הערות או מחרוזות עם בריחה אינם נחלקים בטעות. שגיאה באיזו פסקה מביאה לעצירת ביצוע שאר הפסקאות.

שאילתות מורחבות תומכות ב-`Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` וב-`Sync`. לאחר שגיאה, המסרים מתועדים עד ל-`Sync`; כאשר `Execute` מגיע ל-`max_row`, הוא מחזיר `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` מחזיר `25001` מחוץ לבלוק עסקה, ואילו בתוך בלוק עסקה הוא מעביר את השאילתה למבצע כדי לקשר אותה לסקראנה של המכל כולו.

## ניתוב לשחזור

חיבור `replication=database` אינו מועבר כולו לשכבת השכפול. כל מקטע שאילתה פשוט נבדק תחילה אם הוא פקודת שכפול: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` וכד' נכנסים ל־`ReplHandlerSpi`, והיתר נשארים SQL. באותו חיבור ניתן לבצע ברצף `BEGIN`, `COPY ... TO STDOUT` ו־`START_REPLICATION`, בהתאם ל־`CreateSubscription` ול־tablesync של PG 19.

הזרם המוחזר מ־`START_REPLICATION` מקודד לפי `CopyBothResponse`, `CopyData`, `CopyDone` ו־`CommandComplete`, ובמקביל נקראים `StandbyStatusUpdate` הנשלחים מצד המנוי.

## פג תוקף

חמשת ה־GUC נחשבים כולם באמצעות `EffectiveTimeout::resolve(session, tenant, database, role)`, כאשר כל שכבה בוחרת בערך הקטן ביותר השונה מאפס. `0` מציין בלבד שהשכבה לא הוגדרה, ואינו יכול לבטל גבול עליון של שכבה גבוהה יותר; אין גבול עליון קשיח ברמת המערכת כולה בזמן הרצה.

| GUC | SQLSTATE | רמה |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, נמדד רק במהלך המתנה בפועל לנעילה; כאשר פג תוקף בו־זמנית עם statement, הוא מקבל עדיפות |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

פג תוקף, ביטול וניתוק מופעלים תחילה את `AbortToken`, ולאחר מכן נקרא `abort_and_rollback()` לשחרור נעילות פסימיסטיות ועסקאות שלא נסגרו.

הגבולות העליונים של שוכר, מסד נתונים ותפקיד נרשמים בזמן ההתחברות ל־`SessionIdentity` הבלתי־שניתן לשינוי; לאחר כל `SET` הם נפתורים מחדש לפי גבולות אלה. חיבור מאושר צריך להתחבר מחדש כדי להבחין בהורדה מאוחרת של גבולות מטא־נתונים.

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
- `Require`: התחלה בטקסט רגיל מחזירה `28000`; גם `require_tls` של השוכר מחזיר `28000`.

ה־SNI מועבר על ידי רכיב האינטגרציה של שכבת ההעברה בזמן `serve_conn`. המאזין הנוכחי של `pg/net` אינו חושף SNI; נקודות הכניסה לייצור משתמשות בשוכר ברירת המחדל או ב־`options`/שם תפקיד מורכב כדי להשלים את הניתוב; במבחנים מועבר SNI ישירות כדי לכסות את סדר העדיפויות.

## מבחנים

המבחנים האינטגרטיביים משתמשים בחיבורי TCP ו־TLS אמיתיים דרך loopback, ומיישמים מפעילים מדומים לשלושת ה־SPI:

- התחברות, פריצת פרמטרים, `user@tenant`, `options`, SNI, SCRAM ו־`28P01`;
- עצירה בעת שגיאה בשאילתות מרובות, שדות `ErrorResponse` מלאים, מצב `'E'` של שאילתות מורחבות ושחזור באמצעות `Sync`, ו־`PortalSuspended`;
- ערבוב של SQL ופקודות שכפול באותו חיבור עם `replication=database`;
- חמשת פג התוקף, גבולות השוכר העליונים ועקיפת ערך אפס, וסגירה באמצעות FATAL;
- שני מסלולי `CancelRequest` — פעיל ופנוי, מפתח שגוי, ו־3.0 ו־3.2;
- השבתה/החזרה של `IdleTcpSet`, שחזור GUC ו־prepared statements, וקידוד עמודת השינה העמוקה;
- שדרוג TLS, TLS ישיר, ו־`Disabled` מחזיר `N`.

הרצה:

```text
cargo nextest run -p anydb_pg_server
```
