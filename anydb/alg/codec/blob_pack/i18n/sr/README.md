# blob_pack

Неизменива библиотека за паковане томове намењена објектном складиштању са масом малих фајлова и кључ-вредносним дневницима; потпуно сигурна Rust имплементација са подршком за `no_std`. Комбинује [ptr_mph](https://crates.io/crates/ptr_mph) и [eliasfano](https://crates.io/crates/eliasfano) за изградњу компактне завршне индексације, уз двоструку CRC32C проверу која гарантира интегритет и нула лажних позитивних резултата при читању једног опсега.

Спаја хиљаде малих фајлова у томове само за читање поравнате по границама, елиминише огромне inode трошкове основног фајл система и пружа потпуно безстањевни планер за избор томова ради опоравка просторне амплификације.

## Карактеристике

- Додатно писање уз поравнање: `PackBuilder` подржава поравнање на степене од 64 бајта до 64 KiB, појединачно инкапсулира број, дужину и CRC32C заглавље провере
- Компактна завршна индексација: поново користи [ptr_mph](https://crates.io/crates/ptr_mph) минимални савршени хеш и [eliasfano](https://crates.io/crates/eliasfano) монотона кодирања офсета, уз 48-бајтно `PackTrailer` са двоструком slicing-by-8 CRC32C провером
- Нула лажних позитивних при читању једног опсега: `PackIndexRef::locate` и векторски групни интерфејс `locate_batch` у константном времену дају кандидате опсега за читање, `decode_needle_record` строго верификује број, дужину и CRC32C, не постојећи кључеви не враћају лажне позитивне
- Приказ целог тома са нулом копирања: `PackView` пружa читање по броју и итератор за последователну проверу
- Детерминистичко планирање опоравка: `CompactionPicker` бира томове по растућој стопи преживљавања, опадајућем броју опорављивих бајта и растућем броју тома у оквиру I/O буџета
- Нула `unsafe` у имплементацији, подржава `no_std` уз `alloc`

## Демонстрација употребе

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Паковање малих објеката са поравнањем на 64 бајта.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Претрага целовитог прегледа тома са нулом копирања у меморији.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Симулација удаљеног читања једног опсега на основу завршног блока и индекса.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Детерминистички избор пакованих томова за опоравак и компресију.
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

## Опис интерфејса

- `PackBuilder`: додаје мале објекте и генерише неизменив низ бајтова који садржи тело, завршну индексацију и завршни блок
- `PackTrailer`: кодирање и декодирање 48-бајтног фиксног завршног блока, провера магијског броја, верзије, резервисаних битова, поравнања и CRC32C
- `PackIndexRef`: приказ са нулом копирања који само позајмује завршни блок и завршну индексацију, пружa `locate` и `span_at_phys`
- `PackView` и `PackIter`: приказ са нулом копирања целог пакованог тома и итератор за последователну проверу
- `decode_needle_record`: верификација броја, дужине и CRC32C једног записа враћеног удаљеним читањем опсега
- `CompactionPicker`, `CompactionPolicy` и `PackStat`: безстањевни планер за избор тома за опоравак
- `Error`: еnumерација грешака за градњу, парсирање и верификацију, имплементира `Display` и `core::error::Error`
