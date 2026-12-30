# blob_pack

Бібліотека незмінних упакованих томів для об'єктного сховища та ключових журналів із великою кількістю невеликих файлів, реалізована в чистому безпечному Rust із підтримкою `no_std`. Комбінує [ptr_mph](https://crates.io/crates/ptr_mph) та [eliasfano](https://crates.io/crates/eliasfano) для побудови компактного кінцевого індексу, забезпечуючи цілісність та нульову кількість хибних спрацювань при однодіапазонному читанні завдяки подвійному CRC32C.

Об'єднує тисячі невеликих файлів за межами вирівнювання в незмінні упаковані томи, усуваючи витоку на масові inode у базовій файловій системі та надаючи повністю безстановий планувальник вибору томів для звільнення простору від ампліфікації.

## Особливості

- Вирівняне додаткове записування: `PackBuilder` підтримує вирівнювання за степенями двійки від 64 байтів до 64 КiБ, інкапсулюючи для кожного запису ідентифікаційний номер, довжину та контрольну заголовкову частину CRC32C
- Компактний кінцевий індекс: використовує найменші досконалі хеші [ptr_mph](https://crates.io/crates/ptr_mph) та монотонне кодування зсувів [eliasfano](https://crates.io/crates/eliasfano) у поєднанні з подвійною перевіркою slicing-by-8 CRC32C у 48-байтовому `PackTrailer`
- Нульова кількість хибних спрацювань при однодіапазонному читанні: `PackIndexRef::locate` та векторний пакетний інтерфейс `locate_batch` за константний час повертають кандидатські діапазони читання, `decode_needle_record` суворо перевіряє ідентифікаційний номер, довжину та CRC32C — неіснуючий ключ ніколи не спричиняє хибне спрацювання
- Перегляд всього тому без копіювання: `PackView` надає читання за ідентифікаційним номером та послідовний ітератор із перевіркою
- Детерміноване планування звільнення: `CompactionPicker` вибирає томи в межах IO-бюджету за зростанням частки виживання, за спаданням відновлюваних байтів та за зростанням номера тому
- Реалізація без жодного `unsafe`, підтримка `no_std` разом з `alloc`

## Демонстрація використання

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Упаковування невеликих об'єктів із вирівнюванням 64 байти.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Запити по перегляду всього тому в пам'яті без копіювання.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Імітація одного діапазонного читання на віддаленому кінці за кінцевим блоком та індексом.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Детермінований вибір упакованих томів для звільнення та стиснення.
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

## Опис інтерфейсу

- `PackBuilder`: додавання невеликих об'єктів та формування незмінної послідовності байтів, що містить тіло, кінцевий індекс і кінцевий блок
- `PackTrailer`: кодування та розкодування фіксованого 48-байтового кінцевого блока, перевірка магичного числа, версії, зарезервованих бітів, вирівнювання та CRC32C
- `PackIndexRef`: перегляд без копіювання, що посилається лише на кінцевий блок і кінцевий індекс, надає `locate` та `span_at_phys`
- `PackView` та `PackIter`: перегляд без копіювання повного упакованого тому та послідовний ітератор із перевіркою
- `decode_needle_record`: перевірка ідентифікаційного номера, довжини та CRC32C, отриманих з одного діапазонного читання на віддаленому кінці
- `CompactionPicker`, `CompactionPolicy` та `PackStat`: безстановий планувальник вибору томів для звільнення
- `Error`: енімум помилок побудови, розбору та перевірки, реалізує `Display` та `core::error::Error`
