# blob_pack

Асар олон жижиг файлын объект хадгалалт болон түлхүүр-үүнэ логийн хувьд өөрчлөгдөшгүй багцалсан хөвдөгийн сан; аюулгүй байдлыг тэргүүнд тавьсан цэвэр Rust хэрэгжилт бөгөөд `no_std`-ийг дэмждэг. [ptr_mph](https://crates.io/crates/ptr_mph) болон [eliasfano](https://crates.io/crates/eliasfano)-г хослуулан шаардлагатай хэмжээний эцсийн индекс байгуулж, давхар CRC32C-ээр нэг удаах хүрээний уншилтын бүрэн бүтэн байдал болон тэг мэтэлхийг баталгаажуулна.

Хэдэн мянган жижиг файлыг тэгшлэлтийн хилээр нэгтгэн зөвхөн унших боломжтой багцалсан хөвдөг болгон хөрвүүлдэг; доод түвшний файлын системийн асар олон inode-ийн зардлыг арилгаж, цэвэр төлөвгүй орон зайн өргөтгөл, буцаан авалтын хөвдөг сонгох төлөвлөгчийг санал болгоно.

## Үзүүлэлтүүд

- Тэгшлэлттэй нэмэх бичлэг: `PackBuilder` нь 64 байтаас 64 KiB хүртэлх хоёрын зэрэгтэй тэгшлэлтийг дэмжиж, дугаар, урт болон CRC32C шалгалтын толгойг элемент бүрээр багцална
- Шаардлагатай хэмжээний эцсийн индекс: [ptr_mph](https://crates.io/crates/ptr_mph)-ийн хамгийн бага төгс хэши болон [eliasfano](https://crates.io/crates/eliasfano)-ийн монотон шилжилтийн кодолыг дахин ашиглаж, 48 байтын `PackTrailer`-д давхар slicing-by-8 CRC32C шалгалтаар хослуулна
- Нэг удаах хүрээний уншилтын тэг мэтэлхий: `PackIndexRef::locate` болон векторчилсон багц уншилтын `locate_batch` интерфейс нь тогтмол хугацаанд нэр дэвшигч хүрээний уншилтын мужийг өгнө, `decode_needle_record` нь дугаар, урт болон CRC32C-ийг хатуу шалгаж, оршихгүй түлхүүрээс хуурамч эерэг үр дүн буцаахгүй
- Тэг хуулалттай бүх хөвдөгийн үзэгдэл: `PackView` нь дугаарын дагуу унших болон дараалсан шалгалтын итераторыг санал болгоно
- Тодорхой буцаан авалтын төлөвлөлт: `CompactionPicker` нь амьд үлдэх хувь өсөх дарааллаар, буцаан авч болох байт буурах дарааллаар, хөвдөгийн дугаар өсөх дарааллаар IO төсвийн хүрээнд хөвдөг сонгоно
- `unsafe` ашиглаагүй хэрэгжилт бөгөөд `no_std` дээр `alloc`-ыг дэмждэг

## Хэрэглээний жишээ

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 байтын тэгшлэлтээр жижиг объектыг багцална.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Ой сангаас тэг хуулалттай бүх хөвдөгийн үзэгдлээр хайлт хийнэ.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Эцсийн блок болон индекст суурилж алсын зайн нэг удаах хүрээний уншилтыг загварчилна.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Буцаан авч шахаж болох багцалсан хөвдгийг тодорхой байдлаар сонгоно.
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

## Интерфейсийн тайлбар

- `PackBuilder`: жижиг объектыг нэмж, бие, эцсийн индекс болон эцсийн блокийг агуулсан өөрчлөгдөшгүй байтын дараалал үүсгэнэ
- `PackTrailer`: 48 байтын тогтмол эцсийн блокийг кодчилж, тайлан кодлох бөгөөд махин тоо, хувилбар, хадгалсан битүүд, тэгшлэлт болон CRC32C-ийг шалгана
- `PackIndexRef`: эцсийн блок болон эцсийн индексийг зөвхөн зээлд авдаг тэг хуулалттай үзэгдэл бөгөөд `locate` болон `span_at_phys`-ийг санал болгоно
- `PackView` болон `PackIter`: бүрэн багцалсан хөвдөгийн тэг хуулалттай үзэгдэл болон дараалсан шалгалтын итератор
- `decode_needle_record`: алсын зайн нэг удаах хүрээний уншилтаас буцаасан нэг бичлэгийн дугаар, урт болон CRC32C-ийг шалгана
- `CompactionPicker`, `CompactionPolicy` болон `PackStat`: төлөвгүй буцаан авалтын хөвдөг сонгох төлөвлөгч
- `Error`: бүтээх, тайлан кодлох болон шалгах алдааны enum; `Display` болон `core::error::Error`-ийг хэрэгжүүлнэ
