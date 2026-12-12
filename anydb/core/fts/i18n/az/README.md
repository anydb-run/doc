# anydb_fts_core

Konkret SQL dialektlərindən və saxlama mühərriklərindən asılı olmayan çoxdilli tammetn sözlərə bölünmə və sorğu nüvəsi; altda [mcut](https://crates.io/crates/mcut) əsasında çin və qarışıq mətnlərin sözlərə bölünməsi həyata keçirilir, [lexf](https://crates.io/crates/lexf) ilə sözlərin forması standartlaşdırılır və eyni zamanda `core/expr`, `engine/fts` və Valkey-in tammetn axtarış modulu tərəfindən yenidən istifadə oluna bilər.

## Əsas imkanlar

- `TsConfig`-in vahidləşdirilməsi (avtomatik dil müəyyənləşdirməsi, sadələşdirilmiş və ənənəvi çincə, ingilis, fransız, alman, ispan, rus, ərəb, ivrit, yapon və korey dillərini dəstəkləyir)
- `TsVector`-in qurulması və serialaşdırılması (`<->` və `<N>` ifadə məsafəsi axtarışlarını dəstəkləmək üçün 1-dən başlayan söz mövqeləri məlumatını qoruyur)
- `TsQuery`-nin təhlili və qiymətləndirilməsi (sətrbaşı uyğunlaşması, çəki filtrləri, bulean və ifadə operatorları, `ts_rank` uyğunluq balı)
