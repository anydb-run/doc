# ordkey

Orderpreserverende, bijektiv tuple-nøkkelskodingsbibliotek for lagringsmotorer, indekslag og objektmetadata. Støtter `no_std` og helt sikker Rust, og bruker [fearless_simd](https://crates.io/crates/fearless_simd) til å akselerere nullbyteskanning og bitvis inversjon.

Oppfylle injektivitet, prefiksfrihet og strengt ordentlig isomorfi; enhver tuple-konkatenasjon kan entydig og omvendt dekodes, uten heuristiske skilletegn eller gjetting ved avkorting.

## Funksjoner

- Fastbredde-avbildning av tall med total orden: dekker ulignede heltall, signerte heltall med vippet fortegn, IEEE-754-flyttall med total orden og boolske verdier, samt strengt synkende varianter via bitvis inversjon
- Variabelt lang bytesekvenskoding uten escape: stigende orden escapes `0x00` som `0x00 0xFF` og avsluttes med `0x00 0x00`; vanlig inndata uten nullbyteer medfører bare 2 ekstra byteer, mens synkende orden er den nøyaktige bitvise komplementen
- Nøyaktig prefiksovre grense: `prefix_end` og `bytes_prefix_bounds` beregner den minste gjensidig utelukkende øvre grensen; inndata som er helt `0xFF` returnerer eksplisitt `None`, noe som unngår stille omloop
- Streng spesifikasjonsdekoding: `KeyCursor` og byteavkoderen avviser avkorting, ugyldige escape-sekvenser, ugyldige boolske verdier og resterende byteer i slutten
- Null `unsafe`-implementasjon; kan kjøres i `no_std`-miljøer med `alloc`

## Brukseksempel

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Koding av sammensatt objektversjonstuple: (domenemerke, bøttenummer, objektnøkkel, synkende tidsstempel).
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

  // Beregne nøyaktig halvåpen prefiksintervall, som støtter sammenfoldning av skilletegn og hoppeskanning.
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

## Grensesnittoversikt

- `KeyEncoder`: Kjedelig tuplekoder som støtter stigende og synkende varianter av grunntyper, samt skriving av avsluttede bytestrenger og uavsluttede prefikser
- `KeySink`: Abstraksjon for koderens utdata; standardimplementasjon `Vec<u8>`
- `KeyCursor`: Sekvensiell avkoder uten bytekopiering; `finish` validerer strengt at det ikke finnes resterende byteer i slutten
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: Uavhengige funksjoner for koding og dekoding av bytefelt
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: Funksjoner for nøyaktig halvåpen prefiksovre grense, inkrementering på stedet, direkte etterfølgere og intervallberegning
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: Funksjoner for allokeringsfri koding og dekoding av fastlengde stabeltabeller
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: Hjelpefunksjoner for vektorisert byteskanning og bitvis inversjon
- `Error`: enum for kodings- og dekodefeil, implementerer `Display` og `core::error::Error`
