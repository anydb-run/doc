# ordkey

Een ordetrouwe bijectieve tupel-sleutelcoderingsbibliotheek voor opslagmotoren, indexlagen en objectmetadata, die `no_std` en pure veilige Rust ondersteunt en [fearless_simd](https://crates.io/crates/fearless_simd) gebruikt om nul-bytescans en bitwijze inversies te versnellen.

Voldoet aan injectiviteit, prefixvrijheid en strikt ordetrouwe isomorfie: elke samengevoegde tupel kan uniek en omkeerbaar worden gedecodeerd, zonder heuristische scheidingstekens of truncatie-giswerk.

## Kenmerken

- Volledig ordegewijze getallen-mapping met vaste breedte: dekt ongetekende integers, getekende integers met omgekeerd tekenbit, IEEE-754-vlotpuntwaarden met totale orde en booleaanse waarden, met ondersteuning voor strikt dalende varianten met bitwijze inversie
- Variabele-lengte bytescodering zonder escape: in oplopende volgorde wordt `0x00` geëscaped als `0x00 0xFF` en de reeks beëindigd met `0x00 0x00`; invoer zonder nulbytes veroorzaakt slechts 2 extra bytes overhead, en in dalende volgorde wordt het exacte bitwijze complement gebruikt
- Precieze prefixbovengrens: `prefix_end` en `bytes_prefix_bounds` berekenen de kleinste wederzijds uitsluitende bovengrens; invoer die volledig uit `0xFF` bestaat, geeft expliciet `None` terug om stille overflow te voorkomen
- Strikte gespecificeerde decodering: `KeyCursor` en de byte-decoder weigeren truncatie, ongeldige escapes, ongeldige booleaanse waarden en ongewenste trailing bytes
- Implementatie zonder `unsafe`, uitvoerbaar in een `no_std`-omgeving met `alloc`

## Gebruiksvoorbeeld

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Codeer een versie-tupel van een samengesteld object: (domeinlabel, bucketnummer, objectsleutel, dalende tijdstempel).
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

  // Bereken een precies halfopen prefixinterval om scheidingstekenvouwing en jump-scan te ondersteunen.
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

## Interfacebeschrijving

- `KeyEncoder`: een chainable tupel-encoder die oplopende en dalende varianten voor basistypen ondersteunt, evenals het schrijven van beëindigde byte-strings en niet-beëindigde prefixes
- `KeySink`: abstractie voor encoder-uitvoer, standaardimplementatie `Vec<u8>`
- `KeyCursor`: zero-copy sequentiële decoder, `finish` verifieert strikt dat er geen resterende bytes aan het einde zijn
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: onafhankelijke coderings- en decoderingsfuncties voor bytevelden
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: functies voor een exacte halfgeopende prefix-bovengrens, in-place increment, directe opvolger en intervalberekening
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: zero-allocation coderings- en decoderingsfuncties voor vaste-lengte stack-arrays
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: hulpfuncties voor gvectoriseerde bytescanning en bitwise invertie
- `Error`: enumeratie voor coderings- en decoderingsfouten, implementeert `Display` en `core::error::Error`
