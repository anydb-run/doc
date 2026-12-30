# vacuum_filter

Dinamik Vacuum Filter, yüksək yüklü yazma, sorğu və silmə əməliyyatlarını dəstəkləyir, `no_std` və portativ vektorlaşdırma ssenariləri üçün nəzərdə tutulub.

Wang & Zhou (VLDB)-nun Alternate Range ünvanlamasına və simmetrik involyusiya xəritələməsinə əsaslanır; lokalığı qoruyub saxlayaraq yüksək yuva istifadə nisbətini dəstəkləyir. İtmə zənciri limiti aşıldıqda bütün əvəzetmələr əks istiqamətdə geri alınıb `Error::Full` qaytarılır, beləliklə yazılmış açarlardan heç biri itmir.

Müxtəlif imza enləri üçün `Vf8` və `Vf16` təklif olunur; hər ikisi sıfır `unsafe` istifadə edən daxili vektor qovşaq uyğunlaşdırma nüvəsinə malikdir; `no_std` mühitində avtomatik olaraq hədəf platformanın bazlıq arxa ucu istifadə olunur.

${ ./bench.md }

## İstifadə

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Bir açarı silir, qalan yazılmış açarlar isə çatıla bilən vəziyyətdə qalır.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Toplu sorğular əvvəlcədən hesablana bilən həş dəyərlərindən yenidən istifadə edir və interleave vektor uyğunlaşdırmasından istifadə edir.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 yanlış müsbət nisbətini azaldır, interfeys isə Vf8 ilə simmetriyanı qoruyur.
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## İnterfeys

`Vf8` və `Vf16` simmetrik metodlar dəstəsini təqdim edir:

- `with_capacity(item_n)`: hədəf tutuma görə qovşaq massivini ayırır, boş tutum və çox kiçik tutum sərhədlərini avtomatik idarə edir.
- `insert_hash(hash)` / `insert_key(key)`: əvvəlcədən hesablana bilən həş dəyərini və ya ilkin açarı yazır; itmə limiti aşıldıqda tam geri alma aparılıb `Error::Full` qaytarılır.
- `contains_hash(hash)` / `contains_key(key)`: əsas və ehtiyat qovşaqlardakı imza yuvalarını paralel şəkildə uyğunlaşdırır.
- `contains_batch(hash_li, out)`: giriş və çıxış dilimlərinin ortaq prefiksinə əsasən toplu sorğu edir.
- `delete_hash(hash)` / `delete_key(key)`: uyğun gələn imza nüsxələrindən birini silir və silmənin uğurlu olub-olmamasını qaytarır.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: cari vəziyyəti və imza yaddaşının xərclərini oxuyur.
- `clear()`: bütün yuvaları boşaldır, lakin əvvəlcədən ayrılmış yaddaşı saxlayır.

## Səhv növləri

- `Error::Full`: itmə limiti aşıldığı üçün əlavə daxil etmə mümkün deyil; bütün geri alma əməliyyatları artıq tamamlanıb.
- `Error::CapacityOverflow`: tutum hesablaması ünvanlanabilən yaddaş diapazonunu aşır.

## Xüsusiyyətlər və asılılıqlar

Vektor təlimatlarının iş vaxtı paylanmasını aktivləşdirmək üçün `std` xüsusiyyəti standart olaraq aktivdir; standart xüsusiyyətlər söndürüldükdən sonra yalnız `alloc` asılılığı qalır.

- [ihash](https://crates.io/crates/ihash): ilkin açarların həşlənməsi.
- [fearless_simd](https://crates.io/crates/fearless_simd): təhlükəsiz və portativ vektor uyğunlaşdırması.
