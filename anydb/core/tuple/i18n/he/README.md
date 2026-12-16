# anydb_tuple

שכבת הקידוד/פיענוח שבין ערכי PostgreSQL לבין פורמט האחסון TiKV 9: פורמט שורות v2, Datum להשוואה, `VectorFloat32` ומפתחות לוגיים יחסיים.

מנוע הביצוע המקומי, אחסון השורות של TiKV ו-DAG של Coprocessor משתפים כולם בשכבה זו, ומבטיחים עקביות בייט-אחר-בייט בין כתיבות לקריאות. המפתחות הם תמיד מפתחות לוגיים יחסיים; הקידומת `x{keyspace}` מוזרקת או מוסרת רק על ידי `kv/tikv`.

## שימוש

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // ערכי השורה משתמשים במטענים קומפקטיים של v2; עמודות NULL מקליטות רק את מזהה העמודה.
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

  // גרעיני מרחק מצטברים ב-f32, כב-TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum להשוואה: סיבית הסימן מתהפכת; NaN נקודתי-צף מנורמל כך שיסווג מעל לאינסוף החיובי.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ממשקים

### פורמט שורות v2

- `RowColumn`: מזהה העמודה ומטען קומפקטי; `None` מציין NULL.
- `encode_row`: שורות קטנות משתמשות ב-`u8`/`u16_le`; כאשר מזהה עמודה חורג מ-255 או מטען חורג מ-65535 בתים, הפונקציה עוברת אוטומטית ל-`u32_le` של שורות גדולות.
- `encode_row_with_checksum_stream`: כותבת ערכי עמודות מנורמלים בסדר עולה של מזהי עמודות לתוך CRC32 זורם, מוסיפה סופית באורך 5 או 9 בתים, ואינה מקצה שום ממשק ביניים.
- `RowV2`: לאחר הפיענוח, מבצע חיפוש בינארי לפי מזהה עמודה; `get` ו-`is_null` אינם מפענחים עמודות אחרות. `verify_checksum_stream` מחשב מחדש את קידומת הבדיקה באופן זורם ומשווה אותה לסופית.

### Datum להשוואה

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: יוצרים בהתאמה קידוד מפתח להשוואה וקידוד ערך קומפקטי; `encode_key_li` מקודדת ערכים מרובים ברצף.
- קידוד מפתחות דומה תחילה מנרמל את `-0.0` ל`+0.0`, לאחר מכן מנרמל את כל ערכי ה`NaN` (כולל `NaN` שלילי) ל`NaN` חיובי קנוני, ולבסוף הופך את סיבית הסימן; לפיכך, `NaN` נחשב גדול מאינסוף חיובי ושווה לעצמו. קידוד ערכים שומר על סימן ה`-0.0` ועל נתוני ה`NaN` המקוריים, ומבטיח התאמה בייט־אחר־בייט ל־TiKV.
- האורך ב`COMPACT_BYTES` משתמש ב־varint של זיג־זאג סימני של TiKV, ולא ב־varint בלתי־סימני.

### וקטורים

- `VectorFloat32` / `VectorFloat32Ref`: ממד מסוג `u32_le` מופיע ראשון, ואחריו ערכי `f32_le` רצופים; וקטור ריק הוא `[0, 0, 0, 0]`.
- בנייה ופענוח דוחים באופן מוחלט `NaN` ואינסוף חיובי/שלילי.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: מצטברים ב`f32`, כב־TiKV.
- `l2_norm`: מצטבר ב`f64`, כב־pgvector.
- `cosine_distance`: מחזיר `NaN` עבור וקטורים אפסיים.

### מפתחות לוגיים

- `encode_i64` / `decode_i64`: מספרים שלמים בביג־אנדיאן, עם הפיכת סיבית הסימן המשמעותית ביותר.
- מפתח שורה: `b't' || encode_i64(table_id) || b"_r" || handle`.
- מפתח אינדקס: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, מקודד כ`tail_len | 125 | 1 | 127 | u16_be(length) | handle`; כאשר האורך הוא 9 בייט או פחות, TiKV עלול לפרש את הקידוד בטעות כקידוד מיושן, ולכן ידיות קצרות מדי נדחות.
- `encode_scope_datum`: במצב A, ה`_scope_id` מקודד כ`[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` מחזיר את הקטע חצוי־פתוח של אותו תחום, כאשר הגבול העליון `u64::MAX` מקודד כ`[0x05]`.
- `encode_memcmp` / `decode_memcmp`: מחרוזות דומות בזיכרון של TiKV, מאוגדות בבלוקים של 8 בייט, מלאות באפסים, ומסתיימות בסמן `0xFF - pad_bytes`.
