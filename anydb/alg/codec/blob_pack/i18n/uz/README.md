# blob_pack

Katta miqdordagi kichik fayllar uchun obyekt saqlash va kalit-qad ro'yxatlari mo'ljallangan o'zgarmsiz iqorlangan tom kutubxonasi. Toza xavfsiz Rust amaliyoti, `no_std` qo'llab-quvvatlashiga ega. [ptr_mph](https://crates.io/crates/ptr_mph) va [eliasfano](https://crates.io/crates/eliasfano) yordamida ixchom dumla indeks tuziladi, ikki barobar CRC32C orqali yagona oraliq o'qishning yaxlitligi va nol yolg'ri ijobiy signal berilishi ta'minlanadi.

Minglab kichik fayllar tekislik chegaralari bo'yicha o'qishdan qat'iyatli iqorlangan tomga birlashtiriladi, pastki fayl tizimidagi ulkan miqdordagi inode xarajatlari bartaraf etiladi hamda toza holat-siz joy kengayishini qayta tiklash uchun tom tanlash rejalashtirgichi taqdim etiladi.

## Xususiyatlar

- Tekislik asosidagi qo'shib yozish: `PackBuilder` 64 baytdan 64 KiB gacha daraja tekisligini qo'llab-quvvatlaydi, har bir yozuv uchun raqam, uzunlik va CRC32C tekshiruv sarlavhasini qo'shib yozadi
- Ixchom dumla indeks: [ptr_mph](https://crates.io/crates/ptr_mph) minimal mukammal xeshi va [eliasfano](https://crates.io/crates/eliasfano) monoton ofset kodlanishidan foydalanadi, 48 baytlik `PackTrailer` bilan birga ikki barobar slicing-by-8 CRC32C tekshiruvi amalga oshiriladi
- Yagona oraliq o'qishda nol yolg'ri ijobiy: `PackIndexRef::locate` va vektorlashtirilgan to'plam interfeysi `locate_batch` doimiy vaqtda nomzod oraliq o'qish oralig'ini beradi, `decode_needle_record` raqam, uzunlik va CRC32C'ni qat'iy tekshiradi, mavjud bo'lmagan kalit yolg'ri ijobiy signal qaytarmaydi
- Nol nusxalash tom ko'rinishi: `PackView` raqam bo'yicha o'qish va ketma-ket tekshiruv iteratorini taqdim etadi
- Aniq qayta tiklash rejalashtirish: `CompactionPicker` IO byudjeti ichida tomni tiriklik nisbi o'sish tartibida, qayta tiklanadigan baytlar kamayish tartibida va tom raqami o'sish tartibida tanlaydi
- Nol `unsafe` amaliyoti, `no_std` ga qo'shilgan `alloc` qo'llab-quvvatlanadi

## Ishlatish namunas

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 bayt tekisligiga iqlanib kichik obyektlarni iqorlash.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Xotirada nol nusxalash tom ko'rinishi orqali so'rov.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Dumla blok va indeks asosida uzoqdan yagona oraliq o'qishni modellash.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Qayta tiklash va siqish uchun iqtidorli tomni aniq tanlash.
  let stat_li = [
    PackStat {
      pack_id: 1,
      total_bytes: 1000,
      live_bytes: 900,
    },
    PackStat {
      pack_id: 2,
      total_bytes: 1000,
      live_bytes: 200,
    },
    PackStat {
      pack_id: 3,
      total_bytes: 1000,
      live_bytes: 400,
    },
  ];
  let pick_li = CompactionPicker::pick(
    &stat_li,
    CompactionPolicy {
      min_live_ratio_bps: 5_000,
      min_reclaim_bytes: 500,
      max_batch_bytes: 2_000,
    },
  );
  assert_eq!(pick_li, vec![2, 3]);
  println!("pack_bytes={} entries={} pick_li={pick_li:?}", raw.len(), view.index().len());
}
```

## Interfeys tavsifi

- `PackBuilder`: Kichik obyektlarni qo'shadi va matn, dumla indeks va dumla blokdan iborat o'zgarmsiz bayt ketma-ketligini yaratadi
- `PackTrailer`: 48 baytlik doimiy dumla blok kodlash-dekodlash, magik son, versiya, saqlangan bitlar, tekislik va CRC32C tekshiruvi
- `PackIndexRef`: Faqat dumla blok va dumla indeksga tayanadigan nol nusxalash ko'rinishi, `locate` va `span_at_phys` ni taqdim etadi
- `PackView` va `PackIter`: To'liq iqorlangan tom uchun nol nusxalash ko'rinishi va ketma-ket tekshiruv iteratori
- `decode_needle_record`: Yagona uzoqdan oraliq o'qishdan qaytgan raqam, uzunlik va CRC32C'ni tekshiradi
- `CompactionPicker`, `CompactionPolicy` va `PackStat`: Holat-siz qayta tiklash tom tanlash rejalashtirgichi
- `Error`: Qurish, tahlil qilish va tekshiruv xatoliklar enumi, `Display` va `core::error::Error` ni amalga oshiradi
