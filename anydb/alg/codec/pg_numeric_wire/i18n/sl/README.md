# Binarno kodiranje in dekodiranje decimalnih števil

Pretvarjanje med binarno numerično obliko PostgreSQL in decimalnimi koeficienti. Berljiva polja se pišejo neposredno, predpone dolžine pa obdeluje klicatelj. Običajni celoštevilski koeficienti se neposredno združujejo v skupine na skladu; dekodiranje uporablja vhodne podatke, decimalne nize pa se ustvarijo le, če vrednost preseže obseg celih števil.

Ta paket obravnava tip `NUMERIC`. Datume, ure in intervale obdeluje [pg_temporal_wire](../../../pg_temporal_wire) v istem delovnem območju. Pretvarjanje podatkovnih tipov in preslikovanje napak protokola ostajata v `db/pg/proto`.

## Uporaba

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

Dejansko vrednost dobimo tako, da koeficient pomnožimo z deset na negativno potenco skaliranja. `write_i128` sprejme nenegativno skaliranje, `write_coefficient` pa decimalno celoštevilska besedila z neobveznim predznakom; podpira tudi negativno skaliranje. `Special::write` zapiše neštevilsko vrednost ali pozitivno oziroma negativno neskončnost. Pisanje se nadaljuje v obstoječem pomnilniškem polju; če so parametri neveljavni, se prvotna vsebina ohrani.

`Numeric::decode` preveri celoten podatkovni blok in vrne celoštevilski koeficient in skaliranje, natančno decimalno besedilo ali posebno vrednost. Prikazano skaliranje znaša največ 16383, utež je predznakovano kratko celo število, število skupin pa nepredznakovano kratko celo število. Odvečni bajti, neveljavne skupine in ničelne številke, ki presegajo prikazno natančnost, povzročijo napako.
