# Ondalık sayıların ikili kodlaması ve kod çözümü

PostgreSQL'in ikili sayısal biçimi ile ondalık katsayılar arasında dönüştürür. Yalnızca alan içeriğini okur ve yazar; uzunluk önekini çağıran taraf işler. Yaygın tamsayı katsayıları doğrudan yığında gruplanır, kod çözme girdiyi ödünç alır ve yalnızca tamsayı aralığı aşıldığında ondalık dize oluşturulur.

Bu paket `NUMERIC` türünü işler. Tarih, saat ve zaman aralıkları aynı çalışma alanındaki [pg_temporal_wire](../../../pg_temporal_wire) tarafından işlenir. Veritabanı tür dönüşümleri ve protokol hata eşlemeleri `db/pg/proto` içinde kalır.

## Kullanım

```rust
use pg_numeric_wire::Numeric;

fn main() {
  let mut buf = Vec::new();
  Numeric::write_i128(&mut buf, -12345, 2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(-12345, 2));
  buf.clear();
  Numeric::write_coefficient(&mut buf, "123", -2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(12300, 0));
}
```

Katsayının on üzeri eksi ölçek ile çarpımı gerçek değeri verir. `write_i128` negatif olmayan ölçekleri kabul eder; `write_coefficient` isteğe bağlı artı veya eksi işaretli ondalık tamsayı dizelerini kabul eder ve negatif ölçekleri de destekler. `Special::write` NaN veya artı/eksi sonsuz değerleri yazar. Yazma işlemleri mevcut arabelleğe eklenir; parametreler geçersizse mevcut içerik korunur.

`Numeric::decode` tüm veriyi doğrular ve tamsayı katsayı ile ölçeği, kesin ondalık metni veya özel bir değeri döndürür. Görüntüleme ölçeği en fazla 16383'tür; ağırlık işaretli kısa tamsayı, grup sayısı işaretsiz kısa tamsayıdır. Fazla baytlar, geçersiz gruplar ve görüntüleme hassasiyetini aşan sıfır olmayan rakamlar hata verir.
