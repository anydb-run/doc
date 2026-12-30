# blob_pack

Неизменяема библиотека за пакетни томове, предназначена за обектно съхранение на огромно множество малки файлове и ключ-стойностни дневници; чисто безопасна Rust реализация с поддръжка на `no_std`. Комбинира [ptr_mph](https://crates.io/crates/ptr_mph) и [eliasfano](https://crates.io/crates/eliasfano) за изграждане на компактен опашен индекс; двоен CRC32C гарантира целостността и нулевите фалшиви положителни при единично обхватно четене.

Объединява хиляди малки файлове по подравнени граници в само-четими пакетни томове, елиминира огромния inode разход в основната файлова система и предоставя чисто безсъстоятелен планировъчен модул за подбор на томове при възстановяване от пространствено разширение.

## Характеристики

- Подравнено придобавяне: `PackBuilder` поддържа степенно-на-две подравняване от 64 байта до 64 KiB, инкапсулирайки номер, дължина и CRC32C контролна заглавка за всяка запис
- Компактен опашен индекс: използва минималното перфектно хеширане на [ptr_mph](https://crates.io/crates/ptr_mph) и монотонното смъкване на [eliasfano](https://crates.io/crates/eliasfano), в комбинация с двоен slicing-by-8 CRC32C контролен механизъм върху 48-байтовия `PackTrailer`
- Нулеви фалшиви положителни при единично обхватно четене: `PackIndexRef::locate` и векторизираният пакетен интерфейс `locate_batch` предоставят кандидати за обхватни четения за константно време, а `decode_needle_record` строго валидира номер, дължина и CRC32C — несъществуващ ключ не връща фалшиво положителен резултат
- Нулево копиране за целия том: `PackView` предоставя четене по номер и последователен валидиращ итератор
- Определен план за възстановяване: `CompactionPicker` подбира томове в рамките на IO бюджета — по възходящ ред на отношението на оцелели данни, низходящ ред на възстановимите байтове и възходящ ред на номера на тома
- Нулево `unsafe` в реализацията, поддръжка на `no_std` с `alloc`

## Демонстрация на употреба

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Пакетиране на малки обекти с подравняване по 64 байта.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Запитване с нулево копиране от памет върху целия том.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Симулация на далечно единично обхватно четене на базата на опашен блок и индекс.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Определено избиране на пакетни томове за възстановяване и компресия.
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

## Описание на интерфейса

- `PackBuilder`: придобавя малки обекти и генерира неизменяема байтова последователност, включваща съдържание, опашен индекс и опашен блок
- `PackTrailer`: кодирование/декодирование на 48-байтов фиксиран опашен блок, валидирайки магическото число, версия, запазени битове, подравняване и CRC32C
- `PackIndexRef`: нулево-копиращ изглед, използващ само опашния блок и опашния индекс, предлагащ `locate` и `span_at_phys`
- `PackView` и `PackIter`: нулево-копиращ изглед върху пълен пакетен том и последователен валидиращ итератор
- `decode_needle_record`: валидира номер, дължина и CRC32C на запис, върнат от далечно обхватно четене
- `CompactionPicker`, `CompactionPolicy` и `PackStat`: безсъстоятелен планировъчен модул за подбор на томове при възстановяване
- `Error`: еnumerация на грешки при изграждане, парсиране и валидация, реализираща `Display` и `core::error::Error`
