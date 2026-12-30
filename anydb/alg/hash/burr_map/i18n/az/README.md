# burr_map

BuRR (Bumped Ribbon Retrieval) — statik yalnız-oxu açar-deyər əksləndirmələri üçün tətbiq; istənilən bit genişliyində (1-dən 64 bitədək) dəyər saxlamasını, informasiya nəzəriyyəsi alt həddinə yaxın yox xərclərini, uyğunlaşdırma tələbi olmayan sıfır-kopya görünüşü və `fearless_simd` əsaslı lentvari GF(2) vektorlu skalyar hasil sorğularını dəstəkləyir.

${ ./bench.md }

## Xüsusiyyətlər

- Tamamilə `no_std` + `alloc` əsaslı tətbiq, `unsafe` kodu yoxdur
- Çoxqatlı lentvari xətti sistemdən və qruplama daşma həddindən (bump threshold) istifadə edir; son elementlər sıralanmış dəqiq geri dönüş zonasına düşərək yeganə açarlar çoxluğunun qurulmasının uğurlu olmasını təmin edir
- Yazılan dəyər bit genişliyi maskasına görə avtomatik kəsilir; daxil edilməmiş açar sorğulandıqda eyni bit genişliyində istənilən dəyər qaytarılır
- Ciddi versiya nömrəli seriyalaşdırma formatı; dekodlama zamanı siqnatür, versiya, bit genişliyi, yerləşdirmə, doldurma bitləri və son artıqlıq tam yoxlanılır; istənilən uyğunlaşdırma səviyyəsində bayt dilimlərindən sıfır-kopya borc almanı dəstəkləyir
- Yayımlanmış bayt uyğunlaşdırmalı bit genişlikləri (8, 16, 32, 64 bit) üçün budaqlanmasız SIMD skalyar hasil və dörd yollu interlövlü toplu sorğu təqdim olunur; `no_std` mühitində kompilyasiya zamanı müəyyən edilmiş baza vektor səviyyəsinə geri dönülür

## İstifadə nümunəsi

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // 8 bitlik dəyər genişliyi ilə statik yalnız-oxu əksləndirmə qurun
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Seriyalaşdırmadan sonra sorğu üçün birbaşa sıfır-kopya görünüşdən borc alın
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Arayüz izahı

### BurrMap

- `from_pairs`: əvvəlcədən həşlənmiş `(hash, val)` cütlərindən əksləndirmə qurur; təkrar həşlləri və həddi aşan bit genişliklərini rədd edir
- `from_key_vals`: bayt açarları `ihash::hash64` ilə həşləyərək əksləndirmə qurur
- `get_hash` / `get_key`: tək açar sorğusu
- `get_batch`: toplu həşl sorğusu; giriş və çıxış dilimlərinin ümumi prefiksini yazır
- `len` / `is_empty` / `bits`: açar sayını, boş olub-olmadığını və dəyər bit genişliyini qaytarır
- `bytes` / `overhead_ratio`: tam seriyalaşdırılmış bayt sayını və ideal alt həddə nəzərən əlavə yox nisbətini qaytarır
- `to_bytes` / `from_bytes`: ciddi yoxlamaya tabe ikili formatı kodlaşdırır və dekodlayır
- `as_ref`: sıfır-kopya `BurrMapRef` görünüşü kimi borc verir

### BurrMapRef

- `from_bytes`: yığımdan istifadə etmədən bayt dilimini yoxlayır və borc alır; uyğunlaşdırma tələbi yoxdur
- `get_hash` / `get_key` / `get_batch`: `BurrMap` ilə eyni sorğu arayüzü
- `len` / `is_empty` / `bits`: açar sayını, boş olub-olmadığını və dəyər bit genişliyini qaytarır

### Error

- `DuplicateKey`: girişdə təkrar açar həşli mövcuddur
- `InvalidBits`: dəyər bit genişliyi `1..=64` diapazonunda deyil
- `InvalidFormat`: siqnatür, versiya, ehtiyat nişanları, doldurma bitləri və ya son baytlar qeyri-qanunidir
- `Truncated`: giriş buferi vaxtından əvvəl bitir
- `InvalidLayout`: başlıq, qat parametrləri və ya geri dönüş zonası məhdudiyyətləri pozulub

## Əlaqəli asılılıqlar

- [ihash](https://crates.io/crates/ihash): deterministik, yüksək sürətli, şifrələnməmiş 64 bit həşləmə
- [fearless_simd](https://crates.io/crates/fearless_simd)：sıfır `unsafe` platformlar arası SIMD abstraksiyası
