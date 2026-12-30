# blob_pack

Bibliotek for uforanderlige pakket volum rettet mot massiv objektbasert lagring av små filer og nøkkel-verdi-løggjording, i ren trygg Rust med `no_std`-støtte. Kombinere [ptr_mph](https://crates.io/crates/ptr_mph) og [eliasfano](https://crates.io/crates/eliasfano) for en kompakt haleplassert indeks; dobbel CRC32C sikrer integritet og null falske positiver for enkeltområdelas.

Tusenvis av små filer kombineres ved justerte grenser til skrivebeskyttede pakket volum, noe som eliminerer massiv inode-overhead i det underliggende filsystemet, og det tilbys en rens tilstandsfrå planlegger for reiserbar romforstørring ved volumvalg.

## Egenskaper

- Justert append-skriving: `PackBuilder` støtter potensjustering fra 64 byte til 64 KiB og kapsler sekvensnummer, lengde og CRC32C-sjekksumhode for hver post
- Kompakt haleplassert indeks: gjenbruker [ptr_mph](https://crates.io/crates/ptr_mph) minimal perfekt hash og [eliasfano](https://crates.io/crates/eliasfano) monotont forskyvningskoding, med dobbel slicing-by-8 CRC32C-verifisering i 48-byte `PackTrailer`
- Null falske positiver ved enkeltområdelas: `PackIndexRef::locate` og vektorisert batch-grunn `locate_batch` gir kandidatintervaller for områdelas på konstant tid, og `decode_needle_record` verifiserer strengt sekvensnummer, lengde og CRC32C; ikke-eksisterende nøkler gir ikke falske positiver
- Kopifri helvolumvisning: `PackView` tilbyr lesing etter sekvensnummer og sekvensverifiserende iteratør
- Deterministisk reklamasjonsplanlegging: `CompactionPicker` velger volum innenfor IO-budsjettet, sortert på overlevelsesrate stigende, reiserbare byte synkende og volumnummer stigende
- Null `unsafe`-implementering, støtter `no_std` med `alloc`

## Bruksempele

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Pakke små objekter med 64-bytes justering.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Kopifri helvolumvisningssjekk i minne.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simulert fjernt enkeltområdelas basert på haleblokk og indeks.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Deterministisk valg av pakket volum til reiserbar kompktning.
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

## API-beskrivelse

- `PackBuilder`: Legger til små objekter og genererer en uforanderlig byte sekvens som inneholder brødtekst, haleplassert indeks og haleblokk
- `PackTrailer`: Koding og dekoding av 48-byte faste haleblokker; verifiserer magisk tall, versjon, reserverte biter, justering og CRC32C
- `PackIndexRef`: Kopifri visning som kun låner haleblokk og haleplassert indeks; tilbyr `locate` og `span_at_phys`
- `PackView` og `PackIter`: Kopifri visning av komplett pakket volum og sekvensverifiserende iteratør
- `decode_needle_record`: Verifiserer sekvensnummer, lengde og CRC32C fra enkelt fjernt områdelas-resultat
- `CompactionPicker`, `CompactionPolicy` og `PackStat`: Tilstandsfrå reiserbar volumplanlegger
- `Error`: Enum for bygge-, parsings- og verifiseringsfeil; implementerer `Display` og `core::error::Error`
