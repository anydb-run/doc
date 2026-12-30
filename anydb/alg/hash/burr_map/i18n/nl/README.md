# burr_map

Implementatie van Bumped Ribbon Retrieval (BuRR) voor statische, alleen-lezen key-value-mappingen, met ondersteuning voor waarden van elke bitbreedte (1 tot 64 bits), een opslagverbruik dat de informatietheoretische ondergrens benadert, zero-copy views zonder uitlijningsvereisten, en gestroomlijnde GF(2)-vectoriële puntproductqueries gebaseerd op `fearless_simd`.

${ ./bench.md }

## Kenmerken

- Puur `no_std` + `alloc`-implementatie, zonder `unsafe`-code
- Gebruikt een gelaagd gestroomlijnd lineair systeem met een bucket-overflowdrempel (bump threshold); einditems vallen in een gesorteerd exact fallbackgebied, wat garandeert dat de unieke key-set succesvol wordt opgebouwd
- Geschreven waarden worden automatisch afgekapt met de bitbreedtemasker; bij het opvragen van een niet-opgeslagen key wordt een willekeurige waarde met dezelfde bitbreedte geretourneerd
- Strikt versienummering-gebaseerd serialisatieformaat; tijdens het decoderen worden de magische number, versie, bitbreedte, lay-out, opvulbits en eindredundantie volledig gevalideerd, met ondersteuning voor zero-copy lenen van byte-slices met willekeurige uitlijning
- Biedt branchless SIMD-puntproducten en vierweg-interleaved batchqueries voor gangbare byte-uitgelijnde bitbreedtes (8, 16, 32, 64 bits); in `no_std`-omgevingen wordt teruggevallen op compileertijd-benchmarkniveaus

## Gebruiksvoorbeeld

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Bouw een statische, alleen-lezen mapping met een waardebreedte van 8 bits
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Na serialisatie direct een zero-copy view lenen voor queries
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

## Interfacebeschrijving

### BurrMap

- `from_pairs`: Bouwt een mapping uit vooraf gehashte `(hash, val)`-paren; weigert dubbele hashes en bitbreedtes buiten het bereik
- `from_key_vals`: Bouwt een mapping door byte-keys te hashen met `ihash::hash64`
- `get_hash` / `get_key`: Single-key query
- `get_batch`: Batch-hashquery; schrijft de gemeenschappelijke prefix van de input- en output-slices
- `len` / `is_empty` / `bits`: Geeft het aantal keys, of de mapping leeg is, en de waardebreedte terug
- `bytes` / `overhead_ratio`: Geeft het totale aantal geserialiseerde bytes en de extra opslagverhouding ten opzichte van de ideale ondergrens terug
- `to_bytes` / `from_bytes`: Codeert en decodeert een binair formaat met strikte validatie
- `as_ref`: Leent een zero-copy view als `BurrMapRef`

### BurrMapRef

- `from_bytes`: Valideert en leent een byte-slice zonder heap-allocatie, zonder uitlijningsvereisten
- `get_hash` / `get_key` / `get_batch`: Query-interfaces identiek aan die van `BurrMap`
- `len` / `is_empty` / `bits`: Geeft het aantal keys, of de mapping leeg is, en de waardebreedte terug

### Error

- `DuplicateKey`: Er is een dubbele key-hash in de input
- `InvalidBits`: De waardebreedte valt niet binnen `1..=64`
- `InvalidFormat`: De magische number, versie, gereserveerde flags, opvulbits of eindbytes zijn ongeldig
- `Truncated`: De inputbuffer eindigt voortijdig
- `InvalidLayout`: De beperkingen van de header, laagparameters of het fallbackgebied zijn geschonden

## Gerelateerde afhankelijkheden

- [ihash](https://crates.io/crates/ihash): Deterministische, snelle 64-bit niet-cryptografische hash
- [fearless_simd](https://crates.io/crates/fearless_simd): Platformonafhankelijke SIMD-abstractie zonder `unsafe`
