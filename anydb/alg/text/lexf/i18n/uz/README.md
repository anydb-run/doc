# lexf

To'liq matn qidiruvida foydalanuvchi `cut` deb qidirganda `cutting` natijasini, `数据库` deb qidirganda `數據庫` natijasini, `1000.5` deb qidirganda `1,000.50` natijasini topishni kutadi.

`lexf` so'z shakllantirishdan keyingi har bir so'zni bir nechta qidiruv shaklilarga kengaytiradi: avval normallashtirilgan asl shaklni, so'ngra ildiz va variantlarni beradi.

Indeks tuzish va so'rov bir xil qoidalar to'plami bilan kengaytiriladi, ikkala tomon tabiiy moslashadi; inklinatsiya, an'anaviy/soddalashtirilgan yozuv va yozuv formatlari orqali ham natija topiladi.

Barcha qoidalar algoritm va ichki kod jadvallariga asoslangan; lug'at yoki model yuklanmaydi, tashqi bog'liqliklarsiz, `unsafe` o'z ichiga olmaydi.

Дизайн жиҳатидан [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) нинг `CutMode::Search` усулидаги сўзларга ажратиш натижалари билан ишлатиш учун мўлжалланган; чиқариш натижасини тўғридан-тўғри PostgreSQL билан мос келадиган тўлиқ матнли индексга ёзиш мумкин.

## Ishlatish

```rust
//! Qidiruv so'zini normallashtirilgan shakl va ildizlarga kengaytirish

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Indeks tomoni: har bir so'z uchun asl shakl, ildiz va variantlar
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("ma'lumotlar bazasi", cfg), ["ma'lumotlar bazasi", "ma'lumotlar bazasi"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // So'rov tomoni: prefiks qidiruv va aniq iboralar uchun ildiz ajratilmaydi
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // mcut bilan: butun matn uchun tilni bir marta aniqlash, barcha so'zlar bir xil bufer guruhidan foydalanadi
  let doc = "Die Häuser und der Wald";
  let cfg = LexConfig {
    lang: detect_lang(doc),
    ..cfg
  };
  assert_eq!(cfg.lang, LangHint::De);
  let mut scratch = Scratch::new();
  for tok in MCUT.cut(doc, CutMode::Search) {
    let mut form_li = Vec::new();
    expand_each(tok.text, cfg, &mut scratch, |form| form_li.push(form.to_owned()));
    println!("{} -> {form_li:?}", tok.text);
  }
}
```

```bash
cargo run -p lexf --example basic
```

Chiqish:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Kengaytirish qoidalari

Barcha so'zlar avval umumiy normallashtiruvdan o'tkaziladi: kichik harflarga o'tkazish, to'liq o'lchamli belgilar yarim o'lchamli belgilarga o'tkazish, har bir yozuv tizimidagi o'nli raqamlarni ASCII raqamlariga o'tkazish, egri qavslar, turli gidrifenlar va bo'shliklarni birlashtirish, birlashtirilgan diaeretik belgilarni olib tashlash.

So'ngra so'zda uchraydigan yozuv tizimiga qarab ajratib ishlanadi:

| Yozuv tizimi | Normallashtirish | Ildiz |
|---|---|---|
| Lotin alifbosi | Diaeretik belgilarini olib tashlash (`café` → `cafe`); nemis ikki harfli (`häuser` → `haeuser`); ikki qismlik gidrfenli so'zlarni birlashtirish (`e-mail` → `email`) | Inglizchada Snowball Porter2 va so'z shakli tiklash (`studies` → `study`); nemis, fransuz, ispan, portugal, ital, golland, shved, turk tillari uchun soddalashtirilgan Snowball qoidalari |
| Xitoy harflari | An'anaviydan soddalashtirilganiga o'tkazish (OpenCC jadvali) | Yo'q |
| Yapon kafalari | Yarim o'lchamli katakana to'liq o'lchamli katakanga, katakana hiraganaga o'tkaziladi | Hormatli shakl va ishtirok so'z tugmalari olib tashlanadi (`ます`, `ました` va h.k.) |
| Koreys | Yo'q | Ko'makchilar va so'z tugmalari olib tashlanadi (`를`, `에서` va h.k.) |
| Kirill alifbosi | `ё` → `е` | Snowball rus tili |
| Arab alifbosi | Vokal belgilarini olib tashlash, alef, taa marbuta va boshqa variantlarni birlashtirish | Light10 old va orqa qismlarni ajratish |
| Yunon alifbosi | Aktsentlarni olib tashlash, `ς` → `σ` | Keng tarqalgan inklinatsiya qo'shimchalari |

