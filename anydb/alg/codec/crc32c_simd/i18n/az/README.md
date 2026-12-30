# crc32c_simd

Təchizat sürətləndirməli Castagnoli yoxlama kitabxanası, axınlı sıfır ayrılma artımlı hesablamaları və standart kitabxanasız mühitdə təhlükəsiz cədvəl əsaslı ehtiyat həllini dəstəkləyir.

## Əsas xüsusiyyətlər

- Təchizat təlimatlarının sürətli yolu: aarch64-də üç yollu paralel CRC təlimatları və kompilyasiya zamanı yerdəyişmə cədvəllərinin qatlanmasından, x86_64-də isə üç yollu SSE4.2 təlimatlarından və işləmə zamanı xüsusiyyət aşkarlanmasına əsaslanan avtomatik yönləndirmədən istifadə edir.
- Kompilyasiya zamanı təhlükəsiz ehtiyat həlli: təchizat sürətləndirməsini dəstəkləməyən və ya std xüsusiyyəti qadağalanmış hədəflərdə kompilyasiya zamanı yaradılmış səkkiz yollu dilim cədvəl axtarışı həllinə avtomatik keçid edir.
- Sıfır ayrılma axınlı interfeys: bir dəfəlik yoxlama üçün crc32c, artımlı davam hesablaması üçün crc32c_append və yenidən istifadə oluna bilən vəziyyət maşını Crc32cHasher təqdim edir.

## İstifadə nümunəsi

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Standart test vektorunun bir dəfəlik hesablanması
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Bölünmüş davam hesablaması axınlı hash maşınının nəticəsi ilə eynidir
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
