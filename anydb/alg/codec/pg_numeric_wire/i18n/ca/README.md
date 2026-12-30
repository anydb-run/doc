# Codificació i descodificació binària de nombres decimals

Converteix entre el format numèric binari de PostgreSQL i els coeficients decimals. Només es llegeixen i escriuen els camps; el prefix de longitud el gestiona el cridaner. Els coeficients enters habituals s'agrupen directament a la pila; la descodificació reutilitza l'entrada i només es construeix una cadena decimal quan se supera el rang dels enters.

Aquest paquet gestiona `NUMERIC`. Les dates, les hores i els intervals els gestiona [pg_temporal_wire](../../../pg_temporal_wire) dins del mateix espai de treball. La conversió de tipus de base de dades i el mapatge d'errors de protocol romanen a `db/pg/proto`.

## Ús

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

El coeficient multiplicat per deu elevat a menys l'escala dóna el valor real. `write_i128` accepta una escala no negativa; `write_coefficient` accepta una cadena d'enters decimals amb un signe opcional i també admet escales negatives. `Special::write` escriu valors no numèrics o infinit positiu o negatiu. L'escriptura s'afegeix al búfer existent i, si els paràmetres són invàlids, es conserva el contingut original.

`Numeric::decode` valida tot el bloc de dades i retorna el coeficient enter i l'escala, el text decimal exacte o un valor especial. L'escala mostrada és com a màxim 16383; el pes és un enter curt amb signe i el nombre de grups és un enter curt sense signe. Els bytes sobrants, els grups no vàlids i els dígits diferents de zero que superen la precisió mostrada provoquen un error.
