# Tietorajojen skannaus lohkosten yli

Etsii kokonaiset tallenteet mielivaltaisesti jaetusta tavustrommasta. Skanneri säilyttää kentän aloitus-, lainaus- ja escape-tilan ilman, että se tallentaa syötteitä tai varaa muistia. Sopii erottelimerkittyjen tekstien lukemiseen lohko kerrallaan tai koodattujen tallenteiden lähettämiseen rivi kerrallaan.

## Käyttö

```rust
use record_boundary::Scanner;

fn main() {
  let mut scan = Scanner::csv(b',', b'"', b'"');
  assert_eq!(scan.feed(b"1,\"two\n"), None);
  assert_eq!(scan.feed(b"lines\"\nnext"), Some(7));
  let mut row = scan.split(b"a,b\r\nc,d");
  assert_eq!(row.next(), Some(&b"a,b\r\n"[..]));
  assert_eq!(row.next(), Some(&b"c,d"[..]));
}
```

`Scanner::csv` vastaanottaa erottimen, lainausmerkin ja escape-merkin järjestyksessä. Lainausmerkki avaa lainauksen vain kentän alussa. Kun lainausmerkki ja escape-merkki ovat samat, kaksi peräkkäistä lainausmerkkiä tarkoittaa kirjaimellista lainausmerkkiä. Tunnistetaan oikein vaikka nämä kaksi tavua olisivat erillisissä datalohkoissa. `Scanner::text` ohittaa yhden tavun escape-merkin jälkeen.

`feed` vastaanottaa vain skannaamattoman osan. Palautetun pituuden laskenta alkaa nykyisen viipaleen alusta ja sisältää loppurivin. Kun raja tavataan, tila nollataan automaattisesti, ja jäljellä oleva viipale voidaan syöttää eteenpäin. Palautus `None` tarkoittaa, että nykyinen lohko on käytetty loppuun; tila säilytetään ja seuraava lohko syötetään. Kun nykyinen tallenne hylätään, kutsutaan `reset`.

`split` lainaa suoraan kokonaisesta buferista tallenteet ja säilyttää rivinpäätteet sekä viimeisen osuuden, jossa ei ole rivinvaihtoa. Se jakaa vain rajat. Syötteen lopussa se, otetaanko puutteellisia lainausmerkkejä vastaan ja miten kenttävirheet raportoidaan, määrää ylätasoparsija.
