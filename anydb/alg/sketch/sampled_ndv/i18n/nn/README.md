# Stremsamleg dedupliseringstaljing

`sampled_ndv` tek imot jamt fordelte 64-bitars-hashar og lagra sample inntil kapasitetsgrensa. Egna for partisjonert taljing av besøkjarar, indekknøkkelar eller hendingstypar.

## Bruk

To partisjonar har nokre felles nøkkelar. Etter samanslåing blir kvar hash rekna berre ein gong.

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

## Presisjon og samanslåing

Før kapasiteten blir overskriden for fyrste gong, er resultatet talet på unike hashar. Hash-kollisjonar slår saman ulike nøkkelar. Etter at grensa er overskriden, aukar krava til samanhengjande nullar i lågaste bitar gradvis, og basistallet blir estimert ved å ganga talet på bevarte sample med den omvendte samplefrekvensen. Ved svært liten kapasitet kan sample vere tom, og resultatet kan vere null. Gje ikkje sekvensielle nummer direkte som inndata.

Partisjonane deler same kapasitet, nøkkelkoding, hashalgoritme og frø. `merge` tek det strengare samplevilkåret og fjernar duplikat. Gjenteken samanslåing av same sample gir ikkje dobbelttaljing.

Bruk `mask()` og `sample()` til å lagra stand. Iterasjonsrekkefòlga er ikkje fastsett. `Sketch::restore` avvís diskontinuerlege lågste-bit-maskar, dupliserade hashar, hashar som ikkje oppfyller samplevilkåret, og snapshot som overskrir kapasiteten. Det er kallar sitt ansvar å dokumentere algoritme, frø og kapasitet.
