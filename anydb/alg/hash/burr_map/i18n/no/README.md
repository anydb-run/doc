# burr_map

Implementasjon av Bumped Ribbon Retrieval (BuRR) for statiske, bare-lesende nøkkel-verdi-mappinger. Støtter vilkårlig bitbredde (1–64 bit) for verdilagring, plassforbruk nær den informasjonsteoretiske nedre grensen, nullkopierte visninger uten justeringskrav, samt båndbaserte GF(2)-vektorielle skalarproduktspørringer basert på `fearless_simd`.

${ ./bench.md }

## Funksjoner

- Ren `no_std` + `alloc`-implementasjon uten `unsafe`-kode
- Bruker et flerlags båndbasert lineært system med et overflytterskel for bøtter (bump threshold). Slutelementer plasseres i et ordnet presisstilbakeslagsområde, noe som sikrer at den unike nøkkelsamlingen bygges opp vellykket.
- Skrevne verdier avkortes automatisk med en bitbreddemaske. Ved spørring av nøkler som ikke er registrert, returneres en vilkårlig verdi med samme bitbredde.
- Et strengt versjonsmerket serialiseringsformat som ved avkoding fullt ut validerer magisk tall, versjon, bitbredde, layout, fyllingsbitar og slutredundans. Støtter nullkopiert lån av byte-snitt med vilkårlig justering.
- Tilbyr forgreningsfrie SIMD-skalarprodukter og firevegsinterleverte batchspørringer for vanlige bytejusterte bitbredder (8, 16, 32 og 64 bit). I `no_std`-miljøer slås det ned til kompileringsnivåets referansevektorer.

## Bruksempel

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Bygg en statisk bare-lesende mapping med 8-biters verdibredde
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Lån visningen direkte som nullkopiert oversikt etter serialisering for å utføre spørringer
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Grensesnittbeskrivelse

### BurrMap

- `from_pairs`: Bygger en mapping fra forhåshasede `(hash, val)`-par. Avviser dupliserte hashverdier og bitbredder utenfor området.
- `from_key_vals`: Bygger en mapping ved å hash byte-nøkler med `ihash::hash64`.
- `get_hash` / `get_key`: Spørring etter én nøkkel.
- `get_batch`: Batch-spørring med hashverdier. Skriver den felles prefiksen til inndata- og utdataskivene.
- `len` / `is_empty` / `bits`: Returnerer antall nøkler, om mappingen er tom, og verdibredden.
- `bytes` / `overhead_ratio`: Returnerer antall byte i den fullstendige serialiseringen og andelen ekstra plass i forhold til den ideelle nedre grensen.
- `to_bytes` / `from_bytes`: Koding og avkoding av et strengt validert binært format.
- `as_ref`: Låner mappingen som nullkopert visningstypen `BurrMapRef`.

### BurrMapRef

- `from_bytes`: Validerer uten heap-allokering og låner byte-snittet. Ingen krav til justering.
- `get_hash` / `get_key` / `get_batch`: Spørringsgrensesnitt som er identisk med `BurrMap`.
- `len` / `is_empty` / `bits`: Returnerer antall nøkler, om mappingen er tom, og verdibredden.

### Error

- `DuplicateKey`: Inndataene inneholder dupliserte nøkkelhasher.
- `InvalidBits`: Verdibredden ligger ikke innenfor `1..=64`.
- `InvalidFormat`: Magisk tall, versjon, reserverte flagg, fyllingsbitar eller sluttbyteer er ugyldige.
- `Truncated`: Inndata-bufferten slutter før den er fullstendig.
- `InvalidLayout`: Begrensningene for hodet, lagparametrene eller tilbakeslagsområdet er brutt.

## Relaterte avhengigheter

- [ihash](https://crates.io/crates/ihash): Deterministisk, rask 64-biters ikke-kryptografisk hashing
- [fearless_simd](https://crates.io/crates/fearless_simd): Plattformuavhengig SIMD-abstraksjon uten `unsafe`-kode
