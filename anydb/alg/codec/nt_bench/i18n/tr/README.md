# nt_bench

Biçim ayrıştırıcı ve serileştirme kitaplığını değerlendirirken yalnızca süre ölçümü, yığın ayırmanın yarattığı bellek baskısını yansıtmaz.

`nt_bench`, [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) ile [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt) için karşılaştırma referansı sağlamaktadır.

[`nested-text`](https://docs.rs/nested-text) taban olarak alınarak ortalama süre ve işlem başına yığın ayırma sayısı eşzamanlı olarak ölçülür.

Referans ölçüm bitmeden önce ayrımlaştırma ile serileştirme geri dönüş sonuçları çapraz doğrulanır, böylece karşılaştırılan iki tarafın anlamsal tutarlılığı güvence altına alınır.

## Kullanım

```bash
cargo run --profile bench -p nt_bench
```

Örnekler bellek içinde oluşturulur: 200 iç içe geçmiş sözlük, her biri iki dize, üç öğeli bir liste ve iki anahtarlı bir alt sözlük içerir (`desc`, üç satırlık çok satırlı bir değerdir).

Her işlem önce 10 kez ısıtma yapılır, ardından 200 tur süre ölçülür; ortalama süre ve işlem başına ayırma sayısı yazdırılır.

## Performans Karşılaştırması

`aarch64` üzerinde ölçüm, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| İşlem                       | Bu uygulamada                  | [`nested-text`](https://docs.rs/nested-text) | Dağıtım sayısı  |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Sözdizimi doğrulama         | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849     |
| Değer ağacına ayrıştırma    | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849   |
| Deserileştirme (sahiplenen) | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682 |
| Deserileştirme (ödünç alan) | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682   |
| Serileştirme                | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415     |

Mutlak süreler donanım ve derleme parametrelerine göre değişir; yatay karşılaştırmada oranlar daha faydalı bir referans verir.

## Açıklama

- Taban, `nested-text`'in `loads`, `from_str` ve `to_string` fonksiyonlarını kullanır; bu depoyla aynı optimizasyon derleme yapılandırmasında çalıştırılır.
- Ayrırma sayısı `GlobalAlloc` sarmalayıcısıyla istatistiksel olarak takip edilir; `alloc` ve `realloc` her biri birer kez sayılır.
- Örnekler bellek içinde oluşturulur; okuma/yazma işlemi diske yapılmaz, böylece dosya g/ç gürültüsü ortadan kaldırılır.
- Bitmeden önce iki uygulamanın ayrımlaştırma sonuçlarının tutarlı olduğu, ödünç alınan sürümün sahiplenen sürümle alan alanı aynı olduğu ve serileştirme çıktısının geri dönüş ayrıştırılabilir olduğu doğrulanır.
