# blob_pack

Een bibliotheek van onveranderlijke ingepakte volumes voor objectopslag en key-value-logboeken met massaal kleine bestanden, geïmplementeerd in pure safe Rust met `no_std`-ondersteuning. Combineert [ptr_mph](https://crates.io/crates/ptr_mph) en [eliasfano](https://crates.io/crates/eliasfano) tot een compacte trailerindex en garandeert via dubbele CRC32C de integriteit en nul valse positieven van een enkele range-lees.

Mergt tienduizenden kleine bestanden tot lees-alleen ingepakte volumes op uitlijningsgrenzen, elimineert de massale inode-overhead van het onderliggende bestandssysteem en biedt een puur stateless hergebruik-volumenplanner op basis van space amplification.

## Kenmerken

- Uitgelijnde toevoegschrijving: `PackBuilder` ondersteunt machts-van-twee-uitlijning van 64 bytes tot 64 KiB en verpakt per item een volgnummer, lengte en CRC32C-controlekop
- Compacte trailerindex: hergebruikt de minimale perfecte hashing van [ptr_mph](https://crates.io/crates/ptr_mph) en de monotoon offset-codering van [eliasfano](https://crates.io/crates/eliasfano), in combinatie met een 48-byte `PackTrailer` en dubbele slicing-by-8 CRC32C-verificatie
- Nul valse positieven bij een enkele range-lees: `PackIndexRef::locate` en de gevectoriseerde batch-interface `locate_batch` leveren in constante tijd kandidaat-range-leesintervallen; `decode_needle_record` valideert strikt het volgnummer, de lengte en CRC32C, en niet-bestaande sleppelen leveren geen valse positieven op
- Zero-copy volvolume-weergave: `PackView` biedt lezing per volgnummer en een volgordevaliderende iterator
- Deterministische hergebruikplanning: `CompactionPicker` selecteert volumes binnen de IO-budget op overlevingsratio oplopend, herwinbare bytes aflopend en volumenummer oplopend
- Nul `unsafe`-implementatie, ondersteunt `no_std` plus `alloc`

## Gebruiksdemo

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Kleine objecten uitgelijnd op 64 bytes inpakken.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Zero-copy geheugenvolvolume-weergave voor query's.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simuleer een enkele verre range-lees op basis van de trailer en de index.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Deterministieke selectie van ingepakte volumes voor hergebruik-compactie.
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

## Interfacebeschrijving

- `PackBuilder`: voegt kleine objecten toe en genereert een onveranderlijke bytesequentie met inhoud, trailerindex en trailerblock
- `PackTrailer`: codering en decodering van het vaste 48-byte trailerblock, verificatie van magische nummers, versie, gereserveerde bits, uitlijning en CRC32C
- `PackIndexRef`: zero-copy-weergave die uitsluitend de trailer en de trailerindex leent, biedt `locate` en `span_at_phys`
- `PackView` en `PackIter`: zero-copy-weergave en volgordevaliderende iterator voor een volledig ingepakt volume
- `decode_needle_record`: valideert het volgnummer, de lengte en CRC32C van een enkele verre range-lees-antwoord
- `CompactionPicker`, `CompactionPolicy` en `PackStat`: stateless hergebruik-volumeselectieplanner
- `Error`: enum van bouw-, parseer- en verificatiefouten, implementeert `Display` en `core::error::Error`
