# blob_pack

Leabharlann tomail pacáilte neamhathraitheach do stóráil oibiacht miasán beaga agus do loighneacha eochair-luacha, tionscnamh sláinte iomlán Rust a thacaíonn le `no_std`. Comhcheanglaíonn [ptr_mph](https://crates.io/crates/ptr_mph) agus [eliasfano](https://crates.io/crates/eliasfano) chun cúl-innéacs compact a thógáil, agus cinntíonn dúbailt CRC32C iomláine léamh raon aonair agus nialas mí-thortha.

Chomhcheanglaíonn miotóin miasán beaga ar theorainneacha líniúil ina scrolaigh pacáilte inléite amháin, a éalaíonn cosc na n'inode mhór ón gcóras comhadh bunúsach, agus a sholáthraíonn planálaí roghaithe tomaid athfhorlacha gan stádas ar mhaidh méadú spáis.

## Gnéithe

- Scríobh leasaithe líniúil: tacaíonn `PackBuilder` le líniú cumhachtaí ó 64 bhiyt go 64 KiB, agus cuimsíonn gach earnán a uimhir, a fhad agus ceann CRC32C seiceála
- Cúl-innéacs compact: athúsáidh easaíocht mhínseach iomlán [ptr_mph](https://crates.io/crates/ptr_mph) agus codach monatóineach léimíneach [eliasfano](https://crates.io/crates/eliasfano), i gcomhar le `PackTrailer` 48 bhiyt le seiceáil dúbailte slicing-by-8 CRC32C
- Léamh raon aonair gan mí-thortha: tugann `PackIndexRef::locate` agus an chéim bhalbhach veicteara `locate_batch` eangach léamh raon i réimse tairisigh, déanann `decode_needle_record` seiceáil mhír na huimhreacha, na faide agus an CRC32C, agus ní fhilleann eochracha nach bhfuil ann ar aghaidh le mí-thortha
- Réamhscáil tomaid iomlán gan chóipeáil: soláthraíonn `PackView` léamh de réir uimhreacha agus iomarcaire seiceála seichimh
- Pleanáil athfhorlacha athbhreithnithe: roghnaíonn `CompactionPicker` tomail isteach sa bhuidéad IO de réir ráta beatha i seicheamh ardaithe, báith in-athfhorlacha i seicheamh íslite, agus uimhreacha tomaid i seicheamh ardaithe
- Tionscnamh gan aon `unsafe`, tacaíonn le `no_std` agus `alloc`

## Taispeántas úsáide

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Pacáil oibiacht beaga le líniú 64 bhiyt.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Ainmhnú ar réamhscáil tomaid iomlán sa chuimhne gan chóipeáil.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simiúch léamh raon aonair iomráiteach bunaithe ar an gceann agus ar an innéacs.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Roghnaíocht athbhreithnitheach tomail pacáilte atá á nglacadh chomhthéadh.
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

## Míniú ar an gcomhéide

- `PackBuilder`: cuimsíonn oibiacht beaga agus gineann seicheamh bithe neamhathraitheach a chuirfidh an ábhar, an cúl-innéacs agus an ceann sa áireamh
- `PackTrailer`: codach agus dhíchódach an cheann sheasmhaigh 48 bhiyt, seiceáil an uimhir mhagaice, an leagan, na bithe gléasta, an líniú agus an CRC32C
- `PackIndexRef`: réamhscáil gan chóipeáil a bhaineann le ceann agus cúl-innéacs amháin, soláthraíonn `locate` agus `span_at_phys`
- `PackView` agus `PackIter`: réamhscáil gan chóipeáil agus iomarcaire seiceála seichimh do thomail pacáilte iomlán
- `decode_needle_record`: seiceáil uimhir, fad agus CRC32C a fhilltear ó léamh raon iomráiteach aonair
- `CompactionPicker`, `CompactionPolicy` agus `PackStat`: planálaí roghaithe tomaid athfhorlacha gan stádas
- `Error`: eanamaid earráidí tógála, parsaithe agus seiceála, curtha i bhfeidhm `Display` agus `core::error::Error`
