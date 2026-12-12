# anydb_fts_core

Belirli bir SQL lehçesinden ve depolama motorundan bağımsız, çok dilli tam metin ayrıştırma ve sorgulama çekirdeği. Altyapısında [mcut](https://crates.io/crates/mcut) ile Çince ve karma metinlerin sözcük ayrımı yapılır, ardından [lexf](https://crates.io/crates/lexf) ile sözcük biçimlerinin birleştirilmesi tamamlanır. Aynı zamanda `core/expr`, `engine/fts` ve Valkey tam metin arama modülü tarafından yeniden kullanılabilir.

## Temel Yetenekler

- `TsConfig` standartlaştırma (otomatik dil tespiti, basitleştirilmiş ve geleneksel Çince, İngilizce, Fransızca, Almanca, İspanyolca, Rusça, Arapça, İbranice, Japonca, Korece gibi dilleri destekler)
- `TsVector` oluşturma ve serileştirme (`<->` ve `<N>` ifade mesafesi aramalarını desteklemek için 1 tabanlı sözcük konum bilgilerini korur)
- `TsQuery` ayrıştırma ve değerlendirme (ön ek eşleştirme, ağırlık filtreleme, Boole ve ifade operatörleri, `ts_rank` alaka düzeyi puanlaması)
