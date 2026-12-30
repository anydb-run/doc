# blob_pack

Библиотека неизменяемых упакованных томов для объектного хранилища множества мелких файлов и журналов «ключ–значение»; реализация на чистом безопасном Rust с поддержкой `no_std`. Комбинирует [ptr_mph](https://crates.io/crates/ptr_mph) и [eliasfano](https://crates.io/crates/eliasfano) для построения компактного концевой индекса; двойной CRC32C гарантирует целостность и отсутствие ложных срабатываний при единичном диапазонном чтении.

Объединяет десятки тысяч мелких файлов в упакованные тома только для чтения по границам выравнивания, устраняя накладные расходы на множество inode в файловой системе нижнего уровня; предоставляет чисто бессостоянный планировщик отбора томів для освобождения при пространственном усилении.

## Особенности

- Выравниваемое дописывание: `PackBuilder` поддерживает выравнивание по степеням от 64 байт до 64 КиБ, инкапсулируя для каждой записи порядковый номер, длину и заголовок контрольной суммы CRC32C
- Компактный концевой индекс: использует минимальное совершенное хеширование из [ptr_mph](https://crates.io/crates/ptr_mph) и кодирование монотонных смещений из [eliasfano](https://crates.io/crates/eliasfano); в сочетании с 48-байтовым `PackTrailer` и двойной CRC32C-проверкой slicing-by-8
- Нулевые ложные срабатывания при единичном диапазонном чтении: `PackIndexRef::locate` и векторизованный пакетный интерфейс `locate_batch` за константное время выдают кандидатные интервалы для диапазонного чтения; `decode_needle_record` строго проверяет номер, длину и CRC32C — несуществующие ключи не дают ложных срабатываний
- Вид всего тома без копирования: `PackView` предоставляет чтение по номеру и последовательный итератор с проверкой
- Детерминированное планирование компакции: `CompactionPicker` выбирает тома в рамках IO-бюджета по возрастанию доли живых данных, убыванию количества освобождаемых байт и возрастанию номера тома
- Нулевое использование `unsafe`, поддержка `no_std` + `alloc`

## Примеры использования

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Упаковка мелких объектов с выравниванием по 64 байта.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Запрос к виду всего тома в памяти без копирования.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Эмуляция удалённого единичного диапазонного чтения на основе концевой записи и индекса.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Детерминированный отбор упакованных томів для компакции и освобождения.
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

## Описание интерфейса

- `PackBuilder`: дописывает мелкие объекты и формирует неизменяемую последовательность байт, содержащую тело, концевой индекс и концевую запись
- `PackTrailer`: кодирование/декодирование фиксированной 48-байтовой концевой записи; проверка магического числа, версии, зарезервированных бит, выравнивания и CRC32C
- `PackIndexRef`: вид без копирования, заимствующий только концевую запись и концевой индекс; предоставляет `locate` и `span_at_phys`
- `PackView` и `PackIter`: вид без копирования полного упакованного тома и последовательный итератор с проверкой
- `decode_needle_record`: проверка номера, длины и CRC32C, полученных при единичном удалённом диапазонном чтении
- `CompactionPicker`, `CompactionPolicy` и `PackStat`: бессостоянный планировщик отбора томів для компакции
- `Error`: перечисление ошибок сборки, разбора и проверки; реализует `Display` и `core::error::Error`
