# anydb_pg_net

שכבת גישת הרשת של anydb: כל ליבת עבודה של hio מקשיבה בנפרד לנתבי TCP ו־Unix domain, משלימה את משא ומתן ההפעלה של PostgreSQL ואת שדרוג ה־TLS, ומספקת זרמים ממוסגרים שניתן לשימוש חוזר, ניתוב ביטול בין־ליבתי ויכולת כיבוי מסודר.

זמן הרצה חד־ליבתי מבוסס על [hio](https://atomgit.com/net3/hio); בנתיב החם לא משותף שום מצב בין השרדים. הכיבוי מונע על ידי הקשבה לאותות ושידור כיבוי ללא חלון — ללא צורך בבדיקות תקופתיות.

## תכונות

- כל ליבה מקשיבה לאותה כתובת TCP באמצעות `bind_reused`; מערכת ההפעלה מפצה את החיבורים לתורי הליבות. אותו ממשק תומך גם בנתבים מקומיים בצורת `/tmp/.s.PGSQL.<port>`.
- חבילת ההפעלה מקבלת כל גרסה משנית של הגרסה הראשית 3; גרסאות משניות גבוהות מ־3.2 נמסרות לטיפול נסיגה מצד השרת, שישלח `NegotiateProtocolVersion`. שכבת ההעברה אינה דוחה אותן מראש.
- `SSLRequest` משודרג במקום אל [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); החיבורים משתפים את מאגר החלונות `NetCore::shared_pool()` של כל ליבה.
- כאשר הבית הראשון הוא `0x16`, מדובר ב־TLS ישיר (`sslnegotiation=direct`): תחילה מתבצע `peek` כך שהבתים נשארים בתור הקלט של מערכת ההפעלה; שכבת ה־TLS קוראת ישירות את ClientHello, ללא הצמדת קידומת או המתנה ל־`SSLRequest`.
- לאחר הפעלת תכונת ה־`tls` של `hio`, התעבורה עוברת דרך kTLS: עם השלמת החבקה, מפתחות התעבורה מועברים למערכת ההפעלה ומצב ה־TLS במרחב המשתמש מואפס; ה־`-EIO` שמערכת ההפעלה מדווחת עליו בגבול רשומה (בעקבות `close_notify` מהצד השני) נאחד ל־EOF נקי.
- `NetCfg::tls_mode` מציע `Disabled`, `Allow` ו־`Require`: כאשר לא הוגדרה תעודה, `Allow` יורד ל־`Disabled` ומאפשר הפעלה ללא תעודות; לגבי `StartupMessage` ברור, `Require` מחזיר SQLSTATE `28000`.
- תעודות TLS מחליפות בזמן אמת לפי ליבה דרך `TlsAcceptorSlot`; SIGHUP גורם לקריאה מחדש של הקבצים, בעוד חבקות מתבצעות ממשיכות להשתמש בתעודה הישנה.
- `PgStream` שואל חלון של 4 KiB ממאגר החלונות רק בקריאה הראשונה; מסגרות רגילות אינן מועתקות. במצב מנוחה אינו מחזיק חלונות קלט או פלט; המתנה למנוחה עוטפת רק את `AsyncReadable::readable()`, וזמן המתנה אינו מבטל `io.read` שבתהליך.
- גם חיבורים ברורים וגם חיבורי kTLS ניתנים לייבוש ל־`IdleState` באמצעות `into_idle` ולהשחיה ב־`hio::idle::IdleTcpSet`; `from_idle` מחזיק קריאות עוקבות ומחזיר `WouldBlock` כאשר בחלון עדיין יש בתים. הקריאה הראשונה ברורה עוברת דרך `recv_managed()`.
- `CancelHub` מפנה את `CancelReq` לליבת המושב באמצעות `pid % core_cnt`; `CancelRegistry` מאחסן רק MAC עם מפתח של 16 בתים, ואילו `derive_cancel_secret` מפיק מפתח ללא שמירת מצב מתוך `pid`, דור החיבור וגרסת הפרוטוקול.
- `Shutdown` מוערר על ידי `watch_shutdown_with` ושידור הכיבוי של `hio::chan`; `wait()` אינו משתמש במרווח בדיקה תקופתי.
- הלקוח מאחד את לוגיקת החיוג של `connect_tcp` (Happy Eyeballs v2) ושל `connect_uds`; `PgReplClient` מספק חיבורי העתקה לוגית יוצאת.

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
    // אין נתונים המתחכים לקריאה — כתבו מיד בחזרה כדי למנוע אישור מאוחר.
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

לזמן הרצה רב־ליבתי השתמשו ב־`#[hio::main(core_cnt = 2, mode = "each")]`; כל ליבה מבצעת את אותה לוגיקת קשירה כדי לשתף את הכתובת. לדוגמה מלאה ראו `examples/echo.rs`.

## API

### האזנה

- `Listener::bind_tcp`: מקשר TCP באמצעות `bind_reused`; כמה ליבות יכולות להיקשר לאותה כתובת.
- `Listener::bind_uds`: מקשר נתב Unix domain; `uds_path(port)` יוצר את נתיב ברירת המחדל של PostgreSQL.
- `Listener::accept`: מקבל חיבור ומשלים משא ומתן `SSLRequest`/TLS לפי הצורך, ומחזיר `Incoming::Conn` או `Incoming::Cancel`.
- `Listener::serve`: מעבד כל מושב לפי סדר; מושבים מקבילים מופנים כולם אל `anydb_net::CoreServer`.
- `NetCfg`: מגדיר ערוץ מסגרות, TLS, `TlsMode`, ניתוב ביטול, זמן המתנה להפעלה ו־`TCP_NODELAY` (מופעל כברירת מחדל); `tcp_defer_accept`, `keep_alive`, `tcp_user_timeout` מתאימים בהתאמה ל־`TCP_DEFER_ACCEPT`, `TCP_KEEP*`, `TCP_USER_TIMEOUT` — כולם כבויים כברירת מחדל — אם הממשק האחורי אינו תומך באפשרות מסוימת, נרשמת רק רישום איתור באגים ואין להפריע לקבלת חיבורים; `effective_tls_mode` מדווח על המדיניות המופעלת בפועל.
- המאזין אינו מגדיר `SO_RCVBUF`/`SO_SNDBUF`; חלונות קלט ופלט מונחלים לכוונון אוטומטי של מערכת ההפעלה.

### סשנים

- `Conn::read_startup`: קורא את חבילת נתוני ההפעלה.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: קלט־פלט של מסגרות טיפוסיות.
- `PgStream::buffered_in`: מספר בתים של בקשות שאוחסנו בחלון אך טרם עובדו.
- `PgStream::pending_out`: מספר בתים של תגובות הממתנים לזריקה.
- `Conn::into_idle` / `Conn::from_idle`: חילוץ ושחזור מצב חיבור מנוח; כאשר בחלון הפלט או הקלט נותרו נתונים, `PgStream::into_idle` מחזיר `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: ברור, מעורב ו־TLS חובה; `Require` דוחה הפעלה ברורה ומתרגם ל־`28000`.
- `TlsSource::pem` / `der`: מקור התעודה, התומך בקבצי PEM או ב־DER שנוצר בזמן הרצה.
- `TlsAcceptorSlot::new` / `with_pool`: יוצר קולט TLS עבור הליבה הזו ומשתף מאגר חלונות ביניים.
- `TlsAcceptorSlot::reload` / `install`: טוען מחדש או מחליף את האישורים.
- `TlsAcceptorSlot::arm_reload`: מבצע החלפה חמה אוטומטית בעת קבלת SIGHUP.

### ביטול וסגירה

- `CancelReq`: POD בגודל קבוע, הכולל pid, אורך המפתח וזיכרון ביניים של 256 בתים למפתח; `new` מאמת אורך של 4 עד 256 בתים, ו-`secret_slice` מחזיר את הקידומת התקפה.
- `CancelHub::new`: יוצר תיבת דואר נכנסת נטולת נעילה עבור כל ליבה.
- `CancelHub::pid_for` / `owner_of` / `route`: מקצה, מזהה ומנתב את `CancelReq` המלא לפי pid; `route_u32` תואם לקריאות הישנות ללא מפתח.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: רושם את המושב בליבה הנוכחית תוך שימוש באימות בזמן קבוע; הרישומים מאחסנים רק MAC בגודל 16 בתים; `register_u32` תואם לקריאות הישנות.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: מפיק `CancelKey` ללא שמירת מצב מתוך `pid`, `conn_epoch` וגרסת הפרוטוקול; מושבים מנומנים אינם זקוקים לאחסון מפתח.
- `is_ktls_close_notify`: מזהה `EIO` בגבולות של רשומות kTLS.
- `serve_cancel`: מעבד בקשות ביטול בליבה שבה נמצא המושב; אימות כושל אינו מפעיל `AbortToken`.
- `Shutdown`: משכפל את נעילת SIGINT/SIGTERM המשותפת ואת שידור הסגירה; `wait` חוסם באופן מונע אירועים, ו-`trigger` מפעיל אותו ידנית.

### לקוח

- `connect_tcp`: Happy Eyeballs v2 — תחילה מנתח את שם המארח כדי לתמוך בשכבות כפולות, ולאחר מכן מקים חיבורים לסירוגין.
- `connect_uds`: מתחבר לנתב מקומי.
- `dial`: בוחר באופן אחיד על בסיס `Endpoint`.
- `ReplCfg`, `PgReplClient`: מופעלים עם `replication=database`, משתמשים באימות SCRAM-SHA-256 ותומכים באפשרות TLS במרחב המשתמש (ללא חילוץ מפתחות); `start_replication` שולח `START_REPLICATION` וצורך עד `CopyBothResponse`, ולאחר מכן מחליף `XLogData`, `PrimaryKeepalive` ו-`StandbyStatusUpdate`; `stream_mut` מאפשר לפקודות שכפול אחרות לשתף את אותו ערוץ מסגרות.

## נקודות בולטות בעיצוב

חלונות הביניים לקריאה נשכרים מ-`BufPool`: הגוש הראשון קבוע בגודל 4 KiB; אם המסגרת מגיעה בתוך קריאה או שתיים, היא נשאלת ישירות ללא צורך בהעתקה מסגרת אחר מסגרת. מסגרות החורגות מגבול המאגר של 64 KiB עוברות לחלון ביניים בגב, שכושרו מוכפל לפי הגודל הנוכחי; מורכבות ההחזר של הקריאות היא O(n). לאחר צריכה מלאה, חלונות ביניים הגדולים מ-4 גושי קריאה משוחררים. חלונות הביניים לכתיבה מוחזרים מיד לאחר הסנכרון, וחיבורים מנומנים אינם שומרים שום חלון ביניים במרחב המשתמש.

הכתיבה מטופלת באצווות לפי מסגרות. כאשר האצווה חורגת מהקיבולת של הקטע הראשון, נפתח קטע שני במקום להעתיק את הקטע הראשון כולו לחלון ביניים גדול יותר; פעולת הסנכרון מעבירה את שני הקטעים יחד באמצעות `hio_buf::IoPair` לקריאת `writev` יחידה, ולכן תגובות בזרם דורשות בדרך כלל קריאת מערכת אחת בלבד.

תצורת ה-TLS מוחזקת על ידי rustls באמצעות `Arc` — זהו הגבול המשותף היחיד ב-crate זה; לאחר הקמת החיבור, כל ליבה שומרת רק `Rc<TlsAcceptor>` ו-`Rc<BufPool>`.

בקשות ביטול עלולות להגיע לכל ליבה; `CancelHub` בוחר את תיבת הדואר הנכנסת לפי pid בלבד, ללא שימוש בנעילה כלשהי. הליבה היעד מאמתת את ה-MAC של 16 הבתים או את המפתח המופק באמצעות השוואה בזמן קבוע, ומודיעה למושב באמצעות `AbortSource` של אותה ליבה רק לאחר שהאימות הצליח.

TLS ישיר משתמש ב-`MSG_PEEK` כדי לחשף בת יחיד מבלי לצרוך אותו מתור הקבלה; ידיות, אימות ומסגרות שכפול משתמשים כולם באותו `PgStream` ובמאגר חלונות הביניים של כל ליבה.
