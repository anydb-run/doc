# Tasasyvyyshistogrammi

`equi_depth` puristaa numeeriset näytteet järjestettyihin suihkuihin, joilla arvioidaan pistetiheyttä, välien osuutta ja yhdistettyjen fragmenttien tilastoja. Jokainen suihkku tallentaa ylärajan ja lukumäärän, ja histogrammi säilyttää minimiarvon erikseen.

## Fragmenttien yhdistäminen

```rust
use core::num::NonZeroUsize;
use equi_depth::{Error, Histogram};

fn main() -> Result<(), Error> {
  let limit = NonZeroUsize::new(4).unwrap();
  let a = Histogram::from_sorted(&[1.0, 2.0, 3.0], limit);
  let b = Histogram::build(vec![4.0, 2.0, 2.0], limit);
  let hist = a.merge(&b, limit)?;
  assert_eq!(hist.total(), 6);
  assert_eq!(hist.lower(), Some(1.0));
  Ok(())
}
```

## Käyttöliittymien valinta

- `build` vastaanottaa järjestämättömät näytteet, poistaa ei-äärelliset arvot ja lajittelee ne paikan päällä. `from_sorted` viittaa jo nousevaan järjestykseen lajiteltuihin äärellisiin näytteisiin. Identiset ylärajat yhdistetään, joten suihkujen todellinen määrä voi jäädä enimmärajaa pienemmäksi.
- `merge` edistää kahta kohdistinta ylärajojen mukaisesti. Suihkun sis
- `selectivity_eq` paikantaa arvon sijoittuman binin binäärihaulla. Yhden pisteen bini vastaa vain kyseistä pistettä; arvon ollessa alueen ulkopuolella käytetään reunabinin tiheyttä. `selectivity_range` arvioi suljetun välin kattavuusosuuden; puuttuva pää tarkoittaa rajoittamatonta aluetta.
- `lower()`- ja `bucket_li()`-toiminnolla luetaan pienin arvo ja bini. Tyhjä histogrammi luodaan `Histogram::default()`-toiminnolla. Kun palautetaan epätyhjä histogrammi, `restore` tarkistaa, että ylärajat nousevat, laskennat ovat positiivisia eikä kokonaismäärä ylitä maksimiarvoa.
