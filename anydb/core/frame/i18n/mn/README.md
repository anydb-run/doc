# anydb_frame

Адаптив шахалтын фреймүүд нь бүртгэл, хуудас, spill файлуудад LZ4 кодоос CRC32 бүрэн бүтэнгийн шалгалтаар хангана.

Богино болон шахаж болохгүй ачааллуудыг хэвээр нь хадгална; шахалт үнэхээр ашигтай болсон тохиолдолд л фрейм нэмнэ. Фреймийн толгой нь анхны урт болон IEEE CRC-32-ыг бүртгэнэ. Салан задлах үед магийн тоо, хувилбар, урт, шалгах нийлбэр бүгдийг шалгаж, тасралт болон гэмтлийг илрүүлнэ. Салан задлагдсан гаралтын анхдагч дээд хязгаар нь 64 MiB байна.

## Хэрэглээ

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pack");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("compressible payloads are framed"),
}
```

Олон удаагийн дуудлагын тохиолдолд ижил буферыг дахин ашигла:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Интерфейс

- `Frame::pack_adaptive`: Богино болон шахаж болохгүй ачааллуудыг хэвээр нь буцаана; фреймийн магийн тоогоор эхлэх түүхий ачааллуудыг заавал фреймчилнэ, ингэснээр хоёр хэлбэрийг ялган таньж болно.
- `Frame::pack_adaptive_into`: Дуудлагчийн буферт бичиж, шахалтын буферыг тусдаа `scratch` буфераар дахин ашиглана; ижил хэмжээтэй өгөгдлийг давтан шаххалт хийхэд буферыг дахин тэгтэлгүй ажиллана.
- `Frame::unpack`: Фреймчлээгүй оролтыг шууд зээлж авна; фреймчлэсэн оролтыг салан задлан эзэмшдэг байт болгон буцаана.
