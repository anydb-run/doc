# Eş derinlikli histogram

`equi_depth`, tek nokta yoğunluğunu, aralık oranlarını ve birleştirilmiş parça istatistiklerini tahmin etmek amacıyla sayısal örnekleri sıralı yuvalara sıkıştırır. Her yuva üst sınırı ve sayımını kaydeder; histogram ise minimum değeri ayrı olarak saklar.

## Parçaları birleştirme

```rust
use core::num::NonZeroUsize;
use equi_depth::{Error, Histogram};

fn main() -> Result<(), Error> {
  let limit = NonZeroUsize::new(4).unwrap();
  let a = Histogram::from_sorted(&[1.0, 2.0, 3.0], limit);
  let b = Histogram::build(vec![4.0, 2.0, 2.0], limit);
  let hist = a.merge(&b, limit)?;
  assert_eq!(hist.total(), 6);
  assert_eq!(hist.lower(), Some(1.0));
  Ok(())
}
```

## Arayüz seçimi

- `build`, sıralanmamış örnekleri alır, sonlu olmayan değerleri çıkardıktan sonra yerinde sıralama yapar. `from_sorted` ise zaten artan sırada olan sonlu örnekleri kullanır. Aynı üst sınırlar birleştirilir, bu nedenle gerçek yuva sayısı üst sınırdan daha az olabilir.
- `merge`, iki imleç kullanarak üst sınırlara göre adım adım ilerler. Yuvalar içinde kümülatif sayımlar, tekdüze dağılım varsayımıyla tahmin edilir ve ardından komşu aralıklar arasındaki farklar hesaplanır. Birleştirme süresi, girdideki yuva sayısıyla doğrusal olarak artar ve yalnızca sonuç alanı tahsis edilir. Toplam sayı değişmez; yuvaların yeniden bölünmesi kesinlik kaybına yol açabilir ve birleştirme sırası dağılımı etkileyebilir.
- `selectivity_eq`, sayısal değerin bulunduğu yuvayı ikili arama ile belirler. Tek nokta yuvası yalnızca o nokta ile eşleşir; aralık dışındaki değerler için kenar yuvasının yoğunluğu kullanılır. `selectivity_range`, kapalı bir aralığın kapsama oranını tahmin eder; eksik kalan uç, sınırsız aralığı ifade eder.
- Minimum değeri ve yuvaları okumak için `lower()` ile `bucket_li()` kullanılır. Boş bir histogram `Histogram::default()` ile oluşturulur. Boş olmayan bir histogram geri yüklenirken `restore`, üst sınırların artan sırada olduğunu, sayımların pozitif olduğunu ve toplamın taşmaya neden olmayacağını doğrular.
