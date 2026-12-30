# ordkey

Ordebehoudende bi-jectiewe tuple-sleutelkodeerbibliotheek vir stoor-enjins, indekslae en objekmetagegewens, met ondersteuning vir `no_std` en suiwer veilige Rust; versnel nul-baieskandering en bitgewyse inversie met behulp van [fearless_simd](https://crates.io/crates/fearless_simd).

Voldoen aan injektiviteit, geen-prefix-eienskap en streng ordebehoudende isomorfisme; enige tuple-konkatenasie kan uniek en omkeerbaar ontsleutel word, sonder heuristiese skeidertekens of afkapgingsopsies.

## Kenmerke

- Vasgebreedte-getalvolgorde-afbeelding: dek ongetekende heelgetalle, tekenomgekeerde getekende heelgetalle, IEEE-754-volvolgorde-dryfpuntgetalle en booleaanse waardes, met terselfdertyd ondersteuning vir streng dalende variante wat bitgewyse inversie gebruik
- Varylengte-baiekodering met nul-ontsnapping: in stygende volgorde word `0x00` na `0x00 0xFF` oorgeskakel en met `0x00 0x00` afgesluit; gewone invoer sonder nul-baie voeg slegs 2 baie by, terwyl die dalende variant presies die bitgewyse komplement daarvan is
- Presiese voorvoegsel-bogrens: `prefix_end` en `bytes_prefix_bounds` bereken die kleinste wedersyds uitsluitende bogrens; invoer wat volledig uit `0xFF` bestaan, gee uitdruklik `None` terug om stil oorkanteling te voorkom
- Straang normatiewe ontsleuteling: `KeyCursor` en die baies-ontsleutelwerper verwerp afkapping, ongeldige oorskrywing, ongeldige booleaanse waardes en oorblywende skoonbaie
- 'n Implementering sonder enige `unsafe`, wat in `no_std`-omgewings met `alloc` kan loop

## Gebruiksdemonstrasie

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Kodeer 'n saamgestelde objekversie-tuple: (domeinetiket, emmernommer, objek-sleutel, dalende tydstempel).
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

  // Bereken die presiese halfopen voorvoegselinterval om skeidertekensamevouing en sprongskandering te ondersteun.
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

## Oortrekkingsbeskrywing

- `KeyEncoder`: 'n kettingbare tuple-kodeerder wat stygende en dalende variante van basistipes, asook die skryf van afgeslote byte-reekse en onafgeslote voorvoegsels, ondersteun
- `KeySink`: 'n abstraksie vir die kodeerder se uitvoer; die standaardimplementering gebruik `Vec<u8>`
- `KeyCursor`: 'n nul-kopie-ordelike ontsleutelwerper waarvan `finish` streng verifieer dat geen oorblywende skoonbaie agterbly nie
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: onafhanklike funksies vir die kodering en ontsleuteling van bytevelde
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: funksies vir die berekening van presiese halfopen voorvoegsel-bogrense, plaaslike inkrementering, die direkte opvolger en intervale
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: nul-toewysingsfunksies vir die kodering en ontsleuteling van gestapelde lyste met vaste lengte
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: hulpfunksies vir vektoriseerde baieskandering en bitgewyse inversie
- `Error`: 'n opsommingtipe vir koderings- en ontsleutelingsfoute wat `Display` en `core::error::Error` implementeer
