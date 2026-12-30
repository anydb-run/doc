# Tizedes számok bináris kódolása és dekódolása

Átváltás a PostgreSQL bináris numerikus formátuma és a tizedes együtthatók között. Csak a mező tartalmát olvassa és írja, a hossz-előtaggal a hívó fél foglalkozik. A gyakori egész együtthatók közvetlenül a vermen csoportosulnak, a dekódolás a bemenetet kölcsönzi, és csak az egész tartomány túllépésekor készül tizedes karakterlánc.

Ez a csomag a `NUMERIC`-et kezeli. A dátumot, időt és intervallumot ugyanazon munkaterület [pg_temporal_wire](../../../pg_temporal_wire) modulja kezeli. Az adatbázistípus-átalakítás és a protokollhiba-leképezés a `db/pg/proto`-ban marad.

## Használat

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

Az együttható tíz negatív skálájának hatványával szorozva adja a tényleges értéket. A `write_i128` nem negatív skálát fogad el, a `write_coefficient` opcionális előjellel ellátott tizedes egész karakterláncot is elfogad, és a negatív skálát is támogatja. A `Special::write` nem számot vagy plusz/mínusz végtelent ír. Az írás a meglévő pufferhez fűződik, érvénytelen paraméter esetén az eredeti tartalom megmarad.

A `Numeric::decode` ellenőrzi a teljes adatsort, és visszaadja az egész együtthatót és a skálát, a pontos tizedes szöveget vagy a speciális értéket. A megjelenített skála legfeljebb 16383, a súly előjeles rövid egész szám, a csoportok száma előjel nélküli rövid egész szám. A felesleges bájtok, az illegális csoportok és a megjelenített pontosságot meghaladó nem nulla számok hibát jeleznek.
