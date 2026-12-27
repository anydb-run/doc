<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/he/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/he/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/he/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/he/mobile.24.svg" width="100%" alt="לחץ כדי לנסות את AnyDB – מדבר מופרז רב־פרוטוקול" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB הוא מדבר רב־פרוטוקול שנכתב כולו ב־Rust, ונבנה על ממשק אחסון מלה־בר־עמודה (key-value) מאוחד, על רונטימה משותפת בלי נעילה של שריר יחיד, ועל מוטר אחסון צפוף לוקאלי.

הוא מקיף פרוטוקולים מרובים על מוטר אחסון מאוחד, תשתית רב־שוכנים (multi-tenant) ומדידת שימוש, ללא צורך בשמירה על מופעים נפרדים לכל מוטר. תומך בהרחבה חלקה ובתייבוש והפסקה של מיליוני חיבורים פסיבים.

מלבד פעולה כבסיס נתונים ראשי עצמאי, AnyDB יכול להתחבר ישירות כ-replica של בסיס PostgreSQL (PG) או Valkey (Redis) קיים, להגנה גיאוגרפית מרוחקת, offload של אנליטיקס read-only והעברה גרדויאלית. יכולות מקבילות ל-MariaDB ול-Oracle עדיין נמצאות במסלול הפיתוח.

## תמיכה בפרוטוקולים

PostgreSQL ו־Valkey מופעלים כברירת מחדל בצד השרת, וניתן לצרם אותם לפי דרישה באמצעות דגלי תכונות של Cargo. MariaDB ו־Oracle אינם חלק ממכלול התכונות כברירת מחדל ויש להפעיל אותם במפורש. כל פרוטוקול מקשיב בפורט עצמאי ומתבודד באמצעות קידומת מרחב־מפתח (keyspace prefix), ומאפשר למופע אחד לארח מספר חללי עבודה בלי הפרעה הדדית.

