# Virtaava deduplusoitu laskenta

`sampled_ndv` vastaanottaa tasajakoisia 64-bittisiä haškejä ja säilyttää näytteitä kapasiteetin enimmäisrajaan asti. Soveltuu vierailijoiden, indeksiavainten tai tapahtumatyyppien shardittuun tilastointiin.

## Käyttö

Kaksi shardia jakavat osittain samoja avaimia. Yhdistämisen jälkeen kukin hašsi lasketaan vain kerran.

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

## Tarkkuus ja yhdistäminen

Ennen kuin kapasiteetti ylittyy ensimmäisen kerran, tulos on sama kuin erilaisten hašeiden määrä. Hašikollisionit yhdistävät erilaiset avaimet. Kun kapasiteetti on ylittynyt, vaatimus alimpien peräkkäisten nollien määrälle kiristetään asteittain, ja perusluku arvioidaan kertomalla säilytettyjen näytteiden määrä otantataajuuden käänteisluvulla. Pienen kapasiteetin kanssa näyte voi olla tyhjä ja tulos voi olla nolla. Älä syötä suoraan kasvavia numeroita.

Shardit jakavat saman kapasiteetin, avainkoodauksen, hašialgoritmin ja siemen. `merge` valitsee tiukemman otantaehdon ja deduplusoii. Saman näytteen toistuva yhdistäminen ei aiheuta kaksinkertaista laskentaa.

Tila tallennetaan `mask()`- ja `sample()`-menetelmillä; iteraation järjestys ei ole kiinteä. `Sketch::restore` hylkää epäjatkuvia alibittimastoja, toistuvia hašeja, otantaehtoja täyttämättömiä hašeja sekä kapasiteettirajan ylittäviä snapshotteja. Kutsuja vastaa algoritmin, siemenen ja kapasiteetin kirjaamisesta.
