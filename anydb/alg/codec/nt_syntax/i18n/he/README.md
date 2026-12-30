# nt_syntax

בעת ניתוח [NestedText](https://nestedtext.org), פיצול של פירוק להקסיקלי, אימות הזזה ובניית עץ ערכים לשייטות רבות גורם למספר הקצאות ערימה ועותקים.

`nt_syntax` מבצע אימות תחבירי, ניתוח עץ ערכים ללא העתקה, סריקה זרמית ברמת שורה והפקת תת־קבוצה לאינטרנציונליזציה – הכל במעבר סריקה יחיד.

מפתחות וערכים בשורה יחידה משאילים ישירות את קטע הקלט.

השכבות העליונות [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) ו-`[i18n_fmt_nt](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt)` נבנו כולן על שכבת התחביר הזו.

## שימוש

לדוגמת קוד, ראו [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

פקודת הרצה: `cargo run -p nt_syntax --example parse`

```rust
//! לאמת ולנתח NestedText, להפיק עץ תת־קבוצת i18n עם מספרי שורות

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("מסמך לא ריק");
  assert!(matches!(value, Value::Dict(_)));
  let dict = value.as_dict().unwrap();
  assert_eq!(dict[0].1.as_str(), Some("example.com"));
  assert_eq!(dict[2].1.as_list().unwrap().len(), 2);

  let entry_li = parse_tree(src)?;
  assert_eq!(entry_li[0].key, "host");
  assert_eq!(entry_li[2].key, "tag_li");
  Ok(())
}
```

## ממשק

### check

`pub fn check(src: &str) -> Result<()>`

אימות תחבירי במעבר יחיד, עם דחייה נוספת של CR גלוי בשורה, כדי למנוע סטיות בכתיבה חוזרת לשורה.

שגיאות תחביר מקדימות שגיאות מגבלות תת־קבוצה; קלט שאינו עומד בדרישות אינו מדווח שווא כמגבלת CR גלוי.

### validate

`pub fn validate(src: &str) -> Result<()>`

מאמת תחבירי של המסמך בלבד, בלי לבנות מיכלים או לחבר מחרוזות רב־שוריות.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

פותח את המסמך ל־`Value`; קלט ריק או כזה הכולל רק הערות ושורות ריקות מחזיר `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

פותח את עץ תת־הקבוצה לאינטרנציונליזציה, ומחזיר רשימת `Entry` עם מספרי שורות החל מ־1.

תומך במילון שורש, במילון מקונן, במחרוזות שורה יחידה או רב־שוריות, וברשימות מחרוזות טהורות.

כתיבות המעברות את התת־קבוצה (שורש שאינו מילון, קבוצה בתוך שורה, מפתח רב־שורי, קינאום רשימות, CR גלוי בשורה) עוברים תחילה את אימות התחביר.

לאחר מכן מדווח `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

רץ תחילה את `check`, ואז סורק קטעי ערכים תורגמתיים; מחזיר טווחי בתים, הזזה, מבנה שורה וטקסט; ערכים ריקים אינם מפיקים פריטים.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

פותח ללא העתקה קבוצה בתוך שורה בצורה `[...]` או `{...}` ל־`Value`.

### line_iter ו־Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

מפיק בזרם `Line` שאינו ריק ואינו הערה:

- `line_no`: מספר שורה
- `start` / `end` / `after`: נסח הפתיחה והסיום של השורה הנוכחית ונסח פתיחה של השורה הבאה במבנה הבתים
- `depth` / `rest`: מספר רווחי ההזזה והטקסט לאחר הסרת ההזזה

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

מציע שיטות `empty_str`, `as_str`, `as_list`, `as_dict` ו־`into_owned`.

### Entry ו־Node

`Entry<'a>` רשם את מפתח המילון `key`, את מספר השורה `line_no` ואת צומת הערך `node`.

`Node<'a>` מבדיל בין `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` ל־`Dict(Vec<Entry<'a>>)`.

### Item ו־Kind

`Item<'a>` שומר את טווח הבתים `span`, את מספר רווחי ההזזה `indent`, את מבנה השורה `kind` ואת הטקסט `text`.

`Kind<'a>` מבדיל בין `Block` (בלוק רב־שורי `>`), `List` (פריט רשימה `-`) ל־`Dict(&'a str)` (תג מילון עם נקודתיים).

### render_inline, render_block ו־push_indent

פרימיטיבים לכתיבה חוזרת:

- `render_inline(out, indent, tag, text)`: כותב תג וערך בשורה יחידה; אם `text` כולל סמן שורה או פריט רשימה בצורה `key: val`, הופך לבלוק `>`
- `render_block(out, indent, text)`: כותב כבלוק רב־שורי `>`, ומאחד `\r\n` ו־`\r` ל־`\n`
- `push_indent(out, indent)`: כותב במגף את רווחי ההזזה המובילים

### SyntaxError ו־Result

`SyntaxError` מחולק לשגיאת תחביר `Line { line_no, msg }` ולמגבלת תת־קבוצה `Unsupported { line_no, msg }`.

מציע שיטות `line`, `unsupported`, `is_unsupported` ו־`dup_key`.

`Result<T>` הוא צורה קצרה של `Result<T, SyntaxError>`.

## סמנטיקה

- מכונת המצב מבצעת את סיווג השורות, אימות ההזזה, בדיקת מפתחות כפולים ובניית העץ במעבר יחיד; `validate` עובר דרך מכונת המצב אך אינו מקצה מיכלים
- מפתחות וערכים בשורה יחידה משאילים את קטע הקלט; מחרוזות מקוצים רק בעת מיזוג בלוקי `>` רב־שוריים
- כל 148 תרחוטי הבדיקה בסדרה הרשמית של NestedText עברו בהצלחה; 66 תרחוטי UTF־8 הוסוו פריט־אחר־פריט לגבי הטקסט ומספרי השורות, ו־2 תרחוטי ללא UTF־8 נדחו ברמת הפענוח
- עומק הקינאום המקסימלי הוא 256; מעבר לכך מוחזרת שגיאה, ולא ייפוצץ סטק ה־thread המקרא
- לאחר הסרת שורות ריקות והערות, שורות `>` צמודות עם הזזה זהה נמזגות לערך אחד; `span` של `scan` כולל את בלוק הרב־שורות במלואו
- תמיכה מורחבת בהתאמה בתוך רשימה בצורה `- <key>: <value>` (מפתחות מוגבלים לאותיות ASCII, ספרות ו־`_`/`-`/`.`); `parse_tree` ו־`scan` דוחים כתיבה זו
