# anydb_pg_net

שכבת גישת הרשת של anydb: כל ליבת עבודה של hio מאזינה באופן עצמאי ל־TCP ולטקטים של אזור Unix, משלימה את משא ומתן ההפעלה של PostgreSQL ומעלה TLS, ומספקת זרמי מסגרות ניתנים למחזור, ניתוב ביטול בין־ליבות וכיבוי מסודר.

בזמן ריצה חד־ליבתי מבוסס [hio](https://atomgit.com/net3/hio), הנתיב החם אינו משתף מצב בין־חוטים. הכיבוי מופעל באמצעות watch של אותות ושידור כיבוי ללא תחמושת; אין סריקה תקופתית.

## תכונות

- כל ליבה מאזינה באמצעות `bind_reused` לאותה כתובת TCP; הליבה מחלקת חיבורים לתורי הליבות השונות. אותו ממשק תומך גם בטקטים מקומיים בצורת `/tmp/.s.PGSQL.<port>`.
- חבילת ההפעלה מקבלת כל גרסה משנית של הגרסה הראשית 3; גרסאות משניות גבוהות מ־3.2 מועברות לצד השרת לירידה לאחור ולשליחת `NegotiateProtocolVersion`, ושכבת ההעברה אינה דוחה מראש.
- `SSLRequest` משודרג במקומו ל־[hio_tls](https://atomgit.com/net3/hio/tree/main/tls); החיבור משתף את מאגר המחסנים `NetCore::shared_pool()` של הליבה הנוכחית.
- כאשר הבית הראשון הוא `0x16`, המערכת מטפלת ב־TLS ישיר (`sslnegotiation=direct`): קודם מבוצע `peek` לזיהוי, הבתים נשארים בתור קליטת הליבה, ושכבת ה־TLS קוראת ישירות את ה־ClientHello, ללא צורך בהצטרפות קידומת או בהמתנה ל־`SSLRequest`.
- לאחר הפעלת תכונת ה־`tls` של `hio`, המערכת עוברת ל־kTLS: עם השלמת ההידור, מפתחות התעבורה נמסרים לליבה ומצב ה־TLS במרחב המשתמש מתאפס; ה־`-EIO` המדווח על־ידי הליבה בגבולות הרקורד (בעקבות `close_notify` מהצד השני) מושווה ל־EOF תקין.
- `NetCfg::tls_mode` מספק את `Disabled`, `Allow` ו־`Require`: כאשר לא מוגדר תעוד, `Allow` יורד ל־`Disabled` ואפשר להפעיל ללא תעודות; `Require` מחזיר ל־`StartupMessage` בפורמט פשוט את ה־SQLSTATE `28000`.
- תעודות ה־TLS מתחלפות חם על ליבה בודדת באמצעות `TlsAcceptorSlot`; SIGHUP גורם לקריאה מחדש של הקבצים, והידורים בתהליך ממשיכים להשתמש בתעודה הישנה.
- `PgStream` שוכר בלוק של 4 KiB ממאגר המחסנים רק בקריאה הראשונה; מסגרות רגילות אינן מועתקות. במצב מנוחה איננו מחזיקים במחסני קריאה או כתיבה, וההמתנה במנוחה לוקה סביב `AsyncReadable::readable()` בלבד; פקיעת זמן אינה מבטלת `io.read` פעיל.
- חיבורים בפורמט פשוט וב־kTLS ניתנים לייבוש באמצעות `into_idle` למצב `IdleState` ולהעברה ל־`hio::idle::IdleTcpSet`; `from_idle` שוחזר את קריאות המשך, וכאשר עדיין יש בתים במחסן מוחזר `WouldBlock`. הקריאה הראשונה בפורמט פשוט עוברת דרך `recv_managed()`.
- `CancelHub` מנתב `CancelReq` לליבה שבה נמצא המושב לפי `pid % core_cnt`; `CancelRegistry` שומר רק MAC עם מפתח באורך 16 בתים, ו־`derive_cancel_secret` מאפשר הפקת מפתח ללא־מצב לפי `pid`, דור החיבור וגרסת הפרוטוקול.
- `Shutdown` מותעל על ידי `watch_shutdown_with` ושידור הכיבוי של `hio::chan`; `wait()` אינו מגדיר מרווח סריקה.
- צד הלקוח משתמש באופן אחיד ב־`connect_tcp` (Happy Eyeballs v2) וב־`connect_uds` ליצירת חיבורים; `PgReplClient` מספק חיבורי העתקה לוגית יוצאים.

## שימוש

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// הצגה מחדש של כל מסגרת פרוטוקול לאחר חבילת ההפעלה.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // כאשר אין בקשות ממתינות לקריאה, מתבצעת כתיבה מידית כדי להימנע מעיכוב ב־ACK.
    if conn.stream.buffered_in() == 0 {
      conn.flush().await?;
    }
  }
  conn.flush().await
}

