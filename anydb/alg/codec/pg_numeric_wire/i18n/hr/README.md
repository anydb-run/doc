# Binarno kodiranje i dekodiranje decimalnih brojeva

Konverzija između binarnog numeričkog formata u PostgreSQLu i decimalnih koeficijenata. Čitaju se i zapisuju samo sadržaji polja, dok se prefiks duljine obrađuje na strani pozivatelja. Uobičajeni cjelobrojni koeficijenti grupiraju se izravno na steku; dekodiranje se oslanja na ulaz, a decimalni se niz konstruira tek kada se prekorači raspon cjelobrojnih vrijednosti.

Ovaj paket obrađuje `NUMERIC`. Datume, vrijeme i intervale obrađuje [pg_temporal_wire](../../../pg_temporal_wire) iz istog radnog prostora. Pretvaranje tipova baze podataka i preslikavanje pogrešaka protokola ostaju u `db/pg/proto`.

## Upotreba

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

Koeficijent se množi s deset na negativnu potenciju skale kako bi se dobila stvarna vrijednost. `write_i128` prihvaća nenegativnu skalu, dok `write_coefficient` prihvaća decimalni cijeli broj u obliku niza s opcionalnim predznakom, a podržava i negativne skale. `Special::write` zapisuje nenumeričke vrijednosti te pozitivnu i negativnu beskonačnost. Zapisivanje se nastavlja na postojeći međuspremnik, a pri nevaljanim parametrima njegov se sadržaj ostavlja nepromijenjenim.

`Numeric::decode` provjerava cijeli podatak i vraća cjelobrojni koeficijent i skalu, precizan decimalni tekst ili posebnu vrijednost. Prikazana skala može iznositi najviše 16383, težina se predstavlja kao potpisani kratki cijeli broj, a broj grupa kao nepotpisani kratki cijeli broj. Višak bajtova, nevaljane grupe i nulti brojevi izvan prikazane preciznosti dovode do pogreške.
