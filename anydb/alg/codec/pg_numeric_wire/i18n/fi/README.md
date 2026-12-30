# Kymmenjärjestelmäisten lukujen binäärikoodaus ja -purku

Muuntaa PostgreSQLin binääristen lukumuotojen ja kymmenjärjestelmän kertoimien välillä. Kirjoittaa ja lukee vain kenttien sisältöä; pituusetuli käsitellään kutsujan puolella. Tavalliset kokonaislukukertoimet ryhmitellään suoraan pinolle, purku lainaa syötettä, ja kymmenjärjestelmäinen merkkijono rakennetaan vasta, kun arvo ylittää kokonaislukujen esitysvälin.

Tämä paketti käsittelee tyyppiä `NUMERIC`. Päivät, kellonajat ja aikavälit käsittelee samassa työtilassa oleva [pg_temporal_wire](../../../pg_temporal_wire). Tietokantatyyppien muunnokset ja protokollavirheiden kartoitus jäävät moduuliin `db/pg/proto`.

## Käyttö

```rust
use pg_numeric_wire::Numeric;

fn main() {
  let mut buf = Vec::new();
  Numeric::write_i128(&mut buf, -12345, 2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(-12345, 2));
  buf.clear();
  Numeric::write_coefficient(&mut buf, "123", -2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(12300, 0));
}
```

Kerroin kerrottuna kymmenen negatiivisen skaalan potenssilla antaa todellisen arvon. `write_i128` hyväksyy ei-negatiivisen skaalan, `write_coefficient` hyväksyy kymmenjärjestelmäisen kokonaislukumerkkijonon, jossa voi olla valinnainen etumerkki, ja tukee myös negatiivista skaalaa. `Special::write` kirjoittaa arvon, joka ei ole numero, tai positiivisen tai negatiivisen äärettömän. Kirjoitus lisätään olemassa olevaan puskuriin, ja virheellisillä parametreilla alkuperäinen sisältö säilyy.

`Numeric::decode` tarkistaa koko data-alueen ja palauttaa kokonaislukukertoimen ja skaalan, tarkan desimaalitekstin tai erityisarvon. Näkyvä skaala on enintään 16383, paino on etumerkillinen lyhyt kokonaisluku ja ryhmien määrä etumerkitön lyhyt kokonaisluku. Ylimääräiset tavut, kelvottomat ryhmät ja nollasta poikkeavat numerot, jotka ylittävät näkyvän tarkkuuden, aiheuttavat virheen.
