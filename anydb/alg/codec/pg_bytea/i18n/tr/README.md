# İkili Alanların Metin Kodlama ve Kod Çözme İşlemleri

PostgreSQL ikili alanlarının onaltılık metin ve eski tarz kaçış metinlerini okur. Normal girdilerde orijinal dilim doğrudan kullanılır; kaçış girdilerde çağırıcının arabelleği yeniden kullanılır. İkili protokol değerleri gönderilirken orijinal baytlar doğrudan iletilebilir.

## Kullanım

```rust
use pg_bytea::{decode, encode};

fn main() {
  let mut scratch = Vec::new();
  let text = encode(&[0, 92, 255]);
  assert_eq!(text, r"\x005cff");
  assert_eq!(decode(text.as_bytes(), &mut scratch).unwrap(), [0, 92, 255]);
  assert_eq!(decode(br"cat\000", &mut scratch).unwrap(), b"cat\0");
}
```

`write`, mevcut bir arabelleğe `\x` önekiyle küçük harfli onaltılık metin ekler. `encode` yeni bir dize döndürür. Önek gerekmediğinde `write_hex` veya `encode_hex` kullanılabilir. Mevcut bir dizeye öneksiz sayılar eklemek için `append_hex` kullanılır.

`decode`, `\x` veya `\X` öneklerini kabul eder; her baytın ardışık iki onaltılık basamağa karşılık gelmesi gerekir ve boşluklar atlanmaz. Önek yoksa çift ters eğik çizgi tek bir ters eğik çizgiyi temsil eder; üç basamaklı sekizlik kaçış karakterleri yalnızca `\000` ile `\377` arasında olabilir. Bir hata oluştuğunda geçici içerik temizlenir, ancak kapasite korunur.

Sonucun bağımsız olarak elde edilmesi gerektiğinde `decode_owned` kullanılır. Öneksiz onaltılık sayıların tek başına işlenmesi için `decode_hex` kullanılır. Diziler ve içe aktarılan dosyalar dış katman kaçış karakterlerini zaten işlemiş olabilir; bu nedenle çağırıcı, alanın bulunduğu kodlama katmanını önceden belirlemelidir.

Öneksiz onaltılık metnin bir dosyaya veya terminale yazdırılması gerektiğinde, `write_hex_to` yığın üzerinde toplu kodlama yapar ve her seferinde en fazla 512 bayt yazar; yazma hatası oluşursa derhal geri döner. Yalnızca bir veya iki onaltılık basamağı olan kaçış karakterlerinin ayrıştırılmasına izin verildiğinde, tek bir karakteri okumak için `hex_digit` kullanılır; büyük/küçük harf ayrımı yapılmaz.
