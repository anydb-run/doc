# Binäärikenttien tekstimuotoinen koodaus ja purku

Lue PostgreSQLin binäärikenttien heksadesimaalitekstiä ja vanhan tyylin escape-tekstiä. Tavallinen syöte lainaa alkuperäisen sliisin suoraan, escape-syöte käyttää kutsujan puskuria uudelleen. Binäärisen protokollan arvoa lähetettäessä alkuperäiset tavut voidaan siirtää sellaisenaan.

## Käyttö

```rust
use pg_bytea::{decode, encode};

fn main() {
  let mut scratch = Vec::new();
  let text = encode(&[0, 92, 255]);
  assert_eq!(text, r"\x005cff");
  assert_eq!(decode(text.as_bytes(), &mut scratch).unwrap(), [0, 92, 255]);
  assert_eq!(decode(br"cat\000", &mut scratch).unwrap(), b"cat\0");
}
```

`write` lisää olemassa olevaan puskuuriin heksadesimaalitekstiä, jossa on `\x`-esipäättely ja pienet kirjaimet. `encode` palauttaa uuden merkkijonon. Jos esipäättelyä ei tarvita, voi käyttää `write_hex`- tai `encode_hex`-toimintoa. Olemassa olevaan merkkijonoon lisätään esipäättelytön heksadesimaalidigi käyttäen `append_hex`-toimintoa.

`decode` hyväksyy `\x`- tai `\X`-esipäättelyn ja vaatii, että jokainen tavu vastaa peräkkäisiä kahta heksadesimaalidigitiä, eikä välilyöntejä ohita. Ilman esipäättelyä kaksoistakaverkku edustaa yhtä takaverkkuja, ja kolmen merkin oktaali-escapet voivat olla ainoastaan välillä `\000`–`\377`. Virhetilanteessa väliaikainen sisältö tyhjennetään, mutta kapasiteetti säilytetään.

Jos tuloksen tulee olla itsenäinen kopio, käytä `decode_owned`. Jos käsitellään pelkkää heksadesimaalidigiä ilman esipäättelyä, käytä `decode_hex`. Taulukot ja tuodut tiedostot voivat jo sisältää ulkotasolla käsitellyn escapauksen; kutsujan tulee ensin määrittää, millä koodauskerroksella kenttä sijaitsee.

Kun heksadesimaalitekstiä ilman esipäättelyä kirjoitetaan tiedostoon tai päätteeseen, `write_hex_to` koodaa pinossa erissä, enintään 512 tavua kerrallaan, ja palauttaa heti kirjoitusvirheessä. Jos escapaus sallii vain yhden tai kahden heksadesimaalidiggin, käytä `hex_digit`-toimintoa yksittäisen merkin lukemiseen; isot ja pienet kirjaimet ovat molemmat sallittuja.
