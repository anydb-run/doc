# xor_filter

Statik Binary Fuse filtri, LSM-də SST partisi filtrləmə qatı üçün.

Yazma zamanı açarlar `u64`-ə heşləyərək cədvəl qurulur; oxuma yalnız "mütləq yoxdur" və ya "ola bilər" cavabını verir, yanlış mənfə yoxdur. 8-bit parmak izi 1 million açar üçün təqribən 9 bits/key təşkil edir, yanlış müsbət nisbəti təqribən 0.4%, hər sorğuda 3 yaddaş əməliyyatı.

`std`-dən asılı deyil, yalnız `alloc` istifadə olunur. Filtri öz təsviri deyil: deskriptor, açar sayı, parmak izi massivləri — bütün məzmun budur; maqik ədəd, başlıq, bayt tərtibi və yoxlama cəmi xarici SST səhifə yuvasında cavabdehdir. Oxuma tərəfi keş blokundakı parmak izlərini birbaşa borc ala bilər, bütün filtri dekodlamağa ehtiyac yoxdur.

## Performans

1 million açar, 100 min sorğu, Apple M2 Max, release build. Sürət cədvəli verimlə ifadə olunur, vahid saniyədə milyon əməliyyat, nə qədər yüksək o qədər yaxşı; yaddaş cədvəli isə nə qədər aşağı o qədər yaxşıdır. Pred-heş yolu yuxarı qatda artıq hesablanmış `u64`-ü qəbul edir, ihash key yolu ilkin açardan heşləməyə başlayır.

<!-- BENCH:BEGIN -->

