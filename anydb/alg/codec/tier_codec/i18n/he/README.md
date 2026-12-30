# tier_codec

ספריית קידוד ופירוק דחיסה היררכית למנוע אחסון חד-ליבה. בהתאם למאפייני הקלט ולשכבת האחסון, בוחרת בין שמירה ללא שינוי לבין דחיסה באמצעות LZ4 או Zstd.

## תכונות מרכזיות

- `LocalTierCodec` ניתן לשימוש רק בשריון שבו הוא נוצר. בשאילה הראשונה של `with_local_tier_codec` נוצר על הערימה מקודד־מפענח מיושר; באותו שריון משתמשים בו שנית, והוא משוחרר כאשר השריון מסתיים. שאילה מצומצמת מחזירה `CodecBusy`. פירוק מסגרת גולמית אינו דורש יצירת מקודד־מפענח מראש.
- זיהוי סימנים וזיהוי מהיר של אנטרופיה גבוהה: מזהה אוטומטית סימני זיהוי של נתונים דחוסים כגון JPEG, PNG, WebP, MP4, HEIC, GZIP ו־ZSTD ומעקף אותם ישירות; מדגים קלט גדול באמצעות FearlessSIMD לספירת התפלגויות, ותומך בהעברה שקופה של inherited_high_entropy כדי למנוע בדיקות חוזרות.
- תועלת ומנגנוני בטיחות: כאשר שיעור הדחיסה נמוך מ־3.125% לערך או שהקלט קטן מדי, חוזר אוטומטית ל־Raw; מבצע אימות מחמיר של גבולות הפירוק וחלון הפענוח כדי למנוע פצצות פירוק.

## הדגמת שימוש

```rust
use tier_codec::{LocalTierCodec, TierProfile};

fn main() {
  let mut codec = LocalTierCodec::new().unwrap();
  let input = b"example-structured-object-payload-for-tier-codec-".repeat(16);
  let enc = codec.encode(&input, TierProfile::Hot, false).unwrap();
  let dec = codec
    .decode_ref(enc.codec, &enc.payload, enc.raw_len, None)
    .unwrap();
  assert_eq!(dec, input);
}
```
