# ordkey

Библиотека за биективно кодирање кортежских кључева с очувањем поретка, намењена енџину за складиштење, слоју индекса и метаподацима објекта; подржава `no_std` и чисто сигуран Rust, уз убрзање скенирања нултих бајтова и битског инвертирања помоћу [fearless_simd](https://crates.io/crates/fearless_simd).

Испуњава инјективност, одсуство префикса и строг изоморфизам поретка; спој било којих кортежа може се јединствено и реверзибилно декодирати, без хеуристичких разделника или нагађања о скраћивању.

## Карактеристике

- Потпуно уређено пресликавање нумеричких вредности фиксне ширине: обухвата беззнаке целе бројеве, означене целе бројеве са инверзованим битом знака, потпуно уређене IEEE-754 бројеве покретног зареза и булванe вредности, уз подршку строго опадајућих варијанти са битским инвертирањем
- Кодирање променљиве дужине без преобразбе нултих бајтова: у растућем поретку `0x00` се преобразује у `0x00 0xFF` и завршава се са `0x00 0x00`; улаз без нултих бајтова доводи само до додатних 2 бајта, док је код опадајућег поретка тачно одређен битски комплемент
- Тачна горња граница префикса: `prefix_end` и `bytes_prefix_bounds` израчунавају најмању међусобно искључиву горњу границу; улаз састављен искључиво од `0xFF` експлицитно враћа `None`, избегавајући тихо прекорачење
- Строго нормализовано декодирање: `KeyCursor` и декодер бајтова одбацују скраћене улазе, неважеће преобразбе, неважеће булванe вредности и непотребне бајтове на крају
- Реализација без иједног `unsafe` блока, способна за рад у окружењу `no_std` уз `alloc`

## Пример употребе

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Кодирање кортежа верзије сложеног објекта: (ознака домена, број канте, кључ објекта, опадајући временски печат).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // Израчунавање тачног полуотвореног префиксног интервала ради прескакања при спајању разделника.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## Опис интерфејса

- `KeyEncoder`: ланчани енкодер кортежа, подржава растуће и опадајуће варијанте основних типова, упис завршних низова бајтова и незавршених префикса
- `KeySink`: апстракција излаза енкодера; подразумевана реализација користи `Vec<u8>`
- `KeyCursor`: декодер без копирања са секвенцијалним читањем; `finish` строго проверава да на крају не остаје ниједан бајт
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: независне функције за кодирање и декодирање поља бајтова
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: функције за тачну полуотворену горњу границу префикса, инкрементирање на месту, непосредни следећи кључ и израчунавање интервала
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: funkcije za enkodovanje i dekodovanje fiksne dužine stečkih nizova bez alociranja
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: pomožne funkcije za vektorizovano skeniranje bajtova i po-bitnu inverziju
- `Error`: enum grešaka za enkodovanje i dekodovanje, implementira `Display` i `core::error::Error`
