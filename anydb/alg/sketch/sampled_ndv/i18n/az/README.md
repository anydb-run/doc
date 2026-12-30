# Axında təkrarsız sayı

`sampled_ndv` bərabər paylanmış 64-bit həşləri qəbul edir və tutum həddinə uyğun nümunə saxlayır. Ziyətçilərin, indeks açarlarının və ya hadisə növlərinin pərçələr üzrə statistikası üçün uyğundur.

## İstifadə

İki pərçanın bəzi açarları eynidir. Birləşdirildikdə hər həş yalnız bir dəfə sayılır.

```rust
use sampled_ndv::Sketch;

fn main() {
  let mut left = Sketch::<1024>::default();
  let mut right = Sketch::<1024>::default();
  for key in 0_u64..500 {
    left.insert(ihash::hash64(&key.to_le_bytes()));
  }
  for key in 250_u64..750 {
    right.insert(ihash::hash64(&key.to_le_bytes()));
  }
  left.merge(&right);
  assert_eq!(left.ndv(), 750);
}
```

## Doğruluq və birləşdirmə

İlk dəfə tutum həddi aşkıncaya qədər nəticə fərqli həşlərin sayına bərabərdir. Həş toqquşması fərqli açarları birləşdirə bilər. Hədd aşındıqda aşağı bitlərdə ardıcıl sıfırlar üçün tələb tədricən artırılır və saxlanan nümunə sayı öynəmə dərəcəsinin tərsinə vurulmaqla əsas sayı qiymətləndirilir. Tutum çox kiçik olduqda nümunə boş ola, nəticə isə sıfır çıxara bilər. Artan nömrələri birbaşa daxil etməyin.

Pərçələr eyni tutum, açar kodlaşdırması, həş algoritmi və toxumdan istifadə edir. `merge` daha sərt öynəmə şərtini seçir və təkrarları aradan qaldırır. Eyni nümunənin təkrar birləşdirilməsi təkrar saymağa səbəb olmaz.

`mask()` və `sample()` ilə vəziyyəti saxlayın, təkrarlanma ardıcıllığı sabit deyil. `Sketch::restore` davamsız aşağı bit maskasını, təkrarlanan həşləri, öynəmə şərtini ödəməyən həşləri və tutum həddini aşan snapşotu rədd edir. Alqoritmi, toxumu və tutumu qeydə almaq çağırana aiddir.
