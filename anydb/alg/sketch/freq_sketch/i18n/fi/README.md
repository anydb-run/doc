# Virrallisen frekvenssin estimointi

`freq_sketch` estimaattaa tavukokonaisen avaimen esiintymismäärän kiinteällä muistialueella. Alkuperäisiä avaimia ei tarvitse tallentaa. Tukee useamman samanlaisen esiintymän kirjoittamista yhdellä toimalla sekä erillisten fragmenttien yhdistämistä samalla konfiguraatiolla.

## Käyttö

Esimerkissä lasketaan saman tuotteen esiintymismäärä kahdessa fragmentissa.

```rust
use freq_sketch::Sketch;

fn main() {
  let mut left = Sketch::<2048, 4>::default();
  left.add(b"apple", 7);
  let mut right = Sketch::default();
  right.add(b"apple", 3);
  left.merge(&right);
  assert_eq!(left.total(), 10);
  assert_eq!(left.estimate(b"apple"), 10);
}
```

## Parametrien valinta

- `Sketch<W, D>` koostuu D rivistä, joissa kukin sisältää W merkitöntä laskuria, ja vie 4 × W × D tavua laskentamuistia. Rivin leveyden on oltava kaksion potenssi, joka on suurempi kuin yksi, ja rivien määrän on oltava positiivinen. Kaikkien rivien indeksointi käyttää yhteensä enintään 64 bittiä, ja mitat tarkistetaan käännösaikana.
- `add` ja `estimate` laskevat avaimelle vain yhden hajautusarvon. Jokainen rivi valitsee kolon käyttämällä toisistaan erillisiä bittialueita, ja kyselyssä otetaan rivien pienin laskentatulos. Hajautuskolareiden vuoksi tulos voi olla liian suuri. Kiinteällä rivimäärällä rivin leveyden lisääminen vähentää yleensä kolareita.
- `add_hash` ja `estimate_hash` käyttävät uudelleen olemassa olevaa tasaisesti hajautettua arvoa. Peräkkäisiä numeroita ei voi käyttää suoraan hajautusarvona. Kaikissa fragmenteissa, kyselyissä ja päivityksissä on käytettävä samaa koodausta, hajautusalgoritmia ja siementä.
- `merge` summauttaa koloittain, jolloin saman avaimen painot eri fragmenteissa yhdistetään. Toistuva yhdistäminen johtaa kaksoislaskentaan. Kun yksittäinen kolo saavuttaa arvon `u32::MAX`, sen kasvu pysähtyy, jolloin tätä suuremmat frekvenssit voivat jäädä aliarvioiduiksi. `total` kertyttää kokonaispainon erikseen, ja sen kasvu pysähtyy, kun se saavuttaa arvon `u64::MAX`.

Päivitys ja kysely käyvät läpi D koloa, ja yhdistäminen käy läpi koko laskentataulukon.

## Tallentaminen ja palauttaminen

`write` lisää tavubufferiin kokonaispainon, laskentaleveyden ja ryhmien lukumäärän. Jokaista kahdeksaa koloa kohden yksi tavu merkitsee nollasta poikkeavat kohdat, ja vain nollasta poikkeavat arvot kirjoitetaan. Koko taulukko koodataan pienintä merkkiä käyttäen yhdeksi–neljäksi tavuksi sen suurimman arvon perusteella.

`read` lukee täydellisen tilannekuvan ja tarkistaa sen pituuden sekä jokaisen rivin painon. Kun laskurit ovat kyllästyneet, rivien summa voi olla pienempi kuin kokonaispaino. Kutsuva osapuoli vastaa tilannekuvien rajojen kirjaamisesta sekä rivien määrän, rivin leveyden, avainten koodauksen ja hajautusalgoritmon pysyttämisestä ennallaan. Palauttamisen jälkeen päivityksiä ja yhdistämisiä voidaan jatkaa.
