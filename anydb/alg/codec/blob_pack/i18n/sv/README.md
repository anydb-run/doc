# blob_pack

Oföränderligt paketeringsvolymbibliotek för objektlagring av massor med små filer och nyckel–värdesloggning, implementerat i ren säker Rust med stöd för `no_std`. Kombinera [ptr_mph](https://crates.io/crates/ptr_mph) och [eliasfano](https://crates.io/crates/eliasfano) för att bygga kompakta trailerindex, och garantera integritet samt noll falska positiva vid enskilda ranged reads via dubbel CRC32C.

Konsolidera tiotusentals små filer till läsbundna paketerade volymer vid justeringsgränser, eliminera massiva inode-kostnader från underliggande filsystem, och tillhandahålla en helt statlös planerare för volymval vid återvinning med utrymesamplifiering.

## Egenskaper

- Justerad append-skrivning: `PackBuilder` stöder justering till potens av två från 64 byte till 64 KiB och kapslar in varje post med nummer, längd och CRC32C-verifieringshuvud
- Kompakt trailerindex: återanvänd [ptr_mph](https://crates.io/crates/ptr_mph) minimalt perfekt hash och [eliasfano](https://crates.io/crates/eliasfano) monotont offset-kodning, kombinerat med 48-bytes `PackTrailer` och dubbel slicing-by-8 CRC32C-verifiering
- Noll falska positiva vid enskild ranged read: `PackIndexRef::locate` och vektoriserat batch-gränssnitt `locate_batch` ger kandidatintervall för ranged reads i konstant tid; `decode_needle_record` verifierar strikt nummer, längd och CRC32C – ej existerande nycklar returnerar inte falska positiva
- Nollkopi helvolymvy: `PackView` tillhandahåller läsläsning efter ID och sekventiell verifieringsitererare
- Deterministisk återvinningsplanering: `CompactionPicker` väljer volymer inom IO-budget enligt stigande överlevnadsgrad, fallande återvinnbara bytes och stigande volymnummer
- Noll `unsafe`-implementation, stöd för `no_std` med `alloc`

## Användningsexempel

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Paketera små objekt med 64-bytes justering.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Nollkopi minnesbaserad helvolymvy-fråga.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simulera fjärränd enskild ranged read baserat på trailerblock och index.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Deterministiskt välja paketerade volymer för återvinningskomprimering.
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

## Gränssnittsförklaring

- `PackBuilder`: appenda små objekt och generera en oföränderlig bytesekvens med innehåll, trailerindex och trailerblock
- `PackTrailer`: kodning/avkodning av 48-bytes fixat trailerblock, verifierar magiskt nummer, version, reserverade bitar, justering och CRC32C
- `PackIndexRef`: nollkopi vy som endast låner trailerblock och trailerindex, tillhandahåller `locate` och `span_at_phys`
- `PackView` och `PackIter`: nollkopi vy och sekventiell verifieringsitererare för komplett paketerad volym
- `decode_needle_record`: verifierar nummer, längd och CRC32C returnerade av enskild fjärränd ranged read
- `CompactionPicker`, `CompactionPolicy` och `PackStat`: statlös planerare för volymval till återvinning
- `Error`: felsamling för bygge, parsning och verifiering, implementerar `Display` och `core::error::Error`
