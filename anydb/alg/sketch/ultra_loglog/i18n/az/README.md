# ultra_loglog

`no_std` və `alloc` dəstəyinə malik UltraLogLog kardinalıq qiymətləndirmə kitabxanası, Otmar Ertl-in VLDB 2024-də təklif etdiyi 8 bitlik register kodlaşdırmasını və qapalı formulu FGRA qiymətləndiricisini həyata keçirir.

[fearless_simd](https://crates.io/crates/fearless_simd) vasitəsilə register birləşdirməsini vektorlaşdırmaqla sürətləndirir, [libm](https://crates.io/crates/libm) vasitəsilə standart kitabxanasız riyazi hesablamaları təmin edir, [ihash](https://crates.io/crates/ihash) vasitəsilə standart bayt həşşini təmin edir.

## Performans qiymətləndirməsi

Apple Silicon üçün yayımlanmış qurğuda etalon testlərin faktiki nəticələri aşağıda təqdim olunur.

Birləşdirmə məhsuldarlığı (vektorlaşdırılmış və skalyar istinad reallaşdırmalarının müqayisəsi):

- `p=10` (1024 bayt register): vektorlaşdırılmış `91.5 ns` (`11.19 GB/s`), skalyar `941.9 ns`, sürətləndirmə `10.30x`
- `p=12` (4096 bayt register): vektorlaşdırılmış `370.9 ns` (`11.04 GB/s`), skalyar `4150.9 ns`, sürətləndirmə `11.19x`
- `p=14` (16384 bayt register): vektorlaşdırılmış `1488.4 ns` (`11.01 GB/s`), skalyar `26190.1 ns`, sürətləndirmə `17.60x`

Bir dəfəlik və dörd yollu genişləndirilmiş toplu daxil etmə məhsuldarlığı (1 milyon təsadüfi 64 bitlik həşş):

- `p=10`: bir dəfəlik `1.75 ns/op` (`570.5 M/s`), toplu `1.59 ns/op` (`630.5 M/s`)
- `p=12`: bir dəfəlik `2.32 ns/op` (`431.2 M/s`), toplu `2.16 ns/op` (`463.4 M/s`)
- `p=14`: bir dəfəlik `3.79 ns/op` (`263.6 M/s`), toplu `3.44 ns/op` (`290.7 M/s`)

Dəqiqlik qiymətləndirməsi (kardinalıq `100000`, 256 müstəqil sınaq):

- `p=10` (1024 bayt yaddaş): orta kənarlaşma `-0.034%`, faktiki nisbi standart xəta `2.304%`, nəzəri dəyər `2.444%`, eyni yaddaşlı HyperLogLog-un nəzəri dəyəri `3.250%`
- `p=12` (4096 bayt yaddaş): orta kənarlaşma `-0.162%`, faktiki nisbi standart xəta `1.200%`, nəzəri dəyər `1.222%`, eyni yaddaşlı HyperLogLog-un nəzəri dəyəri `1.625%`

## Xüsusiyyətlər

- Dəqiqlik parametri yalnız `4..=20` diapazonunda müəyyən edilə bilər; diapazonu aşdıqda və ya dəqiqlik uyğun gəlmədikdə açıq şəkildə xəta qaytarılır
- Bir baytlıq registerlər `(k << 2) | h` formasında kodlaşdırılır, `0` boş yuvanı bildirir, yuxarı 6 bit əsas reytinqi, aşağı 2 bit isə ikincili tarixçə bitlərini qeyd edir
- Daxil etmə və birləşdirmə eyni register ötürmə qaydalarından istifadə edir, kommutativlik, assosiativlik və idempotentlik qanunlarına uyğundur
- Birləşdirmə nüvəsi budaqsız vektor əmrləri ilə həyata keçirilir və skalyar istinad reallaşdırması ilə bayt-bayt ekvivalentdir
- Maqik nömrə, versiya, ehtiyat sahələri və register etibarlılıq yoxlamasını əhatə edən daxili seriyalaşdırma formatı sıfır köçürməli icarə görünüşü vasitəsilə birbaşa qiymətləndirməni dəstəkləyir
- Saf təhlükəsiz Rust reallaşdırması, sıfır `unsafe`

## İstifadə nümunəsi

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Kəsişən açarlar çoxluğunu iki müstəqil eskizə yazın.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // Vektorlaşdırılmış register birləşdirməsindən istifadə edin.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Seriyalaşdırın və sıfır köçürməli icarə görünüşü vasitəsilə yoxlayıb oxuyun.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## Arayüz izahı

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: dəqiqlik sərhədləri və seriyalaşdırma başlığının uzunluğu sabitləri
- `UltraLogLog`: dəyişən kardinalıqlı qiymətləndirmə eskizi; `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref` metodlarını təqdim edir
- `UltraLogLogRef`: seriyalaşdırılmış baytlar əsasında sıfır köçürməli yalnız-oxu görünüşü; `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty` metodlarını təqdim edir
- `merge_bytes`: vektor əmrləri əsasında register baytlarını yerində birləşdirən funksiya
- `merge_bytes_scalar`, `merge_reg_scalar`: skalyar istinad birləşdirmə funksiyaları; ekvivalentlik yoxlaması və müqayisəli qiymətləndirmə üçün istifadə olunur
- `Error`: parametr yoxlaması, birləşdirmə və deseriyalaşdırma uğursuz olduqda qaytarılan xəta enumu; `Display` və `core::error::Error` interfeyslərini həyata keçirir
