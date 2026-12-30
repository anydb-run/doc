# Stroomgewijze deduplicatietelling

`sampled_ndv` accepteert uniform verdeelde 64-bits hashes en behoudt samples tot de capaciteitslimiet. Geschikt voor shardstatistieken over bezoekers, indexsleutels of eventtypen.

## Gebruik

Twee shards bevatten een deel identieke sleutels. Na samenvoeging wordt elke hash slechts één keer geteld.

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

## Nauwkeurigheid en samenvoeging

Voordat de capaciteit voor het eerst wordt overschreden, is het resultaat gelijk aan het aantal unieke hashes. Hashbotsingen leiden tot samenvoeging van verschillende sleutels. Na overschrijding wordt de eis voor opeenvolgende nullen in de lagere bits geleidelijk aangescherpt; de cardinaliteit wordt geschat door het aantal behouden samples te vermenigvuldigen met de reciproke van de samplingratio. Bij een zeer kleine capaciteit kan het sample leeg zijn, waardoor het resultaat eveneens nul kan zijn. Voer geen monotoon toenemende volgnummers rechtstreeks in.

Alle shards delen dezelfde capaciteit, sleutelcodering, hashalgoritme en seed. `merge` hanteert de strengste samplingvoorwaarden voordat deduplicatie plaatsvindt. Herhaaldelijk samenvoegen van hetzelfde sample leidt niet tot dubbele telling.

Gebruik `mask()` en `sample()` om de status op te slaan; de iteratievolgorde is niet vast. `Sketch::restore` weigert niet-opeenvolgende lage-bitmaskers, herhaalde hashes, hashes die niet aan de samplingvoorwaarden voldoen en snapshots die de capaciteit overschrijden. De aanroeper is verantwoordelijk voor het registreren van het algoritme, de seed en de capaciteit.
