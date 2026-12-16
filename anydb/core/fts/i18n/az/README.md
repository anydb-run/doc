# anydb_fts_core

Konkret SQL dialektlərindən və saxlama mühərriklərindən asılı olmayan, çoxdilli tam mətn tokenizasiyası və sorğu nüvəsi. Daxildə Çin və qarışıqdilli mətnlərin tokenizasiyası üçün [mcut](https://crates.io/crates/mcut), morfoloji normalizasiya üçün isə [lexf](https://crates.io/crates/lexf) istifadə olunur; bu nüvə `core/expr`, `engine/fts` və Valkey-in tam mətn axtarışı modulu tərəfindən ortaq istifadə edilir.

## Əsas imkanlar

- Birləşdirilmiş `TsConfig` (avtomatik dil müəyyənləşdirməni, sadələşdirilmiş/ənənəvi çincəni, eləcə də ingilis, fransız, alman, ispan, rus, ərəb, ivrit, yapon və korey dillərini dəstəkləyir)
- `TsVector`-un yaradılması və serializasiyası (`<->` və `<N>` ifadə yaxınlığı axtarışını dəstəkləmək üçün terminlərin 1-dən başlayan mövqelərini qoruyur)
- `TsQuery`-nin parslanması və qiymətləndirilməsi (prefiks uyğunlaşdırması, çəki əsaslı filtrləmə, Boolean və ifadə operatorları, eləcə də `ts_rank` uyğunluq balı)
