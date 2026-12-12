# anydbd

`anydbd` הוא תהליך השירות של anydb: הוא מקים מאזיני PostgreSQL על `N` ליבות עבודה, כאשר ליבת Infra נפרדת נושאת את CDC של הקטלוג, את GC ואת חישוב החיוב, וסופקת גם את ממשק הניהול של Prometheus.

התוכנה מיועדת לתרחישים שבהם נדרש להריץ שירותים תואמי PostgreSQL לטובת כמה משתמשים על מכשיר יחיד או בתוך מכולה. כל ליבת עבודה קושרת את מאזין ה-`SO_REUSEPORT` שלה, ללא מתזמון מרכזי; כל מפגש שייך לליבה אחת בלבד.

הפעלת אשכול אמיתי עוברת דרך `server::run_topology`: פונקציית `anydb::run_topology` יוצרת טופולוגיית קישורים של `N + 1` (ליבת Infra + ליבות עבודה), כל ליבת עבודה קושרת את המאזין שלה, וליבת העבודה הראשונה נושאת גם את ממשק הניהול. תצורת `--mock` עדיין משתמשת ב-`serve` חד-שרתי, לצורך הפעלה ישירה של בדיקות דטרמיניסטיות.

כאשר מופעלים בו-זמנית כמה מאפייני מנוע, ליבת עבודה מסוימת, נוסף על קישור מאזין PostgreSQL, תקשר גם את הנמלים המוגדרות כברירת מחדל עבור שאר המנועים בהתאם למתאר `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`). כל הפרוטוקולים משתפים את אותו מעגל אירועים של `hio`. טיפול בפרוטוקולים של מנועים שאינם PostgreSQL יתבצע בהמשך באמצעות מכלולות השירות המתאימות; תצורת ההרכבה הנוכחית אחראית על האזנה, על מספר ליבות העבודה ועל כיבוי מסודר.

המאפיין `pg` מפעיל גם את שירות Wire וגם את ממשק הניהול; כאשר מופעלים רק `mariadb`, `oracle` או `valkey`, פונקציית `serve` תקשר רק את הנמל המוגדר כברירת מחדל עבור המנוע המתאים, וממשק הניהול לא יהיה זמין. כל מאפיין בודד ניתן להרכבה בנפרד, ללא גרירת ערימות פרוטוקולים שאינן רלוונטיות.

## תוספים מותאמים אישית

`ServerApp` טוען כברירת מחדל את כל ההרחבות המובנות המופעלות במאפיין הנוכחי, וניתן להוסיף עליהן הרחבות מותאמות אישית. תוספים חסרי מצב מותקנים אוטומטית בזמן ההפעלה באמצעות `with_auto_plugin`, ואילו `with_plugin` רק רושם את ההרחבה וממתין ל-`CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "דוגמה להרחבה מותאמת אישית")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

תוספים המחזיקים במצב פנימי לליבה, כגון `Rc` או `Cell`, משתמשים ב-`with_plugin_factory` או ב-`with_auto_plugin_factory`. סגירת המפעל מועברת בין הליבות, אין דרישה שהתוסף עצמו יעמוד בתנאי `Send`, וכל ליבת עבודה בונה מחדש את המופע שלו:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

לדוגמה מלאה, ראו `examples/custom_plugin.rs`.

ניתן להסיר הרחבות מובנות שאינן נדרשות מתוך `Cargo.toml`, תוך שמירה על מאפייני המנוע הנחוצים:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

רק אלה מתוך `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` ו-`hstore` שמופעלים ייכללו בהרכבה; הרחבות שלא הופעלו, יחד עם התלויות שלהן, לא ייכללו בקובץ הבינארי.

## בנייה והפעלה

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` משתמש באשכול דטרמיניסטי בתוך התהליך, מתאים לפיתוח ולבדיקות אינטגרציה. ללא פרמטר זה, התוכנה קוראת את `--pd-endpoint-li`, מנתחת את keyspace באמצעות PD, מגלה את ה-store ויוצרת לקוח TiKV אמיתי.

כדי לעצור את התהליך יש לשלוח `SIGTERM` או `SIGINT`: השירות מפסיק לקבל חיבורים חדשים, חיבורים ריקים נסגרים לאחר קבלת `FATAL 57P01`; מפגשים שעדיין פעילים יחכו עד `--shutdown-grace-ms`, ואחר פקיעת הזמן יבוטלו באמצעות אסימון הפסקה וימשו משאבים.

