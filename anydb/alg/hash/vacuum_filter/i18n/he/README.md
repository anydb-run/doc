# vacuum_filter

Vacuum Filter דינמי, תומך בכתיבה, שאילתה ומחיקה בעומס גבוה, מיועד לתרחיסי `no_std` ווקטורציה ניידת.

מבוסס על Alternate Range addressing של Wang & Zhou (VLDB) ואינבולוציה סימטרית, תומך בנצולת גבוהה של תאים תוך שמירה על מקומיות. בעת חריגה מגבול שרשרת הגירוש, מתבצעת אי-הופכה מלאה של כל ההחלפות בסדר הפוך ומוחזר `Error::Full`, להבטחה שמפתחות שנכתבו לא יאבדו.

מספק `Vf8` ו-`Vf16` ברוחב חיווי שונה, שניהם כוללים ליבת התאמת דליים וקטורית ללא `unsafe`; בסביבת `no_std` נעשה שימוש אוטומטי ב-backend הבסיסי של פלטפורמת היעד.

${ ./bench.md }

## שימוש

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // הסרת מפתח אחד, שאר המפתחות שנכתבו נותרים גישיים.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // שאילתה בלוח מנצלת ערכי pre-hash ומיישמת התאמה וקטורית מתחלפת.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 מפחיתה את שיעור הטשטוש, והממשק שומר על סימטריה מול Vf8.
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## ממשק

`Vf8` ו-`Vf16` חושפים קבוצת שיטות סימטרית:

- `with_capacity(item_n)`: הקצאת מערך דליים לפי הקיבולת המבוקשת, עם טיפול אוטומטי בגבולות קיבולת אפס וקיבולת מינימלית.
- `insert_hash(hash)` / `insert_key(key)`: כתיבת ערך pre-hash או מפתח ראשוני; בעת חריגה מגבול הגירוש מתבצעת אי-הופכה מלאה ומוחזר `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: התאמת תאי חיווי בדלי הראשי ובדלי הריזרבי במקביל.
- `contains_batch(hash_li, out)`: שאילתה בלוח לפי הקידום המשותף של קטעי הקלט והפלט.
- `delete_hash(hash)` / `delete_key(key)`: הסרת עותק חיווי תואם אחד, ומחזירה אם המחיקה הצליחה.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: קריאת המצב הנוכחי ועלות אחסון החיוויים.
- `clear()`: ניקוי כל התאים תוך שימור הזיכרון שהוקצה.

## סוגי שגיאה

- `Error::Full`: הגיע גבול הגירוש ואי-אפשר להמשיך בהוספה, כל האי-הופכה הושלמה.
- `Error::CapacityOverflow`: חישוב הקיבולת חרג מתחום הזיכרון הגישים.

## תכונות ותלויות

באופן מחדל, התכונה `std` מפעילה פיצול פקודות וקטוריות בזמן הרצה; לאחר כיבוי תכונות מחדל, התלות היחידה היא ב-`alloc`.

- [ihash](https://crates.io/crates/ihash): חישוב גישון של מפתחות ראשוניים.
- [fearless_simd](https://crates.io/crates/fearless_simd): התאמה וקטורית מאובטחת וניידת.
