# anydb_cli

`anydb` הוא נקודת הכניסה האחידה לשורת הפקודה של anydb: הוא גם לקוח אינטראקטיבי של PostgreSQL גרסה 3 שנכתב במלואו ב-Rust, וגם כלי תפעול משולב לשוכרים, מסדי נתונים, תפקידים, שכפול ותמחור. שם הבנרי הוא `anydb`, שם ה-crate הוא `anydb_cli`, והוא במכוון אינו תלוי ב-`app/embed`, ולכן ניתן לבנותו במקביל למנוע המשובץ.

שכבת הפרוטוקול משתמשת ישירות בהמסגרת ובשיבול TLS מ-[`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), ובחבילות הפתיחה, SCRAM-SHA-256, וקידוד/פיעוד של `RowDescription` ו-`DataRow` מ-[`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). פקודות keyspace וניטור נגשות ל-API ה-HTTP של PD גרסה 2, ללא צורך בהפעלת ריצה של לקוח TiKV.

## תכונות

- ריצון חד-ליבה של `hio`; חיבורים, TLS ובקשות PD HTTP מתבצעים כולם על הליבה הנוכחית, ללא מצב משותף בין חוטים.
- `clap_args` אחראי על פרשנות שורת הפקודה, תומך ב-`--version` / `--help` אוטומטי; לכל תת-פקודה יש דף עזרה עצמאי.
- `serde_nt` קורא הגדרות NestedText; סדר העדיפויות קבוע: שורת פקודה > משתני סביבה > `.nt` > ערכים ברירת המחדל.
- הפענון תומך ב-cleartext, MD5 ו-SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ו-`--no-tls` מנהלים את אבטחת השיבול; ל-`--no-tls` העדיפות הגבוהה ביותר.
- התוצאות מוצגות אחיד כטבלאות מיושרות, CSV או JSON; ב-JSON, שלמים, ערכים בעשרים ו-moots שומרים על סוגם המקורי, והשאר מוצג כמחרוזת.
- כאשר `42501` מוחזר מהשרת, התהליך יוצא בקוד לא-אפס ומדפיס HINT שניתן לפעול לפיו.

## בנייה והפעלה

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

ניתן להריץ ישירות גם:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## אופציות גלובליות

| אופציה | תיאור |
| --- | --- |
| `--host <HOST>` | כתובת PostgreSQL / anydbd, ברירת המחדל `127.0.0.1` |
| `--port <PORT>` | פורט, ברירת המחדל `5432` |
| `--user <USER>` | תפקיד התיעוד, ניתן לכתוב כ-`role@tenant` |
| `--password <PASSWORD>` | סיסמה; אם לא צורנה, נקראת מ-`PGPASSWORD` |
| `--database <DATABASE>` | מסד הנתונים המטרה |
| `--tenant <TENANT>` | שוק המושב; עדיף על השוק ב-`role@tenant` |
| `--keyspace-prefix <PREFIX>` | קידומת keyspace של API גרסה 2, ברירת המחדל `anydb` |
| `--pd <PD>` | כתובת PD HTTP, ברירת המחדל `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | אכיפת טקסט גלוי, מתעלם מ-`sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, ברירת המחדל `table` |
| `--config <PATH>` | קריאת קובץ הגדרות `.nt` |

`--keyspace-prefix` שצוין במפורש מועבר ל-anydbd כפרמטר הפעלה בשם `keyspace`, ונעשה בו שימוש גם על-ידי תת-פקודות `keyspace` / `doctor` לגישה ל-API של PD גרסה 2.

משיכת ההתיעוד תואמת את `pg/server`:

1. `--tenant` מועבר באמצעות פרמטר הפעלה `tenant` ו-`options=-c tenant=...`.
2. `--user role@tenant` מעביר את שם התפקיד המרוכב ישירות לשרת לפרשנות.
3. TLS SNI משתמש ב-`--host`; כאשר תעודות מכסות לפי הסימון `<tenant>.domain`, השרת מזהה את השוק מתווג השמאלי ביותר.

## קובץ הגדרות

דוגמת הגדרת NestedText:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` משמש כערך חלופי ל-`statement_timeout` רק כאשר לא צוין אף פרמטר זמן-המתנה מפורש ב-`tenant create` / `tenant set-timeout`. ה-CLI אינו מציב גבול קשיח גלובלי; הגבול הסופי הוא הערך הלא-אפסי הקטן ביותר בין ארבע השכבות: שוק, מסד נתונים, תפקיד ומושב.

## תת-פקודות

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ניתן לחזרה. במצב אינטראקטיבי הצהרות מסתיימות ב-`;`, ו-`\q`, `quit`, `exit` משביתים את התהליך. `RowDescription` ו-`DataRow` נפרשים ישירות על-ידי שכבת הפרוטוקול; מצב טבלה אוסף שורות לחישוב רוחב עמודות; CSV / JSON נתמכים גם כן.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ברירת המחדל רק טוען; כאשר חסר, יש להוסיף `--auto-create` כדי לעבור דרך `POST /pd/api/v2/keyspaces`. `state` מחזיר קוד יציאה לא-אפסי כאשר הסטטוס אינו `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` מבצע `SET anydb.tenant` במושב הנוכחי; לא נשמר לאחר יציאה מהתהליך; לפקודות הבאות יש להעביר במפורש `--tenant acme`.

פרמטרי זמן-המתנה תומכים בסיומות `ms`, `s`, `m`, `h`, `d`, ויוצרים `CREATE TENANT ... WITH (...)` או `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

