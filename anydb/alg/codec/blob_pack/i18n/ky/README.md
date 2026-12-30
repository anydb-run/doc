# blob_pack

Сансыз кичине файлдар үчүн объекттуу сактоо жана ачкыч-маани логдорун сактоого багытталган өзгөртүлбөс таңгакталган том китепканасы; толугу менен коопсуз Rust ишке ашырылышы жана `no_std` колдоосу. [ptr_mph](https://crates.io/crates/ptr_mph) менен [eliasfano](https://crates.io/crates/eliasfano) айкалыштырып тыгыз соңку индекст түзөт, кош CRC32C аркылуу бир жолку диапазондук окуунун бүтүндүгүн жана нөл жаңылыш табылууну камсыздайт.

Малдан ашык кичине файлдарды тегиздөө чек аралары боюнча окуп гана турган таңгакталган томдорго бириктирет, негизги файл системасындагы сансыз inode чыгымдарын жоёт жана толугу менен абалсыз мейкиндикти кеңейтип кайра иштетүү үчүн том тандоочу пландаштыргычты камсыздайт.

## Өзгөчөлүктөр

- Тегизделген кошумча жазуу: `PackBuilder` 64 байттан 64 KiB'ге чейинки 2нин даражасы боюнча тегиздөөнү колдоп, ар бир жазууну анын номери, узундугу жана CRC32C текшерүү башкаруучусу менен таңгактайт
- Тыгыз соңку индекст: [ptr_mph](https://crates.io/crates/ptr_mph) минималдык мыкты хэшин жана [eliasfano](https://crates.io/crates/eliasfano) монотондуу оңолуш коддошун кайра пайдаланып, 48 байттык `PackTrailer` менен кош slicing-by-8 CRC32C текшерүүсүн аткарат
- Бир жолку диапазондук окууда нөл жаңылыш табылуу: `PackIndexRef::locate` жана векторлоштурулган топтук интерфейс `locate_batch` туруктуу убакытта талап кылынган диапазондук окуу аралыктарын берет; `decode_needle_record` номерди, узундукту жана CRC32C катуу текшерип, жок ачкыч үчүн жалган оң натыйжа кайтарбайт
- Нөл көчүрүү менен толук том көрүнүшү: `PackView` номер боюнча окуу жана иреттүү текшерүү итераторлорун камсыздайт
- Анык кайра иштетүү пландаштыруусу: `CompactionPicker` жашап калган маалыматтын үлүшү боюнча өсүү, кайра иштетиле турган байттардын көлөмү боюнча азайуу жана том номери боюнча өсүү тартибинде IO бюджетинин чегинде томдорду тандайт
- `unsafe` колдонбой ишке ашырылган жана `no_std` менен `alloc` колдоолу

## Колдонуу мисалы

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 байтка тегизделген түрдө кичине объекттерди таңгактоо.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Эстеликтен нөл көчүрүү менен толук том көрүнүшүн издөө.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Соңку блок жана индекст негизинде алыстан бир жолку диапазондук окууну симуляциялоо.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Кайра иштетип, кысуу үчүн таңгакталган томдорду анык түрдө тандоо.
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

## Интерфейстердин түшүндүрмөсү

- `PackBuilder`: кичине объекттерди кошумча жазып, негизги маалыматты, соңку индекстти жана соңку блокту камтыган өзгөртүлбөс байттар ырааттуулугун түзөт
- `PackTrailer`: 48 байттык туруктуу соңку блокту коддоо жана декоддоо; сыйкырдуу сан, версия, сакталган биттер, тегиздөө жана CRC32C текшерүүсүн аткарат
- `PackIndexRef`: соңку блокту жана соңку индекстти гана карызга алуучу нөл көчүрүү көрүнүшү; `locate` жана `span_at_phys` ыкмаларын камсыздайт
- `PackView` жана `PackIter`: толук таңгакталган томдун нөл көчүрүү көрүнүшү жана иреттүү текшерүү итератору
- `decode_needle_record`: алыстан диапазондук окуу аркылуу кайтарылган бир жазуунун номерин, узундугун жана CRC32C текшерет
- `CompactionPicker`, `CompactionPolicy` жана `PackStat`: абалсыз кайра иштетүү үчүн том тандоочу пландаштыргыч
- `Error`: куруу, талдоо жана текшерүү каталарынын типи; `Display` жана `core::error::Error` ишке ашырылган
