# anydb_frame

מסגרות דחיסה אדפטיביות, המספקות קידוד LZ4 עם בדיקות תקינות CRC32 עבור רשומות, דפים וקבצי spill.

עומסים קצרים ועומסים שאינם ניתנים לדחיסה מאוחסנים כפי שהם; מסגרת נוספת רק כאשר הדחיסה אכן מניבה יתרון. כותרת המסגרת רושמת את האורך המקורי ואת IEEE CRC-32. בעת הפענוח, מספר הקסם, הגרסה, האורך וסיכום הבדיקה כולם מאומתים, ומזהים קיצורים ונזקים. המקסימום המוגדר כברירת מחדל עבור הפלט הפוענך הוא 64 MiB.

## שימוש

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pack");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("compressible payloads are framed"),
}
```

לקריאות בתדירות גבוהה, חזרו על שימוש באותו בופר:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## ממשק

- `Frame::pack_adaptive`: עומסים קצרים ועומסים שאינם ניתנים לדחיסה מוחזרים כפי שהם; עומסים גולמיים המתחילים במספר הקסם של המסגרת תמיד ממוסגרים, כדי להבטיח שניתן להבחין בין שתי הצורות.
- `Frame::pack_adaptive_into`: כותב לבופר של הקורא ומחזיר את שימוש בבופר הדחיסה באמצעות `scratch` נפרד; כאשר דוחסים שוב ושוב נתונים באותו גודל, לא מאפס שוב את הבופר.
- `Frame::unpack`: קלט בלתי-ממוסגר נשאב ישירות; קלט ממוסגר מופענך ומוחזר כבתים בבעלות.
