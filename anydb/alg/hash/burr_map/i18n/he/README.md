# burr_map

יישום Bumped Ribbon Retrieval (BuRR) המיועד למפתח־ערך סטטי לקריאה בלבד, התומך באחסון ערכים ברוחב ביטים שרירותי (1 עד 64), בצריכת מרחב הקרובה לגבול התחתון המידע־תיורטי, בתצוגות ללא־העתקה ללא דרישת יישור, ובהשארת מכפול וקטורי מוגדר ב־GF(2) עם עיבוד וקטורי מבוסס `fearless_simd`.

${ ./bench.md }

## מאפיינים

- יישום טהור ב־`no_std` + `alloc`, ללא קוד `unsafe`
- שימוש במערכות ליניאריות מצרניות רב־שכבתיות עם סף יובן דמויי (bump threshold); רשומות הסיום נופלות לאזור נסיגה מדויק וממוין, להבטחת בניית אוסף מפתחות ייחודיים
- ערכים נכתבים מקופסים אוטומטית לרוחב הביטים באמצעות מסכה, ושקילת מפתח שלא נכלל מחזירה ערך שרירותי באותו רוחב ביטים
- פורמט סריאליזציה מוגדר דרגה, עם בדיקה מלאה של magic number, גרסה, רוחב סיביות, פריסה, סיביות מילוי וקטע סוף מיותר בזמן הפענוח, תומך בהשאלת zero-copy של קטעי בתים בכל יישור
- מספק נקודת SIMD ללא ענפים וחזירות batch חצוב ב-4 לרוחבי בתים נפוצים (8, 16, 32, 64 סיביות), עם נסיגה לרמת וקטור בסיסי בזמן התרגום בסביבת `no_std`

## הדגשת שימוש

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // בניית מפה סטטית בקריאה בלבד ברוחב ערכים של 8 סיביות
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // חזית zero-copy ישירה על הצגה לאחר הסריאליזציה לבצע שאילתות
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## תיאור ממשק

### BurrMap

- `from_pairs`: בניית מפה ממזוגות `(hash, val)` שהוחשו מראש, דוחה hash כפול ורוחב סיביות מחוץ לטווח
- `from_key_vals`: בניית מפה לאחר hash על מפתחות בתים באמצעות `ihash::hash64`
- `get_hash` / `get_key`: שאילתת מפתח יחיד
- `get_batch`: שאילתת batch האשות, כתיבה של קידומת משותפת של קטעי קלט ויציאה
- `len` / `is_empty` / `bits`: החזרת מספר מפתחות, האם ריק, ורוחב סיביות הערכים
- `bytes` / `overhead_ratio`: החזרת מספר בתים מלא של הסריאליזציה ויחס המרחב הנוסף ביחס לגבול תחתון אידיאלי
- `to_bytes` / `from_bytes`: פורמט בינארי של קידוד ופענוח עם בדיקה מחמירה
- `as_ref`: השאלה כצגת zero-copy `BurrMapRef`

### BurrMapRef

- `from_bytes`: בדיקה והשאלת קטע בתים ללא הוצאה מ-heap, ללא דרישות יישור
- `get_hash` / `get_key` / `get_batch`: ממשק שאילתות תואם ל-`BurrMap`
- `len` / `is_empty` / `bits`: החזרת מספר מפתחות, האם ריק, ורוחב סיביות הערכים

### Error

- `DuplicateKey`: קיים hash כפול של מפתח בקלט
- `InvalidBits`: רוחב סיביות הערכים מחוץ לטווח `1..=64`
- `InvalidFormat`: magic number, גרסה, דגלי רזרבה, סיביות מילוי או בתים בסוף לא תקינים
- `Truncated`: מטבע הקלט מסתיים מוקדם מדי
- `InvalidLayout`: אילוטי הראש, פרמטרי השכבות או אזור הנסיגה נפגעו

## תלויות רלוונטיות

- [ihash](https://crates.io/crates/ihash): hash דטרמיניסטי מהיר ב-64 סיביות, לא מצופן
- [fearless_simd](https://crates.io/crates/fearless_simd): אבסטרקציית SIMD רב-פלטפורמית ללא `unsafe`
