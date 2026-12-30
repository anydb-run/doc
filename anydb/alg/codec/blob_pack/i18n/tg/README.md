# blob_pack

Китобхонаи ҳаҷмҳои пакушдаи ғайрииғтимеҳ барои захираи объектҳои файли хурди миқдор ва журналҳои калид-арзиш, амалкунӣи комилан бехатари Rust ва дастгирии `no_std`. Бо мавзунии [ptr_mph](https://crates.io/crates/ptr_mph) ва [eliasfano](https://crates.io/crates/eliasfano) фарҳеги похшаклӣ-охирӣ сохта мешавад, ки бо ду қарди CRC32C пуррагии хони давраи ягона ва сифри хатои оромиро таъмин мекунад.

Мутобиқати ҳазорҳо файли хурд ба ҳадди мувофиқатӣ ба ҳаҷмҳои пакушдаи танҳо-хонӣ, хомешазии баромади калони inode дар системаи файли поёнӣ ва пешниҳоди банақшагири беҳолати интихоби ҳаҷм барои барқароркунӣ бо афзоиши фазо.

## Хусусиятҳо

- Навишти иловагӣ бо мувофиқат: `PackBuilder` мувофиқати дараҷаии аз 64 байт то 64 KiB-ро дастгирӣ мекунад, ҳар қаторро бо рақам, дарозӣ ва саршикани санҷиши CRC32C қаҳрамон мекунад
- Фарҳеги похшаклӣ-охирӣ: истифодаи дубораи ҳеши комили хурдтарини [ptr_mph](https://crates.io/crates/ptr_mph) ва коди офсети монотони [eliasfano](https://crates.io/crates/eliasfano), бо 48 байти `PackTrailer` ва ду қарди slicing-by-8 CRC32C
- Сифри хатои орам дар хони давраи ягона: `PackIndexRef::locate` ва интерфейси пурра-вектории `locate_batch` дар вақти доимӣ давраи номзади хони давраҳоро пешниҳод мекунанд, `decode_needle_record` рақам, дарозӣ ва CRC32C-ро бо қатъият санҷидан, калиди вуҷуднадошта хатои орам барнамегардонад
- Нигоҳи ҳаҷми пурра бо сифри нусхабардорӣ: `PackView` хони рақамӣ ва итератори санҷиши пурраи тартибиеро пешниҳод мекунад
- Банақшагирии барқароркунии муайян: `CompactionPicker` ҳаҷмро дар доираи буҷаи IO бо тартиби афзояндаи нисбати зиндагӣ, тартиби инқласи байтҳои барқароркардашаванда ва тартиби афзояндаи рақами ҳаҷм интихоб мекунад
- Амалкунӣи сифри `unsafe`, дастгирии `no_std` бо `alloc`

## Намуди истифода

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Бо 64 байт мувофиқат кардан ва пакуши объектҳои хурд.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Нигоҳи сифри нусхабардорӣ аз ҳаҷми пурра дар ҳофиза барои супурд.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Симулёти хони давраи ягонаи дурӣ бо блокохи охирӣ ва фарҳеги.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Интихоби муайяни ҳаҷмҳои пакушда барои сипаршҳои барқароркунӣ.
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

## Тавзеҳи интерфейсҳо

- `PackBuilder`: илова кардани объектҳои хурд ва сохтани пайдарпайии байтҳои ғайрииғтимеҳ, ки матн, фарҳеги похшаклӣ-охирӣ ва блокохи охирро дар бар мегирад
- `PackTrailer`: коди ва де-коди 48 байти блокохи охири собит, санҷиши рақам, версия, ҷойҳои захифта, мувофиқат ва CRC32C
- `PackIndexRef`: нигоҳи сифри нусхабардорӣ танҳо аз блокохи охирӣ ва фарҳеги похшаклӣ-охирӣ, пешниҳоди `locate` ва `span_at_phys`
- `PackView` ва `PackIter`: нигоҳи сифри нусхабардорӣ ва итератори санҷиши пурраи тартибӣ аз ҳаҷми пакушдаи пурра
- `decode_needle_record`: санҷиши рақам, дарозӣ ва CRC32C-и як қатори баргардонидашудаи хони давраи дурӣ
- `CompactionPicker`, `CompactionPolicy` ва `PackStat`: банақшагири беҳолати интихоби ҳаҷм барои барқароркунӣ
- `Error`: роиҳии хатоҳои сохт, тафсири ва санҷиш, амалкунӣи `Display` ва `core::error::Error`
