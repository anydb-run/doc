# lexf

Tam metin aramada, `cut` arayan kullanıcı `cutting` sonucunu, `数据库` arayan kullanıcı `數據庫` sonucunu, `1000.5` arayan kullanıcı `1,000.50` sonucunu elde etmeyi bekler.

`lexf`, tokenleştirilen her kelimeyi çeşitli arama formlarına açar: önce normalize edilmiş temel formu, ardından kök ve varyantları verir.

Endeks oluşturma ve sorgu, açma işleminde aynı kurallar setini kullanır; iki uç doğal olarak hizalanır, eklemleme, geleneksel/basitleştirilmiş Çin karakterleri ve yazım formatı farkları arasında da sonuç getirilebilir.

Kuralların tamamı algoritmalar ve yerleşik kod tablolarına dayanır; sözlük veya model yüklenmez, dış bağımlılık yoktur, `unsafe` içermez.

Tasarım olarak [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) aracının `CutMode::Search` modülünün kelime ayırma sonuçlarıyla birlikte kullanılır; çıktı, doğrudan PostgreSQL uyumlu tam metin dizinlerine yazılabilir.

## Kullanım

```rust
//! Arama terimini normalize edilmiş form ve kök olarak açar

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Endeks tarafı: her kelime için temel form, kök ve varyantlar verilir
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("Veritabanı", cfg), ["Veritabanı", "Veritabanı"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Sorgu tarafı: önek sorguları ve kesin ifadeler kök çıkarmaz
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // mcut ile birlikte: metin parçasında dil bir kez algılanır, tüm kelimeler aynı tampon setini yeniden kullanır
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

Çıktı:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Açma Kuralları

Tüm kelimeler önce genel normalizasyondan geçirilir: küçük harfe çevrilir, geniş karakterler yarı geniş karaktere çevrilir, her yazıdaki onluk sayılar ASCII rakamlara dönüştürülür, bükümlü tırnaklar, çeşitli çizgiler ve boşluklar birleştirilir, birleşik ek simgeleri kaldırılır.

Ardından kelime içindeki yazı türüne göre işleme ayrılır:

| Yazı | Normalizasyon | Kök |
|---|---|---|
| Latin alfabesi | Üst sesli işaretlerin kaldırılması (`café` → `cafe`); Almanca çift harfler (`häuser` → `haeuser`); iki parçalı çizgili kelimelerin birleştirilmesi (`e-mail` → `email`) | İngilizce Snowball Porter2 ile kök çıkarma (`studies` → `study`); Almanca, Fransızca, İspanyolca, Portekizce, İtalyanca, Hollandaca, İsveççe ve Türkçe için basitleştirilmiş Snowball kuralları |
| Çin karakterleri | Geleneksel → Basitleştirilmiş (OpenCC kod tablosu) | Yok |
| Japon alfabesi (kana) | Yarı geniş katakana geniş katakana'ya, katakana hirokana'ya çevrilir | Saygılı ve eklemlemeli son eklerin kaldırılması (`ます`, `ました` vb.) |
| Korece | Yok | Edat ve son eklerin kaldırılması (`를`, `에서` vb.) |
| Kiril alfabesi | `ё` → `е` | Snowball Rusça |
| Arap alfabesi | Ünlü işaretlerinin kaldırılması, alef, te marbuta vb. varyantların birleştirilmesi | Light10 ön ve son eklerin soyulması |
| Yunan alfabesi | Vurgu işaretlerinin kaldırılması, `ς` → `σ` | Yaygın eklemleme sonekleri |

Sayı ve alfanümerik karışımı kelimeler ayrıca ele alınır:

- Saf sayılar: Binlik ayraçları kaldırılır (yalnızca virgülden sonraki her grubun üç haneli olması durumunda, `3,14` etkilenmez), ondalıkların sonundaki 0'lar kaldırılır.
- Alfanümerik karışım (`gpt-4o`, `v1.2.0`): Sadece normalizasyon yapılır, kök çıkarılmaz.

Çizgili Latin kelimeler için kök çıkarılmaz.

## Arayüz

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Bir kelimeyi açarken her form elde edildiğinde `emit` bir kez çağrılır.

Çıktı sırası sabittir: normalize edilmiş temel form önce, ardından normalize edilmiş varyantlar, en son kökler.

Çıktılar benzersizleştirilmiştir, boş formalar üretilmez, en fazla `cfg.max_form` adet form verilir.

Baş ve sonda boşluklar yok sayılır; boş kelime hiçbir form üretmez.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

`expand_each`'in pratik versiyonu; sonuçlar `Vec<String>` olarak toplanır.

Her çağrıda yeni bir tampon oluşturulur; toplu işlemde `expand_each` kullanın.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: Dil ipucu, varsayılan `LangHint::Auto`. Çin karakterleri, kana, Korece vb. yazı türünün kendisi işlem yöntemini belirler; bu alan esas olarak Latin alfabesi kelimelerinde hangi dilin kök kurallarının seçileceğini etkiler.
- `max_form`: Kelime başına en fazla form sayısı, varsayılan `DEFAULT_MAX_FORM` (6). 0 ise hiçbir form üretilmez.
- `mode`: Açma derinliği, varsayılan `Mode::NormAndStem`.

`lang` `Auto` olduğunda Latin alfabesi kelimeler kendi üst sesli işaretlerine göre kelime kelime dil olarak algılanır; üst sesli işareti yoksa İngilizce olarak işlenir.

`lang` Çince, Japonca gibi Latin dışı bir dil olarak belirtildiğinde içindeki Latin alfabesi kelimeler İngilizce olarak işlenir.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: Sadece normalizasyon yapar. Önek sorguları (ör. `'cutin':*`) ve kesin ifadeler için kullanılır; köklerin öneği değiştirmesini önler.
- `NormAndStem`: Normalizasyon + kök çıkarma; endeks oluşturma ve sıradan sorgular için kullanılır.

### Scratch

```rust
pub struct Scratch
```

Yeniden kullanılabilir çalışma tamponu.

Döngüde aynı `Scratch` nesnesi tekrar tekrar geçirilirse, her kelime işlenirken dinamik bellek ayırtılmaz.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Dil ipucu.

`LangHint::from_code` ISO kodu veya PostgreSQL tam metin arama yapılandırma adını kabul eder, büyük/küçük harf duyarlı değildir; örn. `"de"`, `"German"`. Tanınamazsa `None` döner.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Bir metin parçasının baskın dilini algılar; tüm belge için bir kez algılama yapmaya uygundur, sonuç daha sonra `LexConfig::lang` alanına doldurulur.

Latin dışı yazılar, karakterlerin ait olduğu Unicode blokları üzerinden sayılır; en çok olan seçilir. Kana oranı yeterliyse aynı paragraftaki Çin karakterleri Japoncaya sayılır.

Latin yazılar, dilin kendine özgü üst sesli işaretleri ve Snowball stopword tablosundaki her dile özgü işlev kelimeleriyle birlikte puanlanır.

Desteklenen yazı türlerinin harflerini içermiyorsa `LangHint::Other` döner; Latin yazılar ayırt edilemiyorsa `LangHint::En` döner.
