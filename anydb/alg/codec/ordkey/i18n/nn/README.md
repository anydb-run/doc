# ordkey

Bibliotek for ordningsbevarande bijektiv tupel-nøkkelkoding, retta mot lagringsemotorar, indekslag og objektmetadata. Støttar `no_std` og rein sikker Rust, og akselerer nulbyteskanning og bitvis invertering ved hjelp av [fearless_simd](https://crates.io/crates/fearless_simd).

Oppnår injektivitet, føreleggsfriheit og strengt ordningsbevarande isomorfi; vilken som helst tupel-konkatenasjon kan dekoderas entydig og reversibelt, utan heuristiske skiljeteken eller gjett på avkutt.

## Eigenskapar

- Fastbreidd totalordna numerisk mapping: dekkjer upolerte heiltal, forteiknbit-inverterte polerte heiltal, IEEE-754 totalordna flyttal og boolske verdiar, samt strengt synkrande variant med bitvis invertering
- Variabel langd byte med nul-eskepering: aukande rekkjefølgje eskaperer `0x00` til `0x00 0xFF` og avslutar med `0x00 0x00`; vanleg input utan nullbyte krev berre 2 bytes i overhead, og den synkrande varianten er det eksakte bitvisa komplementet
- Nøyaktig føreleggs-øvre grense: `prefix_end` og `bytes_prefix_bounds` reknar ut den minste eksklusive øvre grensa; input som berre inneheld `0xFF`-byte returnerer eksplisitt `None` for å unngå stille wraparound
- Strengt normert dekoding: `KeyCursor` og bytes-tekodaren avviser avkutt, ulovleg eskapering, ulovleg boolsk verdi og smussbyte i slutten
- Null `unsafe`-implementasjon, kan køyrast i `no_std`-miljø med `alloc`

## Bruksemne

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Koder ein sammensett objekt-versjonstupel: (domenetikett, bucket-nummer, objekt-nøkkel, synkrande tidsstempel).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // Reknar ut nøyaktig halvopna føreleggs-intervall, som støttar skiljetek-folding og hopperskanning.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## Interfeittskildring

- `KeyEncoder`: kjedeformt tupel-tekodar, støttar basis-typar i aukande og synkrande variantar, avslutta bytesekvensar og ikkje-avslutta føreleggs-innskriving
- `KeySink`: abstraksjon for tekodarutdata, standardimplementasjon `Vec<u8>`
- `KeyCursor`: nullkopierings sekvensdekodar, `finish` validerer strengt at ingen byte er att i slutten
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: sjølvstendige bytes-felt-tekoding- og dekodingsfunksjonar
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: nøyaktig halvopna føreleggs-øvre grense, on-place-innkast, direkte etterfølgjar og intervall-utrekning-funksjonar
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: fastlangd stakkarrays med null allokering, tekoding- og dekodingsfunksjonar
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: vektoriserte byteskanningar og bitvis inverteringshjelpefunksjonar
- `Error`: feil-enum for tekoding og dekoding, implementerer `Display` og `core::error::Error`
