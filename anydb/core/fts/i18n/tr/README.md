# anydb_fts_core

Belirli bir SQL lehçesinden ve depolama motorundan bağımsız tutulmuş, çok dilli tam metin ayrıştırma ve sorgulama çekirdeği. Altyapısında Çince ve karma dildeki metinleri ayrıştırmak için [mcut](https://crates.io/crates/mcut) kullanılır; [lexf](https://crates.io/crates/lexf) ile kelime biçim normalleştirme sağlanır. Bu çekirdek, `core/expr`, `engine/fts` ve Valkey tam metin arama modülleri tarafından ortaklaşa kullanılır.

## Temel işlevler

- Birleşik `TsConfig` (otomatik dil tespiti; basitleştirilmiş ve geleneksel Çince ile İngilizce, Fransızca, Almanca, İspanyolca, Rusça, Arapça, İbranice, Japonca ve Korece desteği)
- `TsVector` oluşturma ve serileştirme (1'den başlayan terim konum bilgilerini koruyarak `<->` ve `<N>` ifade yakınlık aramalarını destekleme)
- `TsQuery` ayrıştırma ve değerlendirme (ön ek eşleştirme, ağırlık tabanlı filtreleme, mantıksal ve ifade operatörleri ile `ts_rank` alakalılık puanlaması)
