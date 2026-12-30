# phonetic_code

ספריית אלגוריתמים קלאסיים לקידוד פונטי ללא תלויות חיצוניות (`no_std`), שכלליה וסדר הפלט שלה תואמים באופן מלא ל-`contrib/fuzzystrmatch` של PostgreSQL, וכוללת Soundex, Metaphone חד-ערכי, Double Metaphone וששת קודי הפונטיקה של Daitch-Mokotoff.

- [תכונות](#תכונות)
- [דוגמאות שימוש](#דוגמאות-שימוש)
- [תיאור הממשק](#תיאור-הממשק)

## תכונות

- ללא תלויות חיצוניות וללא קוד `unsafe`, נדרשים רק `core` ו-`alloc`
- `soundex` מחזיר קידוד בן ארבעה בתים; כאשר אין אותיות ASCII, מוחזרים ארבעה בתי אפס, בהתנהגות התואמת ל-PostgreSQL
- `soundex_difference` סופרת את מספר העמדות הזהות בין שני קידודי Soundex (`0..=4`)
- `metaphone` מאמתת בקפדנות את מגבלת 255 הבתים על אורך הקלט והפלט, ומחזירה שגיאה דרך `PhoneticErr`
- `double_metaphone` מפענחת תווים `Ç`/`ç` ו-`Ñ`/`ñ` לפי UTF-8 ומסירה התנגשויות בבית הראשון הלא-לטיני, ומחזירה קוד ראשי בן ארבעה בתים וקוד חלופי שונה אופציונלי
- `daitch_mokotoff` מחלקת לפי כללי דלי (bucket) על סמך הבית הראשון ומפיקה את כל ששת קודי הפונטיקה לפי סדר סריקת העץ של PostgreSQL

## דוגמאות שימוש

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // חישוב קידוד Soundex בן ארבעה בתים ודמיון לפי ביטים.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // חישוב Metaphone חד-ערכי ואימות מגבלת 255 הבתים והפלט שאינו אפס.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // חישוב הקוד הראשי של Double Metaphone, קוד חלופי אופציונלי והשפעת הנרמול של UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("שלום"), (String::new(), None));

  // פלט של ששת קודי הפונטיקה של Daitch-Mokotoff לפי סדר PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## תיאור הממשק

- `soundex(input: &str) -> [u8; 4]`: מייצרת קידוד Soundex בן ארבעה בתים (כאשר אין אותיות ASCII, מוחזר `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`: מחשבת את מספר העמדות הזהות בין שני קידודי Soundex (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: מייצרת Metaphone חד-ערכי, תוך הגבלת הקלט והפלט ל-255 בתים לכל היותר
- `double_metaphone(input: &str) -> (String, Option<String>)`: מייצרת קוד ראשי בן ארבעה בתים וקוד חלופי שונה אופציונלי
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: מייצרת את כל ששת קודי הפונטיקה של Daitch-Mokotoff לפי סדר PostgreSQL
- `PhoneticErr`: מניית שגיאות הכוללת `InputTooLong`, `OutputTooLong` ו-`ZeroOutputLen`, ומיישמת `Display` ו-`core::error::Error`