#[hio::main]
async fn main() -> io::Result<()> {
  let listener = Listener::bind_tcp(
    current_net_core(),
    (Ipv4Addr::LOCALHOST, 5432),
    NetCfg::default(),
  )?;
  let stop = Shutdown::new();
  let _ = stop.arm();
  listener.serve(stop, async |conn| echo(conn).await).await?;
  Ok(())
}
```

בזמן ריצה רב־ליבתי, משתמשים ב־`#[hio::main(core_cnt = 2, mode = "each")]`; כל ליבה מבצעת את אותו קטע לוגיקת היקשרות כך שהכתובת ניתנת למחזור. לדוגמה מלאה ראו `examples/echo.rs`.

## ממשקים

### האזנה

- `Listener::bind_tcp`: מקשרת TCP באמצעות `bind_reused`; כמה ליבות יכולות להיקשר לאותה כתובת.
- `Listener::bind_uds`: מקשרת טקט של אזור Unix; `uds_path(port)` משיב את נתיב ברירת המחדל של PostgreSQL.
- `Listener::accept`: מקבלת חיבור ומשלימה, לפי הצורך, את משא ומתן ה־`SSLRequest`/TLS; מחזירה `Incoming::Conn` או `Incoming::Cancel`.
- `Listener::serve`: מטפלת בכל מושב באופן מקושר; מושבים מקבילים מועברים כולם ל־`anydb_net::CoreServer` לתזמון.
- `NetCfg`: מגדירה את ערוץ המסגרות, TLS, `TlsMode`, ניתוב ביטול, פקיעת זמן להפעלה ו־`TCP_NODELAY` (מופעל ברירת מחדל); `tcp_defer_accept`, `keep_alive` ו־`tcp_user_timeout` משקפים בהתאמה את `TCP_DEFER_ACCEPT`, `TCP_KEEP*` ו־`TCP_USER_TIMEOUT`, וכבויים ברירת מחדל; כאשר האפשרות אינה נתמכת על ידי האחור, נרשם רק יומן איתור ללא הפסקת הקבלה; `effective_tls_mode` מספק את המדיניות בפועל.
- ההאזנה אינה מגדירה `SO_RCVBUF`/`SO_SNDBUF`, ומשאירה את מחסני הקליטה והשליחה לכוונון אוטומטי של הליבה.

### מושבים

- `Conn::read_startup`: קריאת חבילת ההפעלה.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: קריאה וכתיבה של מסגרות מסוגנות.
- `PgStream::buffered_in`: מספר הבתים שבבקשה שנאגרו אך טרם צורכו.
- `PgStream::pending_out`: מספר בתמי התגובה הממתינים ל־flush.
- `Conn::into_idle` / `Conn::from_idle`: ייבוש ושחזור של חיבורים במנוחה; `PgStream::into_idle` מחזיר `Error::IdleWouldBlock` כאשר עדיין קיימים מחסני קליטה או שליחה.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: פשוט, מעורב ו־TLS כפייתית; `Require` דוחה הפעלה בפורמט פשוט ומתאים ל־`28000`.
- `TlsSource::pem` / `der`：מקור התעודה, תומך בקובץ PEM או ב־DER שנוצר בזמן הרצה.
- `TlsAcceptorSlot::new` / `with_pool`：יוצר קבלן (acceptor) לליבה זו ומשתף מאגר מרצות.
- `TlsAcceptorSlot::reload` / `install`：קורא מחדש או מחליף את התעודה.
- `TlsAcceptorSlot::arm_reload`：החלפה חמה אוטומטית בעקבות SIGHUP.

### ביטול והשבתה

