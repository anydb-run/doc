# Kódovanie a dekódovanie desatinných čísel do binárneho formátu

Konvertuje medzi binárnym číselným formátom PostgreSQL a desatinnými koeficientmi. Zapísané a prečítané sú iba obsahy polí, predponu dĺžky spracúva volajúca strana. Bežné celočíselné koeficienty sa priamo zoskupujú na zásobníku, dekódovanie požičiava si vstup a desatinný reťazec sa vytvára až vtedy, keď hodnota presiahne celočíselný rozsah.

Tento balík spracúva `NUMERIC`. Dátumy, časy a intervaly spracúva [pg_temporal_wire](../../../pg_temporal_wire) z rovnakého pracovného priestoru. Konverzie databázových typov a mapovanie chýb protokolu zostávajú v `db/pg/proto`.

## Použitie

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

Skutočnú hodnotu získame vynásobením koeficientu desiatou mocninou na zápornú škálu. `write_i128` prijíma nezápornú škálu, `write_coefficient` prijíma desatinný reťazec celého čísla s voliteľným znamienkom plus alebo mínus a podporuje aj zápornú škálu. `Special::write` zapisuje nečíslo alebo kladné či záporné nekonečno. Zápis sa pripája k existujúcemu vyrovnávaciemu poľu; pri neplatných parametroch zostáva jeho pôvodný obsah zachovaný.

`Numeric::decode` overí celý údajový blok a vráti celočíselný koeficient a škálu, presný desatinný text alebo špeciálnu hodnotu. Zobrazovaná škála má hodnotu najviac 16383, váha je znamienkové krátke celé číslo a počet skupín je bez znamienka krátke celé číslo. Nadbytočné bajty, neplatné skupiny a nenulové číslice presahujúce zobrazovanú presnosť vyvolajú chybu.
