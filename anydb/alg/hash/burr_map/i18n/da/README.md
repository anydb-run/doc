# burr_map

Implementering af Bumped Ribbon Retrieval (BuRR) til statisk, skrivebeskyttet nøgle-værdi-mapping. Understøtter lagring af værdier med vilkårlig bitbredde (1 til 64 bit), pladsforbrug tæt på informationsteoretisk nedre grænse, zero-copy-visninger uden krav til justering samt båndbaserede GF(2)-vektorielle prikproduktforespørgsler baseret på `fearless_simd`.

${ ./bench.md }

## Funktioner

- Ren `no_std` + `alloc`-implementering uden `unsafe`-kode
- Anvender et flerlags båndbaseret lineært system med bucket-overflow-tærskel (bump threshold), hvor efterfølgende poster placeres i et sorteret præcist fallback-område, hvilket sikrer vellykket opbygning af en sæt af unikke nøgler
- Indskrevne værdier afkortes automatisk med en maske svarende til bitbredden; forespørgsler efter en ikke-registreret nøgle returnerer en vilkårlig værdi med samme bitbredde
- Strengt versionsbaseret serialiseringsformat, som ved afkodning validerer det magiske tal, version, bitbredde, layout, fyldningsbit og efterfølgende redundans fuldt ud; understøtter zero-copy-lån af byte-segmenter med vilkårlig justering
- Til almindelige bytejusterede bitbredder (8, 16, 32 og 64 bit) leveres forgreningsfrie SIMD-prikprodukter samt firevejsinterleavede batchforespørgsler; i `no_std`-miljøer falles der tilbage til benchmarkvektorer på kompileringsniveau

## Brugsdemo

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Opbyg en statisk, skrivebeskyttet mapping med 8-bit værdibredde
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Lån direkte en zero-copy-visning efter serialisering og udfør forespørgsler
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

## Grænsefladebeskrivelse

### BurrMap

- `from_pairs`: Opbygger en mapping fra forhashede `(hash, val)`-par og afviser duplikerede hashværdier samt bitbredder uden for intervallet
- `from_key_vals`: Opbygger en mapping ved at hash'e byte-nøgler med `ihash::hash64`
- `get_hash` / `get_key`: Forespørgsler efter en enkelt nøgle
- `get_batch`: Batchforespørgsler med hashværdier; skriver det fælles præfiks af input- og output-segmenter
- `len` / `is_empty` / `bits`: Returnerer antallet af nøgler, om mappingen er tom samt værdiernes bitbredde
- `bytes` / `overhead_ratio`: Returnerer det samlede antal serialiserede bytes samt andelen af ekstra plads i forhold til den ideelle nedre grænse
- `to_bytes` / `from_bytes`: Kodning og afkodning af et binært format med streng validering
- `as_ref`: Låner mappingen som en zero-copy-visning af typen `BurrMapRef`

### BurrMapRef

- `from_bytes`: Validerer og låner et byte-segment uden heap-allokering, uden krav til justering
- `get_hash` / `get_key` / `get_batch`: Forespørgselsgrænseflader identiske med `BurrMap`
- `len` / `is_empty` / `bits`: Returnerer antallet af nøgler, om mappingen er tom samt værdiernes bitbredde

### Error

- `DuplicateKey`: Indtastningen indeholder duplikerede nøglehashværdier
- `InvalidBits`: Værdiens bitbredde ligger ikke inden for `1..=64`
- `InvalidFormat`: Det magiske tal, versionen, reserverede flag, fyldningsbit eller efterfølgende bytes er ugyldige
- `Truncated`: Indtastningsbufferen slutter for tidligt
- `InvalidLayout`: Betingelserne for hoveddelen, lagparametrene eller fallback-området er overtrådt

## Relaterede afhængigheder

- [ihash](https://crates.io/crates/ihash): Deterministisk, hurtig 64-bit ikke-kryptografisk hashing
- [fearless_simd](https://crates.io/crates/fearless_simd): Platformsoverskridende SIMD-abstraktion uden `unsafe`
