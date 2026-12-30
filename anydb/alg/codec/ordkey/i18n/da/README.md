# ordkey

Bibliotek til bijektiv, rækkefølgsbevarende tuple-nøglekodning, designet til lagringsmotorer, indekslag og objektmetadata. Understøtter `no_std` og ren sikker Rust og bruger [fearless_simd](https://crates.io/crates/fearless_simd) til at accelerere scanning af nulle-bytes og bitvis inversion.

Opfylder injektivitet, præfiksfrihed og streng rækkefølgsbevarende isomorfi; ethvert tuple-sammensat resultat kan entydigt og omvendt afkodes, uden heuristiske skilletegn eller gæt om afkortning.

## Funktioner

- Fastbredde-afbildning af numeriske totalordninger: dækker ulignede heltal, signede heltal med invertet fortegnbit, IEEE-754-totalordnede flydende tal og booleske værdier samt en strengt faldende variant med bitvis inversion
- Variabelt lang bytekodning uden nulle-byte-escape: i stigende orden escapes `0x00` som `0x00 0xFF` og afsluttes med `0x00 0x00`; almindelig indgang uden nulle-bytes medfører kun 2 bytes ekstra, mens den faldende variant er dens præcise bitvis komplement
- Præcis øvre grænse for præfikser: `prefix_end` og `bytes_prefix_bounds` beregner den mindste gensidigt udelukkende øvre grænse; ved input udelukkende bestående af `0xFF` returneres eksplicit `None` for at undgå stille wraparound
- Strengt standardiseret afkodning: `KeyCursor` og byteafkoderen afviser afklipning, ugyldige escape-sekvenser, ugyldige booleske værdier og uskårne bytes i slutningen
- Implementering uden `unsafe`, kan køre i et `no_std`-miljø med `alloc`

## Demonstrativ brug

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Kodning af komplekse objekters versionstuple: (domænetag, bøtte-ID, objektnøgle, tidsstempel i faldende rækkefølge).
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

  // Beregning af præcise halvåbne præfiksområder, der understøtter foldning af skilletegn og hoppevisning.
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

## Interfacebeskrivelse

- `KeyEncoder`: Kædebar tuplekoder, der understøtter stignings- og faldende varianter for grundtyper samt skrivning af afsluttede bytestrenge og uafsluttede præfikser
- `KeySink`: Abstraktion for kodernes output; standardimplementeringen er `Vec<u8>`
- `KeyCursor`: Nul-kopierings sekventiel afkoder; `finish` validerer strengt, at der ikke er resterende bytes i slutningen
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: Uafhængige kodnings- og afkodningsfunktioner for bytefelter
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: Funktioner til præcise halvåbne præfiksovergrænser, inkrementering på stedet, direkte efterfølgere og intervalberegning
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: Nul-allokerende kodnings- og afkodningsfunktioner til stabeltabeller med fast længde
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: Vektoriserede hjælpefunktioner til bytesøgning og bitvis inversion
- `Error`: Fejl-enum for kodning og afkodning, implementerer `Display` og `core::error::Error`
