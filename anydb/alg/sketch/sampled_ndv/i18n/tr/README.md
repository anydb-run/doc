# Akışsal tekilleştirme sayımı

`sampled_ndv`, tekdüze dağılmış 64-bit hash değerlerini alır ve kapasite sınırına göre örnekleri saklar. Parça bazında ziyaretçi, indeks anahtarı veya olay türü sayımı için uygundur.

## Kullanım

İki parçada kısmen ortak anahtarlar bulunur. Birleştirme sonrası her hash yalnızca bir kez sayılır.

```rust
use sampled_ndv::Sketch;

fn main() {
  let mut left = Sketch::<1024>::default();
  let mut right = Sketch::<1024>::default();
  for key in 0_u64..500 {
    left.insert(ihash::hash64(&key.to_le_bytes()));
  }
  for key in 250_u64..750 {
    right.insert(ihash::hash64(&key.to_le_bytes()));
  }
  left.merge(&right);
  assert_eq!(left.ndv(), 750);
}
```

## Hassasiyet ve birleştirme

Kapasite ilk kez aşılmadan önce sonuç, farklı hash değerlerinin sayısına eşittir. Hash çakışmaları farklı anahtarları birleştirir. Kapasite aşıldıktan sonra düşük bitlerdeki ardışık sıfır gereksinimi kademeli olarak artırılır; temel sayı, saklanan örnek sayısının örneklem oranının tersiyle çarpımıyla tahmin edilir. Kapasite çok küçükse örnekler boş olabilir ve sonuç da sıfır çıkabilir. Artan sayıları doğrudan girmeyin.

Parçalar aynı kapasiteyi, anahtar kodlamasını, hash algoritmasını ve tohumu paylaşır. `merge`, daha katı örneklem koşullarını seçerek tekilleştirme yapar. Aynı örneğin tekrar tekrar birleştirilmesi sayımı artırmaz.

Durumu kaydetmek için `mask()` ve `sample()` kullanılır; yineleme sırası sabit değildir. `Sketch::restore`, ardışık olmayan düşük bit maskelerini, yinelenen hash değerlerini, örneklem koşullarını karşılamayan hash değerlerini ve kapasiteyi aşan anlık görüntüleri reddeder. Algoritma, tohum ve kapasiteyi kaydetme sorumluluğu çağıran tarafa aittir.
