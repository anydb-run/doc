# mcut_bench

כלי בדיקת ביצועים עצמאי, המשווה בהשוואה אופקית תחת אותו קורפוס ופרמטרי מיטוב של המcompילator את [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) מול ספריות פילוח מילים נפוצות ב-Rust ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) מבחינת יבול, זיכרון הערימה בעת הפעלה קרה וצריכת RSS של התהליך.

הכלי מיועד אך ורק לבדיקות מקומיות ואיסוף נתונים, ואינו מפורסם כלפי חוץ.

## אופן הרצה

```bash
# הרצת בדיקת זיכרון ו-throughput בתהליכי משנה עצמאיים לכלל המנועים
cargo run --profile bench -p mcut_bench

# פלט תוצאות JSON לצריכת תרשימי SVG ויוצרי מסמכים
cargo run --profile bench -p mcut_bench -- --json data/local.json

# יצירת תרשימי SVG להשוואה וכתיבה למסמכי בדיקה בסינית-אנגלית
./bench/bench.js --local

# הדפסת תוצאות פירוק Precise / Search למשפטי ניסוי נפוצים בסינית פשוטה/מסורתית ומשפטים מעורבים
cargo run --profile bench -p mcut_bench -- --sample
```

## עיצוב הבדיקה

- הפרדת תהליכים: במצב הבקרה הראשי ברירת המחדל, יוצר תהליך משנה עצמאי של `--worker <engine>` לכל מנוע, ומונע זיהום הדדי של זיכרון heap ו-`Max RSS` עקב מטמון סטטי פנימי או מילונים טעונים בספריות שונות.
- סטטיסטיקת זיכרון: באמצעות ספירה אטומית של `#[global_allocator]` מותאם, רישום בזמן אמת של בתים חיים ב-heap, שיא ה-heap ומספר הפיחות, ובאמצעות `libc::getrusage` לאיסוף קבוצת התקיים האמיתית בהרמה הגבוהה (ה-`Max RSS`).
- כיסוי תרחישים: השוואה בו-זמנית של `mcut-stream` (מילון גדול ברירת מחדל), `mcut-sm` (מילון קטן), `mcut-zh` מול קווי בסיס עיקריים, הכולל משפטים קצרים בסינית פשוטה (`zh_short`), טקסטים ארוכים בסינית פשוטה (`zh_doc`), טקסטים ארוכים בסינית מסורתית (`zht_doc`), מצב חיפוש סינית (`zh_search`), טקסטים ארוכים ביפנית (`ja_doc`), טקסטים ארוכים בתאית (`th_doc`) וטקסט מעורב ארוך בשבע שפות (`mixed_doc`).
- טווח השוואה: `charabia` מפעיל `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` במסגרת הלא-מקוונת הזמינה (לא כולל תכונות `japanese` ו-`korean` הדורשות הורדת מילונות גדולים דרך רשת בשלב הבנייה).
