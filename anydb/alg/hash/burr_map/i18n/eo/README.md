# burr_map

Bumped Ribbon Retrieval (BuRR)-realigo por statika nur-lega ŝlosil-valora mapado, kiu subtenas konservadon de valoroj kun ajna bitlarĝo (de 1 ĝis 64 bitoj), sporkoston proksiman al la informteoria malsupra limo, senaliniigan senkopian rigardon, kaj striigitajn GF(2)-vektoraĵajn skalarproduktaĵajn serĉojn bazitajn sur `fearless_simd`.

${ ./bench.md }

## Trajtoj

- Plene `no_std` + `alloc`-realigo, sen `unsafe`-kodo
- Uzas plurnivelan striigitan linearan sistemon kaj tranĉan transbordigan sojlon (bump threshold); la lastaj elementoj eniras ordigitan precizan retiriĝan zonon, certigante sukcesan konstruadon de la unika ŝlosila kolekto
- Verkataj valoroj estas aŭtomate trunĉitaj laŭ la bitlarĝa masko; serĉo pri ne registrita ŝlosilo returnas ajnan valoron kun la sama bitlarĝo
- Strekte versio-numita serigita formato, kiu dum malkodado plene kontrolas la magian nombron, version, bitlarĝon, aranĝon, plenigajn bitojn kaj vostan redundon, kaj subtenas senkopian pruntadon de ajnaliniigitaj baitaj tranĉaĵoj
- Por oftaj bait-aliniigitaj bitlarĝoj (8, 16, 32 kaj 64 bitoj), ĝi ofertas senbranĉajn SIMD-skalarproduktaĵojn kaj kvarvoje interplektitajn amasajn serĉojn; en `no_std`-medio ĝi retiriĝas al kompileme bazita vektora nivelo

## Ekzemplo de uzo

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Konstruu statikan nur-legan mapadon kun 8-bita valorlarĝo
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Post serigo, rekte pruntu senkopian rigardon por serĉado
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

## Interfaca priskribo

### BurrMap

- `from_pairs`: konstruas mapadon el antaŭhazitaj `(hash, val)`-paroj, rifuzante duplikajn haŝojn kaj valorlarĝojn ekster la permesita intervalo
- `from_key_vals`: konstruas mapadon post haŝado de baitaj ŝlosiloj per `ihash::hash64`
- `get_hash` / `get_key`: unuŝlosilaj serĉoj
- `get_batch`: amasa haŝoserĉo, kiu skribas en la komunan antaŭprefikson de la eniga kaj eliga tranĉaĵoj
- `len` / `is_empty` / `bits`: returnas la nombron de ŝlosiloj, ĉu la mapado estas malplena, kaj la valorbitlarĝon
- `bytes` / `overhead_ratio`: returnas la tutan nombron de serigitaj baitoj kaj la proporcio de kroma spoko kompare kun la ideala malsupra limo
- `to_bytes` / `from_bytes`: kodado kaj malkodado de binara formato kun strekta kontrolado
- `as_ref`: pruntas la mapadon kiel senkopian rigardon `BurrMapRef`

### BurrMapRef

- `from_bytes`: kontrolas sen ajna staka alokado kaj pruntas baitan tranĉaĵon, sen aliniigaj postuloj
- `get_hash` / `get_key` / `get_batch`: serĉaj interfacoj kongruaj kun `BurrMap`
- `len` / `is_empty` / `bits`: returnas la nombron de ŝlosiloj, ĉu la mapado estas malplena, kaj la valorbitlarĝon

### Error

- `DuplicateKey`: enigaĵo enhavas duplikan ŝlosilhaŝon
- `InvalidBits`: la valorbitlarĝo ne estas en la intervalo `1..=64`
- `InvalidFormat`: la magia numero, versio, rezervitaj flagoj, plenigaj bitoj aŭ vostaj baitoj estas nevalidaj
- `Truncated`: la eniga bufero finiĝas tro frue
- `InvalidLayout`: la kapo, la parametroj de tavoloj aŭ la limigoj de la retiriĝa zono estas malobservitaj

## Rilataj dependaĵoj

- [ihash](https://crates.io/crates/ihash): determina, rapida 64-bita neenkriptita haŝado
- [fearless_simd](https://crates.io/crates/fearless_simd): sen `unsafe`-kodo, plurplatforma SIMD-abstraktado
