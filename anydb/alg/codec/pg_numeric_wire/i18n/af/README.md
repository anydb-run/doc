# Binêre kodeer- en dekodeermetodes vir desimale getalle

Skakel tussen PostgreSQL se binêre getalformaat en desimale koëffisiënte. Slegs die veldinhoud word gelees en geskryf; die lengtevoorvoegsel word deur die oproeper hanteer. Algemene heelgetal-koëffisiënte word direk op die stapel gegroepeer; dekodering leen van die inset, en slegs wanneer die heelgetalbereik oorskry word, word 'n desimale tekenreeks geskep.

Hierdie pakket hanteer `NUMERIC`. Datums, tye en intervalle word deur [pg_temporal_wire](../../../pg_temporal_wire) in dieselfde werkspasie hanteer. Databasetipe-omskakeling en protokol-fouttoewysasie bly in `db/pg/proto`.

## Gebruik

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

Die koëffisiënt word met tien tot die mag van die negatiewe skaal vermenigvuldig om die werklike waarde te kry. `write_i128` aanvaar 'n nie-negatiewe skaal, `write_coefficient` aanvaar 'n desimale heelgetaltekenreeks met 'n opsionele plusteken of minteken, en ondersteun ook negatiewe skale. `Special::write` skryf nie-getalle of positiewe en negatiewe oneindigheid. Skryfwerk word by die bestaande buffer gevoeg; wanneer parameters ongeldig is, word die oorspronklike inhoud behou.

`Numeric::decode` valideer die hele datastroom en gee die heelgetal-koëffisiënt en skaal, presiese desimale teks of 'n spesiale waarde terug. Die vertoonskaal is hoogstens 16383, die gewig is 'n getekende kortheelgetal en die aantal groepe is 'n ongetekende kortheelgetal. Oortollige grepe, ongeldige groepe en nie-nul-syfers wat die vertoonpresisie oorskry, gee almal 'n fout.
