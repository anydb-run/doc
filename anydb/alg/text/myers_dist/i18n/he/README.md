# myers_dist

ספריית מרחקי עריכה התומכת ב־`no_std` — מרחק עריכה מקביל־ביטי של Myers ומרחק Levenshtein ממשקלתי בנפוצ של Ukkonen, כולל קיצוץ קידומת וסיומת שותפות המבוסס על [fearless_simd](https://crates.io/crates/fearless_simd).

סצנות עלות יחידה עוברות בנתיב המקביל־ביטי של Myers; סצנות משקלים מותאמים לא־שליליים וקיצוץ סף עוברות בתכנון תבוני דינמי בנפוצ אסימטרי של Ukkonen; הסמנטיקה תואמת ל־PostgreSQL: `levenshtein` ו־`levenshtein_less_equal`.

## הערכות ביצועים

סביבת המדידה: Apple M2 Max; נמדדו בפועל עם קונפיגורציית `bench` (בהטבות כאשר מופעל הקישור המלא), טבעות האימות תואמות בכל הנתיבים.

- אורך ASCII 16: Myers 63.12 ns, תכנון תבוני דינמי סקלרי 250.68 ns (האצה פי 3.97)
- אורך ASCII 64: Myers 277.41 ns, תכנון תבוני דינמי סקלרי 3581.13 ns (האצה פי 12.91)
- אורך ASCII 128: Myers 857.79 ns, תכנון תבוני דינמי סקלרי 18604.90 ns (האצה פי 21.69)
- אורך ASCII 255: Myers 2176.60 ns, תכנון תבוני דינמי סקלרי 69448.55 ns (האצה פי 31.91)
- אורך Unicode 16: פרסת תווים 80.02 ns, מחרוזת 122.71 ns, תכנון תבוני דינמי סקלרי 337.07 ns (האצה פי 4.21)
- אורך Unicode 64: פרסת תווים 369.12 ns, מחרוזת 650.58 ns, תכנון תבוני דינמי סקלרי 4393.22 ns (האצה פי 11.90)
- אורך Unicode 128: פרסת תווים 1620.96 ns, מחרוזת 1163.87 ns, תכנון תבוני דינמי סקלרי 18795.30 ns (האצה פי 11.60)
- אורך Unicode 255: פרסת תווים 3309.11 ns, מחרוזת 4949.59 ns, תכנון תבוני דינמי סקלרי 72872.69 ns (האצה פי 22.02)
- קידומת שותפת 256 בתים (אי־התאמה במיקום 240): נתיב וקטורי 6.69 ns, נתיב סקלרי 95.93 ns (האצה פי 14.33)

## תכונות

- קידומת וסיומת שותפות נוקזות תחילה ב־SIMD; מחרוזות UTF-8 מתכנסות בגבולות תווים, מה שמצמצם את אורך החישוב הגרעיני
- לעלות יחידה משתמשים באלגוריתם מקביל־ביטי של Myers: קלט קצר עובר בנתיב מילה יחידה, קלט בינוני עובר בבלוקים מרוב־מילים על המעקה, קלט ארוך מאוד יוחזר להַסַּנְד כאשר `alloc` מופעל
- תומך במשקלים לא־שליליים שרירותיים להוספה, מחיקה והחלפה, כולל קיצוץ סף; רוחב הפס מוגבל לפי סטיית האלכסון האמיתית; טיפול נכון בעלות אפס ובמשקלים אסימטריים
- יישום Rust בטוח לחלוטין, ללא `unsafe`; כאשר `alloc` מכובה, עדיין מרץ לִרְצוֹת ללא ייחוץ במסגרת הקיבולת של המעקה

## הדגמת שימוש

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // מרחק עריכת בתים בעלות יחידה (מקביל־ביטי של Myers).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // אורך קידומת וסיומת שותפות ב־SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // מרחק עריכת Unicode למחרוזת UTF-8.
  let d_uni = try_edit_str("קידומת_בדיקה_אבג_סיומת", "קידומת_בדיקה_אדבג_סיומת").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // מרחק Levenshtein ממשקלתי תואם לסמנטיקת PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // דחיית משקלים שליליים.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## תיאור ממשקים

- `Cost`: מבנה נתונים למשקלי פעולות לא־שליליים, כולל השדות `ins`, `del`, `sub` וכן `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: צ'מא פגולות, כולל `NegativeCost`, `InputTooLong`, `Overflow`, מגשימה את `Display` ו־`core::error::Error`
- `edit_bytes`: מרחק עריכת פרסת בתים בעלות יחידה (דורש הפעלת המאפיין `alloc`)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: מרחקי עריכת עלות יחידה החוזרים שגיאה, תומכים קריאות `no_std` ללא ייחוץ
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: מרחקי עריכה ממשקלתיים מדויקים תחת משקלים לא־שליליים שרירותיים
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: מרחקי עריכה ממשקלתיים עם קיצוץ סף, חוזרים `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: חישוב אורך הקידומת והסיומת המשותפת הארוכה ביותר מבוסס פקודות וקטוריות
