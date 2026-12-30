# blob_pack

Eit bibliotek for uendringbare pakka volum, retta mot objektlasting av store mengder småfiler og nøkkel-verdi-loggar, med rein sikker Rust-implementasjon og støtte for `no_std`. Kombinerer [ptr_mph](https://crates.io/crates/ptr_mph) og [eliasfano](https://crates.io/crates/eliasfano) for å byggje ein kompakt bakeinde-avlegd indeks, og sikrar integritet og null falske positive ved enkeltområde-lesing gjennom dubbel CRC32C.

Slår saman ti tusenvis av småfiler til berre-lesbare pakka volum ved justerte grenser, fjernar den massive inode-omkostninga i underliggjande filsystem og gjev ein rein statlaus volumplanner for gjenvinning ved romforstørring.

## Egenskapar

- Justert append-skriving: `PackBuilder` støttar potensjustering frå 64 byte til 64 KiB, og inkapsulerer sekvensnummer, lengd og CRC32C-kontrollheader for kvart element
- Kompakt bakeinde-avlegd indeks: gjenbrukar [ptr_mph](https://crates.io/crates/ptr_mph) minimum-perfekt hashing og [eliasfano](https://crates.io/crates/eliasfano) monotont avlegdskoding, saman med 48-byte `PackTrailer` dubbel slicing-by-8 CRC32C-verifisering
- Null falske positive ved enkeltområde-lesing: `PackIndexRef::locate` og vektorisert batch-grensesnitt `locate_batch` gir kandidate områdelesingsintervall på konstant tid, medan `decode_needle_record` strengt verifiserer sekvensnummer, lengd og CRC32C; ikkje-eksisterande nøklar gir ingen falske positive
- Kopi-laus heil-volum-utsikt: `PackView` gir lesing etter sekvensnummer og rekkefølgekontroll-iterator
- Bestemt gjenvinningsplanner: `CompactionPicker` vel volum innanfor IO-budget etter aukande overlevingsrate, avtakande gjenviningsbyte og aukande volumnummer
- Null `unsafe`-implementasjon, støttar `no_std` pluss `alloc`

## Brukdemo

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Pakk små objekt med 64-byte-justering.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Kopi-laus heil-volum-utsiktssøk i minne.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simuler fjernt enkeltområde-lesing basert på bakklokke og indeks.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Bestemt val av pakka volum som skal gjenvinast og komprimerast.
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

## Grensesnittskildring

- `PackBuilder`: legg til små objekt og genererer ein uendringbar byte-sekvens som inneheld hovudstoff, bakeinde-avlegd indeks og bakklokke
- `PackTrailer`: koding og avkoding av 48-byte fast bakklokke, verifiserer magisk tal, versjon, reserverte bitar, justering og CRC32C
- `PackIndexRef`: kopi-laus utsikt som berre lener seg på bakklokke og bakeinde-avlegd indeks, gjev `locate` og `span_at_phys`
- `PackView` og `PackIter`: kopi-laus utsikt av komplett pakka volum og rekkefølgekontroll-iterator
- `decode_needle_record`: verifiserer sekvensnummer, lengd og CRC32C returnert frå ei enkelt fjernområde-lesing
- `CompactionPicker`, `CompactionPolicy` og `PackStat`: statlaus volumval-planner for gjenvinning
- `Error`: feilenumerasjon for byggjing, parsing og verifisering, implementerer `Display` og `core::error::Error`
