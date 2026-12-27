# anydb_cli

`anydb` הוא נקודת הכניסה האחידה לשורת הפקודה של anydb: הוא משמש הן כקליינט אינטראקטיבי טהור ב-Rust עבור PostgreSQL v3, והן ככלי תפעול לניהול ארגונים, מסדי נתונים, תפקידים, שכפול וחיוב. הקובץ הבינארי נקרא `anydb`, המארז נקרא `anydb_cli`, והוא נמנע במכוון מתלות ב-`app/embed`, כדי לאפשר בנייה במקביל למנוע המשובץ.

שכבת הפרוטוקול עושה שימוש חוזר ישיר בתבנית המסגרת ובתעבורת ה-TLS מתוך [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), וכן בקידוד/פענוח של חבילת ההפעלה, SCRAM-SHA-256, `RowDescription` ו-`DataRow` מתוך [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto).

## תכונות

- תחת סביבת ההרצה `hio` בעלת ליבה יחידה, החיבור וידור ה-TLS מטופלים שניהם בליבה הנוכחית, ואין שיתוף מצב בין התהליכונים.
- `clap_args` אחראית לניתוח שורת הפקודה ותומכת באספקה אוטומטית של `--version` / `--help`; לכל פקודה משנית יש דף עזרה נפרד.
- `serde_nt` משמש לקריאת תצורות NestedText; סדר העדיפויות קבוע: שורת פקודה > משתני סביבה > קובץ `.nt` > ברירת מחדל.
- האימות תומך בטקסט פתוח, ב-MD5 וב-SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ו-`--no-tls` משמשים לשליטה באבטחת התעבורה; ל-`--no-tls` יש סדר עדיפויות גבוה ביותר.
- התוצאות מוצגות באופן אחיד בטבלה מיושרת, ב-CSV או ב-JSON; ב-JSON, שלמים, מספרים עשרוניים וערכים בוליאניים נשמרים בסוגיהם המקוריים, וכל שאר הערכים מוצגים כמחרוזות.
- כאשר השרת מחזיר `42501`, התהליך מסתיים בקוד יציאה שאינו אפס ומציג הודעת HINT ניתנת לפעולה.

## בנייה והפעלה

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

ניתן גם להפעיל ישירות:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## אפשרויות כלליות

- `--host <HOST>`: כתובת PostgreSQL / anydbd, ברירת המחדל `127.0.0.1`
- `--port <PORT>`: פורט, ברירת המחדל `5432`
- `--user <USER>`: תפקיד התחברות, ניתן לכתוב בצורה `role@org`
- `--password <PASSWORD>`: סיסמה; אם לא סופקה, נקרא הערך מ-`PGPASSWORD`
- `--database <DATABASE>`: מסד הנתונים היעד
- `--org <ORG>`: ארגון הסשן; עדיפותו גבוהה מזו של הארגון ב-`role@org`
- `--keyspace-prefix <PREFIX>`: קידומת מרחב המפתחות המשותפת לכל המנועים, ברירת המחדל `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: כפיית תעבורה בטקסט גלוי, תוך התעלמות מ-`sslmode`
- `--format <FORMAT>`: `table`, `json`, `csv`; ברירת המחדל `table`
- `--config <PATH>`: קריאת קובץ תצורה `.nt`

`--keyspace-prefix` שסופק במפורש יועבר ל-anydbd כפרמטר הפעלה `keyspace`.

ניתוב ההתחברות תואם ל-`pg/server`:

1. `--org` מועבר באמצעות פרמטר ההפעלה `org` וכן דרך `options=-c org=...`.
2. `--user role@org` מעביר את שם התפקיד המורכב ישירות לשרת לניתוח.
3. TLS SNI משתמש ב-`--host`; כאשר התעודה מכסה את הסכמה `<org>.domain`, השרת פוצל את ה-org מתווית השמאלית ביותר.

## קבצי תצורה

דוגמה לתצורת NestedText:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` משמש כערך גיבוי ל-`statement_timeout` רק אם לא צוין פרמטר timeout במפורש ב-`org create` / `org set-timeout`. ה-CLI אינו קובע גבול עליון מחייב ברמה גלובלית; המגבלה היעילה בפועל היא הערך הקטן ביותר שאינו אפס מבין רמות הארגון, מסד הנתונים, התפקיד והמושב.

## פקודות־משנה

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ניתן לשימוש חוזר. במצב האינטראקטיבי, פקודות מסתיימות ב-`;`, ו-`\q`, `quit` או `exit` מסיימים את המושב. `RowDescription` ו-`DataRow` מפורקים ישירות ע"י שכבת הפרוטוקול; מצב הטבלה אוסף שורות כדי לחשב רוחב עמודות; גם פורמטי CSV / JSON נתמכים.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` מבצע `SET anydb.org` במושב הנוכחי, אך הגדרה זו אינה נשמרת לאחר סיום התהליך; בפקודות הבאות יש להעביר במפורש `--org acme`.

