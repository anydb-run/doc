# myers_dist

`no_std` тәэмин итүче Myers бит параллельле редакция аралыгы һәм Ukkonen полосалы аерыклы Levenshtein аралыгы кыстыргычы, [fearless_simd](https://crates.io/crates/fearless_simd) нигезендә уртак алды һәм ахыр кисәкләрне аеру эчтәлекле.

Берәмлек бәя сценарийларында Myers бит параллельле юл кулланыла, тискәре түгел булган үз аерыклыклары һәм чик кыйммәт белән кисү сценарийларында Ukkonen асимметрик полосалы динамик планлашту кулланыла, магънә PostgreSQL `levenshtein` һәм `levenshtein_less_equal` белән туры килә.

## Җитешлек бәяләве

Бәяләү мохите — Apple M2 Max, `bench` конфигурация файлы (тулы бәйләнеш ачылганда оптимизацияләнгән) белән үлчәнә, барлык юлларның тикшерү пальчаклары туры килә.

- ASCII озынлык 16: Myers 63.12 ns, скаляр динамик планлашту 250.68 ns (3.97 тапкыр тизрәк)
- ASCII озынлык 64: Myers 277.41 ns, скаляр динамик планлашту 3581.13 ns (12.91 тапкыр тизрәк)
- ASCII озынлык 128: Myers 857.79 ns, скаляр динамик планлашту 18604.90 ns (21.69 тапкыр тизрәк)
- ASCII озынлык 255: Myers 2176.60 ns, скаляр динамик планлашту 69448.55 ns (31.91 тапкыр тизрәк)
- Unicode озынлык 16: тавыш кисәге 80.02 ns, кыйммәт 122.71 ns, скаляр динамик планлашту 337.07 ns (4.21 тапкыр тизрәк)
- Unicode озынлык 64: тавыш кисәге 369.12 ns, кыйммәт 650.58 ns, скаляр динамик планлашту 4393.22 ns (11.90 тапкыр тизрәк)
- Unicode озынлык 128: тавыш кисәге 1620.96 ns, кыйммәт 1163.87 ns, скаляр динамик планлашту 18795.30 ns (11.60 тапкыр тизрәк)
- Unicode озынлык 255: тавыш кисәге 3309.11 ns, кыйммәт 4949.59 ns, скаляр динамик планлашту 72872.69 ns (22.02 тапкыр тизрәк)
- Уртак алды кисәге 256 байт (240 урынында туры килмәү): вектор юлы 6.69 ns, скаляр юлы 95.93 ns (14.33 тапкыр тизрәк)

## Мөмкинлекләр

- Уртак алды һәм ахыр кисәкләр иртәрәк SIMD белән аерыла, UTF-8 кыйммәтләр тавыш чикләре буенча җыела, төп исәпләү озынлыгын киметә
- Берәмлек бәя өчен Myers бит параллельле алгоритм кулланыла: кыска кертеү өчен бер сүз юлы, уртача кертеү өчен стакандагы кыйммәтле блок, озын кертеү өчен `alloc` ачылганда җыюга күчү
- Кайсы да булса тискәре түгел булган өстәү/бүлү/алиштыру аерыклыкларын һәм чик кыйммәт белән кисүне тәэмин итә, чын диагональ шакрылуы буенча киңлек чикләү, нуль бәя һәм асимметрик аерыклыкларны дөрес эшкәртә
- Таза имин Rust реализациясе, `unsafe` юк, `alloc` сүйләнгәндә дә стакан сыйламы эчендә бүлүсез эшли ала

## Куллану үрнәге

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Берәмлек бәя байт редакция аралыгы (Myers бит параллельле).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD уртак алды һәм ахыр кисәк озынлыгы.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 кыйммәт Unicode редакция аралыгы.
  let d_uni = try_edit_str("Кытайча тест алды_甲乙丙_ахыр", "Кытайча тест алды_甲丁丙戊_ахыр").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQL магънәсенә туры килгән аерыклы Levenshtein аралыгы.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Тискәре аерыклыкларны кире кагу.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Интерфейс тасвиры

- `Cost`: тискәре түгел булган операция аерыклыклары структурасы, `ins`, `del`, `sub` кырлары һәм `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: хата enum, `NegativeCost`, `InputTooLong`, `Overflow` камылый, `Display` һәм `core::error::Error` гамәл итә
- `edit_bytes`: берәмлек бәя байт кисәге редакция аралыгы (`alloc` мөмкинлеге ачылган булырга тиеш)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: хата кайтарырга мөмкин булган берәмлек бәя редакция аралыгы, бүлүсез `no_std` чакыруны тәэмин итә
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: кайсы да булса тискәре түгел булган аерыклыклар астында төгәл аерыклы редакция аралыгы
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: чик кыйммәт белән киселгән аерыклы редакция аралыгы, `min(distance, max_d + 1)` кайтара
- `common_prefix_len`, `common_suffix_len`: вектор бурычлары нигезендә иң озын уртак байт алды һәм ахыр кисәк озынлыгын исәпли
