# burr_map

Implementasjon av Bumped Ribbon Retrieval (BuRR) for statiske berre-lesande nøkkel-verdi-mappingar, med støtte for verdiar med vilkårleg bitbreidd (1 til 64 bit), plassbruk nær den informasjonsteoretiske nedre grensa, nullkopierte visingar utan justeringskrav, og båndbaserte GF(2)-vektoriserte skalarproduktspurningar bygde på `fearless_simd`.

${ ./bench.md }

## Funksjonar

- Rein `no_std` + `alloc`-implementasjon, utan `unsafe`-kode
- Brukar fleirlags båndbaserte lineære system og ein overflytterskel for bøtter (bump threshold). Slutelementa hamnar i eit ordna område for presist tilbakeslag, noko som sikrar at samlinga av unike nøklar blir bygd med hell
- Innskrivne verdiar blir automatisk avskorne med ei maske som svarar til bitbreidda. Ved spurning etter ein nøkkel som ikkje er lagra, blir ein vilkårleg verdi med same bitbreidd returnert
- Strengt versjonsmerkt serialiseringsformat. Ved dekoding blir magital, versjon, bitbreidd, oppsett, fyllingsbitar og slutredundans fullstendig kontrollerte. Støttar nullkopiert lån av byte-snarbitar med vilkårleg justering
- Tilbyr forgreiningsfrie SIMD-skalarprodukt og firevegsinterfolerte batchspurningar for vanlege bytejusterte bitbreiddar (8, 16, 32 og 64 bit). I `no_std`-miljø fell det tilbake til kompileringsfast vektorbasert nivå

## Brukardøme

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Bygg ein statisk berre-lesande mapping med 8 bit verdibreidd
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Lån visinga direkte som nullkopiert etter serialisering for spurningar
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

## Grensesnittskildring

### BurrMap

- `from_pairs`: Bygg mappingen frå førehashe `(hash, val)`-par. Avvisar dupliserte hashar og bitbreiddar utanfor intervallet
- `from_key_vals`: Bygg mappingen ved å hashe byte-nøkklar med `ihash::hash64`
- `get_hash` / `get_key`: Spørje etter éin nøkkel
- `get_batch`: Batchspurning med hashar. Skriv den felles prefiksen til inndata- og utdatasnarbitane
- `len` / `is_empty` / `bits`: Returner talet på nøklar, om mappinga er tom, og verdibreidda
- `bytes` / `overhead_ratio`: Returner det totale talet på serialiserte byte og den ekstra plassandelen samanlikna med den ideelle nedre grensa
- `to_bytes` / `from_bytes`: Koding og dekoding av eit binært format med streng kontroll
- `as_ref`: Lån mappinga som nullkopiert vising `BurrMapRef`

### BurrMapRef

- `from_bytes`: Kontroller og lån byte-snarbiten utan heap-allocering. Ingen justeringskrav
- `get_hash` / `get_key` / `get_batch`: Spørjegrensesnitt som er identiske med dei i `BurrMap`
- `len` / `is_empty` / `bits`: Returner talet på nøklar, om mappinga er tom, og verdibreidda

### Error

- `DuplicateKey`: Inndata inneheld dupliserte nøkkelhashar
- `InvalidBits`: Verdibreidda ligg ikkje innanfor `1..=64`
- `InvalidFormat`: Magital, versjon, reserverte flagg, fyllingsbitar eller sluttbyte er ugyldige
- `Truncated`: Inndata-bufferten tek slutt før tid
- `InvalidLayout`: Vilkåra for hovudet, lagsparametrane eller tilbakeslagsområdet er brotne

## Relaterte avhengnader

- [ihash](https://crates.io/crates/ihash): Deterministisk, rask 64-bitars ikkje-kryptografisk hasj
- [fearless_simd](https://crates.io/crates/fearless_simd): Plattformuavhengig SIMD-abstraksjon utan `unsafe`
