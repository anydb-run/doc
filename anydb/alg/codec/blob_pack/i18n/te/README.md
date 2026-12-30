# blob_pack

వల్యం చిన్న ఫైల్ ఆబ్జెక్ట్ స్టోరేజీ మరియు కీ-వ్యాల్యు లాగ్‌ల కోసం అమరియము ప్యాక్డ్ వాల్యూమ్ లైబ్రరీ, పూర్తి భద్రతా Rust అమలు మరియు `no_std` మద్దతు. [ptr_mph](https://crates.io/crates/ptr_mph) మరియు [eliasfano](https://crates.io/crates/eliasfano) కలయికతో సాంద్ర తుది ఇండెక్స్‌ను నిర్మించి, ద్వి CRC32C ద్వారా ఏక రేంజ్ రీడ్ యొక్క అమూల్యతను మరియు తప్పుల శూన్యతను హామీ ఇస్తుంది.

వల్యం చిన్న ఫైల్‌లను అలైన్‌మెంట్ బార్డర్‌లకు అనుగుణంగా రీడ్-ఆన్లీ ప్యాక్డ్ వాల్యూమ్‌లుగా కలిపి, బేస్ ఫైల్ సిస్టమ్‌లో వల్యం ఇనోడె ఖర్చును తొలగించడం, పూర్తి స్థితి-రహిత స్పేస్ అంప్లిఫికేషన్ రికవరీ వాల్యూమ్ ప్లానర్‌ను అందించడం.

## ఫీచర్లు

- అలైన్డ్ అప్‌పెండ్ రైట్: `PackBuilder` 64 బైట్లు నుండి 64 KiB వరకు పవర్-ఆఫ్-ట్వో అలైన్‌మెంట్‌ను మద్దతించి, ప్రతి ఎంట్రీకు సంఖ్య, పొడవు మరియు CRC32C వాలిడేషన్ హెడర్‌ను క్షణకంగా ప్యాక్ చేస్తుంది
- సాంద్ర తుది ఇండెక్స్: [ptr_mph](https://crates.io/crates/ptr_mph) మినిమం పర్ఫెక్ట్ హాష్ మరియు [eliasfano](https://crates.io/crates/eliasfano) మోనోటోనిక్ ఆఫ్సెట్ ఎంకోడింగ్‌ను రీయూస్ చేసి, 48 బైట్ `PackTrailer` ద్వి slicing-by-8 CRC32C వాలిడేషన్‌తో సమర్పిస్తుంది
- ఏక రేంజ్ రీడ్ తప్పుల శూన్యత: `PackIndexRef::locate` మరియు వ్యాక్యువల్ బ్యాచ్ ఇంటర్‌ఫేస్ `locate_batch` స్థిర సమయంలో వాత్య రేంజ్ రీడ్ అంతరాల్ని ఇస్తాయి, `decode_needle_record` సంఖ్య, పొడవు మరియు CRC32C‌ను తీవ్రంగా ధృవీకరించి, లేని కీలు తప్పుడు పాజిటివ్‌ను సమర్పించవు
- శూన్య-కాపీ ఫుల్-వాల్యూమ్ వ్యూ: `PackView` సంఖ్యా ఆధారిత రీడింగ్ మరియు క్రమానుగుణ వాలిడేషన్ ఇటరేటర్‌ను అందిస్తుంది
- డిటర్మినిస్టిక్ రికవరీ ప్లానింగ్: `CompactionPicker` సర్వైవల్ రేట్ యోగ్యత, రికవరబుల్ బైట్లు తగ్గే క్రమం, వాల్యూమ్ సంఖ్య యోగ్యతల ఆధారంగా IO బ్యూడ్జెట్ లోపల వాల్యూమ్‌లను ఎంపిక చేస్తుంది
- శూన్య `unsafe` అమలు, `no_std` + `alloc` మద్దతు

## ఉపయోగం ప్రదర్శన

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 బైట్ అలైన్‌మెంట్‌తో చిన్న ఆబ్జెక్ట్‌లను ప్యాక్ చేయడం.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // మెమరీలో శూన్య-కాపీ ఫుల్-వాల్యూమ్ వ్యూ విచారణ.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // తుది బ్లాక్ మరియు ఇండెక్స్ ఆధారంగా దూరంగా ఏక రేంజ్ రీడ్ సైమ్యులేషన్.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // రికవరీ కోసం ప్యాక్డ్ వాల్యూమ్‌లను డిటర్మినిస్టిక్‌గా ఎంపిక చేయడం.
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

## ఇంటర్‌ఫేస్ వివరణ

- `PackBuilder`: చిన్న ఆబ్జెక్ట్‌లను అప్‌పెండ్ చేసి, బాడీ, తుది ఇండెక్స్ మరియు తుది బ్లాక్‌లను కలిగి ఉన్న అమరియము బైట్ శ్రేణిని ఉత్పత్తి చేస్తుంది
- `PackTrailer`: 48 బైట్ స్థిర తుది బ్లాక్ ఎంకోడ్/డికోడ్, మ్యాగిక్ నంబర్, వెర్షన్, రిజర్వ్ బిట్‌లు, అలైన్‌మెంట్ మరియు CRC32C ధృవీకరణ
- `PackIndexRef`: తుది బ్లాక్ మరియు తుది ఇండెక్స్‌ను మాత్రమే బ్రో చేసే శూన్య-కాపీ వ్యూ, `locate` మరియు `span_at_phys` అందిస్తుంది
- `PackView` మరియు `PackIter`: పూర్తి ప్యాక్డ్ వాల్యూమ్ శూన్య-కాపీ వ్యూ మరియు క్రమానుగుణ వాలిడేషన్ ఇటరేటర్
- `decode_needle_record`: ఏక దూర రేంజ్ రీడ్ సమాధానంలోని సంఖ్య, పొడవు మరియు CRC32C ధృవీకరణ
- `CompactionPicker`, `CompactionPolicy` మరియు `PackStat`: స్థితి-రహిత రికవరీ వాల్యూమ్ ప్లానర్
- `Error`: బిల్డ్, పార్స్ మరియు వాలిడేషన్ తప్పుల ఎండమ్, `Display` మరియు `core::error::Error` అమలు
