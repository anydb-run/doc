# anydb_tuple

שכבת קידוד/פענוח בין ערכי PostgreSQL לפורמט האחסון TiKV 9: Row Format v2, Datum בר השוואה, `VectorFloat32` ומפתח לוגי יחסי.

מנוע הביצוע המקומי, אחסון השורות ב-TiKV ו-Coprocessor DAG משתפים את אותה שכבה, כדי להבטיח התאמה ברמת הבתים כתיבה מול קריאה. כל המפתחות הם מפתחות לוגיים יחסיים; הקידומת `x{keyspace}` מוזרקת או מוסרת אך ורק על ידי `kv/tikv`.

## שימוש

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // ערכי שורות משתמשים בנטל v2 דחוס; עמודות NULL מוקלTES רק כ-ID העמודה.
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

  // ליבת המרחק נצברת ב-f32 בהתאם ל-TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum בר השוואה: סימן הביט מתהפך; NaN נקודתי מנורמל מוצב מעל אינסוף חיובי.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ממשקים

### פורמט שורות v2

- `RowColumn`: ID עמודה ונטל דחוס; `None` מציין NULL.
- `encode_row`: שורות קטנות משתמשות ב-`u8`/`u16_le`; כאשר ID העמודה חורג מ-255 או הנטל חורג מ-65535 בתים, המערכת עוברת אוטומטית לשורה גדולה ב-`u32_le`.
- `encode_row_with_checksum_stream`: כותבת ערכי עמודות מנורמלים בסדר עולה של ID העמודה ל-CRC32 זורם, מוסיפה זנב של 5 או 9 בתים, ואינה מקצה באפר ביניים בכלל.
- `RowV2`: לאחר הפענוח מבוצע חיפוש בינארי לפי ID העמודה; `get` ו-`is_null` אינם ממשחזרים עמודות אחרות; `verify_checksum_stream` מחשבת מחדש את בדיקת השגיאה בזרימה ומשווה לזנב.

### Datum בר השוואה

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: יוצרות בהתאמה קידוד מפתח בר השוואה וקידוד ערך דחוס; `encode_key_li` מקדדת רצף של ערכים.
- קידוד המפתח בר השוואה מנרמל תחילה את `-0.0` ל-`+0.0`, אחר כך מנרמל את כל `NaN` (כולל NaN שלילי) ל-NaN תקני חיובי, ולבסוף הופך את סימן הביט; לפיכך `NaN` גדול מאינסוף חיובי ושווה לעצמו. קידוד הערך שומר על סימן `-0.0` ועל נטל NaN המקורי, בהתאמה ברמת הבתים ל-TiKV.
- האורך של `COMPACT_BYTES` משתמש ב-zig-zag varint סימני של TiKV, ולא ב-varint בלתי סימני.

### וקטורים

- `VectorFloat32` / `VectorFloat32Ref`: ממד ב-`u32_le` מלווה ב-`f32_le` רצופים; וקטור ריק הוא `[0, 0, 0, 0]`.
- הבנייה והפענוח דוחים באופן מוחלט `NaN` ואינסופים חיוביים או שליליים.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: נצברים ב-`f32` בהתאם ל-TiKV.
- `l2_norm`: נצבר ב-`f64` בהתאם ל-pgvector.
- `cosine_distance`: מחזיר `NaN` עבור וקטור אפס.

### מפתח לוגי

- `encode_i64` / `decode_i64`: מספר שלם בביג-אנדיאן שבו סימן הביט העליון הופך.
- מפתח שורה: `b't' || encode_i64(table_id) || b"_r" || handle`.
- מפתח אינדקס: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || ערכי עמודות || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(אורך) | handle`; כאשר האורך אינו עולה על 9 בתים, TiKV עלול לפענח בטעות כקידוד ישן, ולכן handle קצר מדי נדחה.
- `encode_scope_datum`: קידוד ה-`_scope_id` במצב Mode A הוא `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` מגדירים את הטווח הפתוח-ממש של ה-scope, והגבול העליון ל-`u64::MAX` הוא `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: מחרוזת ניתנת להשוואה בזיכרון של TiKV, מחולקת לקבוצות של 8 בתים, מושלמת באפסים ומוספת סימון `0xFF - מספר הבתים שהושלמו`.
