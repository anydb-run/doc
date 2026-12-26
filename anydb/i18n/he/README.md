<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/he/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/he/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/he/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/he/mobile.24.svg" width="100%" alt="לחצו כדי לנסות את AnyDB – מסד נתונים מבוזר רב־פרוטוקול" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB הוא בסיס נתונים מפוצל רב-פרוטוקול, שכתוב כולו ב-Rust. מבוסס על מפתח [TiKV](https://github.com/tikv/tikv)

הוא מאחד מספר פרוטוקולים על פלטפורמה מאוחדת של אחסון מפוצל, multi-tenancy ומדידת צריכה, ללא צורך בניהול קלאסטרים נפרדים לכל מנוע. תומך בהתרחבות אופקית חלקה המגיעה לסדר גודל של עשרות מיליונים, ומסוגל לשאת מיליוני חיבורים לא פעילים.

מלבד פעולה כבסיס נתונים ראשי עצמאי, AnyDB יכול להתחבר ישירות כ-replica של בסיס PostgreSQL (PG) או Valkey (Redis) קיים, להגנה גיאוגרפית מרוחקת, offload של אנליטיקס read-only והעברה גרדויאלית. יכולות מקבילות ל-MariaDB ול-Oracle עדיין נמצאות במסלול הפיתוח.

## תמיכה בפרוטוקולים

PostgreSQL ו-Valkey פעילים בצד השרת כברירת מחדל, וניתן לחדד אותם באמצעות דגלי תכונות (Cargo feature flags) לפי דרוש. MariaDB ו-Oracle אינם חלק מצירוף התכונות כברירת מחדל, ודורשים הפעלה מפורשת. כל פרוטוקול מאזן פורט ייעודי, ומבודד את מרחב המפתחות הייעודי שלו באמצעות קידומת הניתנת להגדרה, כך שקלאסטר TiKV יחיד יכול לשאת מרובי עותקי AnyDB ללא חפיפה הדדית.

