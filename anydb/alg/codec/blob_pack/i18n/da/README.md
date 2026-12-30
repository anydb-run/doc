# blob_pack

Uforanderligt pakkevolumbibliotek til objektgemmesteder med mange små filer og nøgle/værdi-logfiler, implementeret i ren sikker Rust med `no_std`-support. Kombinerer [ptr_mph](https://crates.io/crates/ptr_mph) og [eliasfano](https://crates.io/crates/eliasfano) til at opbygge et kompakt slutindeks og garanterer integritet samt nulle falsk positive ved enkelt interval-læsning gennem dobbelt CRC32C.

Slår tusindvis af små filer sammen til uforanderlige pakkevolummer langs justeringsgrænser, eliminerer de store inode-omkostninger i det underliggende filsystem og tilbyder en fuldstændig tilstandsløs volumplanlægger til genvinding ved rumforstærkning.

## Funktioner

- Justeret append-skrivning: `PackBuilder` understøtter justering til potens
- Kompakt trailer-placeret indeks: Genbruger [ptr_mph](https://crates.io/crates/ptr_mph) minimal perfekt hashing og [eliasfano](https://crates.io/crates/eliasfano) monotone offset-kodning, kombineret med 48 bytes `PackTrailer` dobbelt slicing-by-8 CRC32C-verifikation
- Enkeltrange-læsning med nul falske positive: `PackIndexRef::locate` og det vektoriserede batch-grænseflade `locate_batch` returnerer kandidat-rangelæseintervaller i konstant tid, `decode_needle_record` validerer strengt nummer, længde og CRC32C, ikke-eksisterende nøgler returneres ikke som falske positive
- Zero-copy fuldvolum-view: `PackView` tilbyder nummerbaseret læsning og sekventiel validerende iterator
- Deterministisk reclaim-planlægning: `CompactionPicker` vælger volumener inden for IO-budgetet baseret på stigende overlevelsesrate, faldende reclaimerbare bytes og stigende volumennummer
- Nul `unsafe`-implementation, understøtter `no_std` med `alloc`

## Brugsdemo

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Pakker små objekter med 64-bytes alignment.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Zero-copy fuldvolum-view-query i hukommelse.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simulerer fjernt enkelt rangedlæsning baseret på trailer og indeks.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Deterministisk valg af pakkede volumener til reclaim-komprimering.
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

## Grænsefladeskema

- `PackBuilder`: Tilføjer små objekter og genererer en immutabel byte-sekvens indeholdende brødtekst, trailer-placeret indeks og trailer
- `PackTrailer`: 48 bytes fast trailer-encoder/decoder, validerer magisk tal, version, reserverede bits, alignment og CRC32C
- `PackIndexRef`: Zero-copy view der kun refererer til trailer og trailer-placeret indeks, tilbyder `locate` og `span_at_phys`
- `PackView` og `PackIter`: Zero-copy view af fuldt pakket volumen og sekventiel validerende iterator
- `decode_needle_record`: Validerer nummer, længde og CRC32C for enkelt fjernt rangedlæsningssvar
- `CompactionPicker`, `CompactionPolicy` og `PackStat`: Stateless reclaim- og volumenplanlægger
- `Error`: Fejl-enum for byggeri, parsing og validering, implementerer `Display` og `core::error::Error`
