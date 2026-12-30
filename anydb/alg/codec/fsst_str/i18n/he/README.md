# fsst_str

ספריית לחיצות מחרוזות קצרות המבוססת על אלגוריתם טבלת הסימלים ההסטטית של FSST, התומכת בפירוק עצמאי של פריט יחיד ובסביבה ללא ספריית הסטנדרט.

מתאימה לטקסט קצר בעל חזרות גבוהות כגון URL, נתיבי קבצים, מפתחי שוכנים ושדות יומן.

ניצול [fearless_simd](https://crates.io/crates/fearless_simd) לסריקת בייטי escape, ומעבר בנתיב העתקת סימלים ללא ענפים על בלוקים ללא בייטי escape.

${ ./bench.md }

## תכונות

- פירוק אקראי של מחרוזת קצרה יחידה, ללא צורך בפירוק בלוק הנתונים כולו
- אימון איטרטיבי רב־סיבובים של טבלת הסימלים ההסטטית, עם סינון מחרוזות קצרות בתדירות גבוהה לפי תועלת
- סידור דטרמיניסטי ותמציתי של טבלת הסימלים עם אימות פורמט קפדני; קלט פגום מחזיר שגיאה ללא גרימת קריסה
- סריקת escape באמצעות SIMD נייד ובטוח, עם זיהוי מערך הפקודות בזמן הרצה פעיל כברירת מחדל; לאחר כיבוי תכונות ברירת המחדל ניתן להשתמש בסביבה ללא ספריית הסטנדרט
- אפס קוד לא־בטוח, אפס תלויות נוספות בזמן הרצה

## הדגמת שימוש

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // אימון טבלת הסימלים ההסטטית מ־דגימות
  let compressor = Compressor::train(&sample_li);
  // סידור טבלת הסימלים ואימות קפדני של פירוק הסידור
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // שימוש חוזר באזור זיכרון הפלט לביצוע לחיצה ופירוק
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## תיאור ממשק

### Compressor

- `train`: מקבל פיסת דגימות, מבצע אימון איטרטיבי רב־סיבובים ובונה את המדחס
- `compress`: מאפס את אזור זיכרון הפלט ואז כותב את זרם הבייטים המדוכדק, לקראת שימוש חוזר בלולאה
- `compress_vec`: מדכדק ומחזיר מערך בייטים שהוקצה מחדש
- `decompressor`: יוצר פורק עצמאי המשתף את אותה טבלת סימלים
- `symbol_count`: מחזיר את מספר הסימלים הכלולים בטבלת הסימלים הנוכחית

### Decompressor

- `to_bytes`: מייצא את טבלת הסימלים כרצף בייטים דטרמיניסטי
- `from_bytes`: מאמת את המספר הקסמי, הגרסה, האורך וגבולות העומס לפני טעינת טבלת הסימלים
- `decompress`: מאפס את אזור זיכרון הפלט ואז מבצע פירוק עצמאי של פריט יחיד
- `decompress_vec`: מפירק ומחזיר מערך בייטים שהוקצה מחדש
- `symbol_count`: מחזיר את מספר הסימלים הכלולים בטבלת הסימלים הנוכחית

### Error

- `InvalidFormat`: המספר הקסמי, הגרסה או פריסת בייטי הסיום אינם תקינים
- `Truncated`: מטא־דרכים של הטבלה, עומס הטבלה או זרם בייטי escape קוּצְצוּ
- `InvalidSymbolCode`: זרם הלחיצה מצביע על קוד החורג מטווח טבלת הסימלים הנוכחית
- `InvalidTable`: טבלת הסימלים המסודרת מציינת אורך סימל לא־תקין