- `CancelReq`：POD באורך קבוע, הכולל pid, אורך המפתח ומרצת מפתח בנפח 256 בתים; `new` מאמת אורך של 4 עד 256 בתים, ו־`secret_slice` שואבת את הקידומת התקפה.
- `CancelHub::new`：יוצר תיבת דואר נכנסת ללא נעילה עבור כל ליבה.
- `CancelHub::pid_for` / `owner_of` / `route`：מקצה, מזהה ומנתב את `CancelReq` המלא לפי pid; `route_u32` תואם לקריאות הישנות ללא מפתח.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：רישום מפגש בליבה זו ויכולת אימות באורך זמן קבוע; הרשומה מאחסנת רק MAC בן 16 בתים; `register_u32` תואם לקריאות הישנות.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：מפיק ללא מצב `CancelKey` לפי `pid`, `conn_epoch` וגרסת הפרוטוקול; מפגשים מנומנים אינם נדרשים לשמור מפתח.
- `is_ktls_close_notify`：מזהה את `EIO` בגבולות רשומות kTLS.
- `serve_cancel`：צורכת בקשות ביטול בליבה שבה מתקיים המפגש; אימות כושל אינו מפעיל `AbortToken`.
- `Shutdown`：משכפלת נעילת SIGINT/SIGTERM משותפת ואת שידור הסגירה; `wait` מחכה באופן מופעל־אירועים, ו־`trigger` מפעיל אותה ידנית.

### לקוח

- `connect_tcp`：Happy Eyeballs v2, המבצע תחילה פתרון שם דו־סטאק ואז מרוץ לסירוגין.
- `connect_uds`：חיבור למקליט מקומי.
- `dial`：בוחרת באופן מאוחד לפי `Endpoint`.
- `ReplCfg`、`PgReplClient`：מתחיל עם `replication=database` ומאמת באמצעות SCRAM-SHA-256; ניתן להפעיל TLS בממשק המשתמש (ללא חילוץ מפתחות). `start_replication` שולח `START_REPLICATION` וצורך עד `CopyBothResponse`, ולאחר מכן שולח ומקבל `XLogData`, `PrimaryKeepalive` ו־`StandbyStatusUpdate`; `stream_mut` מאפשרת לפקודות שכפול אחרות לשתף את אותו ערוץ מסגרות.

## נקודות עיצוב מרכזיות

מרצות הקריאה שוכרות מ־`BufPool`: הגוש הראשון קבוע בנפח 4 KiB; כאשר מסגרת מגיעה בתוך קריאה או שתיים, היא נשאלת ישירות ללא העתקה מסגרת־אחר־מסגרת. מסגרות החורגות מגבול המאגר של 64 KiB חוזרות למרצת ערימה, שגודלה מוכפל לפי הנפח הנוכחי, והקריאה בה היא O(n) באופן מדורג; לאחר צריכה מלאה, מרצות החורגות מארבעה גושי קריאה משוחררות. מרצות הכתיבה מוחזרות מיד לאחר ה־flush, וחיבורים מנומנים אינם תופסים מרצות בממשק המשתמש.

צד הכתיבה מצטבר לפי מסגרות ובאצווות. כאשר האצווה חורגת מהקיבולת של הקטע הראשון, נפתח קטע שני; הקטע הראשון אינו מועתק כולו למרצת גדולה יותר. ה־flush מעביר את שני הקטעים באמצעות `hio_buf::IoPair` לקריאת `writev` אחת, כך שהתגובה בשורה התחתונה בדרך כלל מייצרת קריאת מערכת אחת בלבד.

תצורת TLS מוחזקת על ידי rustls באמצעות `Arc`; זהו הגבול המשותף היחיד ב־crate זה. לאחר יצירת החיבור, כל ליבה שומרת רק `Rc<TlsAcceptor>` ו־`Rc<BufPool>`.

בקשות ביטול עשויות להגיע לכל ליבה. `CancelHub` בוחרת את תיבת הדואר הנכנסת לפי pid בלבד, ללא נעילה. הליבה היעד מאמתת בהשוואה באורך זמן קבוע את ה־MAC בן 16 הבתים או את המפתח המופק, ורק לאחר אימות מוצלח ה־`AbortSource` של אותה ליבה מודיע למפגש.

TLS ישיר משתמש ב־`MSG_PEEK` כדי לבדוק רק בת אחד, מבלי לצרוך מתור הקבלה. ידון, אימות ומסגרות שכפול משתמשים כולם באותו `PgStream` ובאותו מאגר מרצות לפי ליבה.
