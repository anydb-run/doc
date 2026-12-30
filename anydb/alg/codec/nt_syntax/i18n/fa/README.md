# nt_syntax

هنگام تجزیهٔ [NestedText](https://nestedtext.org)، شکستن جداسازی واژگانی، اعتبارسنجی تورفتگی و ساخت درخت مقادیر به چند پاس اسکن باعث تخصیص‌های مکرر حافظهٔ هیپ و کپی‌ها می‌شود.

`nt_syntax` در یک پاس اسکن، اعتبارسنجی نحو، تجزیهٔ درخت مقدار بدون کپی، اسکن جریانی در سطح خط و استخراج زیرمجموعهٔ بین‌المللی‌سازی را انجام می‌دهد.

کلیدها و مقادیر تک‌خطی مستقیماً از برش ورودی قرض گرفته می‌شوند.

لایه‌های بالاییِ [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt)، [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) و [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) همگی بر پایهٔ این لایهٔ نحوی بنا شده‌اند.

## استفاده

برای کد نمونه به [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) مراجعه کنید.

دستور اجرا：`cargo run -p nt_syntax --example parse`

```rust
//! اعتبارسنجی و تجزیهٔ NestedText، استخراج درخت زیرمجموعهٔ i18n همراه با شمارهٔ خط

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("سند غیرخالی");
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

## رابط

### check

`pub fn check(src: &str) -> Result<()>`

نحو را در یک پاس اعتبارسنجی می‌کند و علاوه بر آن CR خالی در میان خط را رد می‌کند تا از ناهم‌ترازی هنگام بازنویسی خط جلوگیری شود.

خطای نحوی بر خطای محدودیت زیرمجموعه اولویت دارد؛ وقتی ورودی نامعتبر است، به‌اشتباه به‌عنوان محدودیت CR خالی گزارش نمی‌شود.

### validate

`pub fn validate(src: &str) -> Result<()>`

فقط نحو سند را اعتبارسنجی می‌کند، ظرفی نمی‌سازد و رشته‌های چندخطی را نیز به هم نمی‌چسباند.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

سند را به `Value` تجزیه می‌کند؛ برای سند خالی یا ورودی‌ای که فقط شامل توضیح و خط خالی است، `None` برمی‌گرداند.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

درخت زیرمجموعهٔ بین‌المللی‌سازی را تجزیه می‌کند و فهرستی از `Entry` با شمارهٔ خط شروع‌شده از ۱ برمی‌گرداند.

دیکشنری ریشه، دیکشنری تودرتو، رشتهٔ تک‌خطی یا چندخطی و فهرست رشتهٔ خالص را پشتیبانی می‌کند.

نوشتارهای خارج از زیرمجموعه (سطح بالا غیردیکشنری، مجموعهٔ درون‌خطی، کلید چندخطی، تودرتویی فهرست، CR خالی در میان خط) ابتدا اعتبارسنجی نحو را کامل اجرا می‌کنند.

سپس `SyntaxError::Unsupported` را گزارش می‌کنند.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

ابتدا `check` را اجرا می‌کند، سپس بخش‌های مقدار قابل‌ترجمه را اسکن می‌کند و بازهٔ بایتی، تورفتگی، ساختار خط و متن را برمی‌گرداند؛ مقدار خالی موردی تولید نمی‌کند.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

مجموعهٔ درون‌خطی تک‌خطی `[...]` یا `{...}` را بدون کپی به `Value` تجزیه می‌کند.

### line_iter و Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

به‌صورت جریانی `Line`های غیرخالی و غیرتوضیح را تولید می‌کند：

- `line_no`：شمارهٔ خط
- `start` / `end` / `after`：افست شروع و پایان خط جاری و افست بایت شروع خط بعدی
- `depth` / `rest`：تعداد فاصله‌های تورفتگی و متن بدون تورفتگی

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

متدهای `empty_str`، `as_str`، `as_list`، `as_dict` و `into_owned` را ارائه می‌دهد.

### Entry و Node

`Entry<'a>` کلید دیکشنری `key`، شمارهٔ خط `line_no` و گرهٔ مقدار `node` را ثبت می‌کند.

`Node<'a>` میان `Str(Cow<'a, str>)`، `List(Vec<(u32, Cow<'a, str>)>)` و `Dict(Vec<Entry<'a>>)` تمایز قائل می‌شود.

### Item و Kind

`Item<'a>` بازهٔ بایتی `span`، تعداد فاصله‌های تورفتگی `indent`، ساختار خط `kind` و متن `text` را نگه می‌دارد.

`Kind<'a>` میان `Block` (بلوک چندخطی `>`)، `List` (آیتم فهرست `-`) و `Dict(&'a str)` (برچسب دیکشنری همراه با دونقطه) تمایز قائل می‌شود.

### render_inline، render_block و push_indent

توابع ابتدایی بازنویسی：

- `render_inline(out, indent, tag, text)`：برچسب و مقدار تک‌خطی را می‌نویسد؛ وقتی `text` شامل خط جدید باشد یا آیتم فهرست به شکل `key: val` باشد، به بلوک `>` تبدیل می‌شود
- `render_block(out, indent, text)`：به‌صورت بلوک چندخطی `>` می‌نویسد و `\r\n` و `\r` را به `\n` یکسان‌سازی می‌کند
- `push_indent(out, indent)`：فاصله‌های تورفتگی ابتدای خط را به‌صورت دسته‌ای می‌نویسد

### SyntaxError و Result

`SyntaxError` به خطای نحوی `Line { line_no, msg }` و محدودیت زیرمجموعه `Unsupported { line_no, msg }` تقسیم می‌شود.

متدهای `line`، `unsupported`، `is_unsupported` و `dup_key` را ارائه می‌دهد.

`Result<T>` نام مستعار `Result<T, SyntaxError>` است.

## معناشناسی

- ماشین حالت در یک پیمایش، دسته‌بندی خط، اعتبارسنجی تورفتگی، بررسی کلید تکراری و ساخت درخت را انجام می‌دهد؛ `validate` از همان ماشین حالت عبور می‌کند اما ظرفی تخصیص نمی‌دهد
- کلیدها و مقادیر تک‌خطی برش ورودی را قرض می‌گیرند و فقط هنگام ادغام بلوک چندخطی `>` رشته تخصیص می‌دهند
- همهٔ ۱۴۸ مورد مجموعه‌آزمون رسمی NestedText گذشتند؛ ۶۶ مورد UTF-8 به‌صورت موردی از نظر متن و شمارهٔ خط مقایسه شدند و ۲ مورد غیر UTF-8 دیگر در لایهٔ رمزگشایی رد شدند
- حداکثر عمق تودرتویی ۲۵۶ است؛ در صورت تجاوز خطا برمی‌گرداند و پشتهٔ نخ فراخوانی سرریز نمی‌شود
- پس از حذف خطوط خالی و توضیحات، خطوط `>` مجاور با تورفتگی یکسان در یک مقدار ادغام می‌شوند؛ `span` در `scan` کل بلوک چندخطی را پوشش می‌دهد
- پشتیبانی گسترده از نگاشت درون‌خطی فهرست `- <key>: <value>` (کلید محدود به حروف ASCII، ارقام و `_`/`-`/`.`)؛ `parse_tree` و `scan` این نوشتار را رد می‌کنند
