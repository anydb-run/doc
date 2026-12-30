# Strøm-basert unikt telt

`sampled_ndv` mottar jevnt fordelte 64-biters hash-verdier og bevarer prøver innenfor kapasitetsgrensen. Egnet for shardbasert telling av besøkere, indeksnøkler eller hendystyper.

## Bruk

To shard deler en del av nøklene. Etter sammenslåing telles hver hash kun en gang.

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

## Nøyaktighet og sammenslåing

Inntil kapasiteten først overskrides, er resultatet lik antallet av ulike hash. Hash-kollisjoner slår sammen ulike nøkler. Når grensen er overskrevet, økes terskelen for påfølgende nuller i de laveste bitene gradvis; antallet bevarte verdier multiplisert med gjeldstykket av uttaksraten gir et estimat av kardinaliteten. Ved svært lav kapasitet kan prøven være tom, og resultatet kan bli null. Ikke matiser sekvensielle ID-er direkte.

Alle shard deler samme kapasitet, nøkkelskoding, hash-algoritme og frø. `merge` velger den strengere uttaksbetingelsen og fjerner deretter duplikater. Å slå sammen den samme prøven flere ganger fører ikke til dobbelttelling.

Bruk `mask()` og `sample()` for å lagre tilstand; iterasjonsrekkefølgen er ikke fast. `Sketch::restore` forkaster ikke-kontinuerlige lav-bitmasker, dupliserte hash, hash som ikke oppfyller uttaksbetingelsen og snapshots som overskrider kapasiteten. Calleren er ansvarlig for å dokumentere algoritme, frø og kapasitet.