פרמטרי המתנה תומכים בסיומות `ms`, `s`, `m`, `h` ו-`d`, ויוצרים `CREATE ORG ... WITH (...)` או `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

כאשר `SET` חורג מגבול הארגון הנוכחי, או כשמתאפס הגבול הפנימי של הארגון, השרת מחזיר `42501`; ה-CLI מציג את השגיאה כפי שהיא וממליץ להפחית את הערך או לפנות ל-`OrgAdmin`. `RESET` גורם לרמה המשנית לרשת מחדש את גבול הארגון.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

תפקידים מאוחסנים ב-`SYS_META_ROLE` (טבלה פיזית 14) ומבודדים לפי ארגון; תפקידים בעלי אותו שם אינם נראים בארגונים אחרים. גם `--conn-limit` וגבולות המתנה כפופים לגבולות הארגון.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` מבצע דילוג דפי קבוצת מפתחות באמצעות `ORDER BY <pk>` (כלומר `WHERE (pk...) > (last_pk...)`), וחושב בשטף, שורה אחר שורה ובזיכרון של O(1), גיבוס XOF דטרמיניסטי בן 256 סיביות (`ihash`). בכל בלוק משווים בין מספר השורות לבין ערך הגיבוס; כאשר נמצא הבדל לראשונה, מוצג מספר השורות שאומתו ומוחזר קוד יציאה שאינו אפס. `--sslmode` / `--no-tls` מיושמים בשני הקצוות.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

שאילתות קריאה בלבד ל-`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ול-`pg_billing_usage_daily`. כאשר הפורמט הכללי הוא `table`, `export` יחזור אוטומטית ל-CSV; באמצעות `--format json` ניתן לייצא ל-JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

הפלט מדווח על קידומת מרחב המפתחות שהוגדרה ועל המנוע הנבחר (`--engine`), וכאשר `pg` מופעל הוא בודק את זמינות החיבור בטקסט גלוי בפורט PostgreSQL ואת התגובה ל-`SSLRequest`. כאשר הערך של `--engine` אינו חוקי, כאשר הבדיקה של PostgreSQL נכשלת או מסתיימת בחריגת זמן, או כאשר TLS נדרש אך נדחה, מוחזר קוד יציאה שאינו אפס; פלט האבחון המלא עדיין נוצר.

## הסבר בנושא TLS

- `disable`: שולח רק `StartupMessage` בטקסט רגיל.
- `allow`: שולח תחילה `StartupMessage` בטקסט רגיל; אם השרת מסרב (למשל מחזיר `28000`), מתחבר מחדש ומשדרג ל-TLS באמצעות `SSLRequest`. תואם להתנהגות של libpq.
- `prefer`: שולח תחילה `SSLRequest`; אם השרת מקבל — משדרג ל-TLS; אם נדחה או שהידור כשל — חוזר לחיבור בטקסט רגיל.
- `require`: חובה לשדרג ל-TLS, אך אין אימות תעודות (תואם לניסוח של libpq).
- `verify-ca`: מאמת שרשרת תעודות, אך לא שם מארח; `verify-full`: מאמת גם שרשרת תעודות וגם שם מארח. קודם קורא תעודות שורש מ-`SSL_CERT_FILE`; אם לא נמצאו — מנסה בזה אחר זה חבילות תעודות מערכת נפוצות (Debian, RHEL, Alpine ונתיבים נוספים), ולבסוף חוזר לתיקיית `SSL_CERT_DIR`.

## מגבלות ידועות

- `repl slot-status` מחזיר את ה-LSN הגולמי מתוך `pg_replication_slots`; כדי לדעת את ההשהיה מקצה לקצה של `pgoutput` ושל קו המים של השכפול, יש לפנות ישירות לסביבת ההרצה של השכפול בשרת.
- `doctor` בודק את נגישות הצומת, את משא ומתן ה-TLS ואת הגדרות ההפעלה של המנוע, ואינו מספק מידע על פיזור השברים ברמת הטבלה.

## בדיקות

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

טווח כיסוי הבדיקות:

- ניתוח `clap_args`, סדרי עדיפות של תצורת `serde_nt`, `--sslmode` / `--no-tls` ופורמט היעד `role@org`.
- יצירת SQL, ניתוח משך, עיבוד פורמט JSON/CSV ופונקציית חלוקה לפי חתימה.
- משיב PG Wire מדומה בעל משקל נמוך הבנוי על המאזין `pg/net`: תומך באימות בטקסט רגיל וב-SCRAM-SHA-256, ב-`shell -c`, ב-`billing current`, באימות מעבר שקוף של DDL באמצעות `org create` ובמעבר שקוף של `42501`.
- `sslmode=allow` מתחבר מחדש ומשדרג ל-TLS לאחר שחיבור בטקסט רגיל נדחה עקב שגיאת `28000`; גם אם מתרחשת שגיאת `hash_page` — החיבור עדיין ניתן להשימוש חוזר.
- מדמה נקודות קצה של PostgreSQL TCP ו-`SSLRequest`, כדי לוודא שכאשר הפורט אינו נגיש או שה-TLS הנדרש נדחה, `doctor` אכן מחזיר קוד יציאה שאינו אפס.
