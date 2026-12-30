# ultra_loglog

ספריית אומדן קרדינליות UltraLogLog התומכת ב-`no_std` וב-`alloc`, המיישמת את קידוד הרישום 8-ביטי ואת האומדן FGRA בצורה סגורה שהציע Otmar Ertl ב-VLDB 2024.

משתמשת ב-[fearless_simd](https://crates.io/crates/fearless_simd) להאצת מיזוג רישומים באמצעות וקטור, ב-[libm](https://crates.io/crates/libm) לחישובים מתמטיים ללא ספריית התקן, וב-[ihash](https://crates.io/crates/ihash) להשתת בייטים ברירת מחדל.

## הערכת ביצועים

תוצאות המדידה בפועל של מבחני הביצועים, שרצו בבניית release על Apple Silicon, מוצגות להלן.

תפוקת המיזוג (השוואה בין יישום וקטורי ליישום ייחוס סקלרי):

- `p=10` (רישום בגודל 1024 בתים): וקטורי `91.5 ns` (`11.19 GB/s`), סקלרי `941.9 ns`, האצה `10.30x`
- `p=12` (רישום בגודל 4096 בתים): וקטורי `370.9 ns` (`11.04 GB/s`), סקלרי `4150.9 ns`, האצה `11.19x`
- `p=14` (רישום בגודל 16384 בתים): וקטורי `1488.4 ns` (`11.01 GB/s`), סקלרי `26190.1 ns`, האצה `17.60x`

תפוקת הוספה חד-פעמית ותפוקת הוסה במנות מורחבות לארבעה מסלולים (מיליון השתתי 64-ביט אקראיים):

- `p=10`: חד-פעמי `1.75 ns/op` (`570.5 M/s`), במנה `1.59 ns/op` (`630.5 M/s`)
- `p=12`: חד-פעמי `2.32 ns/op` (`431.2 M/s`), במנה `2.16 ns/op` (`463.4 M/s`)
- `p=14`: חד-פעמי `3.79 ns/op` (`263.6 M/s`), במנה `3.44 ns/op` (`290.7 M/s`)

הערכת דיוק (קרדינליות `100000`, 256 ניסויים בלתי תלויים):

- `p=10` (זיכרון 1024 בתים): סטייה ממוצעת `-0.034%`, שגיאה יחסית סטנדרטית נמדדת `2.304%`, ערך תאורטי `2.444%`, ערך תאורטי של HyperLogLog באותו נפח זיכרון `3.250%`
- `p=12` (זיכרון 4096 בתים): סטייה ממוצעת `-0.162%`, שגיאה יחסית סטנדרטית נמדדת `1.200%`, ערך תאורטי `1.222%`, ערך תאורטי של HyperLogLog באותו נפח זיכרון `1.625%`

## מאפיינים

- טווח פרמטר הדיוק מוגבל ל-`4..=20`; מחוץ לטווח או בהתאמה לא נכונה של דיוק - מוחזרת שגיאה במפורש
- רישום בבת יחיד מקודד לפי `(k << 2) | h`; `0` מסמן מקום פנוי; 6 הביטים העליונים רושמים את הדירוג הראשי ו-2 הביטים התחתונים רושמים את ביטי ההיסטוריה המשניים
- ההוספה והמיזוג משתפים באותם כללי מעבר רישום; מקיימים את החלפיות, ההתאבכות והאידימפוטנטיות
- ליבת המיזוג מיושמת בהוראות וקטור ללא ענפים; שקולה בי-אחר-בי ליישום הייחוס הסקלרי
- פורמט סידור מובנה, הכולל מספר קסם, גרסה, שדות שמורים ובדיקת תקפות רישומים; תומך באומדן ישיר באמצעות תצוגת השאלה ללא העתקה
- יישום Rust בטוח לחלוטין, ללא `unsafe`

## הדגמת שימוש

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // כתיבת קבוצות מפתחות חופפות לשתי סקיצות נפרדות.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // שימוש במיזוג רישומים וקטורי.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // סידור ובדיקה וקריאה באמצעות תצוגת השאלה ללא העתקה.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## תיאור הממשק

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: קבועים לגבולות הדיוק ולאורך כותרת הסידור
- `UltraLogLog`: סקיצה משתנה לאומדן קרדינליות; מספקת `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: תצוגה קריאה-בלבד ללא העתקה המבוססת על בייטים מסודרים; מספקת `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: פונקציית מיזוג מקומית של בייטי רישום, המבוססת על הוראות וקטור
- `merge_bytes_scalar`, `merge_reg_scalar`: פונקציות מיזוג ייחוס סקלרי; לשם אימות שקילות והשוואת ביצועים
- `Error`: אפינת שגיאות המוחזרת כישלון באימות פרמטרים, במיזוג או בפירוק; מיישמת את `Display` ואת `core::error::Error`
