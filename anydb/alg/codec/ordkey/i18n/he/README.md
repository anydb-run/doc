# ordkey

ספריית קידוד מפתחות טופל שומרת סדר ודו-חד-חד-ערכית עבור מנועי אחסון, שכבת אינדקס ומטא-נתוני אובייקטים, תומכת ב-`no_std` וב-Rust בטוחה בלבד, ומאיצה סריקת בתי אפס והיפוך סיביות בעזרת [fearless_simd](https://crates.io/crates/fearless_simd).

מקיימת חד-חד-ערכיות, אי-קידומיות ואיזומורפיזם קפדני שומר סדר; כל שרשור טופלים ניתן לפענוח יחיד והפיך, ללא תוויות הפרדה היוריסטיות או ניחושי קיצוץ.

## תכונות

- מיפוי סדר מלא של מספרים ברוחב קבוע: מכסה מספרים שלמים לא מסומנים, מספרים שלמים מסומנים עם היפוך סיבית הסימן, מספרי נקודה צפה IEEE-754 בסדר מלא וערכי בוליאני, ובמקביל תומך בגרסאות יורדות קפדניות עם היפוך סיביות
- קידוד בתים באורך משתנה ללא בריחה: בסדר עולה `0x00` מומר ל-`0x00 0xFF` ומסתיים ב-`0x00 0x00`; קלט רגיל ללא בתי אפס מוסיף רק 2 בתים של תקורה, והסדר היורד הוא המשלים הביטי המדויק שלו
- גבול עליון מדויק לקידומת: `prefix_end` ו-`bytes_prefix_bounds` מחשבים את הגבול העליון המינימלי שאינו חופף; קלט שכולו `0xFF` מחזיר במפורש `None`, כדי למנוע עטיפה שקטה
- פענוח קפדני ותקני: `KeyCursor` ומפענח הבתים דוחים קיטוע, בריחות לא חוקיות, ערכי בוליאני לא חוקיים ובתים מזוהמים בסוף
- מימוש ללא `unsafe`, שיכול לפעול בסביבת `no_std` בתוספת `alloc`

## הדגמת שימוש

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // קידוד טופל של גרסת אובייקט מורכב: (תווית תחום, מספר דלי, מפתח אובייקט, חותמת זמן יורדת).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // חישוב טווח קידומת חצי-פתוח מדויק, לתמיכה בסריקה קפיצית עם קיפול מפרידים.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## תיאור הממשק

- `KeyEncoder`: מקודד טופלים שרשרתי, תומך בגרסאות עולות ויורדות של טיפוסים בסיסיים, בכתיבת מחרוזות בתים עם סיום ובכתיבת קידומות ללא סיום
- `KeySink`: הפשטה של פלט המקודד, עם מימוש ברירת מחדל `Vec<u8>`
- `KeyCursor`: מפענח סדרתי ללא העתקה; `finish` מאמת בקפדנות שאין בתים שיוריים בסוף
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: פונקציות עצמאיות לקידוד ולפענוח של שדות בתים
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: פונקציות לחישוב גבול עליון חצי-פתוח מדויק לקידומת, להגדלה במקום, לממשיך הישיר ולחישוב טווחים
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: פונקציות קידוד ופענוח ללא הקצאה למערכי מחסנית באורך קבוע
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: פונקציות עזר וקטוריות לסריקת בתים ולהיפוך סיביות
- `Error`: אנומרציית שגיאות קידוד ופענוח, מיישמת `Display` ואת `core::error::Error`
