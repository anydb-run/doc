# anydb_fts_core

Belirli SQL türlerinden ve depolama motorlarından bağımsız, çok dilli tam metin belirteçleme ve sorgu çekirdeği. Arka planda, Çince ve karma dildeki metinleri belirteçlemek için [mcut](https://crates.io/crates/mcut) kullanır, morfolojik normalleştirme için [lexf](https://crates.io/crates/lexf) ile birlikte çalışır ve `core/expr`, `engine/fts` ile Valkey tam metin arama modülü tarafından paylaşılır.

## Temel Yetenekler

- Birleşik `TsConfig` (otomatik dil algılama, Basitleştirilmiş/Geleneksel Çince ile İngilizce, Fransızca, Almanca, İspanyolca, Rusça, Arapça, İbranice, Japonca ve Korece dillerini destekler)
- `TsVector` oluşturma ve serileştirme (`<->` ve `<N>` ifade yakınlık sorgularını desteklemek için 1 tabanlı terim konumlarını korur)
- `TsQuery` ayrıştırma ve değerlendirme (ön ek eşleştirme, ağırlık tabanlı filtreleme, mantıksal ve ifade operatörleri ile `ts_rank` alaka düzeyi puanlaması)