הערכים `anydb_conn{state="active"|"idle"}` ב-`/metrics` נגזרים מכל `ServerStat`, ומשקפים את מספר המפגשים והחיבורים הממתנים הנוכחיים, ולא את מספר ביצועי הפקודות.

## שורת הפקודה

- `--config <PATH>`: קורא קובץ תצורת `.nt`.
- `--keyspace <NAME>`: שם keyspace ל-API v2, ברירת המחדל `anydb`.
- `--keyspace-id <24-BIT>`: מזהה keyspace מפורש.
- `--auto-create-keyspace <true|false>`: יוצר keyspace באמצעות PD API v2 אם אינו קיים, ברירת מחדל דלוקה; ציון `false` מפורש מדכא את ברירת המחדל.
- `--worker-core-cnt <N>`: מספר ליבות העבודה ל-SQL; בנוסף קיימת ליבת Infra אחת.
- `--pin-cpu-li <0,2,4>`: רשימת קישורי CPU מפורשים.
- `--default-tenant-timeout <MS>`: תבנית פרק זמן ליצירת `CREATE TENANT`, ברירת מחדל `0` מציין ללא הגבלה.
- `--tls-mode <disabled|allow|require>`: מצב אבטחת התעבורה; ציון מפורש של `disabled` לא יוחלף ל-`allow` על ידי זוג תעודות.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: תעודה ומפתח פרטי של השרת.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: כתובות האזנה לתעבורה רגילה ול-TLS נפרד; שתיהן פעילות בו-זמנית.
- `--admin-listen <ADDR>`: כתובת ממשק הניהול, ברירת מחדל `127.0.0.1:9187`.
- `--pg-port <PORT>`: הנמל המופיע בשם קובץ ה-socket המקומי.
- `--uds-dir <DIR>`: ספריית ה-socket המקומי; לאחר הגדרתו ייפתח האזנה נוספת ל-`.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: תקופת המתנה בעת כיבוי, ברירת מחדל `30000`.
- `--grpc-compression <none|gzip>` וכן `--grpc-gzip-level`, `--grpc-compress-min-byte` ו-`--grpc-max-decode-byte`: דחיסת gRPC עבור TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32` ו-`--autoid-ttl-ms`: מטמון AutoID.
- `--pd-endpoint-li <A,B>`: כתובות PD המופרדות בפסיקים.
- `--mock`: משתמש באשכול דטרמיניסטי בתוך התהליך.

הסדר הקבוע הוא: שורת פקודה > קובץ `.nt` > ברירת מחדל מובנית.

## קובץ תצורה

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` ו-`autoid.max_entry` שניהם זמינים, והם שקולים.

`default_tenant_timeout` משפיע רק על תבנית תקופת היצירה כאשר `CREATE TENANT` אינו מציין הגבלה במפורש, ואינו מהווה גבול עליון מחייב בזמן הריצה.

## ממשק הניהול

- `GET /healthz`: בדיקת זמינות, מחזירה `ok`.
- `GET /livez`: בדיקת פעילות, מחזירה `ok`.
- `GET /metrics`: נתונים בטקסט לפי Prometheus, הכוללים את מספר החיבורים, השהיית TSO, `slow_score` של TiKV, השהיית CDC, כתיבת נתוני חיוב, נסיגות paging/bucket, ניתוח נעילה, ניסיונות חוזרים של Region והשהיית שכפול. מספר החיבורים ומספר הבקשות נלקחים מסופרי בזמן אמת של ליבות העבודה, והם משתנים מיד לאחר הפניה.

כל חיבור לממשק הניהול מטופל במשימה נפרדת. לקריאת ראש הבקשה יש זמן תגובה מוגדר, ולמספר החיבורים המקבילים יש גבול עליון; לקוחים איטיים אינם חוסמים את `/metrics`, `/healthz` או `/livez`.

## רשת והליבה

המאזין מפעיל `SO_REUSEPORT` ו-`TCP_DEFER_ACCEPT`, ומגדיר עבור החיבורים keep-alive וכן `TCP_USER_TIMEOUT` במאמץ הטוב ביותר. הוא מסתמך רק על הכוונון האוטומטי של sysctl באמצעות `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, אינו כובע את `SO_RCVBUF`, וכך נמנע מביטול הכוונון האוטומטי של חלון הקבלה.
