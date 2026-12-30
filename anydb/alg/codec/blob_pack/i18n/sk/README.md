# blob_pack

Nepromenná knižnica balíkových zväzkov pre objektové úložiská s obrovským počtom malých súborov a kľúčovo-hodnotové logy, v čisto bezpečnej Rust implementácii so podporou `no_std`. Kombinácia [ptr_mph](https://crates.io/crates/ptr_mph) a [eliasfano](https://crates.io/crates/eliasfano) vytvára kompaktný koncový index, dvojité CRC32C zaručuje integritu a nulový počet falošných pozitívov pri jednorazovom rozsahovom čítaní.

Zlúči tisíce až desaťtisíce malých súborov podľa hraníc zarovnania do len na čítanie balíkových zväzkov, odstráni obrovskú nákladnosť inode v základnom súborsystéme a poskytuje čisto bezstavový plánovač výberu zväzkov na recykláciu s ohľadom na priestorovú expanziu.

## Vlastnosti

- Zarovnané dopĺňanie: `PackBuilder` podporuje mocninné zarovnanie od 64 bajtov po 64 KiB, postupné zabalenie čísla, dĺžky a CRC32C kontrolnej hlavičky
- Kompaktný koncový index: opäť využíva minimálny dokonalý hash z [ptr_mph](https://crates.io/crates/ptr_mph) a monotónné kódovanie posunov z [eliasfano](https://crates.io/crates/eliasfano), spolu s 48-bajtovým `PackTrailer` a dvojitou CRC32C kontrolou metódou slicing-by-8
- Nulový počet falošných pozitívov pri jednorazovom rozsahovom čítaní: `PackIndexRef::locate` a vektorizované batch rozhranie `locate_batch` v konštantnom čase vráti kandidátsky interval rozsahového čítania, `decode_needle_record` prísne overí číslo, dĺžku a CRC32C, neexistujúci kľúč nevráti falošné pozitívum
- Zero-copy pohľad na celý zväzok: `PackView` poskytuje čítanie podľa čísla a sekvenčný overovací iterátor
- Deterministické plánovanie recyklácie: `CompactionPicker` vyberá zväzky v rámci IO rozpočtu podľa vzostupného usporiadania prežitia, zostupného usporiadania recyklovateľných bajtov a vzostupného usporiadania čísla zväzku
- Implementácia s nulovým počtom `unsafe`, podporuje `no_std` s `alloc`

## Ukážka použitia

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Balenie malých objektov s 64-bajtovým zarovnaním.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Zero-copy dopyt pomocou pohľadu na celý zväzok v pamäti.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simulácia jednorazového vzdialeného rozsahového čítania na základe koncového bloku a indexu.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Deterministická voľba balíkových zväzkov na recykláciu a kompresiu.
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

## Popis rozhrania

- `PackBuilder`: dopĺňa malé objekty a generuje nepromenný bajtový rad obsahujúci telo, koncový index a koncový blok
- `PackTrailer`: kódovanie a dekódovanie pevného 48-bajtového koncového bloku, overenie magického čísla, verzie, rezervovaných bitov, zarovnania a CRC32C
- `PackIndexRef`: zero-copy pohľad, ktorý len požičiava koncový blok a koncový index, poskytuje `locate` a `span_at_phys`
- `PackView` a `PackIter`: zero-copy pohľad na celý balíkový zväzok a sekvenčný overovací iterátor
- `decode_needle_record`: overenie čísla, dĺžky a CRC32C vrátených jedným vzdialeným rozsahovým čítaním
- `CompactionPicker`, `CompactionPolicy` a `PackStat`: bezstavový plánovač výberu zväzkov na recykláciu
- `Error`: enumerácia chýb pri tvorbe, analýze a overovaní, implementuje `Display` a `core::error::Error`
