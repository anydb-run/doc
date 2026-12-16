# anydb_frame

Moslashuvchan siqish ramkalari; recordlar, sahifalar va spill-fayllar uchun LZ4 kodlash hamda CRC32 yaxlitlik tekshiruvlarini taʼminlaydi.

Qisqa yuklamalar va siqib boʻlmaydigan yuklamalar oʻz holicha saqlanadi; ramka faqat siqish haqiqatan foyda keltirganda qoʻshiladi. Ramka boshliqida asl uzunlik va IEEE CRC-32 qayd etiladi. Ochish paytida sehirli son, versiya, uzunlik va tekshiruv yigʻindisi toʻliq tekshirilib, kesilish yoki buzilish aniqlanadi. Dekompressiya natijasi uchun standart maksimal hajm — 64 MiB.

## Foydalanish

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

Yuqori chast

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Interfeys

- `Frame::pack_adaptive`: Qisqa va siqib boʻlmaydigan yuklamalar oʻz holicha qaytariladi; ramka sehriy raqami bilan boshlanadigan xom yuklamalar doimiy ramkalashgani uchun ikki shaklni farqlash taʼminlanadi.
- `Frame::pack_adaptive_into`: Chaqiruvchi buferiga yozadi va alohida `scratch` orqali siqish buferidan qayta foydalanadi; bir xil oʻlchamdagi maʼlumotlarni takroran siqishda buferni endi qaytadan nolga tushirmaydi.
- `Frame::unpack`: Ramkalanmagan kirish maʼlumoti bevosita qarzga olinadi; ramkalangan kirish maʼlumoti dekompressiya qilinib, egalikdagi baytlar sifatida qaytariladi.
