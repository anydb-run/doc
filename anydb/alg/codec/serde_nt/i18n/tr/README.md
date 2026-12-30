# serde_nt

[NestedText](https://nestedtext.org), yapılandırma dosyaları ve elle düzenlenen metinlere yöneliktir.

[serde](https://serde.rs) ekosistemiyle entegre olurken önce ara bir ağaç oluşturup sonra dönüştürmek, heap tahsisi ve kopyalama maliyetini artırır.

`serde_nt`, [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) üzerine inşa edilmiş, akış tabanlı serileştirme ve ters serileştirme sağlar.

Deserializasyon, sıfır kopyalı `&str` ve `Cow<str>` ödünç almayı destekler; yaprak değerler dize olarak sayı, boolean, karakter ve enumlara eşlenir.

## Kullanım

Demo kod için [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs) dosyasına bakın.

Çalıştırma komutu: `cargo run -p serde_nt --example conf`

```rust
//! NestedText'i bir struct'a deserialize edip yeniden metne serialize eder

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

## Arayüz

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

NestedText metnini tek geçişte akışlı olarak `T` türüne deserialize eder; ara ağaç oluşturmaz ve doğrudan `&str` veya `Cow<'_, str>` ödünç alabilir.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Zaten ayrıştırılmış `nt_syntax::Value` değer ağacından `T` türüne deserialize eder.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Tek geçişte akışlı olarak NestedText metnine serialize eder; ara `Value` ağacı tahsis etmez ve çıktının sonuna satır sonu ekler.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

`T` türünü sahiplik taşıyan `nt_syntax::Value<'static>` türüne serialize eder.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

`nt_syntax::Value` değer ağacını metne geri yazar; biçimlendirme kuralları `to_string` ile aynıdır.

### Error ve Result

`Error`, `Syntax(nt_syntax::SyntaxError)` ve `Msg(String)` varyantlarını içerir; anlamsal hatalar oluşturmak için `Error::msg` sunar.

`Result<T>`, `Result<T, Error>` için bir tür diğer adıdır.

## Tür eşlemesi

- Dizeler olduğu gibi eşlenir; sayılar, boolean değerler (`true`/`yes` ve `false`/`no`, büyük/küçük harfe duyarsız), `char` ve `FromStr` türleri dize olarak ayrıştırılır
- `Option<T>`: boş değer `None` ile, boş olmayan değer `Some` ile eşleşir
- Listeler, demetler, eşlemeler ve struct'lar NestedText listeleri ve sözlükleriyle eşleşir
- Enumlar bir dizeye veya tek anahtarlı sözlüğe karşılık gelir; birim varyantları ve veri taşıyan varyantlar desteklenir
- `#[serde(untagged)]` ve `#[serde(borrow)]` desteklenir; ödünç alarak deserializasyon sıfır kopyalıdır

## Geri yazma kuralları

- Girinti sabit 2 boşluktur; satır sonu veya baş/son boşluk içeren dizeler `>` çok satırlı blok olarak yazılır
- Tek satırda yazılamayan anahtarlar (`: `, baş/son boşluk, satır sonu içerenler veya sözdizimi başlatıcı bir karakterle başlayanlar) `: ` çok satırlı anahtar olarak yeniden yazılır
- Boş liste `[]`, boş sözlük `{}`, boş dize `key:` olarak yazılır
- `\r\n` ve çıplak `\r`, `\n` olarak tek biçimde yazılır

## Hatalar

NestedText'in şema kısıtlaması yoktur; sözdizimi hataları satır bazında raporlanır.

Hata metinleri resmi uygulamayla birebir aynıdır; örneğin `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

`from_str` ve `from_value` için tür uyuşmazlıkları `Error::Msg` olarak sınıflandırılır ve satır numarası içermez.

## Performans

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) ölçümü: 200 adet iç içe sözlük, `aarch64`, `--profile bench`, işlem başına süre ve yığın ayırma sayısı.

| İşlem                            | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Dağıtım sayısı  |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Sözdizimi doğrulama              | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849     |
| Değer ağacına ayrıştırma         | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 vs 13,849   |
| Seri durum çözme (sahiplenilmiş) | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| Seri durum çözme (ödünç alınmış) | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| Seri durumlandırma               | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## Sınırlamalar

- Bayt dizileri desteklenmez; NestedText'in ikili türü yoktur
- Sözlük anahtarları dize olarak serialize edilmelidir; liste veya sözlüğü anahtar olarak kullanmak hata verir

Uyumluluk testleri resmi test kümesindeki 148 vakayı kapsar; geçerli belgeler geri yazıldıktan sonra yeniden ayrıştırıldığında değer ağacı değişmeden kalır.

Hata metinleri ve satır numaralarının birebir karşılaştırması için `nt_syntax` testlerine bakın.