- PostgreSQL (`pg`, מופעל כברירת מחדל, פורט ברירת מחדל `5432`): פרוטוקול PostgreSQL 19 והרפליקציה לוגית דו־כיוונית מבוססת `pgoutput`.
- Valkey (`valkey`, מופעל כברירת מחדל, פורט ברירת מחדל `6379`): פרוטוקול Valkey 9.2 (ברירת מחדל RESP2, שדרוג ל־RESP3 דרך `HELLO 3`), Lua 5.1/פונקציות (ברירת מחדל RESP2, RESP3 מופעל דרך `setresp(3)`) והרפליקציה `PSYNC2`/AOF.
- MariaDB (`mariadb`, כבוי כברירת מחדל, במפת הדרכים, פורט ברירת מחדל `3306`): פרוטוקול MariaDB 13.2 והרפליקציה דו־כיוונית של Binlog.
- Oracle (`oracle`, כבוי כברירת מחדל, במפת הדרכים, פורט ברירת מחדל `1521`): סמנטיקה מבוססת [IvorySQL](https://github.com/IvorySQL/IvorySQL), פרוטוקול TNS וזרם שינויים לוגי.

בדיקות regression מקצה-לקצה המכסות תאימות לשלבי עבודה גרעיניים של אפליקציות בקוד-פתוח ומנוהלי ניהול; ראו [compat](https://atomgit.com/anydb/compat).

## עותקים והגנה גיאוגרפית מרוחקת

באמצעות איסוף תזרמי ה-Replication הישירים של כל פרוטוקול, AnyDB מסוגל לסנכרן נתונים במצב עותק, ללא שינוי בבסיס הנתונים הראשי הקיים או בקוד האפליקציה:

- גיבוי גיאוגרפי רחוק: הרשמה לשינויים במאגרים ראשיים (upstream primary) במרכזי נתונים ברחבי העולם, והמשכה שלהם לאחסון מלה־בר־עמודה מאוחד.
- פיזור עומס read-only ודוחות: טיפול בשאילתות read-only, ייצוא סטטיסטיקות ושאיבת גיבויים, לקיזוז עומס מהמאגר המקור.
- מניעת לולאות דו-כיווניות והעברה מדרגתית: שימוש במזהה מקור transaktion למניעת לולאות Replication, תוך תמיכה בהשוואת כתיבה כפולה ובתרגילי cutover במהלך ההעברה.

## רב־שוכנים וניהול

- בידוד ארגון ומדבר: תומך במזהה ארגון `u64` ובמזהה מדבר `u64`. ארגון פסיב צורך כ־1 KB בלבד של מטא־דאטה, ואינו מקצה שרירים ייעודיים או אזורים ריקים.
- לוח זמנים לחיבורים וייבוש מצב: באמצעות [hio](https://crates.io/crates/hio) מופעל ציקל אירועים lock-free עם שיוך per-core. מצב חיבורים לא פעילים ניתן לייבוש ולהשהיה, כדי לשמור על צריכת זיכרון בסיסית סבירה.
- ניהול timeout בארבעה רמות: הערך הלא-אפסיילי הקטן ביותר בין רמות הארגון, בסיס הנתונים, המשתמש והאסיסיה נקבע כגבול ה-timeout, ומציב ייחוס אחיד על שאילתות איטיות ועסקאות ממושכות.
- מדידת צריכה וחלוקת עלויות: סטטיסטיקה אונליין על צריכת קריאה/כתיבה, חישוב ואחסון — לפי ארגון, בסיס נתונים ומשתמש — לאפשרת בניית מערכת factoring רב-ארגונית.

## אחסון מכולות בסדר גודל עצום ופילוג סינית

- אחסון מאות מיליוני קונטיינרים: קונטיינרי Hash, Set, ZSet, List, Stream ו־Bitmap ב־Valkey (Redis) מתפצלים למפתחות־בת גרסאיות ונשמרים באחסון מלה־בר־עמודה. קונטיינרים גדולים מוחקים באמצעות החלפת גרסה בשילוב ניקוי רקע אסינכרוני, בעוד שהעוררות של תורי חסימה מונעת על ידי זרמי שינויים והודעות בין־שרירים.
- פילוג סינית וחיפוש מלא: SQL Full-Text Search ו-Valkey Search משתמשים ב-[mcut](https://crates.io/crates/mcut) לפילוג סינית, וב-[lexf](https://crates.io/crates/lexf) לנרמול צורות מילים להבנת inverted index.

## מסלול: MariaDB ו-Oracle

טווח המסירה למשתמשים בשלב זה כולל PostgreSQL, Valkey ורכיבי בסיס משותפים. פרוטוקולים, דיאלקטים, תצוגות מערכת, Replication וסויות תאימות של MariaDB ו-Oracle נשמרים בעמדת הקוד ובשערי regression, אך אינם כלולים בגרסת השחרור כברירת מחדל:

- דגלי Cargo כברירת מחדל של `app/srv` ו-`app/embed` כוללים רק `pg`, `valkey`, `builtin_all` ו-`pg_abi`; לבניית MariaDB או Oracle יש להפעיל במפורש את `mariadb` או `oracle`.
- הגדרות Docker ולפיתוח מקומי מגדירות כברירת מחדל `mariadb.enabled` ו-`oracle.enabled` ל-`false`; הגדרות אינטגרציה ייעודיות יכולות להפעיל אותן מחדש.
- כרטיסי משימות רלוונטיים נמצאים ב-`issue/next/`, מסודרים לפי קטגוריות: סויות תאימות, ניהול, Replication, אפליקציות אקוסיסטם ועומס. הקו הראשי הנוכחי עדיין לא ייחד ערוצי פיתוח מקבילים עבורם.
- `./test.sh` ו-`./sh/clippy.sh` עדיין משתמשים ב-`--all-features`, ולכן בדיקות קיימות עבור שני המנועים משמשות כשערי regression, ולא כיעדי acceptance של השלב הנוכחי.

לחידוש הפעלה יש להשלים קודם את התצבר P0/P1 של PostgreSQL, Valkey ורכיבי הבסיס המשותפים, לספק לפחות מסלול acceptance אחד חוזר באפליקציה אמיתית, ולוודא שלא יפגעו שוב במנהלי הביצועים המשותפים או במסלול הפרוטוקול.

## מבנה מודולרי

- `core/`: סוגי בסיס בלתי־תלויים בפרוטוקול, קידוד אריתמטי, סריקליזציה של טיפלים, תשתית טקסט מלא וביצוע ביטויים וקטוריים.
- `net/`: פרימיטיבי רשת משותפים בין־פרוטוקולים והרכבת מקשיבים.
- `kv/`: ממשק אחסון מאוחד (`spi`), פורמט צפוף, מוטר LSM לוקאלי, טרנזקציות MVCC, ניתוב שארדים, RPC וצבירה אסינכרונית.
- `engine/`: מטא־דאטת קטלוג, AutoID, אינדקסים, אחסון טרנזקציות, DDL מקוון, חלוקה לחלקים, חיפוש טקסט מלא, קטלוג ארגוני, מדידת שימוש וצפיית שינויים (change capture).
- `sql/`: לשונות SQL, ייצוג ביניים, אופטימיזציית תוכניות, מבצע, מכונה וירטואלית וטריגרים.
- `db/pg/`: פרוטוקול PostgreSQL, ניתוח, קישור (binding), גישה רשתית, מוטר, תצוגות מערכת והרפליקציה לוגית.
- `db/valkey/`: פרוטוקול Valkey, אחסון, שרת, הרפליקציה, תורים, Lua, JSON וחיפוש.
- `db/mariadb/`, `db/oracle/`: פרוטוקולי MariaDB ו־Oracle ומימושים, במפת הדרכים.
- `plugin/`: פלאגיני הרחבה מובנים וממתב תאימות PG C ABI.
- `app/`: רונטימה מוטמעת, שד (daemon) של שירות, ממשק ניהול וכלי־קומנד־שורה.
- `dev/`: סטאבי בדיקה ורונטימה עזרית לפיתוח.
- `tests/`: מקרי בדיקה להערכת תאימות ליבה ולאימות קצה־לקצה.

## התחלה מהירה באמצעות מכלים

הקלונו את [מאגר פריסת קונטיינרים העצמאי של AnyDB](https://github.com/anydb-run/docker), ופתחו במצוה אחת סביבת פיתוח מקומית בעלת צומדה בודד או קונסולה מובנית:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# שירות צומדה־בודד מינימלי (אחסון נתונים נהדק אל ./data/anydb)
./up.js

# או פתחו במצוה אחת סביבת פיתוח מקומית, הכוללת קונסולות pgAdmin 4, phpMyAdmin ו־DbGate ללא סיסמה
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
```

- `keyspace_prefix`: קידומת מרחב־מפתח משותפת לכל המוטרים.
- `node_id`: מספר צומדה ייחודי גלובלי.
- `auto_create_keyspaces`: האם ליצור את מרחב־המפתח אוטומטית אם אינו קיים.
- `worker_core_cnt`: מספר ליבות העבודה. המערכת תשייך אוטומטית ליבת תשתית נוספת ל-CDC ול-GC.
- `admin_listen`: כתובת האזנה לממשק הניהול ולמדדי הניטור.
- `default_org_timeout`: תבנית ריתוק-זמן ברירת המחדל לארגון שנוצר, במילישניות (`0` משמעו ללא הגבלה).
- `tls_mode`: מצב אבטחת תעבורה; נתמכים `disabled`, `allow` ו-`require`; שני האחרונים דורשים הגדרת `tls_cert` ו-`tls_key` יחד.
- `pg`, `mariadb`, `oracle`, `valkey`: סעיפי תצורה עצמאיים לכל מנוע; `enabled` שולט במתג האזנה, ו-`plain_listen` מגדיר כתובת האזנה בטקסט גלוי.
- `valkey.inline_value_max_byte`: הגבול העליון לאחסון ערך משובץ; מעבר אליו מועבר למסלול מפוצל.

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
