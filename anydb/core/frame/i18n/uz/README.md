# anydb_frame

Moslashuvchan siqish kadrlari — yozuvlar, sahifalar va ortiqcha yozish fayllari uchun CRC32 yaxlitlik tekshiruvi bilan LZ4 kodlashni ta'minlaydi.

Qisqa yuklamalar va siqilmaydigan yuklamalar o'zgarishsiz saqlanadi; faqat siqish haqiqatan ham foyda keltiradigan holatlarda kadr qo'shiladi. Kadr sarlavhasi asl uzunlik va IEEE CRC-32 qiymatini qayd etadi; ajratib olish paytida magik son, versiya, uzunlik va tekshiruv yig'indisi yagona tartibda tekshiriladi, bu esa kesilib qolish va buzilishlarni aniqlash imkonini beradi. Siqilmagan natija uchun standart yuqori chegara 64 MiB.

## Ishlatish

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Paketlash");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Ajratib olish") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Siqiluvchan yuklama kadrga qo'shiladi"),
}
```

Yuqori chastotali chaqiruvlarda bir xil buferdan qayta foydalanish mumkin:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Paketlash");
```

## Interfeys

- `Frame::pack_adaptive`: qisqa yuklamalar va siqilmaydigan yuklamalar o'zgarishsiz qaytariladi; kadr magik soni bilan boshlanadigan asl yuklamalarga doim kadr qo'shiladi, bu esa ikki shaklni farqlashni ta'minlaydi.
- `Frame::pack_adaptive_into`: chaqiruvchi tomon buferiga yozadi va siqish buferini qayta ishlash uchun alohida `scratch` dan foydalanadi; bir xil o'lchamda takroran siqishda bufer qayta nollanmaydi.
- `Frame::unpack`: kadr qo'shilmagan kiritmalar bevosita qarzga olinadi; kadr qo'shilgan kiritmalar siqilgach o'ziga tegishli baytlar qaytariladi.
