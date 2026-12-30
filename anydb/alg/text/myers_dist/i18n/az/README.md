# myers_dist

`no_std` dəstəkli Myers bit-parallel redaktə məsafəsi və Ukkonen zolaqlı çəkili Levenshtein məsafəsi kitabxanası; daxili olaraq [fearless_simd](https://crates.io/crates/fearless_simd) əsasında ortaq prefiks və suffikslərin silinməsi daxildir.

Bərabər xərc ssenariləri Myers bit-parallel yolundan, qeyri-mənfi xüsusi çəki və hədd üzrə kəsmə ssenariləri isə Ukkonen qeyri-simmetrik zolaqlı dinamik proqramlaşdırma yolundan keçir; semantika PostgreSQL-in `levenshtein` və `levenshtein_less_equal` funksiyaları ilə eynidir.

## Performans qiymətləndirməsi

Qiymətləndirmə Apple M2 Max mühitində aparılıb, `bench` konfiqurasiya faylı (tam link zamanı optimallaşdırma) istifadə olunub; bütün yolların yoxlama imzaları eynidir.

- ASCII uzunluğu 16: Myers 63.12 ns, skalyar dinamik proqramlaşdırma 250.68 ns (3.97 dəfə sürətlənmə)
- ASCII uzunluğu 64: Myers 277.41 ns, skalyar dinamik proqramlaşdırma 3581.13 ns (12.91 dəfə sürətlənmə)
- ASCII uzunluğu 128: Myers 857.79 ns, skalyar dinamik proqramlaşdırma 18604.90 ns (21.69 dəfə sürətlənmə)
- ASCII uzunluğu 255: Myers 2176.60 ns, skalyar dinamik proqramlaşdırma 69448.55 ns (31.91 dəfə sürətlənmə)
- Unicode uzunluğu 16: simvol dilimləməsi 80.02 ns, string 122.71 ns, skalyar dinamik proqramlaşdırma 337.07 ns (4.21 dəfə sürətlənmə)
- Unicode uzunluğu 64: simvol dilimləməsi 369.12 ns, string 650.58 ns, skalyar dinamik proqramlaşdırma 4393.22 ns (11.90 dəfə sürətlənmə)
- Unicode uzunluğu 128: simvol dilimləməsi 1620.96 ns, string 1163.87 ns, skalyar dinamik proqramlaşdırma 18795.30 ns (11.60 dəfə sürətlənmə)
- Unicode uzunluğu 255: simvol dilimləməsi 3309.11 ns, string 4949.59 ns, skalyar dinamik proqramlaşdırma 72872.69 ns (22.02 dəfə sürətlənmə)
- Ortaq prefiks 256 bayt (240-cı mövqedə uyğunsuzluq): vektor yolu 6.69 ns, skalyar yol 95.93 ns (14.33 dəfə sürətlənmə)

## Xüsusiyyətlər

- Ortaq prefiks və suffikslər əvvəlcə SIMD vasitəsilə silinir; UTF-8 stringləri simvol sərhədləri üzrə birləşdirilir, əsas hesablama uzunluğu azaldılır
- Bərabər xərc üçün Myers bit-parallel alqoritmdən istifadə olunur: qısa girişlər bir sövh yolundan, orta girişlər yığımdakı çoxsövh bloklarından, çox uzun girişlər isə `alloc` aktivləşdirildikdə yığıma ayırmaya keçir
- İstənilən qeyri-mənfi daxil etmə, silmə və əvəzetmə çəkilərini, həmçinin hədd üzrə kəsməni dəstəkləyir; real diaqonal ofsetə uyğun zolaq eni məhdudlaşdırılır, sıfır xərc və qeyri-simmetrik çəkilər düzgün işləndirilir
- Tam təhlükəsiz Rust implementasiyası, `unsafe` yoxdur; `alloc` deaktiv edildikdə belə yığın tutumu daxilində ayırmasız işləyə bilir

## İstifadə nümunəsi

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Bərabər xərcli bayt redaktə məsafəsi (Myers bit-parallel).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD ortaq prefiks və suffiks uzunluğu.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 stringinin Unicode redaktə məsafəsi.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQL semantikasına uyğun çəkili Levenshtein məsafəsi.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Mənfi çəkilərə icazə verilmir.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Arayüz izahı

- `Cost`: qeyri-mənfi əməliyyat çəkiləri strukturu; `ins`, `del`, `sub` sahələri və `UNIT`, `new`, `try_new`, `is_unit` üsulları daxildir
- `Error`: `NegativeCost`, `InputTooLong`, `Overflow` hallarını əhatə edən xəta enumu; `Display` və `core::error::Error` həyata keçirilir
- `edit_bytes`: bərabər xərcli bayt dilimi redaktə məsafəsi (`alloc` xüsusiyyətinin aktivləşdirilməsi tələb olunur)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: xəta qaytara bilən bərabər xərcli redaktə məsafələri; ayırmasız `no_std` çağırışlarını dəstəkləyir
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: istənilən qeyri-mənfi çəki altında dəqiq çəkili redaktə məsafəsi
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: hədd üzrə kəsməli çəkili redaktə məsafəsi; `min(distance, max_d + 1)` qaytarır
- `common_prefix_len`, `common_suffix_len`: vektor əmrləri əsasında ən uzun ortaq bayt prefiksi və suffiks uzunluğunun hesablanması
