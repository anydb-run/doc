# blob_pack

Непроменлива библиотека за спакувани томови наменета за објектно складирање со огромен број мали датотеки и дневници на клуч-вредност, имплементирана целосно во безбеден Rust и поддржува `no_std`. Комбинира [ptr_mph](https://crates.io/crates/ptr_mph) и [eliasfano](https://crates.io/crates/eliasfano) за да изгради компактен индекс на крајот, обезбедувајќи интегритет и нула лажни позитиви при едно читање на опсег преку двоен CRC32C.

Спојува илјадници и илјадници мали датотеки по граници на порамнување во спакувани томови само за читање, елиминирајќи го огромниот трошок за inode во основниот датотечен систем и обезбедува целосно безсостојбен планирач за избор на том за враќање на просторот при просторно зголемување.

## Карактеристики

- Порамнето додавање при пишување: `PackBuilder` поддржува порамнување на степен на две од 64 бајти до 64 KiB, спакувајќи поединечно број, должина и заглавие за проверка CRC32C
- Компактен индекс на крајот: повторно користи минимално совршено хеширање [ptr_mph](https://crates.io/crates/ptr_mph) и монотоно кодирање на поместувања [eliasfano](https://crates.io/crates/eliasfano), заедно со 48-бајтен `PackTrailer` за двојна slicing-by-8 CRC32C проверка
- Едно читање на опсег, нула лажни позитиви: `PackIndexRef::locate` и векторизираниот batch интерфејс `locate_batch` во константно време даваат кандидатски интервал за читање на опсег, `decode_needle_record` строго валидира број, должина и CRC32C, а непостоечките клучеви нема да вратат лажни позитиви
- Изглед на цел том без копирање: `PackView` обезбедува читање по број и итератор за секвенцијална валидација
- Детерминистичко планирање на рекуперација: `CompactionPicker` избира томови во рамките на IO буџетот според растечка стапка на преживување, опаѓачки рекуперирани бајти и растечки број на том
- Имплементација со нула `unsafe`, со поддршка за `no_std` и `alloc`

## Демонстрација на употреба

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Пакување мали објекти порамнети на 64 бајти.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Преглед на целиот волумен со нула копирање во меморија.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Симулација на едно оддалечено читање на опсег врз основа на завршниот блок и индексот.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Детерминистичко избирање на пакуван волумен за собирање и компактирање.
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

## Опис на интерфејсот

- `PackBuilder`: додава мали објекти и генерира непроменлива бајт-низа што содржи содржина, завршен индекс и завршен блок
- `PackTrailer`: кодирање и декодирање на фиксен завршен блок од 48 бајти, проверка на магичен број, верзија, резервирани битови, порамнување и CRC32C
- `PackIndexRef`: преглед со нула копирање што само го позајмува завршниот блок и завршниот индекс, обезбедува `locate` и `span_at_phys`
- `PackView` и `PackIter`: преглед со нула копирање на целосен пакуван волумен и итератор за последователна проверка
- `decode_needle_record`: проверува број, должина и CRC32C вратени од едно оддалечено читање на опсег
- `CompactionPicker`, `CompactionPolicy` и `PackStat`: планer за избор на волумен за собирање без состојба
- `Error`: енумерaција на грешки при изградба, парсирање и проверка, имплементира `Display` и `core::error::Error`
