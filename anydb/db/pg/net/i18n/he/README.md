# anydb_pg_net

שכבת גישה לרשת של anydb: כל ליבת עובד של hio מקשיבה באופן עצמאי על פיעימות TCP ופיעימות אזורי Unix, משלימה את משא ומתן ההפעלה של PostgreSQL ואת שדרוג ה-TLS, ומספקת זרמים מוסגרים שניתן ליישור, ניתוב ביטול בין-ליבות וסגירה חלקה.

סביבת ריצה חד-ליבתית המבוססת על [hio](https://atomgit.com/net3/hio); נתיבי החום אינם משתפים מצב בין חוטים. הסגירה מונעת על ידי מעקב אחר אותות ושדר סגירה ללא בופר — ללא סריקה תקופתית.

## תכונות

- כל ליבה מקשיבה על אותה כתובת TCP באמצעות `bind_reused`; מערכת ההפעלה מפנה חיבורים לתורים ייעודיים לכל ליבה. אותו ממשק תומך גם בפיעימות מקומיות בצורת `/tmp/.s.PGSQL.<port>`.
- חבילת ההפעלה מקבלת כל גרסה משנית של גרסה עיקרית 3; גרסאות משניות מעל 3.2 מועברות לשרת לצורך נסיגה, והוא שולח `NegotiateProtocolVersion`. שכבת התעבורה אינה דוחה מוקדם.
- `SSLRequest` משודרגת במיקום ל-[hio_tls](https://atomgit.com/net3/hio/tree/main/tls); החיבורים משתפים את מאגר הבופרים `NetCore::shared_pool()` לכל ליבה.
- כאשר הבית הראשון הוא `0x16`, TLS ישיר (`sslnegotiation=direct`) פעיל: מבצעים הצצה ראשונה כדי שהבתים ישארו בתור הקליטה של מערכת ההפעלה; שכבת ה-TLS קוראת את ClientHello ישירות, ללא חיבור קידומת וללא המתנה ל-`SSLRequest`.
- כאשר תכונת ה-`tls` של `hio` מופעלת, התעבורה עוברת דרך kTLS: עם השלמת החבקה, מפתחות התעבורה מועברים למערכת ההפעלה ומצב ה-TLS במרחב המשתמש מאופס; `-EIO` המדווחת על ידי מערכת ההפעלה בגבולות רשומות (`close_notify` של הצד השני) מוסדרת ל-EOF נקי.
- `NetCfg::tls_mode` מציעה `Disabled`, `Allow` ו-`Require`: כאשר לא הוגדרה תעודת אבטחה, `Allow` נסערת ל-`Disabled`, ומאפשרת הפעלה ללא תעודות; `Require` מחזירה SQLSTATE `28000` עבור `StartupMessage` בטקסט רגיל.
- תעודות ה-TLS מתחלפות בזמן ריצה לכל ליבה באמצעות `TlsAcceptorSlot`; אות SIGHUP גורם לקריאה מחדש של הקובץ, בעוד שהחבקות המתמשכות ממשיכות עם התעודה הישנה.
- `PgStream` שואל בלוק בגודל 4 KiB ממאגר הבופרים רק בקריאה הראשונה; מסגרות רגילות אינן מועתקות. בוחרי קריאה/כתיבה אינם נשמרים במצב בלתי-פעיל; ההמתנה לחוסר פעילות עוטפת רק את `AsyncReadable::readable()`, וזמן המתנה אינו מבטל `io.read` בביצוע.
- גם חיבורי טקסט רגיל וגם חיבורי kTLS ניתנים לייבוש ל-`IdleState` באמצעות `into_idle` ולהשאה ב-`hio::idle::IdleTcpSet`; `from_idle` ממשיך את הקריאות העוקבות ומחזיר `WouldBlock` כאשר נותרו בתים ממוגרים. הקריאה הראשונה בטקסט רגיל עוברת דרך `recv_managed()`.
- `CancelHub` מפנה את `CancelReq` לליבת הסשן באמצעות `pid % core_cnt`; `CancelRegistry` מאחסן MAC מונח־מפתח בגודל 16 בתים בלבד, ו-`derive_cancel_secret` מפיק מפתחות באופן ללא־מצב מתוך `pid`, דור החיבור וגרסת הפרוטוקול.
- `Shutdown` מתעורר על ידי `watch_shutdown_with` ועל ידי שידור הסגירה של `hio::chan`; `wait()` אינו משתמש בפרק זמן בדיקה.
- הלקוח מאחד את פעולות החיבור של `connect_tcp` (Happy Eyeballs v2) ושל `connect_uds`; `PgReplClient` מספק חיבורי שכפול לוגי יוצאים.

## שימוש

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// מהדהד כל מסגרת פרוטוקול לאחר חבילת ההתחלה.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // כותב בחזרה מיד כאשר אין קריאות צפויות, בהימנע מ-ACK מאוחר.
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

לזמני ריצה רב־ליביים, השתמשו ב־`#[hio::main(core_cnt = 2, mode = "each")]`; כל ליבה מריצה את לוגיקת הקישור הזהה כדי לשתף את הכתובת. ראו `examples/echo.rs` לדוגמה מלאה.

## API

### האזנה

- `Listener::bind_tcp`: מקשר TCP באמצעות `bind_reused`; מספר ליבות יכולות לקשר את אותה כתובת.
- `Listener::bind_uds`: מקשר סוקט יחידת Unix; `uds_path(port)` מניב את נתיב ברירת המחדל של PostgreSQL.
- `Listener::accept`: מקבל חיבור ומשלים משא ומתן `SSLRequest`/TLS לפי הצורך, ומחזיר `Incoming::Conn` או `Incoming::Cancel`.
- `Listener::serve`: מטפל בכל סשן באופן מקומי; סשנים מקבילים מפוזרים באופן אחיד ל־`anydb_net::CoreServer`.
- `NetCfg`: מציב ערוצי מסגרת, TLS, `TlsMode`, נתיב ביטולים, זמן תום סבלנות להתחלה ו־`TCP_NODELAY` (מופעל ברירת מחדל); `tcp_defer_accept`, `keep_alive` ו־`tcp_user_timeout` מתאימים ל־`TCP_DEFER_ACCEPT`, `TCP_KEEP*` ו־`TCP_USER_TIMEOUT` בהתאמה, כולם כבויים ברירת מחדל—אם השרת האחורי אינו תומך באפשרות, נרשמת הודעת אבחון ללא הפרעה לקבלת חיבורים; `effective_tls_mode` מדווח על מדיניות האכיפה בפועל.
- המאזינים אינם מגדירים את `SO_RCVBUF`/`SO_SNDBUF`; מרזבי הקליטה והשליחה מושארים לכוונון האוטומטי של ליבת המערכת.

### סשנים

- `Conn::read_startup`: קורא את חבילת ההפעלה.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: קלט־פלט של מסגרות מטיפוסים מוגדרים.
- `PgStream::buffered_in`: מספר הבתים של הבקשות המאוחסנים במרזב אך טרם נצרכו.
- `PgStream::pending_out`: מספר הבתים של התגובות הממתינות לניפוי.
- `Conn::into_idle` / `Conn::from_idle`: מפרקים ומשחזרים חיבורים במצב מנוחה; `PgStream::into_idle` מחזיר `Error::IdleWouldBlock` כאשר עדיין קיימים בתים במרזבי השליחה או הקליטה.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: טקסט רגיל, מצב מעורב ו־TLS אנוכי; `Require` דוחה הפעלה בטקסט רגיל ומתאימם למקוד `28000`.
- `TlsSource::pem` / `der`: מקור התעודה, התומך בקבצי PEM או ב־DER שנוצר בזמן הרצה.
- `TlsAcceptorSlot::new` / `with_pool`: יוצר קבלן עבור ליבה זו, תוך שיתוף מאגר מרזבים.
- `TlsAcceptorSlot::reload` / `install`: טוען מחדש או מחליף את התעודה.
- `TlsAcceptorSlot::arm_reload`: החלפה חמה אוטומטית בעת קבלת SIGHUP.

### ביטול וסגירה

- `CancelReq`: POD בגודל קבוע הנושא pid, אורך מפתח ומרזב מפתח בן 256 בתים; `new` מאמת אורך של 4 עד 256 בתים, ו־`secret_slice` מחזיר את הקידומת התקפה.
- `CancelHub::new`: יוצר תיבת דואר ללא נעילה עבור כל ליבה.
- `CancelHub::pid_for` / `owner_of` / `route`: מקצה, מאתר ומנתב `CancelReq` מלא לפי pid; `route_u32` תואם לקריאות ישנות ללא מפתח.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: רושם סשן בליבה זו תוך אימות בזמן קבוע; הרשומות מאחסנות רק MAC בן 16 בתים; `register_u32` תואם לקריאות ישנות.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: מסיק ללא שמירת מצב `CancelKey` מתוך `pid`, `conn_epoch` וגרסת הפרוטוקול; סשנים במצב מנוחה אינם נדרשים לאחסן מפתחות.
- `is_ktls_close_notify`: מזהה `EIO` בגבולות רשומות kTLS.
- `serve_cancel`: צורך בקשות ביטול בליבה שבה נמצא הסשן; כשלים באימות אינם מפעילים `AbortToken`.
- `Shutdown`: משכפל את מתג ה־SIGINT/SIGTERM המשותף ואת שידור הסגירה; `wait` חוסם באופן מופעל־אירועים, ו־`trigger` יוזם ידנית.

### לקוח

- `connect_tcp`: Happy Eyeballs v2, פותר את שם המארח תחילה עבור ערימת IP כפולה, ולאחר מכן מתזמן חיבורים לסירוגין.
- `connect_uds`: מתחבר לסקט מקומי.
- `dial`: בוחר באופן אחיד לפי `Endpoint`.
- `ReplCfg`, `PgReplClient`: מתחילים עם `replication=database`, אימות SCRAM-SHA-256, TLS אופציונלי בתחום המשתמש (ללא חילוץ מפתח); `start_replication` שולח `START_REPLICATION` וצורך עד ל־`CopyBothResponse`, ואז מתבצע איחול `XLogData`, `PrimaryKeepalive` ו־`StandbyStatusUpdate`; `stream_mut` מאפשר לפקודות הרפליקציה האחרות לנצל מחדש את ערוץ המסגרת היחיד.

## נקודות עיצוב בולטות

בופרים לקריאה מושכרים מ־`BufPool`: החסימה הראשונה קבועה ב־4 KiB, וכאשר מסגרת מגיעה תוך קריאה אחת או שתיים, היא מושאלת ישירות ללא העתקה לכל מסגרת. מסגרות העולות על גבול הפול של 64 KiB נופלות לבופר שבע, עם כפל התכולה בהתבסס על הגודל הנוכחי וקריאות בתפוקה ממוצעת O(n); לאחר צריכה מלאה, בופרים העולים על 4 חסימות קריאה מוחררים. בופרים לכתיבה מוחזרים מיד לאחר flush, וחיבורים רפויים אינם מחזיקים בופרים בתחום המשתמש.

כתיבות נאגרות לכל מסגרת. כאשר אגירה עולה על התכולה של הסגמנט הראשון, נפתח סגמנט שני במקום העתקת כל הסגמנט הראשון לבופר גדול יותר; flush מגישה את שני הסגמנטים ל־`writev` יחיד דרך `hio_buf::IoPair`, כך שתגובות מועברות ב־pipeline בדרך כלל גורמות לקריאת מערכת אחת בלבד.

הגדרות TLS נשמרות על ידי rustls מאחורי `Arc` — הגבול המשותף היחיד בקרייט זה; לאחר ייצוב החיבור, כל ליבה שומרת רק `Rc<TlsAcceptor>` ו־`Rc<BufPool>`.

בקשות ביטול עשויות להיפגש בכל ליבה; `CancelHub` בוחר תיבה על סמך pid בלבד, ללא הנהגת נעילות. הליבה היעד מאמתת MAC או מפתח נגזר באורך 16 בתים בהשוואה בזמן קבוע, ורק לאחר האמות מודיע ה־`AbortSource` של הליבה זו לשסעון.

TLS ישיר משתמש ב־`MSG_PEEK` כדי לבדוק בייט יחיד ללא צריכת תור הקליטה; צ'קסאטים, אימות ומסגרות הרפליקציה כולם מוחזרים לשימוש באותו `PgStream` ובפול הבופרים לכל ליבה.