כאשר `SET` עולה על גבול השוק הנוכחי או מגדיר את הגבול בתוך השוק ל-`0`, השרת מחזיר `42501`; ה-CLI מציג זאת כפי שהיא ומציע להנמיך את הערך או ליצור קשר עם `TenantAdmin`. `RESET` מאפשר לשכבות תת-שכביות לרשת מחדש את גבול השוק.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

תפקידים נשמרים ב-`SYS_META_ROLE` (טבלה פיזית 14), מופרדים לפי שוק; תפקיד בשם זהה בלתי-נראה בשוקים אחרים. `--conn-limit` וגבולות זמן-המתנה כפופים גם הם לגבול העליון של השוק.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` מבצע דילוג מקבצים (keyset pagination) לפי `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), מחשב שורה אחר שורה ובזרימה גיבוב XOF חד-משמעי בן 256 סיביות (`ihash`), עם צריכת זיכרון של O(1). בכל מקטע משווים את מספר השורות ואת הגיבוב; בהופעת ההפרה הראשונה מוצג מספר השורות שאומתו ומוחזר קוד יציאה שאינו אפס. `--sslmode` / `--no-tls` חלים על שני הקצוות בו-זמנית.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

שאילתות לקריאה בלבד ל-`pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ו-`pg_billing_usage_daily`. כאשר הפורמט הכללי הוא `table`, הפעולת `export` עוברת אוטומטית ל-CSV; ניתן לייצא JSON באמצעות `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

נבדקים בזה אחר זה: גרסת ה-PD, מצב ה-keyspace של API v2, מספר ה-Regions, רשימת ה-Stores (כולל `slow_score` אם ה-PD מספק אותו), וכן התקשרות בטקסט רגיל ותגובת `SSLRequest` לפורט PostgreSQL. אם הבדיקה של PD, TiKV (מספר ה-Regions או מצב ה-Stores) או PostgreSQL נכשלת, או אם ה-keyspace חסר, אינו פעיל, ה-Store מחוץ למערכת, נמצא במצב מצבה (tombstone), או ש-`slow_score` גבוה מ-1 — יוחזר קוד יציאה שאינו אפס; תוצאות האבחון יוצגו במלואן בכל מקרה.

## הסבר על TLS

- `disable`: שולח רק `StartupMessage` בטקסט רגיל.
- `allow`: שולח תחילה `StartupMessage` בטקסט רגיל; אם השרת דוחה (למשל בקוד `28000`), מתחברים מחדש ומשדרגים ל-TLS באמצעות `SSLRequest`. התנהגות תואמת ל-libpq.
- `prefer`: שולח תחילה `SSLRequest`; אם השרת מקבל — משדרגים ל-TLS, ואם דוחה או החפיפה (handshake) נכשלת — חוזרים לטקסט רגיל.
- `require`: חובה לשדרג ל-TLS, אך ללא אימות תעודה (המשמעות תואמת ל-libpq).
- `verify-ca`: מאמת את שרשרת התעודות אך אינו מאמת את שם המארח; `verify-full`: מאמת גם את שרשרת התעודות וגם את שם המארח. התעודה השורש נקראת תחילה מ-`SSL_CERT_FILE`; אם היא אינה קיימת — נבדקים בזה אחר זה מאגרי תעודות מערכת נפוצים (מסלולים של Debian, RHEL, Alpine וכדומה), ולבסוף עוברים לספרייה `SSL_CERT_DIR`.

## גבולות ידועים

- `repl slot-status` מציג את ה-LSN הגולמני של `pg_replication_slots`; למדידת האיחור מקצה לקצה של `pgoutput` ו-`ResolvedTs` של TiKV נדרש חיבור ישיר ל-TiKV/CDC בזמן הפעולה — CLI זה אינו יוצר חיבור כזה.
- `doctor` מספק מידע על ה-PD, ה-keyspace, סך ה-Regions, בריאות ה-Stores (כולל `slow_score` החשוף על ידי ה-PD) וזמינות פורט PG; לצורך בדיקת חלוקת ה-Regions ונקודות החום per-table נדרשים ממשקי סטטיסטיקה נוספים של PD.

## בדיקות

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

כיסוי הבדיקות:

- ניתוח `clap_args`, סדרי העדיפויות של תצורת `serde_nt`, `--sslmode` / `--no-tls` וגיבוש היעד `role@tenant`.
- יצירת SQL, ניתוח משך זמן, פורמט JSON/CSV וhiגיון חלוקת הגיבובים למקטעים.
- משיב mock קל משקל ל-PG Wire שנבנה באמצעות מאזין `pg/net`: אימות cleartext ו-SCRAM-SHA-256, `shell -c`, `billing current`, בדיקה מלאה של DDL של `tenant create` ככתבו, והעברה שקופה של `42501`.
- ב-`sslmode=allow` — לאחר שטקסט רגיל נדחה בקוד `28000`, מתחברים מחדש ומשדרגים ל-TLS; גם לאחר שגיאה ב-`hash_page` החיבור עדיין ניתן לריבוי שימוש.
- מדמים קצוות PD ו-PG כדי לוודא ש-`doctor` מחזיר קוד יציאה שאינו אפס במקרים של: Store מחוץ למערכת או בעומס גבוה, מספר Regions חסר, ודחיית TLS חובה.
