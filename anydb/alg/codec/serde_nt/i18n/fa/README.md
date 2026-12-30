# serde_nt

[NestedText](https://nestedtext.org) برای پرونده‌های پیکربندی و متن‌هایی که به‌صورت دستی ویرایش می‌شوند.

هنگام یکپارچه‌سازی با بوم‌سازگان [serde](https://serde.rs)، ابتدا ساختن درخت میانی و سپس تبدیل کردن، هزینهٔ تخصیص هیپ و کپی را افزایش می‌دهد.

`serde_nt` بر پایهٔ [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) امکان بازسریال‌سازی و سریال‌سازی جریان‌ای را فراهم می‌کند.

واسازی از وام‌گیری بدون کپی `&str` و `Cow<str>` پشتیبانی می‌کند، و مقادیر برگ بر اساس رشته به عدد، بولی، نویسه و enum نگاشت می‌شوند.

## استفاده

کد نمونه را در [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs) ببینید.

فرمان اجرا:`cargo run -p serde_nt --example conf`

```rust
//! NestedText را به یک ساختار واسازی کنید و سپس دوباره به متن سریال‌سازی کنید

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

## اینترفیس

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

متن NestedText را در یک گذر جریانی به `T` واسازی می‌کند، بدون ساختن درخت میانی، و می‌تواند مستقیماً `&str` یا `Cow<'_, str>` را وام بگیرد.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

از درخت مقدار `nt_syntax::Value` که قبلاً واکافت شده است، به `T` واسازی می‌کند.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

در یک گذر جریانی به متن NestedText سریال‌سازی می‌کند، درخت `Value` میانی را تخصیص نمی‌دهد، و خروجی در پایان یک نویسهٔ خط جدید دارد.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

`T` را به `nt_syntax::Value<'static>` دارای مالکیت سریال‌سازی می‌کند.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

درخت مقدار `nt_syntax::Value` را دوباره به متن می‌نویسد، با قواعد قالب‌بندی یکسان با `to_string`.

### Error و Result

`Error` شامل `Syntax(nt_syntax::SyntaxError)` و `Msg(String)` است و `Error::msg` را برای ساختن خطای معنایی فراهم می‌کند.

`Result<T>` نام مستعار `Result<T, Error>` است.

## نگاشت نوع

- رشته‌ها همان‌گونه نگاشت می‌شوند؛ عددها، بولی‌ها (`true`/`yes` و `false`/`no`، بدون حساسیت به بزرگی و کوچکی حروف)، `char` و نوع‌های `FromStr` بر اساس رشته واکافت می‌شوند
- `Option<T>`: مقدار تهی به `None` و مقدار غیرتهی به `Some` نگاشت می‌شود
- فهرست‌ها، تاپل‌ها، نگاشت‌ها و ساختارها به فهرست‌ها و دیکشنری‌های NestedText نگاشت می‌شوند
- enum به رشته یا دیکشنری تک‌کلیدی نگاشت می‌شود و از واریانت‌های واحد و واریانت‌های دارای داده پشتیبانی می‌کند
- از `#[serde(untagged)]` و `#[serde(borrow)]` پشتیبانی می‌کند؛ واسازی وام‌گیرانه بدون کپی است

## قواعد نوشتن برگشتی

- تورفتگی ثابت 2 فاصله است؛ رشته‌های دارای نویسهٔ خط جدید یا فاصلهٔ ابتدا و انتها به‌صورت بلوک چندخطی `>` نوشته می‌شوند
- کلیدهایی که نمی‌توان آن‌ها را در یک خط نوشت (شامل `: `، فاصلهٔ ابتدا و انتها، نویسهٔ خط جدید، یا شروع با نشانگر نحوی) به کلید چندخطی `: ` بازنویسی می‌شوند
- فهرست خالی به‌صورت `[]`، دیکشنری خالی به‌صورت `{}` و رشتهٔ خالی به‌صورت `key:` نوشته می‌شود
- `\r\n` و `\r` تنها، به‌طور یکسان به‌صورت `\n` نوشته می‌شوند

## خطا

NestedText محدودیت طرح‌واره ندارد و خطاهای نحوی به‌صورت خط‌به‌خط گزارش می‌شوند.

متن پیام‌ها با پیاده‌سازی رسمی واژه‌به‌واژه یکسان است، مانند `invalid indentation.`، `duplicate key: name.` و `expected ‘:’, found ‘}’.`.

ناسازگاری نوع در `from_str` و `from_value` به `Error::Msg` نسبت داده می‌شود و شمارهٔ خط ندارد.

## کارایی

آزمایش عملی با [`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): ۲۰۰ دیکشنری تو در تو، `aarch64`، `--profile bench`؛ زمان هر عملیات و تعداد تخصیص‌های حافظهٔ پشته.

| عملیات                     | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | تعداد تخصیص‌ها  |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| اعتبارسنجی گرامری          | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849     |
| تجزیه به درخت مقدار        | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849   |
| ضدسریالیزاسیون (با مالکیت) | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| ضدسریالیزاسیون (با ارجاع)  | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| سریالیزاسیون               | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## محدودیت‌ها

- آرایه‌های بایتی پشتیبانی نمی‌شوند؛ NestedText نوع دودویی ندارد
- کلیدهای دیکشنری باید به رشته سریال‌سازی شوند؛ استفاده از فهرست یا دیکشنری به‌عنوان کلید خطا می‌دهد

آزمون‌های انطباق 148 مورد از مجموعه‌آزمون رسمی را پوشش می‌دهند؛ سندهای معتبر پس از نوشتن دوباره و واکافت مجدد، درخت مقدارشان بدون تغییر می‌ماند.

مقایسهٔ کلمه‌به‌کلمهٔ متن خطاها و شمارهٔ خطوط را در آزمون‌های `nt_syntax` ببینید.
