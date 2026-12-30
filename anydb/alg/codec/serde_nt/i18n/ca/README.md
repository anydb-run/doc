# serde_nt

[NestedText](https://nestedtext.org) per a fitxers de configuració i text editat manualment.

En integrar-se amb l'ecosistema [serde](https://serde.rs), construir primer un arbre intermedi i després convertir-lo augmenta el cost d'assignacions al heap i còpies.

`serde_nt` ofereix deserialització i serialització en flux basades en [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax).

La deserialització admet préstecs sense còpia de `&str` i `Cow<str>`; els valors fulla es mapen a partir de cadenes a nombres, booleans, caràcters i enumeracions.

## Ús

El codi d'exemple es troba a [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Ordre d'execució: `cargo run -p serde_nt --example conf`

```rust
//! Deserialitza NestedText en una estructura i la torna a serialitzar com a text

use serde::{Deserialize, Serialize};

#[derive(Debug, PartialEq, Serialize, Deserialize)]
struct Conf {
  host: String,
  port: u16,
  debug: bool,
  tag_li: Vec<String>,
}

fn main() -> serde_nt::Result<()> {
  let text = "host: example.com\nport: 8080\ndebug: no\ntag_li:\n  - alpha\n  - beta\n";
  let conf: Conf = serde_nt::from_str(text)?;
  assert_eq!(conf.port, 8080);

  let out = serde_nt::to_string(&conf)?;
  assert_eq!(serde_nt::from_str::<Conf>(&out)?, conf);
  Ok(())
}
```

## Interfície

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Deserialitza el text NestedText en `T` en un sol pas i en flux, sense construir un arbre intermedi; pot manllevar directament `&str` o `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserialitza en `T` a partir de l'arbre de valors `nt_syntax::Value` ja analitzat.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Serialitza en text NestedText en un sol pas i en flux, sense assignar un arbre `Value` intermedi; la sortida acaba amb un salt de línia.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serialitza `T` en un `nt_syntax::Value<'static>` amb propietat pròpia.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Torna a escriure l'arbre de valors `nt_syntax::Value` com a text; les regles de format són les mateixes que a `to_string`.

### Error i Result

`Error` conté `Syntax(nt_syntax::SyntaxError)` i `Msg(String)`, i proporciona `Error::msg` per construir errors semàntics.

`Result<T>` és un àlies de `Result<T, Error>`.

## Mapatge de tipus

- Les cadenes es mapen tal qual; els nombres, els booleans (`true`/`yes` i `false`/`no`, sense distingir majúscules i minúscules), `char` i els tipus `FromStr` s'analitzen a partir de cadenes
- `Option<T>`: el valor buit correspon a `None` i el valor no buit correspon a `Some`
- Les llistes, les tuples, els mapes i les estructures corresponen a llistes i diccionaris de NestedText
- Les enumeracions corresponen a cadenes o a diccionaris d'una sola clau, i admeten variants unitàries i variants amb dades
- Admet `#[serde(untagged)]` i `#[serde(borrow)]`; la deserialització per préstec és sense còpia

## Regles d'escriptura de retorn

- La indentació és fixa de 2 espais; les cadenes que contenen salts de línia o espais al principi o al final s'escriuen com a blocs multilínia `>`
- Les claus que no es poden escriure en una sola línia (contenen `: `, tenen espais al principi o al final, contenen salts de línia o comencen amb un caràcter introductori de sintaxi) es reescriuen com a claus multilínia `: `
- Les llistes buides s'escriuen `[]`, els diccionaris buits `{}` i les cadenes buides com a `key:`
- `\r\n` i `\r` sols s'escriuen uniformement com a `\n`

## Errors

NestedText no té restriccions d'esquema; els errors de sintaxi es reporten per línia.

Els missatges coincideixen literalment amb la implementació oficial, com ara `invalid indentation.`, `duplicate key: name.` i `expected ‘:’, found ‘}’.`.

Les discrepàncies de tipus de `from_str` i `from_value` es classifiquen com a `Error::Msg`, sense número de línia.

## Rendiment

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): proves reals amb 200 diccionaris niuats, `aarch64`, `--profile bench`, temps per operació i nombre d'assignacions de memòria.

| Operació                     | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Nombre d'assignacions |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Validació de sintaxi         | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849           |
| Anàlisi a arbre de valors    | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849         |
| Desserialització (propietat) | 130 µs                   | 379 µs                                       | 2,438 vs 17,682       |
| Desserialització (préstec)   | 101 µs                   | 379 µs                                       | 638 vs 17,682         |
| Serialització                | 40 µs                    | 289 µs                                       | 2 vs 10,415           |

## Limitacions

- No s'admeten matrius de bytes; NestedText no té tipus binaris
- Les claus de diccionari s'han de serialitzar com a cadenes; usar llistes o diccionaris com a clau provoca un error

Les proves de conformitat cobreixen 148 casos del conjunt oficial de proves; els documents vàlids, després de reescriure's i tornar-se a analitzar, conserven l'arbre de valors sense canvis.

La comparació literal dels missatges d'error i els números de línia es troba a les proves de `nt_syntax`.