Raqam va alifbo-raqamli aralash so'zlar alohida ishlanadi:

- Toza raqamlar: ming birlik vergul olib tashlanadi (faqat verguldan keyin uchlik guruhlar bo'lsa, `3,14` ta'sirlanmaydi), kasr qismining oxiridagi 0 lar olib tashlanadi.
- Alifbo-raqamli aralash (`gpt-4o`, `v1.2.0`): faqat normallashtirish, ildiz ajratilmaydi.

Gidrfenli lotin so'zlaridan ildiz ajratilmaydi.

## Interfeys

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

So'zni kengaytirishda, har bir shakl olinganda `emit` bir marta chaqiriladi.

Chiqish tartibi o'zgarmas: avval normallashtirilgan asl shakl, so'ngra normallashtirilgan variantlar, oxirida ildizlar.

Chiqishdan takrorlanishlar olib tashlangan, bo'sh shakllar chiqarilmaydi, eng ko'pi bilan `cfg.max_form` ta chiqariladi.

Bosh va dumdagi bo'sh joylar e'tiborsiz qoldiriladi, bo'sh so'zdan hech qanday shakl chiqarilmaydi.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

`expand_each` ning qulay versiyasi, natija `Vec<String>` ga yig'riladi.

Har bir chaqiruvda yangi bufer yaratiladi; to'plam ishlov berishda `expand_each` dan foydalaning.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: til ko'rsatmasi, standart `LangHint::Auto`. Xitoy, kafa, koreys va boshqalarni yozuv tizimi o'zi ishlov berish usulini belgilaydi; bu maydon asosan lotin so'zlari uchun qaysi tildagi ildiz qoidalari tanlanishiga ta'sir qiladi.
- `max_form`: har bir so'z uchun maksimal shakllar soni, standart `DEFAULT_MAX_FORM` (6). 0 bo'lsa, chiqarilmaydi.
- `mode`: kengaytirish chuqurligi, standart `Mode::NormAndStem`.

`lang` `Auto` bo'lganda, lotin so'zlar o'z diaeretik belgilariga qarab so'zma-so'z til bo'yicha aniqlanadi; diaeretik belgisi bo'lmasa inglizcha sifatida ishlanadi.

`lang` xitoy, yapon kabi lotin bo'lmagan til sifatida belgilanganda, undagi lotin so'zlar inglizcha sifatida ishlanadi.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: faqat normallashtirish. Prefiks qidiruvlar (masalan, `'cutin':*`) va aniq iboralar uchun ishlatiladi, ildiz prefiksni o'zgartirmasligi uchun.
- `NormAndStem`: normallashtirish va ildiz, indeks tuzish va oddiy so'rovlar uchun.

### Scratch

```rust
pub struct Scratch
```

Qayta ishlatiladigan ish buferi.

Siklda bir xil `Scratch` ni takror uzatish orqali, har bir so'zni ishlashda ustadagi xotira ajratib olinmaydi.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Til ko'rsatmasi.

`LangHint::from_code` ISO kod yoki PostgreSQL to'liq matn qidiruv sozlamasini qabul qiladi, katta-kichik harflarga farq qilmaydi, masalan, `"de"`, `"German"`; tan olinmasa `None` qaytaradi.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Matn parchasining asosiy tilini aniqlash; butun hujjat uchun bir marta aniqlashga mos, so'ngra natijani `LexConfig::lang` ga kiriting.

Lotin bo'lmagan yozuv tizimlari har bir belgining tegishli Unicode bloki bo'yicha sanaladi, eng ko'pi tanlanadi. Kafa ulushisi yetarli bo'lsa, xuddi shu paragraftagi xitoy harflari yapon tiliga kiradi.

Lotin yozuvi tildagi diaeretik belgilar va Snowball to'xtatilgan so'zlar ro'yxatidagi har bir tildagi xususiy xizmat qiluvchi so'zlar bilan baholanadi.

Qo'llab-quvvatlanadigan yozuv tizimlarining harflari bo'lmasa `LangHint::Other` qaytariladi; lotin yozuvi farqlanmasa `LangHint::En` qaytariladi.