![Performans müqayisəsi](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Reallaşdırma | Qurulma M keys/s | Tövsif M query/s | Tövsif edilməmiş M query/s |
| --- | ---: | ---: | ---: |
| xor_filter（əvvəlcədən heşləmə） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash açarı） | 27.12 | 474.63 | 474.41 |
| xor_filter（keş görünüşü） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Reallaşdırma | bits/key | Yanlış müsbət nisbəti | Yaddaş |
| --- | ---: | ---: | ---: |
| xor_filter（əvvəlcədən heşləmə） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Platformalararası vektor sürətləndirmə müqayisəsi

Apple M2 Max-də `cargo +nightly bench -p xor_filter --bench simd` əmri ilə əyani sınaq aparılıb (262144 açar, 100 min sorğu; bütün vektor və skalyar yolların nəticələri tam eynidir):

- `FastLocalBloom` uyğun gəldikdə: skalyar 197.35 M sorğu/s, vektor 368.69 M sorğu/s, partiyalı 405.07 M sorğu/s
- `FastLocalBloom` uyğun gəlmədikdə: skalyar 72.76 M sorğu/s, vektor 379.43 M sorğu/s, partiyalı 429.46 M sorğu/s
- `Ribbon` 7 bit uyğun gəldikdə: skalyar 22.09 M sorğu/s, vektor 93.79 M sorğu/s, partiyalı 110.89 M sorğu/s
- `Ribbon` 7 bit uyğun gəlmədikdə: skalyar 22.57 M sorğu/s, vektor 93.92 M sorğu/s, partiyalı 112.53 M sorğu/s
- `Ribbon` 8 bit uyğun gəldikdə: skalyar 26.56 M sorğu/s, vektor 175.78 M sorğu/s, partiyalı 247.82 M sorğu/s
- `Ribbon` 8 bit uyğun gəlmədikdə: skalyar 26.70 M sorğu/s, vektor 175.50 M sorğu/s, partiyalı 253.93 M sorğu/s
- `Bf8` partiyalı axtarış: uyğun gəldikdə 1046.87 M sorğu/s, uyğun gəlmədikdə 982.24 M sorğu/s

"Pred-heş" o deməkdir ki, daxil artıq `ihash::hash64`-ün `u64`-üdür; filtri yalnız seed-ə görə bir bit rotasiyası aparır, tam heş hesablamır. `xorf`, `xorfilter-rs` ilə müqayisə edilərkən bu sətirə baxın, üçü filtri yalnız özünə görə ölçür. "ihash key" hər açar üçün heş xərcini əhatə edir və ilkin açar baytlarından filtərə qədər uc-dan-uca keçid vaxtını ifadə edir.

Sorğu yolu hər açar üçün sabit 3 parmak izi oxuma, 3 XOR, bir müqayisə, budaqlanma yoxdur. 4 yollu toplu sorğu 12 oxumayı növbələşdirir, kiçik partisi L1-də olanda ardıcıl sorğudan təqribən 10% sürətlidir.

Quruluş zamanı parmak izi massivləri sıfırla təşkil olunur, təyinatı verilməmiş yuvalar 0-da qalır, bütün massivlərin doldurulması bir dəfə aradan qalxır. Quruluş uğursuzluğunda yenidən cəhd maksimal 1000 dəfədir, hər dəfə yalnız sayma massivləri, yuva məşğul işarələri və parmak izi massivləri sıfırlanır, yenidən təyinat verilmir.

Partisi qurulanda, 4K açar təqribən 11 bits/key, 32K açar təqribən 9.75 bits/key, 64K açar təqribən 9.5 bits/key, 1M açar təqribən 9.0 bits/key; 4K-dan 64K-ə sorğu verimi əsasən dəyişmir. Düzgün saxlananda 64K açar götürülə bilər; 4 KiB yuvaya görə saxlananda 32K açar götürülür, 3 KiB axtarma pəncərəsi maksimum 2 yuvanı keçir, 64K həmişə 2 yuvanı keçir.

Müqayisə obyektləri [xorf 0.13](https://crates.io/crates/xorf) və [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs)-dir. `Xorfilter` 0.2.2 və `xorfilter-rs` eyni kitabxana adından istifadə edir, `fusefilter` 0.1.0 cari nightly-də quraşdırıla bilmir, ikisi avtomat baza xəttinə daxil edilmir.

`./bench.sh` Criterion-ı işlədir, `target/criterion`-i oxuyur, SVG yaradır və yuxarıdakı cədvəli və şəkli əvəz edir. Yükləmə uğursuz olduqda `i18n/zh/bench.svg` lokal fayl saxlanılır.

## İstifadə

```rust
use xor_filter::{Bf8, Bf8Ref};

fn main() -> Result<(), xor_filter::Error> {
  let keys: [&[u8]; 4] = [b"alpha", b"beta", b"gamma", b"delta"];
  let filter = Bf8::from_keys(&keys)?;

  assert!(filter.contains_key(b"beta"));
  assert!(!filter.contains_key(b"epsilon"));

  // A cached block rebuilds a view from its descriptor and fingerprint bytes.
  let desc = filter.desc();
  let cached = Bf8Ref::from_parts(
    filter.len() as u32,
    desc.seed,
    desc.seg_len,
    desc.seg_count_len,
    filter.fingerprint_li(),
  )?;
  assert!(cached.contains_key(b"beta"));

  // Batch queries amortize the three memory accesses of each lookup.
  let mut present = vec![false; 2];
  let probes: [&[u8]; 2] = [b"alpha", b"epsilon"];
  filter.contains_keys(&probes, &mut present);
  assert_eq!(present, [true, false]);

  println!(
    "filter uses {} bytes for {} hashes",
    filter.bytes(),
    filter.len()
  );
  Ok(())
}
```

Eyni açar yazma və sorğuda eyni heş funksiyasından istifadə etməlidir. Açar interfeysi sabit olaraq `ihash::hash64`-dən istifadə edir. Əgər yuxarı qat bu heşi artıq hesabladıbsa, pred-heş interfeysi ilə təkrar istifadə olunur, ikinci heşləmə qarşısı alınnır.

## İnterfeys

### Quruluş

- `Bf8::from_keys(&keys)`: ilkin açarları qəbul edir, daxili olaraq `ihash::hash64` ilə heşləyir, sıralayır, təkrarları aradan qaldırır.
- `Bf8::try_from_hashes(&hash_li)`: istənilən sıralı heşləri qəbul edir, daxili olaraq sıralayıb təkrarları aradan qaldırır, yuxarı qatda heş artıq hesablanmış hallar üçün uyğundur.
- `Bf8::from_sorted_hashes(&hashes)`: qatı artan sıra tələb edir, sıralama və kopyalama aradan qaldırılır, SST quruluş mərhələsində artıq sıralanmış heşlər üçün uyğundur.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: çağıran tərəfin sahib olduğu deskriptor və parmak izlərinə əsasən owned filtri bərp edir. Çağıran tərəf əvvəlcədən xarici crc32 və uzunluğu yoxlamalıdır.
- `Scratch::with_capacity(key_n)` təkrar istifadə olunan müvəqqəti saxlama yeri ayırır. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` eyni müvəqqəti saxlama yerini təkrar istifadə edir, hər partisi üçün peeling massivlərinin təkrar təyinatı qarşısı alınnır. Müvəqqəti saxlama sərilaizasiya olunmur, təmiz quruluş massivləri təqribən 26 B/key, heş buferi daxil təqribən 34 B/key.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (və ya `with_key_count_and_bits`): axın şəklində bir keçidli quruluş üçün nəzərdə tutulmuş, 64 bayt üzrə uyğunlaşdırılmış bloklar şəklində Bloom filtri qurucusu; `push_hash` çağırışı tam hash massivini keşləmədən birbaşa bitləri qurur, `finish()` isə boş giriş halında `None` qaytarır. Təxmini ayrılmalı bayt sayını `byte_len_for_keys` ilə əvvəlcədən hesablamaq mümkündür.

### Sorğu

- `contains(hash)`: artıq heşlənmiş `u64`-i sorğulayır, yenidən heşləmir.
- `contains_key(key)`: ilkin açarı sorğulayır, daxili olaraq `ihash::hash64` ilə heşləyir.
- `contains_keys(keys, out)`: ilkin açarları toplu sorğulayır, hər açar yalnız bir dəfə heşlənir, 4 yollu növbələşmə.
- `contains_batch(hashes, out)`: pred-heş qiymətlərini toplu sorğulayır, nəticə `out`-a yazılır.
- `contains_batch_vec(hashes)`: pred-heş qiymətlərini toplu sorğulayır, yeni təyinat verilmiş `Vec<bool>` qaytarır.

Toplu interfeys yalnız `keys` və `out`-un ortaq ön hissəsini emələnir, həddi aşan elementlər ilkin qiymətini saxlayır.

### Borc və bərpası

- `as_ref()`: sıfır kopya ilə filtri borc alır.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: keş blokundakı deskriptor və parmak izi dilimindən görünüşü bərp edir, yalnız düzülüş və uzunluğu yoxlayır.
- `Filter::from_parts` `Vec` qəbul edir, `Ref::from_parts` dilim qəbul edir; əvvəlki parmak izlərinin sahibidir, sonuncu borc alır.
- `desc()` `Desc` qaytarır, `fingerprint_li()` ilkin parmak izi massivini qaytarır.

`Bf8`, `Bf16`, `Bf32`, `Bf64` dörd parmak izi eninin təlqinləridir. Standart olaraq `Bf8` istifadə olunur; daha aşağı yanlış müsbət nisbəti tələb olunan hallarda `Bf16`, təqribən 18 bits/key, yanlış müsbət nisbəti təqribən 0.0015%.

### Yuva üsulu axtarma

SST parmak izi massivləri üst-üstə düşməyən 4 KiB çiplə yuvalarda saxlanıla bilər. Bu halda `Ref` qurulmur, birbaşa `Desc` ilə axtarma aparılır:

- `Desc::probe::<T>(hash)` `Probe { fingerprint, index_li }` qaytarır, üç indeks üç ardıcıl segmentə düşür, pəncərə `3 * seg_len`-dir.
- Saxlama qatı `index * size_of::<T>()` ilə bayt offset hesablayır, sonra `slot_bytes`-ə bölərək yuva nömrəsi və yuvadakı offset-i alır, yalnız pəncərəni əhatə edən yuvaları yükləyir (32K adətən 1-2, 64K maksimum 3), yuva crc yoxlanışıdan sonra üç parmak izi oxunur və XOR edilir.
- `Desc::fingerprint_len()` parmak izlərinin ümumi sayını qaytarır, yuva əhatə diapazonunun yoxlanışı üçün istifadə olunur.

Bf8 əsasən, 32K açar partisi üçün `seg_len` 1024-dür, pəncərə 3 KiB, maksimum 2 ədəd 4 KiB yuvası keçir; 64K açar partisi üçün pəncərə 6 KiB, həmişə 2 yuvası keçir (Bf16 pəncərə 12 KiB, 3 yuvası keçir).

### Meta məlumat

- `len()`: əlavə olunan heş sayı.
- `is_empty()`: filtri boşdur yox.
- `bits_per_key()`: hər açar üçün parmak izi bit sayı.
- `bytes()`: parmak izi massivinin bayt sayı, xarici başlıq və yoxlama cəmi daxil deyil.

## Açıq format

Filtri başlıq yazmır, maqik ədəd də yazmır. Xarici SST səhifə yuvası kind, partisi nömrəsi, uzunluq və crc32-dən cavabdehdir, ona görə də eyni parmak izi SST səhifəsinə, keşə və ya mmap-ə qoya bilir, təkrar dekodlama tələb olunmur.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: əlavə olunan heş sayı
- Parmak izi massivləri: `seg_count_len + 2 * seg_len` element, eni 8, 16, 32 və ya 64 bit
- Bayt tərtibi və bütövlük: xarici tərəf tərəfindən müəyyənləşdirilir, yazma və oxuma uyğun olmalıdır

Parmak izi massivinin uzunluğu deskriptor tərəfindən bənzərsiz müəyyənləşdirilir. `seg_len` 4-dən kiçik olmayan 2-nin qüvvətidir, maksimal 1048576; `seg_count_len` `seg_len`-ın tam qatıdır.

Boş filtri üçün `n` 0-dur, parmak izi massivləri boşdur, yenə də sorğu edilə bilər.

## Quruluş uğursuzluğu və pozulma

Binary Fuse quruluşu ekstremal girişdə uğursuz ola bilər, `Error::BuildFailed` qaytarır, panika deyil. Partisi quruluşu uğursuz olduqda, partisi ikinə bölünərək yenidən qurulur; hələ uğursuz olarsa, həmin partisi üçün filtri qurulmur, oxuma yolu birbaşa məlumat səhifəsinə baxır. Bloom-a geriyə dönülmir.

Parmak izi məzmununun pozulması düzülüş yoxlanışı ilə aşkarlana bilməz. Oxuma tərəfi əvvəlcə xarici crc32-ni yoxlamalı, sonra `Ref::from_parts` çağırmalıdır; yoxlanışı atma mövcud açarın mövcud deyil kimi yanlış qiymətləndirilməsinə səbəb ola bilər. Düzülüş uyğunluğu pozulursa `Error::InvalidLayout` və ya `Error::LengthMismatch` qaytarılır.

İcra [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) və [ihash](https://crates.io/crates/ihash) asılılıqlarından istifadə edir; bunların hamısı `no_std` mühitində işləyə bilər. `std` xüsusiyyəti aktivləşdirildikdə `FastLocalBloom`, `FastBloom` və `Ribbon` `fearless_simd` vasitəsilə platformalararası vektor sürətləndirməsini avtomatik aktivləşdirir; aktivləşdirilmədikdə isə skalyar icraya keçirlər.
