# nt_syntax

[NestedText](https://nestedtext.org)ni tahlil qilishda leksik bo‘laklash, chekinishni tekshirish va qiymat daraxtini qurishni bir necha marta skanerlashga bo‘lish ko‘p marta heap ajratish va nusxalashga olib keladi.

`nt_syntax` bir marta skanerlashda sintaksisni tekshirish, nusxasiz qiymat daraxtini tahlil qilish, satr darajasidagi oqimli skanerlash va internatsionalizatsiya quyi to‘plamini ajratib olishni bajaradi.

Bir satrli kalitlar ham, qiymatlar ham bevosita kirish bo‘lagidan qarz oladi.

Yuqori qatlamdagi [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) va [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) modullari hammasi ushbu sintaksis qatlamiga asoslanadi.

## Foydalanish

Namuna kodni [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) faylida ko'rish mumkin.

Ishga tushirish buyrug‘i: `cargo run -p nt_syntax --example parse`

```rust
//! NestedTextni tekshirish va tahlil qilish, satr raqamlari bilan i18n quyi to‘plam daraxtini ajratib olish

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("bo‘sh bo‘lmagan hujjat");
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

## Interfeys

### check

`pub fn check(src: &str) -> Result<()>`

Bir marta o‘tishda sintaksisni tekshiradi va qo‘shimcha ravishda satrdagi yalang‘och CR ni rad etadi, satrga qayta yozishda siljishning oldini oladi.

Sintaksis xatolari quyi to‘plam cheklovlari xatolaridan ustuvor; kirish mos kelmasa, uni yalang‘och CR cheklovi deb noto‘g‘ri xabar qilmaydi.

### validate

`pub fn validate(src: &str) -> Result<()>`

Faqat hujjat sintaksisini tekshiradi, konteyner qurmaydi va ko‘p satrli satrlarni birlashtirmaydi.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Hujjatni `Value` sifatida tahlil qiladi; bo‘sh hujjat yoki faqat izohlar va bo‘sh satrlardan iborat kirish `None` qaytaradi.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Internatsionalizatsiya quyi to‘plami daraxtini tahlil qiladi, 1 dan boshlanuvchi satr raqamlari bilan `Entry` ro‘yxatini qaytaradi.

Ildiz lug‘at, ichki lug‘atlar, bir yoki ko‘p satrli satrlar hamda sof satrlar ro‘yxatini qo‘llab-quvvatlaydi.

Quyi to‘plamdan tashqari yozuvlar (yuqori daraja lug‘at emas, satr ichidagi to‘plamlar, ko‘p satrli kalitlar, ro‘yxat ichida ro‘yxat, satrdagi yalang‘och CR) avval sintaksis tekshiruvidan to‘liq o‘tadi.

Shundan keyin `SyntaxError::Unsupported` xabar qilinadi.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Avval `check`ni bajaradi, so‘ng tarjima qilinadigan qiymat bo‘laklarini skanerlaydi, bayt oralig‘i, chekinish, satr tuzilmasi va matnni qaytaradi; bo‘sh qiymatlar uchun yozuv hosil qilmaydi.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Bir satrli `[...]` yoki `{...}` inline to‘plamlarini nusxasiz `Value` sifatida tahlil qiladi.

### line_iter va Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Bo‘sh bo‘lmagan va izoh bo‘lmagan `Line`larni oqimli tarzda chiqaradi:

- `line_no`：satr raqami
- `start` / `end` / `after`：joriy satrning boshlanish va tugash siljishi hamda keyingi satrning boshlanish bayt siljishi
- `depth` / `rest`：chekinish bo‘shliqlari soni va chekinish olib tashlangan matn

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

`empty_str`, `as_str`, `as_list`, `as_dict` va `into_owned` metodlarini taqdim etadi.

### Entry va Node

`Entry<'a>` lug‘at kaliti `key`, satr raqami `line_no` va qiymat tuguni `node`ni qayd etadi.

`Node<'a>` `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` va `Dict(Vec<Entry<'a>>)` ni farqlaydi.

### Item va Kind

`Item<'a>` bayt oralig‘i `span`, chekinish bo‘shliqlari soni `indent`, satr tuzilmasi `kind` va matn `text`ni saqlaydi.

`Kind<'a>` `Block` (`>` ko‘p satrli blok), `List` (`-` ro‘yxat elementi) va `Dict(&'a str)` (ikki nuqta bilan lug‘at yorlig‘i)ni farqlaydi.

### render_inline, render_block va push_indent

Qayta yozish primitivlari:

- `render_inline(out, indent, tag, text)`：bir satrli yorliq va qiymatni yozadi; `text`da qator ko‘chirish bo‘lsa yoki ro‘yxat elementi `key: val` ko‘rinishida bo‘lsa, `>` blokiga aylantiradi
- `render_block(out, indent, text)`：ko‘p satrli `>` blok sifatida yozadi, `\r\n` va `\r`ni `\n`ga birxillashtiradi
- `push_indent(out, indent)`：boshidagi chekinish bo‘shliqlarini ommaviy yozadi

### SyntaxError va Result

`SyntaxError` sintaksis xatosi `Line { line_no, msg }` va quyi to‘plam cheklovi `Unsupported { line_no, msg }`ga bo‘linadi.

`line`, `unsupported`, `is_unsupported` va `dup_key` metodlarini taqdim etadi.

`Result<T>` `Result<T, SyntaxError>` taxallusidir.

## Semantika

- Holat mashinasi bir marta o‘tishda satrlarni tasniflash, chekinishni tekshirish, takroriy kalitlarni tekshirish va daraxt qurishni bajaradi; `validate` xuddi shu holat mashinasidan foydalanadi, lekin konteyner ajratmaydi
- Bir satrli kalitlar va bir satrli qiymatlar kirish bo‘lagidan qarz oladi, faqat ko‘p satrli `>` bloklarini birlashtirganda satr ajratadi
- Rasmiy NestedText test to‘plamining 148 ta holati to‘liq o‘tdi; 66 ta UTF-8 holati matn va satr raqamlari bo‘yicha alohida-alohida solishtirildi, yana 2 ta UTF-8 bo‘lmagan holat dekodlash qatlamida rad etildi
- Ichki joylashish chuqurligi chegarasi 256; oshib ketsa, xato qaytaradi va chaqiruvchi oqim stekida toshib ketmaydi
- Bo‘sh satrlar va izohlar olib tashlangach, bir xil chekinishdagi qo‘shni `>` satrlari bitta qiymatga birlashtiriladi; `scan`ning `span`i butun ko‘p satrli blokni qamrab oladi
- Qo‘shimcha ravishda `- <key>: <value>` ro‘yxat ichidagi inline xaritalash qo‘llab-quvvatlanadi (kalit ASCII harflari, raqamlar va `_`/`-`/`.` bilan cheklangan); `parse_tree` va `scan` bu yozuvni rad etadi
