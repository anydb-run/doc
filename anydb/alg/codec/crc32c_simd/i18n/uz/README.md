# crc32c_simd

Qattiq dasturiy tezlatilgan Castagnoli tekshiruv kutubxonasi, oqimli nol ajratishli inkremental hisoblashni va standart kutubxonasiz muhitda xavfsiz jadval asosidagi zaxira usulini qo‘llab-quvvatlaydi.

## Asosiy xususiyatlar

- Qattiq dasturiy buyruqlarning tezkor yo‘li: aarch64 da uch yo‘nalishli parallel CRC buyruqlari va kompilyatsiya paytidagi siljitish jadvalini yig‘ishdan, x86_64 da esa uch yo‘nalishli SSE4.2 buyruqlari hamda ish vaqtidagi xususiyatlarni aniqlash orqali avtomatik taqsimotdan foydalanadi.
- Kompilyatsiya paytidagi xavfsiz zaxira usuli: qattiq dasturiy tezlatishni qo‘llab-quvvatlamaydigan yoki std xususiyatlari o‘chirilgan maqsadlarda kompilyatsiya paytida yaratilgan sakkiz yo‘nalishli slice-jadvalli amalga oshirishga avtomatik o‘tadi.
- Nol ajratishli oqimli interfeys: bir martalik tekshiruv uchun crc32c, inkremental davom ettirish uchun crc32c_append va qayta ishlatiladigan holat mashinasi Crc32cHasher ni taqdim etadi.

## Foydalanish namoyishi

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Bir martalik hisoblash uchun standart sinov vektori
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Bo‘laklab davom ettirish natijasi oqimli hashlash mashinasi natijasiga mos keladi
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
