# Strømbaseret tælling af unikke værdier

`sampled_ndv` modtager uniformt fordelte 64-bit hashværdier og opretholder et udvalg op til en kapacitetsgrænse. Egner sig til at estimere antallet af besøgende, indeksnøgler eller eventtyper i partitioner.

## Brug

To partitioner har nogle fælles nøgler. Efter sammenføjning tælles hver hashværdi kun én gang.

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

## Præcision og sammenføjning

Før kapacitetsgrænsen overskrides for første gang, svarer resultatet til antallet af forskellige hashværdier. Hashkollisioner medfører, at forskellige nøgler slås sammen. Når grænsen er overskredet, skærpes kravet til antallet af sammenhængende nuller i de laveste bit trinvist, og grundmængden estimeres ved at multiplicere antallet af opretholdte elementer med den inverse samplingrate. Ved meget lille kapacitet kan udvalget være tomt, og resultatet kan derfor også blive nul. Indtast ikke stigende sekvensnumre direkte.

Partitionerne deler samme kapacitet, nøglekodning, hashalgoritme og seed. `merge` anvender strengere samplingbetingelser og fjerner herefter duplikater. Gentagen sammenføjning af det samme udvalg medfører ikke dobbelttælling.

Brug `mask()` og `sample()` til at gemme tilstanden; iterationsrækkefølgen er ikke fastlagt. `Sketch::restore` afviser diskontinuerte laveste-bitmasker, duplikerede hashværdier, hashværdier, der ikke opfylder samplingbetingelserne, samt snapshots, der overskrider kapaciteten. Anvenderen er ansvarlig for at registrere algoritme, seed og kapacitet.
