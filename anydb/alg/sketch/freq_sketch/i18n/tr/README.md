# Akışsal sıklık tahmini

`freq_sketch`, sabit alan kullanarak bayt anahtarlarının oluşma sayısını tahmin eder. Orijinal anahtarları saklamaya gerek yoktur; tek seferde yazma ve tekrar sayısını artırma işlemlerini destekler, ayrıca aynı yapılandırmaya sahip farklı parçaları birleştirebilir.

## Kullanım

Örnek, iki parçadaki aynı ürünün oluşma sayısını sayar.

```rust
use freq_sketch::Sketch;

fn main() {
  let mut left = Sketch::<2048, 4>::default();
  left.add(b"apple", 7);
  let mut right = Sketch::default();
  right.add(b"apple", 3);
  left.merge(&right);
  assert_eq!(left.total(), 10);
  assert_eq!(left.estimate(b"apple"), 10);
}
```

## Parametre seçimi

- `Sketch<W, D>`, D satır ve her satırda W adet işaretsiz sayaçtan oluşur; 4 × W × D bayt sayım alanı kullanır. Satır genişliği birden büyük bir iki kuvveti, satır sayısı ise pozitif bir tam sayı olmalıdır. Tüm satır indislerinin toplamı en fazla 64 bit kullanabilir ve boyut derleme zamanında kontrol edilir.
- `add` ve `estimate`, anahtar için yalnızca bir kez karma hesaplama yapar. Her satır, birbirini örtmeyen bit aralıklarıyla yuva seçer ve sorgulama sırasında tüm satırlardaki en küçük sayım alınır. Karma çakışmaları sonucu daha yüksek gösterebilir. Sabit satır sayısında, satır genişliğini artırmak genellikle çakışmaları azaltır.
- `add_hash` ve `estimate_hash`, mevcut tekdüze karmayı yeniden kullanır. Ardışık numaralar doğrudan karma olarak kullanılamaz. Tüm parçalar, sorgular ve güncellemeler aynı kodlama, karma algoritması ve tohumu kullanmalıdır.
- `merge`, yuvalara göre toplama yapar; parçalar içindeki aynı anahtarın ağırlıkları toplanır. Tekrarlanan birleştirme işlemleri sayımı tekrar tekrar artırır. Tek bir yuva `u32::MAX` değerine ulaştığında artış durur ve bu değeri aşan sıklıklar daha düşük tahmin edilebilir. `total`, toplam ağırlığı ayrı olarak biriktirir ve `u64::MAX` değerine ulaştığında artış durur.

Güncelleme ve sorgulama işlemleri D adet yuvaya erişir; birleştirme ise tüm sayım tablosunu tarar.

## Kaydetme ve geri yükleme

`write`, bayt arabelleğine toplam ağırlığı, sayım genişliğini ve grup sayımını ekler. Her sekiz yuva için bir bayt kullanarak sıfır olmayan konumları işaretler; yalnızca sıfır olmayan değerler yazılır ve tüm tablo, maksimum değere göre bir ila dört baytlık küçük-uydu kodlamayla yazılır.

`read`, tam bir anlık görüntüyü okur, uzunluğu ve her satırın ağırlığını doğrular. Sayımlar doygunluğa ulaştıktan sonra satır toplamları toplam ağırlıktan daha düşük olabilir. Çağırıcı, anlık görüntü sınırlarını kaydetmekten, satır sayısını, satır genişliğini, anahtar kodlamasını ve karma algoritmasını tutarlı tutmaktan sorumludur. Geri yüklendikten sonra güncelleme ve birleştirme işlemlerine devam edilebilir.
