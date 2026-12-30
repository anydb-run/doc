# lexf

Tam mətn axtarışında istifadəçi `cut` axtardıqda `cutting` nəticəsini, `数据库` axtardıqda `數據庫` nəticəsini, `1000.5` axtardıqda isə `1,000.50` nəticəsini tapmağı gözləyir.

`lexf` segmentasiya edilmiş hər sözü bir neçə axtarış formasına açır: əvvəlcə normallaşdırılmış ilkin formada, sonra kök və variantlar verilir.

İndeksləmə və sorğular eyni qaydalarla açılır, iki uq təbii olaraq sinxronlaşır; fleksion, tradisionallıq sadələşdirilmiş hieroqliflər və yazı formatı fərqləri arasında da nəticələr əldə edilir.

Qaydalar tamamilə alqoritm və daxil kod cədvəllərinə əsaslanır; lüğət və ya model yüklənmir, xarici asılılıqlar yoxdur, `unsafe` ehtiva etmir.

Dizayn baxımından [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) proqramının `CutMode::Search` rejiminin sözlərə ayırma nəticələri ilə birlikdə istifadə edilmək üçün nəzərdə tutulub; çıxış birbaşa PostgreSQL ilə uyğun tamtext indeksinə yazıla bilər.

## İstifadə

```rust
//! Axtarış sözlərini normallaşdırılmış formalar və köklərə açır

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // İndeks tərəfi: hər söz üçün ilkin forma, kök və variantlar verilir
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("məlumat bazası", cfg), ["məlumat bazası", "məlumat bazası"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Sorğu tərəfi: prefix sorğuları və dəqiq ifadələr kök çıxarmaz
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // mcut ilə birlikdə: bütün mətn üçün dili bir dəfə aşkarla, bütün sözlər eyni bufer qrupundan istifadə edir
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

Nəticə:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Açılma qaydaları

Bütün sözlər əvvəlcə ümumi normallaşdırmadan keçir: kiçik hərflərə çevrilir, tam ölçülü simvollar yarım ölçülüyə çevrilir, hər yazının onluq rəqəmləri ASCII rəqəmlərinə çevrilir, əyri nöqtələr, müxtəlif kəbirələr və boşluqlar bircəşidləşdirilir, birləşmiş əlavə simvollar silinir.

Sonra sözdə görünən yazıya görə ayrı-ayrılıqda emal olunur:

| Yazı | Normallaşdırma | Kök |
|---|---|---|
| Latın hərfləri | Diakritik işarələri silinir (`café` → `cafe`); alman cüt hərfləri (`häuser` → `haeuser`); iki parçalı kəbirəli sözlər birləşdirilir (`e-mail` → `email`) | İngilis dilində Snowball Porter2 + söz formasının bərpası (`studies` → `study`); alman, fransız, ispan, portuqal, italı, niderland, isveç, türk dillərində sadələşdirilmiş Snowball qaydaları |
| Hieroqif | Tradisionallıq sadələşdirilmişə çevrilir (OpenCC kod cədvəli) | Yox |
| Yapon katanaları | Yarım ölçülü katakana tam ölçülüyə çevrilir, katakana hıracanaya çevrilir | Hörmət formaları və fleksion sonları silinir (`ます`, `ました` və s.) |
| Koreya dili | Yox | Köməkçi sözlər və söz sonları silinir (`를`, `에서` və s.) |
| Kirill hərfləri | `ё` → `е` | Snowball rus dili |
| Ərəb hərfləri | Samə işarələri silinir, alef, ta marbuta və s. variantlar bircəşidləşdirilir | Light10 prefiks/suffiks çıxarma |
| Yunan hərfləri | Akssent işarələri silinir, `ς` → `σ` | Ümumi fleksion suffiksləri |

Rəqəmlər və hərflə-rəqəm qarışığı sözlər ayrıca emal olunur:

- Təkcə rəqəmlər: minlik vergülləri silinir (yalnız vergüldən sonra hər qrup 3 rəqəmlikdirsə, `3,14` təsirlənmir), ondağın sonundakı 0-lar silinir.
- Hərf-rəqəm qarışığı (`gpt-4o`, `v1.2.0`): yalnız normallaşdırma edilir, kök çıxarılmır.

Kəbirəli latın sözlərində kök çıxarılmır.

## İnterfeys

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Bir sözü açır, hər forma alındıqda `emit` bir dəfə çağırılır.

Çıxış ardıcıllığı sabitdir: normallaşdırılmış ilkin forma əvvəldə, sonra normallaşdırılmış variantlar, sonunda kök.

Çıxış unikalıqlaşdırılıb, boş formalar çıxarılmır, ən çox `cfg.max_form` ədəd.

Baş və son boşluqlar nəzərə alınmır, boş sözün heç bir forması çıxarılmır.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

`expand_each`-in istifadəsi asan versiyası, nəticələr `Vec<String>` toplanır.

Hər çağırışda yeni bufer yaradılır, toplu emalda `expand_each` istifadə edin.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: Dil göstəricisi, təyinatən `LangHint::Auto`. Hieroqif, katanalar, koreya dili və s. üsulu yazının özü tərəfindən müəyyən olunur; bu sahə əsasən latın sözləri üçün hansı dilin kök qaydalarının seçiləcəyinə təsir edir.
- `max_form`: Hər sözdə ən çox çıxarılan forma sayı, təyinatən `DEFAULT_MAX_FORM` (6). 0 olduqda heç nə çıxarılmır.
- `mode`: Açılma dərinliyi, təyinatən `Mode::NormAndStem`.

`lang` `Auto` olduqda, latın sözlər öz diakritik işarələrinə görə söz-bazada dil müəyyən edilir; diakritik işarələr yoxdursa ingilis dilinə görə emal olunur.

`lang` çini, yapon və s. qeyri-latın dilinə təyin olunduqda, içəridəki latın sözlər ingilis dilinə görə emal olunur.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: Yalnız normallaşdırma. Prefix sorğuları (məs. `'cutin':*`) və dəqiq ifadələr üçün; kökdən prefixin dəyişməsinin qarşısını alır.
- `NormAndStem`: Normallaşdırma + kök, indeks qurulması və adətən sorğular üçün.

### Scratch

```rust
pub struct Scratch
```

Yenidən istifadə olunan iş buferi.

Dövrüdə eyni `Scratch`-i təkrar-təkrar keçirməklə, hər söz emal olunarkən yığın yaddışı ayrılmır.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Dil göstəricisi.

`LangHint::from_code` ISO kodu və ya PostgreSQL tam mətn axtarış konfiqurasiyası adını qəbul edir, böyük/kiçik hərfdən asılı deyil, məs. `"de"`, `"German"`; tanınmadıqda `None` qaytarılır.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Mətnin əsas dilini aşkarlayır; bütün sənəd üçün bir dəfə aşkarlamaq üçün uyğundur, nəticəni `LexConfig::lang`-a daxil edin.

Qeyri-latın yazılar simvolların məxsus olduğu Unicode bloqlarına görə sayılır, ən çox olan seçilir. Katanaların payı kifayət qədərdirsə, eyni paracadakı hieroqiflər yapon dilinə daxil edilir.

Latın yazı dilə xas diakritik işarələri və Snowball stop-word siyahısındakı dillərə xas funksional sözlərlə yanaşı qiymətləndirilir.

Dəstəklənən yazıların heç birini ehtiva etmədikdə `LangHint::Other` qaytarılır; latın yazı fərqləndirilmədikdə `LangHint::En` qaytarılır.
