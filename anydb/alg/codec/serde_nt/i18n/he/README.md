# serde_nt

[NestedText](https://nestedtext.org) מיועד לקבצי תצורה ולטקסט שנערך בידי אדם.

בשילוב עם המערכת האקולוגית של [serde](https://serde.rs), בניית עץ ביניים תחילה ואז המרה מוסיפות תקורת הקצאות בערימה והעתקות.

`serde_nt` מבוסס על [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) ומספק סדרה וביטול סדרה בצורת זרם.

דה-סריאליזציה תומכת בהשאלה ללא העתקה של `&str` ו-`Cow<str>`, וערכי עלים ממופים לפי מחרוזת למספרים, ערכים בוליאניים, תווים ומניומים.

## שימוש

קוד הדגמה נמצא ב-`[conf.rs](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs)`.

פקודת הרצה:`cargo run -p serde_nt --example conf`

```rust
//! דה-סריאליזציה של NestedText למבנה, ואז סריאליזציה חזרה לטקסט

use serde::{Deserialize, Serialize};

#[derive(Debug, PartialEq, Serialize, Deserialize)]
struct Conf {
  host: String,
  port: u16,
  debug: bool,
  tag_li: Vec<String>,
}

fn main() -> serde_nt::Result<()> {
  let text = "host: example.com\nport: 8080\ndebug: no\ntag_li:\n  - alpha\n  - beta\n";
  let conf: Conf = serde_nt::from_str(text)?;
  assert_eq!(conf.port, 8080);

  let out = serde_nt::to_string(&conf)?;
  assert_eq!(serde_nt::from_str::<Conf>(&out)?, conf);
  Ok(())
}
```

## ממשק

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

מבצע דה-סריאליזציה של טקסט NestedText ל-`T` בזרימה ובמעבר אחד, ללא בניית עץ ביניים, ויכול להשאיל ישירות `&str` או `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

מבצע דה-סריאליזציה ל-`T` מתוך עץ ערכים `nt_syntax::Value` שכבר נפרס.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

סריאליזציה לטקסט NestedText בזרימה ובמעבר אחד, ללא הקצאת עץ `Value` ביניים, כשהפלט מסתיים בשורה חדשה.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

ממיר את `T` ל-`nt_syntax::Value<'static>` בבעלות מלאה.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

כותב את עץ הערכים `nt_syntax::Value` חזרה לטקסט, עם כללי עיצוב זהים ל-`to_string`.

### Error ו-Result

`Error` מכיל `Syntax(nt_syntax::SyntaxError)` ו-`Msg(String)`, ומספק `Error::msg` לבניית שגיאה סמנטית.

`Result<T>` הוא כינוי ל-`Result<T, Error>`.

## מיפוי טיפוסים

- מחרוזות ממופות כפי שהן; מספרים, ערכים בוליאניים (`true`/`yes` ו-`false`/`no`, ללא תלות ברישיות), `char` וטיפוסים של `FromStr` מפוענחים לפי מחרוזת
- `Option<T>`: ערך ריק מתאים ל-`None`, וערך לא ריק מתאים ל-`Some`
- רשימות, טאפלים, מפות ומבנים מתאימים לרשימות ולמילונים של NestedText
- מניומים מתאימים למחרוזת או למילון עם מפתח יחיד, עם תמיכה בווריאנטים יחידים ובווריאנטים עם נתונים
- תמיכה ב-`#[serde(untagged)]` ו-`#[serde(borrow)]`; דה-סריאליזציה בהשאלה ללא העתקה

## כללי כתיבה חזרה

- הזחה קבועה של 2 רווחים; מחרוזות המכילות שורה חדשה או רווחים בהתחלה/סוף נכתבות כבלוק רב-שורתי עם `>`
- מפתחות שלא ניתן לכתוב בשורה אחת (הכוללים `: `, רווחים בהתחלה/סוף, שורה חדשה, או שמתחילים בתו תחבירי מוביל) נכתבים כמפתח רב-שורתי עם `: `
- רשימה ריקה נכתבת כ-`[]`, מילון ריק נכתב כ-`{}`, ומחרוזת ריקה נכתבת כ-`key:`
- `\r\n` ו-`\r` חשוף נכתבים תמיד כ-`\n`

## שגיאות

ל-NestedText אין אילוצי סכימה, ושגיאות תחביר מדווחות לפי שורה.

ההודעות זהות מילה במילה למימוש הרשמי, כגון `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

אי-התאמת טיפוסים ב-`from_str` וב-`from_value` מסווגת כ-`Error::Msg`, ללא מספר שורה.

## ביצועים

בדיקה בפועל עם [`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): 200 מילונים משובצים, `aarch64`, `--profile bench` — זמן לכל פעולה ומספר הקצאות בזיכרון.

| פעולה               | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | מספר הקצאות     |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| אימות תחביר         | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 vs 13,849     |
| ניתוח לעץ ערכים     | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 vs 13,849   |
| פירוק סידור (בעלות) | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| פירוק סידור (השארה) | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| סידור               | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## מגבלות

- אין תמיכה במערכי בתים; ל-NestedText אין טיפוס בינארי
- מפתחות מילון חייבים להיות מסודרים כמחרוזת; שימוש ברשימה או במילון כמפתח יגרום לשגיאה

בדיקות התאמה מכסות 148 מקרים ממערך הבדיקות הרשמי; מסמכים חוקיים, לאחר כתיבה חזרה ופירוס מחדש, שומרים על עץ הערכים ללא שינוי.

השוואה מילה במילה של הודעות שגיאה ומספרי שורות נמצאת בבדיקות של `nt_syntax`.
