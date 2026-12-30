# serde_nt

[NestedText](https://nestedtext.org) konfiqurasiya faylları və əl ilə redaktə olunan mətn üçün nəzərdə tutulub。

[serde](https://serde.rs) ekosistemi ilə inteqrasiya edərkən əvvəlcə aralıq ağac qurub sonra çevirmək heap ayırması və kopyalama xərclərini artırır。

`serde_nt` [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) əsasən axınvari deserializasiya və serializasiya imkanı təqdim edir.

Deserializasiya `&str` və `Cow<str>` üçün sıfır kopyalama ilə borc almağı dəstəkləyir; yarpaq dəyərləri sətir kimi rəqəm, boolean, simvol və enum-lara map edilir。

## İstifadə

Nümayiş kodu üçün [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs) faylına baxın.

İşə salma əmri: `cargo run -p serde_nt --example conf`

```rust
//! NestedText-i struktura deserializasiya edin, sonra mətnə serializasiya edin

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

## İnterfeys

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Bir keçidli axınla NestedText mətnini `T`-yə deserializasiya edir, aralıq ağac qurmur, birbaşa `&str` və ya `Cow<'_, str>` borc ala bilir。

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Artıq parse olunmuş `nt_syntax::Value` dəyər ağacından `T`-yə deserializasiya edir。

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Bir keçidli axınla NestedText mətninə serializasiya edir, aralıq `Value` ağacı ayırmır, çıxışın sonunda yeni sətir olur。

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

`T`-ni sahiblikli `nt_syntax::Value<'static>`-ə serializasiya edir。

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

`nt_syntax::Value` dəyər ağacını mətnə geri yazır, formatlama qaydaları `to_string` ilə eynidir。

### Error və Result

`Error` `Syntax(nt_syntax::SyntaxError)` və `Msg(String)` ehtiva edir, semantik xətalar üçün `Error::msg` konstruktorunu təqdim edir。

`Result<T>` `Result<T, Error>` üçün ləqəbdir。

## Tipə uyğunlaşdırma

- Sətirlər olduğu kimi map edilir; rəqəmlər, boolean-lar (`true`/`yes` və `false`/`no`, böyük-kiçik hərfə həssas deyil), `char` və `FromStr` tipləri sətir kimi parse edilir
- `Option<T>`: boş dəyər `None`-a, boş olmayan dəyər `Some`-a uyğun gəlir
- Siyahılar, tuple-lar, map-lər və strukturlar NestedText siyahıları və lüğətlərinə uyğun gəlir
- Enum-lar sətirə və ya tək açar lüğətə uyğun gəlir, vahid variantları və verili variantları dəstəkləyir
- `#[serde(untagged)]` və `#[serde(borrow)]` dəstəklənir; borc alma ilə deserializasiya sıfır kopyalamadır

## Geri yazma qaydaları

- Girinti sabit 2 boşluqdur; yeni sətir və ya əvvəlində/sonunda boşluq olan sətirlər `>` çoxsətirli blok kimi yazılır
- Bir sətirdə yazıla bilməyən açarlar (`: `, əvvəlində/sonunda boşluq, yeni sətir ehtiva edən və ya sintaksis istiqamətləndiricisi ilə başlayan) `: ` çoxsətirli açar kimi yenidən yazılır
- Boş siyahı `[]`, boş lüğət `{}`, boş sətir `key:` kimi yazılır
- `\r\n` və çılpaq `\r` vahid şəkildə `\n` kimi yazılır

## Xətalar

NestedText-in sxem məhdudiyyəti yoxdur, sintaksis xətaları sətir üzrə bildirilir。

Mesajlar rəsmi implementasiya ilə hərf-hərf uyğundur, məsələn `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`。

`from_str` və `from_value` üçün tip uyğunsuzluğu `Error::Msg` kimi təsnif edilir, sətir nömrəsi olmur。

## Performans

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) real ölçmə: 200 qatlı lüğət, `aarch64`, `--profile bench`, hər əməliyyatın müddəti və yığın aloqasiyası sayı.

| Əməliyyat               | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Təyinat sayı    |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Sintaksis yoxlanışı     | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849     |
| Dəyər ağacına təhlil    | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849   |
| Deserializasiya (özlük) | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| Deserializasiya (ödünç) | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| Serializasiya           | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## Məhdudiyyətlər

- Bayt massivləri dəstəklənmir, NestedText-in binar tipi yoxdur
- Lüğət açarları sətirə serializasiya olunmalıdır, siyahı və ya lüğəti açar kimi istifadə etmək xəta verir

Uyğunluq testləri rəsmi test dəstinin 148 halını əhatə edir, qanuni sənədlər geri yazıldıqdan sonra yenidən parse edildikdə dəyər ağacı dəyişməz qalır。

Xəta mesajlarının və sətir nömrələrinin hərf-hərf müqayisəsi üçün `nt_syntax` testlərinə baxın。
