# Sıralı anahtar histogramı

`ord_histogram` sıralanabilir anahtarları işler. Tek bir sıralamayla her anahtarın sıklığı, orijinal konumu ve anahtar sırasıyla korelasyon katsayısı elde edilir; farklı kova sayılarıyla histogram oluşturulması da desteklenir. Bayt dizileri, tamsayılar ve bileşik anahtarlar için uygundur.

## Kullanım

Aynı anahtarlar her zaman aynı kovada yer alır. Popüler anahtarlar hedef kova sınırlarını aşsa bile sıklıkları bütünlüklü olarak korunur.

```rust
use std::{
  num::NonZeroUsize,
  ops::Bound::{Included, Unbounded},
};

use ord_histogram::Ranked;

fn main() {
  let data = Ranked::new(vec![3, 1, 2, 2, 2]);
  let hist = data.histogram(NonZeroUsize::new(2).unwrap());
  assert_eq!(hist.selectivity_eq(&2), 0.6);
  assert_eq!(hist.selectivity_range(Included(&2), Unbounded), 0.8);
  assert_eq!(data.into_counts(), [(1, 1), (2, 3), (3, 1)]);
}
```

## Tahmin yöntemleri

- `Ranked::new` anahtarlara göre sıralar; eşit anahtarların ortalama sıra değerini alır. Aynı arabellekte sıklıkları sıkıştırır ve gruplar halinde kovaryansı toplar. Boş örneklem ve sabit değerlerin korelasyon katsayısı, anlaşma gereği bire ayarlanır.
- `histogram` kalan satır sayısına ve kova sayısına göre hedefi ayarlar; her kovada en az bir farklı anahtar korunur. Her kova, iki uçtaki anahtarı ve sıklıklarını, kümülatif satır sayısını ve kova içindeki farklı değer sayısını kaydeder.
- `selectivity_eq` kovaları ikili arama ile konumlandırır. Kova uç noktalarının sıklıkları kesin olarak verilirken, kovalar arası boşluklar için sıfır döndürülür. Kova içindeki diğer anahtarlar için iki uç nokta çıkarıldıktan sonraki ortalama sıklık kullanılır; bu, var olmayan anahtarların sıklığının abartılmasına neden olabilir.
- `selectivity_range`, `Bound` aracılığıyla açık ve kapalı aralıkları ayırarak iki ikili arama ile çözülür. Tam kovalar ve bilinen uç noktalar, gerçek satır sayısına göre hesaplanır. Anahtarların yalnızca sıralı olduğu durumlarda kova içi mesafeler tahmin edilemez; tek bir bilinmeyen sınır için iç orta sıra değeri alınır, iki farklı sınırın aynı kovada bulunması durumunda ise eşit aralıklı varsayılan beklentiye göre tahmin yapılır. Çarpık veya dar aralıklarda kova sayısı artırılmalı veya kesin sayımlar korunmalıdır.

## Bellek ve karmaşıklık

Örneklem sıralaması O(n log n) zaman alır; sıralamadan sonra farklı anahtar sayısına göre doğrusal olarak kovalara ayrılır. Histogram yalnızca sınır anahtarlarını kopyalar ve sorgu süresi O(log b) olur; burada b kova sayısıdır. `into_counts` sıralama arabelleğini devreder. `retain_frequent` önce seçim yapıp ardından sıralar; sıklığa göre azalan, aynı sıklıktaki anahtarlara göre artan sırayla ön ekleri korur. Her ikisi de orijinal kapasiteyi korur; uzun süre küçük sonuçlar tutulduğunda ihtiyaca göre küçültülebilir.

## Önceden toplanmış sıklıklar

Anahtarlara göre kesin olarak artan pozitif tamsayı sıklıklar zaten mevcutsa, `Histogram::from_counts` kullanılarak histogram doğrudan oluşturulur. Süre, farklı anahtar sayısıyla doğrusal olarak artar ve ağırlıklara göre genişlemez. Sırasızlık, tekrar eden anahtarlar, sıfır ağırlık veya toplam taşması durumlarında `None` döndürülür.

`compact_counts`, bitişik anahtarların ağırlıklarını grup içindeki en büyük anahtarda birleştirerek yerinde işlem yapar; bu, sınırlı kapsamlı istatistikler için depolama miktarını azaltmaya uygundur. Kapasite birden büyük olduğunda en küçük ve en büyük anahtarlar korunur, toplam ağırlık değişmez. Dönen değer, bu birleştirme turunda ortaya çıkan en büyük kümülatif satır sayısı hatasıdır. Çoklu sıkıştırma işlemlerinde hata üst sınırı biriktirilmelidir. Sıkıştırılmış ağırlıklar, tek bir anahtarın kesin sıklığı olarak kullanılamaz.
