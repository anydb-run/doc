# Onluq ədədlərin ikilik kodlaşdırılması və açılması

PostgreSQL-in ikilik ədəd formatı ilə onluq əmsal arasında çevirmə aparır. Sadəcə sahə məzmunu oxunub yazılır, uzunluq prefiksi çağırıcı tərəfindən idarə olunur. Adətən istifadə olunan tam ədəd əmsalları birbaşa yığda qruplaşdırılır, açma girdini ödünç götürür; yalnız tam ədəd diapazonu aşdıqda onluq simvol sırası yaradılır.

Bu paket `NUMERIC`-i işləyir. Tarix, vaxt və interval eyni iş sahəsindəki [pg_temporal_wire](../../../pg_temporal_wire) tərəfindən işlənir. Verilənlər bazası növ çevrilməsi və protokol xəta xəritələməsi `db/pg/proto`-da qalır.

## İstifadə qaydası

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

Əmsal onun mənfi miqyas qüvvətinə vurulduqda faktiki qiymət alınır. `write_i128` qeyri-mənfi miqyas qəbul edir, `write_coefficient` isə istəməyə görə müsbət və ya mənfi işarəli onluq tam ədəd simvol sırasını qəbul edir və mənfi miqyası da dəstəkləyir. `Special::write` NaN və ya müsbət/mənfi sonsuzluq yazır. Yazma mövcud buferə əlavə olunur; parametr etibarsızdırsa, əvvəlki məzmun qorunur.

`Numeric::decode` bütün məlumat seqmentini yoxlayaraq tam ədəd əmsalını və miqyası, dəqiq onluq mətni və ya xüsusi qiyməti qaytarır. Göstərilən miqyas ən çox 16383 ola bilər; çəki işarəli qısa tam ədəd, qrupların sayı isə işarəsiz qısa tam ədəd kimi təmsil olunur. Artıq baytlar, qeyri-qanuni qruplar və göstərilən dəqiqliyi aşan sıfırdan fərqli rəqəmlər xəta verir.
