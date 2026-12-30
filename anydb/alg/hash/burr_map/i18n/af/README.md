# burr_map

'n Implementering van Bumped Ribbon Retrieval (BuRR) vir statiese, skryfbeskermde sleutel-waarde-mappings, met ondersteuning vir enige bitbreedte-waardes (1 tot 64 bit), ruimtegebruik naby die informatieteoretiese ondergrens, nul-kopieërsigte sonder uitlyningvereistes, en gestreepte GF(2)-vektorpuntproduknavrae gebaseer op `fearless_simd`.

${ ./bench.md }

## Kenmerke

- Suivere `no_std` + `alloc`-implementering sonder enige `unsafe`-kode
- Gebruik 'n meerlagige gestreepte lineêre stelsel en 'n bakkie-oorstroomdrempel (bump threshold); die laaste item val in die geordende, presiese terugvalgebied wat die suksesvolle konstruksie van die unieke sleutelversameling verseker
- Skryfwaardes word outomaties volgens die bitbreedtemasker afgekap; wanneer 'n nie-gereelde sleutel opgesoek word, word 'n willekeurige waarde met dieselfde bitbreedte teruggegee
- Streng serialiseringsformaat met weergavenummers; tydens dekodering word die magiese teken, weergawe, bitbreedte, uitleg, vulbitte en stertredundansie volledig gevalideer, met ondersteuning vir nul-kopieërlening van bytesnyers met enige uitlyning
- Vir algemene byte-uitgelinde bitbreedtes (8, 16, 32 en 64 bit) word vertakkingsvrye SIMD-puntprodukte en vierweg-interleukte batchnavrae verskaf; in `no_std`-omgewings word teruggeval na kompileringstyd-basisvektorniveau

## Gebruiksdemonstrasie

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Bou 'n statiese, skryfbeskermde mapping met 'n 8-bitwaardebreedte
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Gebruik die geserialiseerde data direk as 'n nul-kopieërsig vir navrae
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

## Opsigverduideliking

### BurrMap

- `from_pairs`: Bou die mapping uit vooraf gehashte `(hash, val)`-pare en verwerp dubbele hashs of bitbreedtes buite die toegelate reeks
- `from_key_vals`: Bou die mapping deur bytesleutels met `ihash::hash64` te hash
- `get_hash` / `get_key`: Enkelsleutelnavrae
- `get_batch`: Batch-hashnavrae; skryf die gemeenskaplike voorvoegsel van die invoer- en uitvoersnyers
- `len` / `is_empty` / `bits`: Gee die aantal sleutels, of die mapping leeg is, en die waardebitbreedte terug
- `bytes` / `overhead_ratio`: Gee die totale aantal geserialiseerde bytes en die verhouding van oortollige ruimte relatief tot die ideale ondergrens terug
- `to_bytes` / `from_bytes`: Kodeer en dekodeer die binêre formaat met streng validasie
- `as_ref`: Leen die data as die nul-kopieërsig `BurrMapRef`

### BurrMapRef

- `from_bytes`: Valideer sonder heap-alkoool en leen die bytesnyer, sonder enige uitlyningvereiste
- `get_hash` / `get_key` / `get_batch`: Navraag-interfaces wat met `BurrMap` ooreenstem
- `len` / `is_empty` / `bits`: Gee die aantal sleutels, of die mapping leeg is, en die waardebitbreedte terug

### Error

- `DuplicateKey`: Die invoer bevat 'n dubbele sleutelhash
- `InvalidBits`: Die waardebitbreedte val nie binne `1..=64` nie
- `InvalidFormat`: Die magiese teken, weergawe, gereserveerde merkers, vulbitte of stertbytes is ongeldig
- `Truncated`: Die invoerbuffer eindig voortydig
- `InvalidLayout`: Die kop-, laagparameter- of terugvalgebiedbeperkings is oortree

## Verwante afhanklikhede

- [ihash](https://crates.io/crates/ihash): 'n Deterministiese, hoëspoed, nie-gekripteerde 64-bit-hashfunksie
- [fearless_simd](https://crates.io/crates/fearless_simd): 'n Platformoorskrydende SIMD-abstractie sonder enige `unsafe`-gebruik
