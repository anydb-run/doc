# anydb_cli

`anydb` הוא נקודת הכניסה המאוחדת לשורת הפקודה של anydb: הוא גם לקוח אינטראקטיבי ב-Rust טהור עבור PostgreSQL v3 וגם כלי תפעול מרכזי לארגונים, מסדי נתונים, תפקידים, שכפול וחיוב. הקובץ הבינארי נקרא `anydb`, הקראט נקרא `anydb_cli`, והוא נמנע במכוון מהסתמכות על `app/embed` כדי שאפשר יהיה לבנות אותו במקביל למנוע המובנה.

שכבת הפרוטוקול משתמשת מחדש ישירות במסגור ובתעבורת TLS מ-[`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), וכן בחבילות ההתחלה, SCRAM-SHA-256, קידוד/פיעוד `RowDescription` ו-`DataRow` מ-[`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). פקודות מרחב מפתחות ובדיקת בריאות נגישות דרך PD HTTP API v2 ואינן דורשות התחלת סביבת הפעלת לקוח ה-TiKV.

## תכונות

- בסביבת הפעלה של `hio` בליבה בודדת, חיבורים, TLS ובקשות PD HTTP מטופלים כולם בליבה הנוכחית, ללא מצב משותף בין רצועות.
- `clap_args` מטפל בניתוח שורת הפקודה ותומך אוטומטית ב-`--version` / `--help`; לכל פקודה משנה יש עמוד עזרה ייעודי.
- `serde_nt` קורא תצורת NestedText; סדר העדיפויות קבוע: שורת הפקודה > משתנים סביבתיים > `.nt` > ברירות מחדש.
- אימות תומך בטקסט פתוח, MD5 ו-SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ו-`--no-tls` שולטים באבטחת התעבורה; `--no-tls` בעל העדיפות הגבוהה ביותר.
- תוצאות מוצגות באופן אחיד כטבלאות מיושרות, CSV או JSON; ב-JSON, מספרים שלמים, מספרים עשרוניים וערכים בוליאניים שומרים על סוגיהם המקורי, בעוד שאר הערכים מוצאים כמחרוזות.
- כאשר השרת מחזיר `42501`, התהליך יוצא עם קוד שאינו אפס ומדפיס HINT מעשי.

## בנייה והפעלה

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

אפשר גם להריץ אותו ישירות:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## אפשרויות כלליות

| אפשרות | תיאור |
| --- | --- |
| `--host <HOST>` | כתובת PostgreSQL / anydbd, ברירת מחדל `127.0.0.1` |
| `--port <PORT>` | פורט, ברירת מחדל `5432` |
| `--user <USER>` | תפקיד התחברות, שאפשר לכתוב כ-`role@org` |
| `--password <PASSWORD>` | סיסמה; אם לא צוינה, תקרא את `PGPASSWORD` |
| `--database <DATABASE>` | מסד הנתונים היעד |
| `--org <ORG>` | ארגון המושב; גובר על הארגון שב-`role@org` |
| `--keyspace-prefix <PREFIX>` | קידומת מרחב המפתחות של ממשק API v2, ברירת מחדל `anydb` |
| `--pd <PD>` | כתובת HTTP של PD, ברירת מחדל `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | כפיית שימוש בטקסט רגיל, תוך התעלמות מ־`sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; ברירת מחדל `table` |
| `--config <PATH>` | קורא קובץ תצורה בפורמט `.nt` |

קידומת `--keyspace-prefix` שסופק במפורש נשלח אל anydb כפרמטר ההפעלה `keyspace`, ובו־זמנית משמש את הפקודות־המשנה `keyspace` ו־`doctor` כדי לגשת ל־PD API v2.

הניתוב לפי התחברות מותאם ל־`pg/server`:

1. `--org` מועבר באמצעות פרמטר ההפעלה `org` וכן באמצעות `options=-c org=...`.
2. `--user role@org` מעביר את שם התפקיד המורכב ישירות אל השרת לצורך פתרון.
3. SNI של TLS משתמש ב־`--host`; כאשר תעודת אבטחה מתעלמת מהנוסחה `<org>.domain`, השרת פותר את ה־org מהתווית השמאלית ביותר.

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
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` משמש כערך גיבוי עבור `statement_timeout` רק כאשר לא צוינו במפורש פרמטרי זמן־השהיה ב־`org create` / `org set-timeout`. ממשק השורה הפקודתית אינו מטיל סף עליון גלובלי; הגבול בפועל הוא הערך הקטן ביותר שאינו אפס בין שכבות ה־org, מסד הנתונים, התפקיד והמושב.

## פקודות־משנה

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ניתן לחזרה עליו. במצב אינטראקטיבי, פקודות מסתיימות ב־`;`, ו־`\q`, `quit` או `exit` מסיימים את המושב. `RowDescription` ו־`DataRow` מנותחים ישירות בידי שכבת הפרוטוקול; מצב טבלה אוסף שורות כדי לחשב את רוחבות העמודות; גם CSV / JSON נתמכים.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` מבצע מטעם ברירת המחדל פעולת טעינה בלבד; אם מרחב המפתחות אינו קיים, יש להוסיף `--auto-create` כדי לשלוח בקשת `POST /pd/api/v2/keyspaces`. `state` מחזיר קוד יציאה שאינו אפס כאשר המצב אינו `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` מבצע `SET anydb.org` במושב הנוכחי ואינו שומר את השינוי לאחר יציאת התהליך; פקודות בהמשך צריכות להעביר במפורש את `--org acme`.

