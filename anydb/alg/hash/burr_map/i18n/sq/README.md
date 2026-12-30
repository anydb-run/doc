# burr_map

Implementimi Bumped Ribbon Retrieval (BuRR) për hartëzime statike vetëm-lexuese të çelës-vlerash, që mbështet ruajtje me gjerësi bitore arbitrare (nga 1 deri në 64 bitë), përdorim hapësire pranë kufirit të poshtëm të teorisë së informacionit, pamje zero-kopjim pa kërkesa për rreshtim, si dhe pyetje produkti skalar të vektorizuara brenda brezave në GF(2), të bazuara në `fearless_simd`.

${ ./bench.md }

## Karakteristikat

- Implementim i pastër `no_std` + `alloc`, pa kod `unsafe`
- Përdorim i sistemeve lineare brezore me shumë shtresa dhe pragje rrjedhjeje për kovat (bump threshold); elementet e fundit vendosen në zonën e rënieve të renditura e të sakta, duke garantuar ndërtimin e suksesshëm të bashkësisë së çelësve unikë
- Vlerat e shkruara shkurtohen automatikisht sipas maskës së gjerësisë bitore; kur kërkohet një çelës i pa-regjistruar, kthehet një vlerë arbitrare me të njëjtën gjerësi bitore
- Format serializimi me numër versioni të rreptë; gjatë dekodimit verifikohen plotësisht numri magjik, versioni, gjerësia bitore, renditja, bitët e mbushjes dhe redundanca e fundit; mbështet huazimin zero-kopjim nga prerje bajtesh me rreshtim arbitrar
- Për gjerësitë bitore të zakonshme të rreshtuara me bajte (8, 16, 32, 64 bitë), ofron prodhim skalar SIMD pa degëzime dhe pyetje batch me katër rrjedha të ndërthurura, dhe në mjediset `no_std` kthehet në nivelin e vektorëve bazë të përcaktuar gjatë komplitimit

## Shembull përdorimi

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Ndërtim i hartëzimit statik vetëm-lexues me gjerësi vlerash 8-bitore
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Pas serializimit, huazoni drejtpërdrejt pamjen zero-kopjim për pyetje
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

## Përshkrimi i ndërfaqes

### BurrMap

- `from_pairs`: Ndërton hartëzimin nga çiftet e parahashuara `(hash, val)`; refuzon hash-et e përsëritura dhe gjerësitë bitore jashtë intervalit
- `from_key_vals`: Hash-on çelësat e bajteve me `ihash::hash64` dhe ndërton hartëzimin
- `get_hash` / `get_key`: Pyetje për një çelës
- `get_batch`: Pyetje batch me hash; shkruan prefiksin e përbashkët të prerjeve të hyrjes dhe daljes
- `len` / `is_empty` / `bits`: Kthejnë numrin e çelësve, nëse është bosh dhe gjerësinë bitore të vlerave
- `bytes` / `overhead_ratio`: Kthejnë numrin total të bajteve të serializuara dhe raportin e hapësirës shtesë krahasuar me kufirin e poshtëm ideal
- `to_bytes` / `from_bytes`: Kodim dhe dekodim i formatit binar me verifikim të rreptë
- `as_ref`: Huazoni si pamje zero-kopjim `BurrMapRef`

### BurrMapRef

- `from_bytes`: Verifikim dhe huazim i prerjes së bajteve pa alokim grumbulli; pa kërkesa për rreshtim
- `get_hash` / `get_key` / `get_batch`: Ndërfaqe pyetjesh e njëjtë me `BurrMap`
- `len` / `is_empty` / `bits`: Kthejnë numrin e çelësve, nëse është bosh dhe gjerësinë bitore të vlerave

### Error

- `DuplicateKey`: Hyrja përmban hash-e të përsëritura të çelësve
- `InvalidBits`: Gjerësia bitore e vlerës nuk është në intervalin `1..=64`
- `InvalidFormat`: Numri magjik, versioni, shenjat e rezervuara, bitët e mbushjes ose bajtet e fundit janë të pavlefshëm
- `Truncated`: Bufferi i hyrjes përfundon para kohe
- `InvalidLayout`: Kufizimet e kokës, parametrave të shtresave ose zonës së rënieve janë shkelur

## Varësi të lidhura

- [ihash](https://crates.io/crates/ihash): Hash i përcaktueshëm, i shpejtë dhe jo-kriptografik 64-bitësh
- [fearless_simd](https://crates.io/crates/fearless_simd): Abstraksion SIMD ndërplatformë pa `unsafe`
