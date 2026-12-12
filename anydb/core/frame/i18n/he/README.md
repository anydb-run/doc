# anydb_frame

מסגרות דחיסה אדפטיביות המספקות קידוד LZ4 עם אימות שלמות CRC32 עבור רשומות, עמודים וקבצי overflow.

עומסים קצרים ועומסים שאינם ניתנים לדחיסה נשמרים כפי שהם; מסגרת נוספת רק כאשר הדחיסה אכן מניבה תועלת. ראש המסגרת רושם את האורך המקורי ואת CRC-32 של IEEE; בעת הפירוק נבדקים באופן אחיד המספר המגנטי, הגרסה, האורך והסיכום הבדיקתי, כך שניתן לזהות קיצוץ ונזק. הגביל המרטי בברירת המחדל לתוצאת הפירוק הוא 64 MiB.

## שימוש

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("אריזה");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("פריקה") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("עומס ניתן לדחיסה יקבל מסגרת"),
}
```

בקריאות בתדירות גבוהה ניתן לשחזר את אותו חלק מהזיכרון הזמני:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("אריזה");
```

## ממשק

- `Frame::pack_adaptive`: עומסים קצרים ועומסים שאינם ניתנים לדחיסה מוחזרים כפי שהם; עומס מקורי הפותח במספר המגנטי של המסגרת תמיד מקבל מסגרת, כדי להבטיח ששתי הצורות ניתנות להבחנה.
- `Frame::pack_adaptive_into`: כותב לזיכרון הזמני של הקורא ומשתמש ב-`scratch` נפרד כדי לשחזר את זיכרון הדחיסה; בדחיסה חוזרת באותו גודל אין איפוס מחדש.
- `Frame::unpack`: קלט ללא מסגרת מוחזר כהשאלה ישירה; קלט עם מסגרת מוחזר כבתים בעליה לאחר הפירוק.