פרמטרי תזמון תומכים בסיומות `ms`, `s`, `m`, `h` ו-`d`, ומייצרים `CREATE ORG ... WITH (...)` או `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

כאשר פקודת `SET` חורגת מתקרת הארגון הנוכחית או מגדירה תקרה פנים־ארגונית ל־`0`, השרת מחזיר `42501`; ה־CLI מציג זאת כפי שהיא ומציע להפחית את הערך או ליצור קשר עם `OrgAdmin`. `RESET` גורם לשכבת הילד לרשת מחדש את תקרת הארגון.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

תפקידים מאוחסנים ב־`SYS_META_ROLE` (טבלה פיזית 14) ומבודדים לפי ארגון; תפקיד באותו שם אינו נראה בארגונים אחרים. גם `--conn-limit` ותקרות התזמון מוגבלות באותה צורה על ידי תקרת הארגון.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` מבצעת דילוג לפי מפתח (keyset pagination) באמצעות `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), ומחשבת האש XOF דטרמיניסטי ברוחב 256 סיביות (`ihash`) באופן זורם שורה אחרי שורה, בזיכרון O(1). כל בלוק משווה את מספר השורות ואת ההאש; סטייה ראשונה מציגה את מספר השורות שאומתו ומחזירה קוד יציאה שאינו אפס. `--sslmode` / `--no-tls` נוגעים בשני קצוות בו־זמנית.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

שואליות קריאה־בלבד מול `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ו־`pg_billing_usage_daily`. `export` חוזר אוטומטית ל־CSV כאשר הפורמט הגלובלי הוא `table`; השתמשו ב־`--format json` לייצוא ב־JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

בודק ברצף את גרסת PD, את מצב מרחב המפתחות של API v2, את מספר האזורים, את רשימת המאגרים (כולל `slow_score` אם PD מספק אותו), ואת חיבוריות הטקסט הרגיל וכן את תגובת `SSLRequest` על פורט PostgreSQL. קוד יציאה שאינו אפס יוחזר כאשר בדיקות PD, TiKV (מספר האזורים או מצב המאגרים) או PostgreSQL נכשלות, או כאשר מרחב מפתחות חסר או מושבת, מאגר אינו זמין או מנוקז, או ש-`slow_score` עולה על 1; פלט האבחון המלא עדיין יופק.

## הערות על TLS

- `disable`: שולח רק `StartupMessage` בטקסט רגיל.
- `allow`: שולח תחילה `StartupMessage` בטקסט רגיל; אם השרת דוחה אותו (למשל, `28000`), מתחבר מחדש ומשדרג ל-TLS באמצעות `SSLRequest`. תואם ל-libpq.
- `prefer`: שולח תחילה `SSLRequest`; משדרג ל-TLS אם השרת מקבל, וחוזר לטקסט רגיל אם נדחה או שהידור היד נכשל.
- `require`: שדרוג ל-TLS הוא חובה, אך התעודה אינה מאומתת (תואם למשמעות של libpq).
- `verify-ca`: מאמת את שרשרת התעודות אך לא את שם המארח; `verify-full`: מאמתת הן את השרשרת והן את שם המארח. תעודת השורש נקראת תחילה מ-`SSL_CERT_FILE`; אם לא, חבילות המערכת הנפוצות (Debian, RHEL, Alpine ונתיבים נוספים) נבדקות ברצף, וסופו של דבר נעשה שימוש בתיקיית `SSL_CERT_DIR` כפיתרון גיבוי אחרון.

## מגבלות ידועות

- `repl slot-status` מפיק את ה-LSN הגולמי מ-`pg_replication_slots`; למדידת השהיה מקצה לקצה עבור `pgoutput` ו-`ResolvedTs` של TiKV נדרש חיבור ישיר לזמן הריצה של TiKV/CDC, וה-CLI הזה אינו יוצר חיבור כזה.
- `doctor` מדווח על PD, מרחב המפתחות, מספר האזורים הכולל, בריאות המאגרים (כולל `slow_score` ש-PD חושף) וזמינות פורט PG; לצורך חלוקת האזורים לפי טבלה וגילוי נקודות חמות נדרשים ממשקי סטטיסטיקה נוספים של PD.

## בדיקות

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

כיסוי הבדיקות:

- ניתוח `clap_args`, עדיפות הגדרות `serde_nt`, `--sslmode` / `--no-tls`, ופורמט יעד `role@org`.
- יצירת SQL, ניתוח מתיקון, פורמט JSON/CSV, ולוגיקת חיתוכי hash.
- תגובת mock קלה ל-PG Wire המבוססת על מאזין `pg/net`: אימות בטקסט רגיל ו-SCRAM-SHA-256, `shell -c`, `billing current`, אימות העברת DDL של `org create`, והעברת `42501`.
- `sslmode=allow` מתחבר מחדש ומשדרג ל-TLS לאחר שטקסט רגיל נדחה עם `28000`; ההתחברות נשארת זמינה לשימוש חוזר לאחר שגיאת `hash_page`.
- מדמה קצות PD ו-PG כדי לוודא ש-`doctor` מחזיר קוד יציאה שאינו אפס כאשר Store אינו זמין או עמוס מדי, מספר האזורים חסר, או ש-TLS הנדרש נדחה.