| פרוטוקול | פורט כברירת מחדל | דגל תכונה | מצב כברירת מחדל | טווח תאימות ו-Replication |
| --- | --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | מופעל | פרוטוקול PostgreSQL 19 ו-Replication לוגית דו-כיוונית מבוססת `pgoutput` |
| Valkey (Redis) | `6379` | `valkey` | מופעל | פרוטוקול Valkey 9.2 (ברירת מחדל RESP2, שגרים ל-RESP3 באמצעות `HELLO 3`), Lua 5.1/פונקציות (ברירת מחדל RESP2, RESP3 באמצעות `setresp(3)`) ו-Replication של `PSYNC2`/AOF |
| MariaDB (MySQL) | `3306` | `mariadb` | כבוי, במסלול | פרוטוקול MariaDB 13.2 ו-Replication דו-כיוונית של Binlog |
| Oracle (IvorySQL) | `1521` | `oracle` | כבוי, במסלול | סמנטיקה מבוססת [IvorySQL](https://github.com/IvorySQL/IvorySQL), פרוטוקול TNS ותזרם שינויים לוגית |

בדיקות regression מקצה-לקצה המכסות תאימות לשלבי עבודה גרעיניים של אפליקציות בקוד-פתוח ומנוהלי ניהול; ראו [compat](https://atomgit.com/anydb/compat).

## עותקים והגנה גיאוגרפית מרוחקת

באמצעות איסוף תזרמי ה-Replication הישירים של כל פרוטוקול, AnyDB מסוגל לסנכרן נתונים במצב עותק, ללא שינוי בבסיס הנתונים הראשי הקיים או בקוד האפליקציה:

- הגנה מפני אסון (DR) מרוחק: הרשמה לשינויים במאגר הראשי במרכז נתונים רחוק, ואחסון מרוכז באותו קלאסטר TiKV.
- פיזור עומס read-only ודוחות: טיפול בשאילתות read-only, ייצוא סטטיסטיקות ושאיבת גיבויים, לקיזוז עומס מהמאגר המקור.
- מניעת לולאות דו-כיווניות והעברה מדרגתית: שימוש במזהה מקור transaktion למניעת לולאות Replication, תוך תמיכה בהשוואת כתיבה כפולה ובתרגילי cutover במהלך ההעברה.

## רב־שוכנים וניהול

- בידוד ארגוני ומרחב נתונים: תומך במזהי ארגון `u64` ומזהי מרחב נתונים `u64`. ארגון לא פעיל צורך כ-1 KB מטא-נתונים בלבד, בלי קצאת תהליך ייעודי או Region ריק.
- לוח זמנים לחיבורים וייבוש מצב: באמצעות [hio](https://crates.io/crates/hio) מופעל ציקל אירועים lock-free עם שיוך per-core. מצב חיבורים לא פעילים ניתן לייבוש ולהשהיה, כדי לשמור על צריכת זיכרון בסיסית סבירה.
- ניהול timeout בארבעה רמות: הערך הלא-אפסיילי הקטן ביותר בין רמות הארגון, בסיס הנתונים, המשתמש והאסיסיה נקבע כגבול ה-timeout, ומציב ייחוס אחיד על שאילתות איטיות ועסקאות ממושכות.
- מדידת צריכה וחלוקת עלויות: סטטיסטיקה אונליין על צריכת קריאה/כתיבה, חישוב ואחסון — לפי ארגון, בסיס נתונים ומשתמש — לאפשרת בניית מערכת factoring רב-ארגונית.

## אחסון מכולות בסדר גודל עצום ופילוג סינית

- אחסון מכולות בסדר גודל של מאות מיליונים: מכולות Hash, Set, ZSet, List, Stream ו-Bitmap ב-Valkey (Redis) מפוצלות למפתחות sub-keys מגורסנים ואגורות ב-TiKV. מכולות גדולות נמחקות באמצעות החלפת גרסה בשילוב ניקוי רקע אסינכרוני, בעוד שהעברת תרבות blocking מונעת על ידי תזרם שינויים והתראות בין-לינוקים (inter-core).
- פילוג סינית וחיפוש מלא: SQL Full-Text Search ו-Valkey Search משתמשים ב-[mcut](https://crates.io/crates/mcut) לפילוג סינית, וב-[lexf](https://crates.io/crates/lexf) לנרמול צורות מילים להבנת inverted index.

## מסלול: MariaDB ו-Oracle

טווח המסירה למשתמשים בשלב זה כולל PostgreSQL, Valkey ורכיבי בסיס משותפים. פרוטוקולים, דיאלקטים, תצוגות מערכת, Replication וסויות תאימות של MariaDB ו-Oracle נשמרים בעמדת הקוד ובשערי regression, אך אינם כלולים בגרסת השחרור כברירת מחדל:

- דגלי Cargo כברירת מחדל של `app/srv` ו-`app/embed` כוללים רק `pg`, `valkey`, `builtin_all` ו-`pg_abi`; לבניית MariaDB או Oracle יש להפעיל במפורש את `mariadb` או `oracle`.
- הגדרות Docker ולפיתוח מקומי מגדירות כברירת מחדל `mariadb.enabled` ו-`oracle.enabled` ל-`false`; הגדרות אינטגרציה ייעודיות יכולות להפעיל אותן מחדש.
- כרטיסי משימות רלוונטיים נמצאים ב-`issue/next/`, מסודרים לפי קטגוריות: סויות תאימות, ניהול, Replication, אפליקציות אקוסיסטם ועומס. הקו הראשי הנוכחי עדיין לא ייחד ערוצי פיתוח מקבילים עבורם.
- `./test.sh` ו-`./sh/clippy.sh` עדיין משתמשים ב-`--all-features`, ולכן בדיקות קיימות עבור שני המנועים משמשות כשערי regression, ולא כיעדי acceptance של השלב הנוכחי.

לחידוש הפעלה יש להשלים קודם את התצבר P0/P1 של PostgreSQL, Valkey ורכיבי הבסיס המשותפים, לספק לפחות מסלול acceptance אחד חוזר באפליקציה אמיתית, ולוודא שלא יפגעו שוב במנהלי הביצועים המשותפים או במסלול הפרוטוקול.

## מבנה מודולרי

| תיקייה | אחריות |
| --- | --- |
| `core/` | טיפוסים בלתי-תלויי פרוטוקול, frame codec, אונקודינג אריתמטי, סריאליזציה של tuples, מבנה יסודי ל-full-text והערכה וקטורית של ביטויים |
| `net/` | פרימיטיבים נטעל משותפים בין-פרוטוקולים והרכבת listeners |
| `kv/` | שכבת transport gRPC של TiKV, coprocessors, בקרת זרימה, Keyspace handles ותיווך עסקאות |
| `engine/` | מטא-נתוני קטלוג, AutoID, אינדקסים, אחסון עסקאות, DDL באונליין, פרטישנינג, חיפוש מלא, קטלוג ארגוני, מדידת צריכה ותפיסת שינויים |
| `sql/` | דיאלקטי SQL, ייצוג ביניים, אופטימיזציה תוכניות, מנוע ביצוע, מכונה וירטואלית ומפעילים |
| `db/pg/` | פרוטוקול PostgreSQL, ניתוח, קישור, גישה רשתית, מנוע, תצוגות מערכת והעתקה לוגית |
| `db/valkey/` | פרוטוקול Valkey, אחסון, שרת, העתקה, תורים, Lua, JSON וחילוץ מידע |
| `db/mariadb/`、`db/oracle/` | פרוטוקולים ויישומים של MariaDB ו-Oracle במפת הדרכים |
| `plugin/` | תוספי הרחבה מובנים ומתאמים התואמים ל-PG C ABI |
| `app/` | סביבת ריצה משובצת, תהליכי רקע, ממשקי ניהול וכלי שורת פקודה |
| `dev/` | תחליפי בדיקה וסביבת ריצה לעזר בפיתוח |
| `tests/` | מקרי בדיקה להערכת תואם ליבה ולאימות קצה-אל-קצה |

## התחלה מהירה באמצעות מכלים

שכפלו את [מאגר הפריסה במכלים של AnyDB](https://github.com/anydb-run/docker) כדי להפעיל בלחיצה אחת אשכול הדגמה או סביבת פיתוח מקומית עם לוחות בקרה מובנים:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# אשכול ליבה מינימלי (אחסון נתונים מותקן ב-`./data/pd` וב-`./data/tikv`)
./up.js

# או הפעלת סביבת פיתוח מקומית בלחיצה אחת, הכוללת לוחות בקרה pgAdmin 4 ו-phpMyAdmin ללא סיסמה
./dev.js
```

לענייני רשת ביבשת סין, ניתן להשתמש בכתובת AtomGit `https://atomgit.com/anydb/docker.git` כתחליף; לפרטים על אפשרויות התצורה והפרמטרים, עיינו ב-[docker](https://atomgit.com/anydb/docker).

## בנייה והרצה

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### הרצת בדיקות

בצעו `./test.sh` בספריית השורש של המאגר כדי להפעיל את כל התכונות, להריץ בדיקות שגרתיות ולרכז את הפריטים שנכשלו. במהלך הפיתוח השתמשו ב-`-p` לבחירת חבילה וב-`--test` לבחירת קבוצת בדיקות, כדי להימנע מבניית בדיקות שאינן רלוונטיות. בסוף ניתן להוסיף קטע שם של מקרה בדיקה.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

מקרי Valkey להרשאות, פקודות, רשת, צינורות ואחסון ממוקמים בהתאמה תחת `access`, `command`, `network`, `pipeline` ו-`storage`. הוסיפו מקרים חדשים לספרייה המתאימה והרשילו את המודול ב-`main.rs`. בדיקות הדורשות משַׁכֵּם גלובלי עצמאי מתבנות בנפרד.

לממשקי הניהול יש אזור עבודה עצמאי; בצעו `./app/admin/test.sh` כדי לבדוק הרשאות מקומיות וקריאה/כתיבה של צריכה. הוספת `--all` מאמתת גם פתיחת מסד נתונים אמיתי, קבוצות חישוב ותהליך מדידה; יש קודם לבנות את `anydbd`.

### תצורה

קבצי תצורה הם בפורמט [NestedText](https://nestedtext.org/) ונפתרים על ידי [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: קידומת מרחב מפתחות API v2 המשותפת לכל המנועים.
- `node_id`: מספר צומת חישוב ייחודי ברמה גלובלית.
- `auto_create_keyspace`: האם ליצור אוטומטית דרך PD אם מרחב המפתחות אינו קיים.
- `worker_core_cnt`: מספר ליבות העבודה. המערכת תשייך אוטומטית ליבת תשתית נוספת ל-CDC ול-GC.
- `admin_listen`: כתובת האזנה לממשק הניהול ולמדדי הניטור.
- `default_org_timeout`: תבנית ריתוק-זמן ברירת המחדל לארגון שנוצר, במילישניות (`0` משמעו ללא הגבלה).
- `tls_mode`: מצב אבטחת תעבורה; נתמכים `disabled`, `allow` ו-`require`; שני האחרונים דורשים הגדרת `tls_cert` ו-`tls_key` יחד.
- `pg`, `mariadb`, `oracle`, `valkey`: סעיפי תצורה עצמאיים לכל מנוע; `enabled` שולט במתג האזנה, ו-`plain_listen` מגדיר כתובת האזנה בטקסט גלוי.
- `valkey.inline_value_max_byte`: הגבול העליון לאחסון ערך משובץ; מעבר אליו מועבר למסלול מפוצל.
- `tikv.pd_endpoint_li`: רשימה מופרדת בפסיקים של כתובות צמתי PD.

## שחרור קומפילציה מוקדמת ובנייה חוצת פלטפורמות

עם כל דחיפת תג `pg-v*`, זרימת העבודה בונה במקביל בתוך מכלי Linux חבילות שחרור לששת היעדים של Linux, macOS ו-Windows (MSVC) (`anydb.pg-<os>-<arch>.tar.zst` ו-`SHA256SUMS.txt`) ומפרסמת אותן ב-GitHub Releases.

תהליך מקומי לבנייה בהדמיה, אימות ושחרור בלחיצה:

```bash
# קומפילציה חוצת פלטפורמות מקומית ב-Docker ואימות כל היעדים (מקור אימוגי ברירת מחדל: ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# תצוגה מקדימה או הרצת שחרור בלחיצה (עדכון VERSION, התחייבות, סימון תג ודחיפה ל-GitHub באמצעות SSH)
./dist.js --dry-run
./dist.js
```

פרטי משתני סביבה מחוזקים (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), עדכוני אימוגי מזוקגים ותסריטי זרימת עבודה — ראו [שחרור חוצה פלטפורמות ו-CI](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

לבדיקות עומס ביצועים ותוצאות השוואה, עיינו ב-[bench](https://atomgit.com/anydb/bench).
