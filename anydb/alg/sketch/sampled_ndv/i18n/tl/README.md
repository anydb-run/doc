# Pagbibilang ng natatanging halaga gamit ang stream-based deduplication

Tumatanggap ang `sampled_ndv` ng mga 64-bit na hash na may pantay na distribusyon, at nagpapanatili ng mga sample hanggang sa itinakdang kapasidad. Angkop ito para sa pagtatantya bilang ng mga bisita, key sa index, o uri ng event bawat shard.

## Paggamit

May bahagyang magkaparehong key ang dalawang shard. Pagkatapos pagsamahin, isang beses lang bibilangin ang bawat hash.

```rust
use sampled_ndv::Sketch;

fn main() {
  let mut left = Sketch::<1024>::default();
  let mut right = Sketch::<1024>::default();
  for key in 0_u64..500 {
    left.insert(ihash::hash64(&key.to_le_bytes()));
  }
  for key in 250_u64..750 {
    right.insert(ihash::hash64(&key.to_le_bytes()));
  }
  left.merge(&right);
  assert_eq!(left.ndv(), 750);
}
```

## Katumpakan at pagsasama

Bago muna maabot ang kapasidad, ang resulta ay katumbas ng bilang ng mga natatanging hash. Ang hash collision ay magsasama-sama sa magkakaibang key. Kapag nalampasan na ang kapasidad, unti-unti na hihigpitan ang kinakailangan para sa magkakasunod na zero sa mababang bit, at tatantiyahin ang cardinality sa pamamagitan ng pag-multiply ng bilang ng mga napanatiling sample sa inverse ng sampling rate. Kapag napakaliit ng kapasidad, maaaring maging walang laman ang sample at maging zero rin ang resulta. Huwag direktang magpasok ng sunud-sunod na numero.

Magkapareho ang kapasidad, key encoding, hashing algorithm, at seed na ginagamit ng mga shard. Kinukuha ng `merge` ang mas mahigpit na kondisyon sa sampling bago magsagawa ng deduplication. Ang paulit-ulit na pagsasama ng iisang sample ay hindi magdudulot ng dobleng bilang.

Gamitin ang `mask()` at `sample()` para i-save ang estado; hindi tiyak ang pagkakasunod-sunod ng iteration. Tinatanggihan ng `Sketch::restore` ang hindi magkakasunod na low-order mask, mga paulit-ulit na hash, mga hash na hindi nakakatugon sa kondisyon ng sampling, at mga snapshot na lumampas sa kapasidad. Responsibilidad ng tumatawag na itala ang algorithm, seed, at kapasidad.
