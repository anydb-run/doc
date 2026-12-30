# Binara kodado kaj malkodado de decaj nombroj

Inter la binara nombra formato de PostgreSQL kaj decaj koeficientoj konverti. Oni legas kaj skribas nur la enhavon de kampoj; la longoprefikson traktas la vokanto. Oftajn entierajn koeficientojn oni rekte grupigas en la stako; malkodado pruntedonas la enigan buferon, kaj decan ĉenon oni konstruas nur kiam la valoro superas la entieran intervalon.

Ĉi tiu pakaĵo traktas `NUMERIC`. Datojn, horojn kaj daŭrojn traktas [pg_temporal_wire](../../../pg_temporal_wire) en la sama laborspaco. Konvertado de datumbazaj tipoj kaj mapado de protokoleraroj restas en `db/pg/proto`.

## Uzo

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

La koeficiento multiplikita per 10 en la potencio −skalo donas la faktan valoron. `write_i128` akceptas nenegativan skalon; `write_coefficient` akceptas decan entieran ĉenon kun opcia signo (+ aŭ −), kaj ankaŭ subtenas negativan skalon. `Special::write` skribas nonombrajn valorojn aŭ pozitiva/negativa senfinecon. Skribado aldoniĝas al la ekzistanta bufero; se la parametroj estas malvalidaj, la originala enhavo restas netuŝita.

`Numeric::decode` kontrolas la tutan datumsegmenton kaj revenas entieran koeficienton kaj skalon, precizan frakcian tekston aŭ specialan valoron. La montrata skalo atingas maksimume 16383; la pezo estas signita mallonga entjero, kaj la nombro de grupoj estas nesignita mallonga entjero. Supraj bajtoj, malvalidaj grupoj kaj nenulaj ciferoj super la montrata precizeco ĉiuj kaŭzas eraron.
