# anydb_fts_core

Müəyyən bir SQL dialektindən və saxlama mühərrikindən asılı olmayan çoxdilli tam mətn tokenizasiyası və sorğu nüvəsi. Altda [mcut](https://crates.io/crates/mcut) çin və qarışıqdilli mətnləri tokenizasiya etmək üçün istifadə olunur, [lexf](https://crates.io/crates/lexf) ilə birləşdirilərək sözlərin formalarının normalaşdırılması həyata keçirilir və `core/expr`, `engine/fts` və Valkey-in tam mətn axtarış modulları tərəfindən ortaq istifadə üçün təqdim olunur.

## Əsas funksiyalar

- Birləşdirilmiş `TsConfig` (avtomatik dil müəyyənləşdirməsini, sadələşdirilmiş və ənənəvi çin dilini, həmçinin ingilis, fransız, alman, ispan, rus, ərəb, ivrit, yapon və korey dillərini dəstəkləyir)
- `TsVector`-un qurulması və seriallaşdırılması (1-dən başlayan element mövqeyi məlumatlarını qoruyaraq `<->` və `<N>` ifadə yaxınlığı axtarışlarını dəstəkləyir)
- `TsQuery`-nin təhlili və hesablanması (prefiks uyğunlaşması, çəki əsaslı filtrasiya, bulean və ifadə operatorları, eləcə də `ts_rank` uyğunluq balı)
