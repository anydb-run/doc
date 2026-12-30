# Järjestettyjen avainten histogrammi

`ord_histogram` käsittelee järjestettäviä avaimia. Yhdellä järjestelykerralla se määrittää kunkin avaimen frekvenssin, alkuperäisen sijainnin sekä avainjärjestyksen korrelaatiokertoimen ja tukee histogrammin luomista eri määrillä lokerikoita. Soveltuu bittijonoille, kokonaisluville ja moniosaisille avaimille.

## Käyttö

Samat avaimet sijoitetaan aina samaan lokeroon. Vaikka kuumat avaimet ylittäisivät tavoitellut lokerorajat, niiden frekvenssit säilyvät kokonaisuudessaan.

```rust
use std::{
  num::NonZeroUsize,
  ops::Bound::{Included, Unbounded},
};

use ord_histogram::Ranked;

fn main() {
  let data = Ranked::new(vec![3, 1, 2, 2, 2]);
  let hist = data.histogram(NonZeroUsize::new(2).unwrap());
  assert_eq!(hist.selectivity_eq(&2), 0.6);
  assert_eq!(hist.selectivity_range(Included(&2), Unbounded), 0.8);
  assert_eq!(data.into_counts(), [(1, 1), (2, 3), (3, 1)]);
}
```

## Arviointimenetelmät

- `Ranked::new` järjestää avaimet ja laskee samalle sijalle sijoittuvien avainten keskimääräinen arvosana. Frekvenssit puristetaan samassa puskurissa ja kovarianssi lasketaan yhteen ryhmittäin. Tyhjän otoksen ja vakion korrelaatiokertoimeksi otetaan sovitusti yksi.
- `histogram` mukauttaa tavoitteen jäljellä olevien rivien ja lokeroiden määrän perusteella siten, että jokaiseen lokeroon jää vähintään yksi erillinen avain. Jokaisesta lokerosta tallennetaan molempien päiden avaimet ja frekvenssit sekä kertyneet rivimäärät ja lokerossa olevien erillisten arvojen määrä.
- `selectivity_eq` paikantaa lokerot binäärihausta. Lokerojen päiden frekvenssit ovat tarkkoja, ja lokerojen välisten aukkojen arvo on nolla. Muille lokeron avaimille käytetään kahden pään poistamisen jälkeen laskettua keskimääräistä frekvenssiä, mikä voi yliarvioida olemattomien avainten arvoja.
- `selectivity_range` erottaa auki- ja kiinni-intervallit `Bound`-tyypin avulla, ja ratkaisu saadaan kahdella binäärihaulla. Täydelliset lokerot ja tunnetut päät lasketaan niiden todellisten rivimäärien perusteella. Jos avaimilla on vain järjestys, lokeroiden sisäisiä etäisyyksiä ei voida päätellä. Yhden tuntemattoman rajan tapauksessa käytetään sisäistä keskiarvosanaa, ja kahden eri rajan ollessa samassa lokerossa arvio tehdään tasaisesti jakautuneiden sijaintien odotetun leveyden perusteella. Vinoutuneissa tai kapeissa intervalleissa lokeroita on lisättävä tai tarkat laskennat säilytettävä.

## Muisti ja monimutkaisuus

Otoksen järjestely vie aikaa O(n log n), minkä jälkeen lokerot jaetaan lineaarisesti erillisten avainten määrän perusteella. Histogrammi kopioi vain reunavaimet, ja kysely vie aikaa O(log b), missä b on lokerojen määrä. `into_counts` luovuttaa järjestelypuskurin. `retain_frequent` valitsee ensin ja järjestää sitten, säilyttäen etupään frekvenssien laskeneessa järjestyksessä ja samalla frekvenssillä olevien avainten nousevassa järjestyksessä. Molemmat säilyttävät alkuperäisen kapasiteetin, mutta pienet tulokset voidaan puristaa tarpeen mukaan myöhemmin.

## Jo aggregoidut frekvenssit

Kun avainten frekvenssit ovat jo tiukasti kasvavia positiivisia kokonaislukuja, histogrammi voidaan muodostaa suoraan `Histogram::from_counts`-funktiolla. Aikakustannus kasvaa lineaarisesti erillisten avainten määrän mukaan eikä laajene painojen perusteella. Epäjärjestys, toistuvat avaimet, nulpaino tai kokonaismäärän ylitys tuottavat `None`.

`compact_counts` yhdistää vierekkäisten avainten painot ryhmän suurimpaan avaimeseen paikan päällä, mikä soveltuu tilavuuden rajoittamiseen tilastoissa. Kun kapasiteetti on yli yksi, pienin ja suurin avain säilytetään ja kokonaispaino pysyy ennallaan. Palautusarvo on tämän yhdistelykerran aiheuttama suurin kertyneen rivimäärän virhe. Useiden puristuskertojen virherajat on laskettava yhteen. Puristettuja painoja ei voida käyttää yksittäisten avainten tarkkoina frekvensseinä.
