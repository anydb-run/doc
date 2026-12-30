# blob_pack

Bibliotekë e volumeve të pakuar të palosshme për magazinim objektash me shumë skedarë të vegjël dhe regjistra çelës–vlerë, implementim i pastër i sigurtë në Rust me mbështetje `no_std`. Kombinon [ptr_mph](https://crates.io/crates/ptr_mph) dhe [eliasfano](https://crates.io/crates/eliasfano) për të ndërtuar një tregues kompakt fundor dhe, përmes CRC32C të dyfishtë, garanton integritetin si edhe mungesën e fals-pozitivëve në çdo lexim me një interval.

Merr mijëra skedarë të vegjël dhe i integron sipas kufinjve të përputhur në volume të pakuar me vetëm-lexim, duke eliminuar koston e inode-ve të numëruar në sistemin nën-skedarësh, dhe ofron një planifikues të pastër pa gjendje për rikuperim të amplifikimit të hapësirës.

## Karakteristika

- Shkrim shtesë i përputhur: `PackBuilder` mbështet përputhje me fuqi të dy nga 64 bajte deri në 64 KiB, duke mbështjellë secilën regjistër me numër, gjatësi dhe kokë verifikuese CRC32C
- Tregues kompakt fundor: Rikthen [ptr_mph](https://crates.io/crates/ptr_mph) me hash minimal perfekt dhe [eliasfano](https://crates.io/crates/eliasfano) me kodim monotone të zhvendosjeve, i shoqëruar nga `PackTrailer` 48 bajte me CRC32C të dyfishtë slicing-by-8
- Zero fals-pozitivë në lexim me një interval: `PackIndexRef::locate` dhe interfaqsi i vektorizuar `locate_batch` japin kopshtin e leximit me kohë konstante, ndërsa `decode_needle_record` verifikon rreptësisht numrin, gjatësinë dhe CRC32C-në; çelësit që nuk ekzistojnë nuk kthehen si fals-pozitivë
- Pamje me zero-kopjim e vullimit të plotë: `PackView` ofron lexim sipas numrit dhe iterues verifikues me rend
- Planifikim deterministik i rikuperimit: `CompactionPicker` zgjedh vullimet brenda buxhetit IO sipas rritjes së normës së mbijetesës, rënit e bajteve të rikuperueshëm dhe rritjes së numrit të vullimit
- Implementim me zero `unsafe`, me mbështetje `no_std` me `alloc`

## Demonstrim përdorimi

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Përputhje me 64 bajte për paketim objektash të vegjël.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Kërkim me pamje zero-kopjim të gjithë vullimit në memorie.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simulim leximi me një interval distancë bazuar në bllokun fundor dhe treguesin.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Zgjedhje deterministike e vullimeve të pakuar për rikuperim kompresimi.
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

## Shpjegim interfaqesh

- `PackBuilder`: Shton objekte të vegjël dhe gjeneron sekuencë të palosshme bajtesh që përmban trupin, treguesin fundor dhe bllokun fundor
- `PackTrailer`: Kodim/dekodim i bllokut fundor fiks 48-bajtesh; verifikon magjinë, versionin, bitet e rezervuara, përputhjen dhe CRC32C-në
- `PackIndexRef`: Pamje me zero-kopjim që merr vetëm bllokun fundor dhe treguesin fundor; ofron `locate` dhe `span_at_phys`
- `PackView` dhe `PackIter`: Pamje me zero-kopjim e vullimit të pakuar të plotë dhe iterues verifikues me rend
- `decode_needle_record`: Verifikon numrin, gjatësinë dhe CRC32C-në e kthyer nga leximi me interval distancë i vetëm
- `CompactionPicker`, `CompactionPolicy` dhe `PackStat`: Planifikues pa gjendje për zgjedhjen e vullimeve për rikuperim
- `Error`: Enumerim gabimesh për ndërtim, analizë dhe verifikim; implementon `Display` dhe `core::error::Error`
