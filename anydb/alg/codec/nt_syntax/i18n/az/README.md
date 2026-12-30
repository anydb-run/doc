# nt_syntax

[NestedText](https://nestedtext.org) təhlil edilərkən leksik seqmentləşdirmə, girinti yoxlaması və dəyər ağacının qurulmasının çoxkeçidli skanlara bölünməsi çoxsaylı heap ayırması və kopyalamaya səbəb olur.

`nt_syntax` təkkeçidli skan daxilində sintaksis yoxlamasını, sıfır kopyalamalı dəyər ağacı təhlilini, sətir səviyyəsində axın skanını və beynəlmiləlləşdirmə alt çoxluğunun çıxarılmasını tamamlayır.

Tək sətirli açarlar və dəyərlər birbaşa giriş diliminə istinad edir.

Üst səviyyədəki [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) və [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) modullarının hamısı bu sintaksis qatına əsaslanır.

## İstifadə

Nümunə kodu [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) faylında yerləşir.

İşə salma əmri: `cargo run -p nt_syntax --example parse`

```rust
//! NestedText-i yoxlayır və təhlil edir, sətir nömrəli i18n alt çoxluğu ağacını çıxarır

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("boş olmayan sənəd");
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

## İnterfeys

### check

`pub fn check(src: &str) -> Result<()>`

Sintaksisi tək keçiddə yoxlayır və əlavə olaraq sətirdə çılpaq CR-i rədd edir ki, sətir istiqamətində geri yazma yerdəyişməsinin qarşısı alınsın.

Sintaksis xətası alt çoxluq məhdudiyyəti xətasından üstündür; giriş uyğun olmadıqda səhvən çılpaq CR məhdudiyyəti kimi bildirilmir.

### validate

`pub fn validate(src: &str) -> Result<()>`

Yalnız sənədin sintaksisini yoxlayır, konteyner qurmur və çoxsətirli sətirləri birləşdirmir.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Sənədi `Value` kimi təhlil edir; boş sənəd və ya yalnız şərhlər və boş sətirlərdən ibarət giriş `None` qaytarır.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Beynəlmiləlləşdirmə alt çoxluğu ağacını təhlil edir, 1-dən başlayan sətir nömrəsi olan `Entry` siyahısı qaytarır.

Kök lüğəti, iç-içə lüğətləri, tək və ya çoxsətirli sətirləri və yalnız sətirlərdən ibarət siyahıları dəstəkləyir.

Alt çoxluqdan kənar yazılışlar (yuxarı səviyyədə lüğət olmayan, sətirdaxili kolleksiyalar, çoxsətirli açarlar, siyahı iç-içəliyi, sətirdə çılpaq CR) əvvəlcə sintaksis yoxlamasını tam başa çatdırır.

Sonra `SyntaxError::Unsupported` bildirir.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Əvvəlcə `check` icra edilir, sonra tərcümə oluna bilən dəyər seqmentləri skan edilir; bayt aralığı, girinti, sətir strukturu və mətn qaytarılır, boş dəyərlər üçün element yaradılmır.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Tək sətirli `[...]` və ya `{...}` sətirdaxili kolleksiyalarını sıfır kopyalama ilə `Value` kimi təhlil edir.

### line_iter və Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Boş olmayan və şərh olmayan `Line`-ları axın şəklində hasil edir:

- `line_no`:sətir nömrəsi
- `start` / `end` / `after`: cari sətrin başlanğıc və son ofsetləri və növbəti sətrin başlanğıc bayt ofseti
- `depth` / `rest`: girinti boşluqlarının sayı və girintisi çıxarılmış mətn

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

`empty_str`, `as_str`, `as_list`, `as_dict` və `into_owned` metodlarını təqdim edir.

### Entry və Node

`Entry<'a>` lüğət açarını `key`, sətir nömrəsini `line_no` və dəyər düyününü `node` qeyd edir.

`Node<'a>` `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` və `Dict(Vec<Entry<'a>>)` variantlarını fərqləndirir.

### Item və Kind

`Item<'a>` bayt aralığını `span`, girinti boşluqlarının sayını `indent`, sətir strukturunu `kind` və mətni `text` saxlayır.

`Kind<'a>` `Block` (`>` çoxsətirli blok), `List` (`-` siyahı elementi) və `Dict(&'a str)` (iki nöqtəli lüğət etiketi) variantlarını fərqləndirir.

### render_inline, render_block və push_indent

Geri yazma primitivləri:

- `render_inline(out, indent, tag, text)`: tək sətirli etiket və dəyəri yazır; `text` sətir sonu ehtiva edərsə və ya siyahı elementi `key: val` formasında olduqda `>` bloka çevrilir
- `render_block(out, indent, text)`: çoxsətirli `>` blok kimi yazır, `\r\n` və `\r`-i `\n`-ə bərabərləşdirir
- `push_indent(out, indent)`: başlanğıc girinti boşluqlarını toplu yazır

### SyntaxError və Result

`SyntaxError` sintaksis xətası `Line { line_no, msg }` və alt çoxluq məhdudiyyəti `Unsupported { line_no, msg }` olmaqla iki yerə bölünür.

`line`, `unsupported`, `is_unsupported` və `dup_key` metodlarını təqdim edir.

`Result<T>` `Result<T, SyntaxError>` üçün aliasdır.

## Semantika

- Vəziyyət maşını tək keçiddə sətir təsnifatını, girinti yoxlamasını, təkrar açar yoxlamasını və ağac qurulmasını tamamlayır; `validate` eyni vəziyyət maşınından keçir, lakin konteyner ayırmır
- Tək sətirli açarlar və dəyərlər giriş diliminə istinad edir; yalnız çoxsətirli `>` bloklarını birləşdirərkən sətir ayırır
- Rəsmi NestedText test dəstinin 148 halı tam keçir; 66 UTF-8 halı mətn və sətir nömrəsi üzrə bənd-bənd müqayisə edildi, digər 2 qeyri-UTF-8 hal isə dekodlama qatında rədd edildi
- İç-içəlik dərinliyinin yuxarı həddi 256-dır; aşıldıqda xəta qaytarır və çağıran ipin yığınını daşmır
- Boş sətirlər və şərhlər çıxarıldıqdan sonra eyni girintili qonşu `>` sətirləri bir dəyərdə birləşir; `scan`-in `span`-ı bütün çoxsətirli bloku əhatə edir
- `- <key>: <value>` siyahıdaxili inlayn xəritələməni genişləndirilmiş şəkildə dəstəkləyir (açarlar ASCII hərfləri, rəqəmlər və `_`/`-`/`.` ilə məhdudlaşır); `parse_tree` və `scan` bu yazılışı rədd edir
