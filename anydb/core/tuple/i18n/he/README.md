# anydb_tuple

שכבת קידוד/פענוח בין ערכי PostgreSQL לבין פורמט האחסון של TiKV 9 (פורמט שורות v2, Comparable Datum, `VectorFloat32` ומפתחות לוגיים יחסיים).

מנוע הביצוע המקומי, אחסון השורות של TiKV ו-Coprocessor DAG משתפים את אותה שכבה, ובכך מבטיחים עקביות ברמת הבתים בין כתיבה לקריאה. המפתחות הם תמיד מפתחות לוגיים יחסיים; הקידומת `x{keyspace}` מוחדרת או מוסרת רק על ידי `kv/tikv`.

## שימוש

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // ערכי השורות משתמשים בנטען v2 דחוס; עמודות NULL נרשמות רק עם מזהה העמודה.
  let id = 7_i64.to_le_bytes();
  let text = b"hello";
  let row = encode_row(&[
    RowColumn::new(1, Some(&id)),
    RowColumn::new(2, Some(text)),
    RowColumn::new(3, None),
  ])?;
  let parsed = RowV2::parse(&row)?;
  assert_eq!(parsed.get(2)?, Some(text.as_slice()));
  assert_eq!(parsed.get(3)?, None);
  assert!(parsed.is_null(3));
  assert!(!parsed.is_null(4));

  // חישוב המרחק נערך בצבירת f32, בהתאם ל-TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: סימן הביט מופך; NaNים עשרוניים מנורמלים כך שיוצבו מעל האינסוף החיובי.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ממשקים

### פורמט שורות v2

- `RowColumn`: מזהה העמודה והנטען הדחוס שלה; `None` מציין NULL.
- `encode_row`: שורות קטנות משתמשות ב-`u8`/`u16_le`; כאשר מזהה העמודה עולה על 255 או הנטען עולה על 65535 בתים, המערכת עוברת אוטומטית לפורמט שורות גדול `u32_le`.
- `encode_row_with_checksum_stream`: כותב את ערכי העמודות המנורמלים לפי סדר עולה של מזהי עמודות ל-CRC32 זורם, מוסיף סיומת של 5 או 9 בתים, ולא מקצה בופר ביניים בכלל.
- `RowV2`: לאחר הפענוח מתבצע חיפוש בינארי לפי מזהה העמודה; `get` ו-`is_null` אינם מפענחים עמודות אחרות. `verify_checksum_stream` מחשב מחדש את הבדיקה באופן זורם ומשווה אותה לבדיקת הסיומת.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: יוצרים בהתאמה קידוד מפתח ניתן להשוואה וקידוד ערך דחוס; `encode_key_li` מאפשר לקודד ערכים רבים ברצף.
- קידוד המפתח הניתן להשוואה מנרמל תחילה את `-0.0` ל-`+0.0`, לאחר מכן מנרמל את כל ה-NaNים (לרבות NaN שלילי) ל-NaN חיובי תקני, ולבסוף הופך את סימן הביט; לפיכך, NaN גדול מהאינסוף החיובי ושווה לעצמו. קידוד הערך, לעומת זאת, שומר על הסימן של `-0.0` ועל נטען ה-NaN המקורי, כדי להבטיח עקביות בתאית עם TiKV.
- האורך ב-`COMPACT_BYTES` משתמש במספר השלם המשתנה והסימני של TiKV (zig-zag), ולא במספר השלם המשתנה הלא-סימני.

### וקטורים

- `VectorFloat32` / `VectorFloat32Ref`: מורכב מממד `u32_le` שאחריו ערכי `f32_le` רצופים; וקטור ריק הוא `[0, 0, 0, 0]`.
- בזמן יצירה ופענוח, `NaN` ואינסופים חיוביים או שליליים נדחים באופן מוחלט.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: בהת
- `l2_norm`: בהתאם ל-pgvector, משתמש בצבירת `f64`.
- `cosine_distance`: מחזיר `NaN` עבור וקטור אפס.

### מפתחות לוגיים

- `encode_i64` / `decode_i64`: מספרים שלמים ב-big-endian, כאשר סיבית הסימן המשמעותית ביותר מופרעת.
- מפתח שורה: `b't' || encode_i64(table_id) || b"_r" || handle`.
- מפתח האינדקס: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, מקודד כ-`tail_len | 125 | 1 | 127 | u16_be(length) | handle`; כאשר האורך הוא 9 בתים או פחות, TiKV עלול לפרש זאת בטעות כקידוד גרסה ישנה, ולכן ידיות קצרות מדי יידחו.
- `encode_memcmp` / `decode_memcmp`:מחרוזות להשוואה בזיכרון של TiKV, מחולקות לחלקים של 8 בתים; חלקים לא מלאים מוסתמים באפסים, ואחריהם סימון `0xFF - pad_bytes`.
