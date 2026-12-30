# blob_pack

Knihovna neproměnných zabalených svazků pro objektové úložiště s velkým počtem malých souborů a pro klíč-hodnotové logy, čistá bezpečná implementace v Rustu se podporou `no_std`. Kombinuje [ptr_mph](https://crates.io/crates/ptr_mph) a [eliasfano](https://crates.io/crates/eliasfano) ke konstrukci kompaktního závěrečného indexu a pomocí dvojího CRC32C zajišťuje integritu a nulovou chybovost při jednotlivém čtení rozsahu.

Sloučí desítky tisíc malých souborů na zarovnaných hranicích do pouze čtivých zabalených svazků, eliminuje obrovskou režii inode v podkladovém souborovém systému a poskytuje čistý bezstavový plánovač výběru svazků pro reklamací prostoru s amplifikací.

## Funkce

- Zarovnané přírůstkové zapisování: `PackBuilder` podporuje mocninné zarovnání od 64 bajtů do 64 KiB a u každé položky zabalí pořadové číslo, délku a hlavičku s kontrolním součtem CRC32C
- Kompaktní závěrečný index: využívá minimální dokonalý hash [ptr_mph](https://crates.io/crates/ptr_mph) a monotonní kódování posuvů [eliasfano](https://crates.io/crates/eliasfano), doplněno 48bajtovým `PackTrailer` s dvojitou kontrolou CRC32C (slicing-by-8)
- Nulová chybovost při jednotlivém čtení rozsahu: `PackIndexRef::locate` a vektorizované batch rozhraní `locate_batch` vracejí kandidátské intervaly pro čtení rozsahu v konstantním čase; `decode_needle_record` přísně validuje pořadové číslo, délku a CRC32C – neexistující klíče nevracejí falešně pozitivní odpovědi
- Pohled na celý svazek bez kopírování: `PackView` nabízí čtení dle pořadového čísla a sekvencí validující iterátor
- Deterministické plánování obnovy: `CompactionPicker` vybírá svazky v rámci IO rozpočtu podle stoupající míry přežití, klesajícího počtu obnovitelných bajtů a stoupajícího čísla svazku
- Implementace bez `unsafe`, podpora `no_std` + `alloc`

## Ukázka použití

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Balí malé objekty se zarovnáním na 64 bajtů.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Dotazy na celosvazkový pohled bez kopírování v paměti.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simulace jednotlivého vzdáleného čtení rozsahu na základě závěrečného bloku a indexu.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Deterministický výběr zabalených svazků k obnově a kompresi.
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

## Popis rozhraní

- `PackBuilder`: přidává malé objekty a generuje neproměnnou bajtovou sekvenci obsahující tělo, závěrečný index a závěrečný blok
- `PackTrailer`: kódování a dekódování pevného 48bajtového závěrečného bloku; validace magického čísla, verze, vyhrazených bitů, zarovnání a CRC32C
- `PackIndexRef`: pohled bez kopírování, který pouze odkazuje na závěrečný blok a závěrečný index; poskytuje `locate` a `span_at_phys`
- `PackView` a `PackIter`: pohled bez kopírování a sekvencí validující iterátor pro kompletní zabalený svazek
- `decode_needle_record`: validuje pořadové číslo, délku a CRC32C vrácené při jednotlivém vzdáleném čtení rozsahu
- `CompactionPicker`, `CompactionPolicy` a `PackStat`: bezstavový plánovač výběru svazků pro obnovu
- `Error`: enumerace chyb pro stavění, analýzu a validaci; implementuje `Display` a `core::error::Error`
