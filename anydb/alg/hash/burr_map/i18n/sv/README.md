# burr_map

Implementering av Bumped Ribbon Retrieval (BuRR) för statiska, skrivskyddade nyckel-värde-mappningar, med stöd för värden av valfri bitbredd (1 till 64 bitar), utrymmesåtgång nära informationsteoretiska nedre gränsen, nollkopierade vyer utan krav på justering samt bandbaserade GF(2)-vektoriella punktmultipelquery med `fearless_simd`.

${ ./bench.md }

## Funktioner

- Ren `no_std` + `alloc`-implementering, utan `unsafe`-kod
- Använder flerskikts bandbaserade linjära system och fackbaserad överflödeströskel (bump threshold). Sista elementen hamnar i ett sorterat exakt tillbakagångsområde, vilket säkerställer att uppsättningen av unika nycklar byggs framgångsrikt
- Skrivna värden trunkeras automatiskt med en bitbreddsmask. Vid query efter en nyckel som inte finns i mappningen returneras ett godtyckligt värde med samma bitbredd
- Strikt serialiseringsformat med versionsnummer. Vid avkodning valideras helt magiskt nummer, version, bitbredd, layout, fyllnadsbitar och slutredundans. Stödjer nollkopierad lånad åtkomst till valfritt justerade byte-snitt
- För vanliga byte-justerade bitbredder (8, 16, 32, 64 bitar) tillhandahålls grenfria SIMD-punktmultipel samt fyrvägsinterfolierade batchquery. I `no_std`-miljö faller systemet tillbaka till kompileringsbaserad basvektornivå

## Användningsexempel

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Bygg en statisk, skrivskyddad mappning med 8-bitars värdebredd
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Låna en nollkopierad vy direkt efter serialisering för query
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

## Gränssnittsbeskrivning

### BurrMap

- `from_pairs`: Bygger mappningen från förhashade `(hash, val)`-par, avvisar dubbla hashvärden och bitbredder utanför intervallet
- `from_key_vals`: Bygger mappningen genom att hasha byte-nycklar med `ihash::hash64`
- `get_hash` / `get_key`: Enkelnyckelquery
- `get_batch`: Batchhashquery. Skriver den gemensamma prefixen i in- och utdatasnitten
- `len` / `is_empty` / `bits`: Returnerar antalet nycklar, om mappningen är tom samt värdernas bitbredd
- `bytes` / `overhead_ratio`: Returnerar totalt antal serialiserade byte samt andelen extra utrymme i förhållande till den ideala nedre gränsen
- `to_bytes` / `from_bytes`: Kodar respektive avkodar ett strikt validerat binärt format
- `as_ref`: Lånar som nollkopierad vy `BurrMapRef`

### BurrMapRef

- `from_bytes`: Validerar och lånar byte-snitt utan heap-allocering, utan krav på justering
- `get_hash` / `get_key` / `get_batch`: Query-gränssnitt identiskt med `BurrMap`
- `len` / `is_empty` / `bits`: Returnerar antalet nycklar, om mappningen är tom samt värdernas bitbredd

### Error

- `DuplicateKey`: En nyckelhash förekommer flera gånger i indata
- `InvalidBits`: Värdebredden ligger inte inom `1..=64`
- `InvalidFormat`: Magiskt nummer, version, reserverade flaggor, fyllnadsbitar eller slutbyte är ogiltigt
- `Truncated`: Indatabufferten tar slut i förtid
- `InvalidLayout`: Begränsningar för huvud, lagerparametrar eller tillbakagångsområde har brutits

## Relaterade beroenden

- [ihash](https://crates.io/crates/ihash): Deterministisk, snabb icke-kryptografisk 64-bitars hashning
- [fearless_simd](https://crates.io/crates/fearless_simd): Plattformsoberoende SIMD-abstraktion helt utan `unsafe`
