# burr_map

Isang implementasyon ng Bumped Ribbon Retrieval (BuRR) para sa static na read-only na key-value mapping, na sumusuporta sa storage ng mga value na may kahit anong bit width (1 hanggang 64 bits), space overhead na malapit sa information-theoretic lower bound, zero-copy na view na walang alignment requirement, at band-based na GF(2) vectorized dot-product query gamit ang `fearless_simd`.

${ ./bench.md }

## Mga Tampok

- Purong `no_std` + `alloc` na implementasyon, walang `unsafe` na code
- Gumagamit ng multi-layer na band-based linear system at bucketed overflow threshold (bump threshold); ang mga tail entry ay lumalagok sa isang nakaayos na exact fallback zone, na tinitiyak ang matagumpay na pagbuo ng unique key set
- Awtomatikong pinuputol ang mga isinusulat na value gamit ang bit width mask; sa paghahanap ng isang key na wala sa mapa, nagbabalik ng kahit anong value na may parehong bit width
- Mahigpit na serialized format na may version number; sa pag-decode, kumpletong inii-verify ang magic number, version, bit width, layout, padding bits, at trailing redundancy; sumusuporta sa zero-copy na pag-uuwi ng kahit anong aligned na byte slice
- Nag-aalok ng branchless na SIMD dot product at four-way interleaved na batch query para sa mga karaniwang byte-aligned na bit width (8, 16, 32, 64 bits); sa `no_std` na environment, bumabagsak sa compile-time na baseline vector level

## Demo ng Paggamit

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Bumubuo ng static na read-only na mapping gamit ang 8-bit na value width
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Pagkatapos i-serialize, direktang inuuwi ang view sa zero-copy para sa paghahanap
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

## Paliwanag ng Interface

### BurrMap

- `from_pairs`: Bumubuo ng mapping mula sa mga pre-hashed na `(hash, val)` na pair; tinatanggihan ang mga duplicate na hash at out-of-range na bit width
- `from_key_vals`: Bumubuo ng mapping matapos i-hash ang mga byte key gamit ang `ihash::hash64`
- `get_hash` / `get_key`: Single-key na query
- `get_batch`: Batch na hash query; isinusulat ang common prefix ng input at output slice
- `len` / `is_empty` / `bits`: Nagbabalik ng bilang ng mga key, kung wala namang laman, at bit width ng mga value
- `bytes` / `overhead_ratio`: Nagbabalik ng kabuuang bilang ng serialized bytes at ng extra space ratio kumpara sa ideal lower bound
- `to_bytes` / `from_bytes`: Pag-encode at pag-decode ng mahigpit na inii-verify na binary format
- `as_ref`: Inuuwi bilang zero-copy na view na `BurrMapRef`

### BurrMapRef

- `from_bytes`: Inii-verify nang walang heap allocation at inuuwi ang byte slice, walang alignment requirement
- `get_hash` / `get_key` / `get_batch`: Mga query interface na pantay sa `BurrMap`
- `len` / `is_empty` / `bits`: Nagbabalik ng bilang ng mga key, kung wala namang laman, at bit width ng mga value

### Error

- `DuplicateKey`: Mayroong duplicate na key hash sa input
- `InvalidBits`: Ang bit width ng value ay nlabas sa saklaw na `1..=64`
- `InvalidFormat`: Hindi balido ang magic number, version, reserved flags, padding bits, o trailing bytes
- `Truncated`: Maagang natapos ang input buffer
- `InvalidLayout`: Nasira ang mga constraint ng header, layer parameters, o fallback zone

## Mga Kaugnay na Dependency

- [ihash](https://crates.io/crates/ihash): Deterministic, mabilis na 64-bit na non-cryptographic na hash
- [fearless_simd](https://crates.io/crates/fearless_simd): Zero-`unsafe` na cross-platform na SIMD na abstraction
