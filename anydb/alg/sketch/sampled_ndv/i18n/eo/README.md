# Fluksa unika kalkulado

`sampled_ndv` ricevas unuforme distribuitajn 64-bitajn hahojn kaj konservas specimenojn ĝis la kapacita limo. Taŭgas por fragmentita statistiko de vizitantoj, indeksaj ŝlosiloj aŭ eventospecoj.

## Uzo

Du fragmentoj komikas kelkajn ŝlosilojn. Post kunigo, ĉiu haho estas kalkulata nur unufoje.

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

## Precizeco kaj kunigo

Antaŭ ol la kapacito unuafoje estas superita, la rezulto egalas la nombron da malsamaj hahoj. Haha kolizio kunigas malsamajn ŝlosilojn. Post la limo, oni iom post iom pliigas la postulon pri sinsekvaj nulaj bitoj en la malsupaj pozicioj kaj taksas la bazon per la konservita nombro multiplikita per la reciproka de la specimena proporcio. Kiam la kapacito estas tre malgranda, la specimeno povas esti malplena kaj la rezulto ankaŭ povas esti nula. Ne enigu rekte kreskantan numeradon.

La fragmentoj komune uzas la saman kapaciton, ŝlosilan kodadon, haha algoritmon kaj semon. `merge` prenas pli striktajn specimenajn kondiĉojn antaŭ ol kalkuli malsamajn. Rekunigi la saman specimenon ne kaŭzas duoblan kalkulon.

Uzu `mask()` kaj `sample()` por konservi la staton; la iteracia ordo ne estas fiksa. `Sketch::restore` rifuzas nekontinuan malsup-bitan maskon, duplikajn hahojn, hahojn ne plenumantajn la specimenajn kondiĉojn kaj momentbildojn super la kapacito. La alvokanto respondecas registri la algoritmon, semon kaj kapaciton.
