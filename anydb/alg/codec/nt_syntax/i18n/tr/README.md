# nt_syntax

[NestedText](https://nestedtext.org) ayrıştırılırken sözcüksel bölümleme, girinti doğrulama ve değer ağacı oluşturmanın birden çok tarama geçişine bölünmesi çok sayıda yığın tahsisi ve kopyalamaya yol açar.

`nt_syntax` tek geçişli taramada sözdizimi doğrulaması, sıfır kopyalı değer ağacı ayrıştırması, satır düzeyinde akışlı tarama ve uluslararasılaştırma alt kümesi çıkarımını gerçekleştirir.

Tek satırlık anahtarlar ve değerler doğrudan girdi dilimini ödünç alır.

Üst katmandaki [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) ve [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) modülleri bu söz dizimi katmanına dayanmaktadır.

## Kullanım

Örnek kod [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) dosyasında yer almaktadır.

Çalıştırma komutu:`cargo run -p nt_syntax --example parse`

```rust
//! NestedText'i doğrula ve ayrıştır, satır numaralı i18n alt kümesi ağacını çıkar

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("boş olmayan belge");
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

## Arayüz

### check

`pub fn check(src: &str) -> Result<()>`

Sözdizimini tek geçişte doğrular ve ayrıca satır içindeki çıplak CR'yi reddeder; böylece satır yönlü geri yazımda kayma oluşmasını önler.

Sözdizimi hataları alt küme kısıtlaması hatasından önce gelir; girdi uygun değilse çıplak CR kısıtlaması olarak yanlış raporlanmaz.

### validate

`pub fn validate(src: &str) -> Result<()>`

Yalnızca belge sözdizimini doğrular; kapsayıcı oluşturmaz ve çok satırlı dizeleri birleştirmez.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Belgeyi `Value` olarak ayrıştırır; boş belge veya yalnızca yorum ve boş satır içeren girdi `None` döndürür.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Uluslararasılaştırma alt kümesi ağacını ayrıştırır ve 1'den başlayan satır numaralarına sahip `Entry` listesi döndürür.

Kök sözlük, iç içe sözlük, tek veya çok satırlı dize ve saf dize listesini destekler.

Alt küme dışındaki yazımlar (üst düzey sözlük olmayan, satır içi koleksiyon, çok satırlı anahtar, iç içe liste, satır içinde çıplak CR) önce sözdizimi doğrulamasından tamamen geçirilir.

Daha sonra `SyntaxError::Unsupported` bildirilir.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Önce `check` çalıştırılır, ardından çevrilebilir değer bölümleri taranır; bayt aralığı, girinti, satır yapısı ve metin döndürülür; boş değerler için öğe üretilmez.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Tek satırlık `[...]` veya `{...}` satır içi koleksiyonlarını sıfır kopyayla `Value` olarak ayrıştırır.

### line_iter ve Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Boş olmayan ve yorum olmayan `Line` değerlerini akışlı olarak üretir:

- `line_no`:satır numarası
- `start` / `end` / `after`:geçerli satırın başlangıç ve bitiş uzaklığı ile sonraki satırın başlangıç bayt uzaklığı
- `depth` / `rest`:girinti boşluk sayısı ve girintisi çıkarılmış gövde

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

`empty_str`, `as_str`, `as_list`, `as_dict` ve `into_owned` yöntemlerini sağlar.

### Entry ve Node

`Entry<'a>` sözlük anahtarı `key`, satır numarası `line_no` ve değer düğümü `node` bilgilerini tutar.

`Node<'a>`; `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` ve `Dict(Vec<Entry<'a>>)` arasında ayrım yapar.

### Item ve Kind

`Item<'a>` bayt aralığı `span`, girinti boşluk sayısı `indent`, satır yapısı `kind` ve metin `text` bilgilerini saklar.

`Kind<'a>`; `Block` (`>` çok satırlı blok), `List` (`-` liste öğesi) ve `Dict(&'a str)` (iki nokta üst üste içeren sözlük etiketi) arasında ayrım yapar.

### render_inline, render_block ve push_indent

Geri yazma ilkelleri:

- `render_inline(out, indent, tag, text)`:tek satırlık etiket ve değeri yazar; `text` satır sonu içeriyorsa veya liste öğesi `key: val` biçimindeyse `>` bloğuna dönüştürür
- `render_block(out, indent, text)`:çok satırlı `>` blok olarak yazar, `\r\n` ve `\r` karakterlerini `\n` olarak tekilleştirir
- `push_indent(out, indent)`:öndeki girinti boşluklarını toplu olarak yazar

### SyntaxError ve Result

`SyntaxError`, sözdizimi hatası `Line { line_no, msg }` ve alt küme kısıtlaması `Unsupported { line_no, msg }` olarak ikiye ayrılır.

`line`, `unsupported`, `is_unsupported` ve `dup_key` yöntemlerini sağlar.

`Result<T>` bir `Result<T, SyntaxError>` takma adıdır.

## Anlambilim

- Durum makinesi tek geçişli dolaşımda satır sınıflandırması, girinti doğrulaması, yinelenen anahtar denetimi ve ağaç oluşturmayı tamamlar; `validate` aynı durum makinesini kullanır ancak kapsayıcı tahsis etmez
- Tek satırlık anahtarlar ve tek satırlık değerler girdi dilimini ödünç alır; yalnızca çok satırlı `>` blokları birleştirilirken dize tahsis edilir
- Resmî NestedText test takımındaki 148 test durumunun tamamı geçer; 66 UTF-8 test durumu metin ve satır numarası bakımından tek tek karşılaştırılır, diğer 2 UTF-8 olmayan test durumu kod çözme katmanında reddedilir
- İç içe geçme derinliği üst sınırı 256'dır; aşıldığında hata döndürülür ve çağıran iş parçacığının yığını taşmaz
- Boş satırlar ve yorumlar çıkarıldıktan sonra aynı girintideki bitişik `>` satırları tek bir değerde birleştirilir; `scan` çıktısındaki `span` tüm çok satırlı bloğu kapsar
- Uzantı olarak `- <key>: <value>` liste satır içi eşlemesi desteklenir (anahtar ASCII harfleri, rakamlar ve `_`/`-`/`.` ile sınırlıdır); `parse_tree` ve `scan` bu yazımı reddeder
