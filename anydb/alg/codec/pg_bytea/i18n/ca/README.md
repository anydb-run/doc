# Codificació i descodificació textual de camps binaris

Llegeix el text hexadecimal i el text amb escapes d’estil antic dels camps binaris de PostgreSQL. Per a l’entrada normal, es reutilitza directament el tall original; per a l’entrada amb escapes, es reutilitza el búfer del cridant. En enviar valors del protocol binari, es poden transmetre directament els bytes originals.

## Ús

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

`write` afegeix a un búfer existent text hexadecimal en minúscules amb el prefix `\x`. `encode` retorna una cadena nova. Quan no calgui cap prefix, es poden utilitzar `write_hex` o `encode_hex`. Per afegir a una cadena existent nombres sense prefix, utilitzeu `append_hex`.

`decode` accepta els prefixes `\x` o `\X` i exigeix que cada byte correspongui a dos dígits hexadecimals consecutius, sense ometre espais en blanc. Sense prefix, dues barres invertides representen una barra invertida, i els escapes octals de tres dígits només poden estar compresos entre `\000` i `\377`. En cas d’error, es buida el contingut temporal i es conserva la capacitat.

Si cal conservar el resultat de manera independent, utilitzeu `decode_owned`. Per processar per separat nombres hexadecimals sense prefix, utilitzeu `decode_hex`. Les matrius i els fitxers importats poden haver processat ja els escapes externs; el cridant ha de determinar primer la capa de codificació en què es troba el camp.

Per imprimir text hexadecimal sense prefix en un fitxer o terminal, `write_hex_to` codifica per lots a la pila i escriu com a màxim 512 bytes cada vegada; si es produeix un error d’escriptura, retorna immediatament. Quan l’anàlisi només permet escapes d’un o dos dígits hexadecimals, utilitzeu `hex_digit` per llegir un sol caràcter, tant en majúscules com en minúscules.
