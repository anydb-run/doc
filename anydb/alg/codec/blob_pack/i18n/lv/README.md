# blob_pack

Nemainīgu iepakojuma sējumu bibliotēka, kas paredzēta objektu krātuvei ar milzīgu mazu failu skaitu un atslēgu-vērtību žurnāliem, tīri drošā Rust implementācijā ar `no_std` atbalstu. Apvienojot [ptr_mph](https://crates.io/crates/ptr_mph) un [eliasfano](https://crates.io/crates/eliasfano), tā veido kompaktu indeksu faila beigās un ar dubulto CRC32C nodrošina vienreizējas diapazona nolasīšanas integritāti un nulles viltus pozitīvos.

Apvieno tūkstošiem mazu failu atbilstoši izlīdzinājuma robežām vienā tikai lasāmā iepakojuma sējumā, novēršot pamatā esošās failu sistēmas milzīgās inode izmaksas, un nodrošina tīri bezstāvokļa sējumu atlases plānotāju telpas amplifikācijas atgūšanai.

## Iespējas

- Izlīdzināta pievienojošā rakstīšana: `PackBuilder` atbalsta divu pakāpju izlīdzinājumu no 64 baitiem līdz 64 KiB, katru ierakstu iepakojot ar numuru, garumu un CRC32C pārbaudes galveni
- Kompakts indekss faila beigās: atkārtoti izmanto [ptr_mph](https://crates.io/crates/ptr_mph) minimālo perfekto jaucēšanu un [eliasfano](https://crates.io/crates/eliasfano) monotonā nobīdes kodējumu, kopā ar 48 baitu `PackTrailer` dubulto slicing-by-8 CRC32C pārbaudi
- Vienreizējs diapazona lasījums bez viltus pozitīvajiem rezultātiem: `PackIndexRef::locate` un vektorizētais pakešu interfeiss `locate_batch` konstantā laikā sniedz kandidāta diapazona lasīšanas intervālu, `decode_needle_record` stingri pārbauda numuru, garumu un CRC32C, neesošas atslēgas neatgriež viltus pozitīvos rezultātus
- Bezkopēšanas pilna sējuma skats: `PackView` nodrošina lasīšanu pēc numura un secīgas pārbaudes iteratoru
- Deterministiska kompaktēšanas plānošana: `CompactionPicker` IO budžetā izvēlas sējumus pēc izdzīvošanas līmeņa augošā secībā, atgūstamo baitu dilstošā secībā un sējuma numura augošā secībā
- Nulles `unsafe` implementācija, atbalsta `no_std` ar `alloc`

## Lietošanas demonstrācija

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Pakot mazus objektus ar 64 baitu izlīdzinājumu。
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Pilna sējuma skatījuma vaicājums ar nulles kopēšanu atmiņā.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Attālinātas vienreizējas diapazona lasīšanas simulācija, balstoties uz astes bloku un indeksu.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Determinēta iepakojuma sējuma izvēle, kas jāatgūst un jāsaspiež.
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

## Saskarnes apraksts

- `PackBuilder`: pievieno mazus objektus un ģenerē nemainīgu baitu secību, kas satur pamattekstu, astes indeksu un astes bloku
- `PackTrailer`: 48 baitu fiksēta astes bloka kodēšana un dekodēšana, pārbauda maģisko skaitli, versiju, rezervētās daļas, izlīdzinājumu un CRC32C
- `PackIndexRef`: nulles kopēšanas skatījums, kas tikai aizņemas astes bloku un astes indeksu, piedāvā `locate` un `span_at_phys`
- `PackView` un `PackIter`: pilna iepakojuma sējuma nulles kopēšanas skatījums un secīgas pārbaudes iterators
- `decode_needle_record`: pārbauda viena attālinātas diapazona lasīšanas atgrieztā ieraksta numuru, garumu un CRC32C
- `CompactionPicker`, `CompactionPolicy` un `PackStat`: bezstāvokļa atgūšanas sējuma izvēles plānotājs
- `Error`: būvēšanas, parsēšanas un pārbaudes kļūdu uzskaitījums, realizē `Display` un `core::error::Error`
