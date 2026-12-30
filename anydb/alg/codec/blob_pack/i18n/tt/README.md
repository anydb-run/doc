# blob_pack

Бик күп кечкенә файллар өчен объект саклау һәм ачкыч-кыйммәт журналлары өчен үзгәрмәс паковка томнары китапханәсе, тулысынча имин Rust гамәле һәм `no_std` таянычы. [ptr_mph](https://crates.io/crates/ptr_mph) белән [eliasfano](https://crates.io/crates/eliasfano) куштырып тыгыз ахирдагы индекс төзелә, икеле CRC32C аша бер тапкыр диапазон укып алуда тулылык һәм нуль ялгыш нәтиҗә тәэмин ителә.

Миннәрләгән кечкенә файлларны төгәл чикләр буенча укып алу өчен генә паковка томнарына берләштерелә, түбәндәге файлга системасындагы бик күп inode чыгымнары юкка чыгарыла, һәм тулысынча халәтсез киңлек киңәюе җыю өчен том сайлау планлаштыручысы бирелә.

## Мүмкинлекләр

- Төгәл өстәп язылу: `PackBuilder` 64 байттан 64 КиB кадәр дәрәҗәле төгәллекне таянып, һәр элементны номер, озынлык һәм CRC32C тикшерү башы белән урамлаштыра
- Тыгыз ахирдагы индекс: [ptr_mph](https://crates.io/crates/ptr_mph) минималь тулы хэше һәм [eliasfano](https://crates.io/crates/eliasfano) монотон офсет кодлавы кулланыла, 48 байтлы `PackTrailer` белән икеле slicing-by-8 CRC32C тикшерү бергә эшли
- Бер тапкыр диапазон укып алуда нуль ялгыш нәтиҗә: `PackIndexRef::locate` һәм векторлы пакетлы интерфейс `locate_batch` констант вакыт эчендә мөмкин булган диапазон укып алу аралыкларын бирәләр, `decode_needle_record` номер, озынлык һәм CRC32C ны нык тикшерә, булмаган ачкыч ялгыш уңай нәтиҗә кайтара алмый
- Нуль копияләштерү бөтен том карашы: `PackView` номер буенча укып алу һәм тәртиплек тикшерү итераторын бирә
- Билгеле җыю планлаштыру: `CompactionPicker` IO бюджеты эчендә томнарны яшәү дәрәҗәсе үрпә, җыя алына торган байтлар кимүчә һәм том номеры үрпә тәртиптә сайлый
- Нуль `unsafe` гамәле, `no_std` һәм `alloc` таянычы

## Куллану күрсәткече

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 байт төгәллегендә кечкенә объектларны паковкалау.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Хәтердә нуль копияләштерү бөтен том карашы белән сорав.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Ахирдагы блок һәм индекс нигезендә ерактан бер тапкыр диапазон укып алуны симуляцияләү.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Җыю өчен сайланган паковка томнарын билгеле итеп сайлау.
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

## Интерфейс аңлатмасы

- `PackBuilder`: кечкенә объектларны өсти һәм мәтн, ахирдагы индекс һәм ахирдагы блоктан тора торган үзгәрмәс байт тәртибе ясый
- `PackTrailer`: 48 байтлы тотрыклы ахирдагы блокны кодлау һәм декодлау, magic сан, версия, сакланган битләр, төгәллек һәм CRC32C ны тикшерү
- `PackIndexRef`: ахирдагы блок һәм ахирдагы индекстә генә файдаланып нуль копияләштерү карашы, `locate` һәм `span_at_phys` бирә
- `PackView` һәм `PackIter`: тулы паковка том өчен нуль копияләштерү карашы һәм тәртиплек тикшерү итераторы
- `decode_needle_record`: бер тапкыр ерактан диапазон укып алу кайтарган номер, озынлык һәм CRC32C ны тикшерү
- `CompactionPicker`, `CompactionPolicy` һәм `PackStat`: халәтсез җыю өчен том сайлау планлаштыручысы
- `Error`: төзү, анализлау һәм тикшерү хата төрләре исемлеге, `Display` һәм `core::error::Error` гамәл итә
