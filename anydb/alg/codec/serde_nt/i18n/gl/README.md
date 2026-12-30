# serde_nt

[NestedText](https://nestedtext.org) é para ficheiros de configuración e texto editado manualmente.

Ao integrarse co ecosistema [serde](https://serde.rs), construír primeiro unha árbore intermedia e logo converter engade sobrecarga de asignacións no montón e copias.

`serde_nt` baséase en [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) para ofrecer deserialización e serialización por fluxos.

A desen_serialización admite préstamos sen copia de `&str` e `Cow<str>`; os valores de folla mapeanse desde cadenas a números, booleanos, caracteres e enumeracións.

## Uso

O código de exemplo está en [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Comando de execución: `cargo run -p serde_nt --example conf`

```rust
//! Desen_serializa NestedText a unha estrutura e logo serialízao de volta a texto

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

## Interface

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Desen_serializa texto NestedText a `T` nun único paso en fluxo, sen construír unha árbore intermedia; pídese directamente `&str` ou `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Desen_serializa dunha árbore de valores `nt_syntax::Value` xa analisada a `T`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Serializa en fluxo nun único paso a texto NestedText, sen asignar unha árbore intermedia de `Value`; a saída remata cun salto de liña.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serializa `T` nun `nt_syntax::Value<'static>` con posuído.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Escribe a árbore de valores `nt_syntax::Value` de volta a texto, coas mesmas regras de composición que `to_string`.

### Error e Result

`Error` inclúe `Syntax(nt_syntax::SyntaxError)` e `Msg(String)`, e ofrece `Error::msg` para construír erros semánticos.

`Result<T>` é un apodo de `Result<T, Error>`.

## Correspondencia de tipos

- As cadenas mapeanse tal cal; os números, os booleanos (`true`/`yes` e `false`/`no`, sen distinguir maiúsculas de minúsculas), `char` e os tipos `FromStr` análízanse como cadenas
- `Option<T>`: un valor baleiro corresponde a `None`, e un valor non baleiro a `Some`
- As listas, as túplas, os mapas e as estruturas corresponden a listas e dicionarios de NestedText
- As enumeracións corresponden a cadenas ou a dicionarios dunha soa chave; ádanse variantes unitarias e variantes con datos
- Ádase `#[serde(untagged)]` e `#[serde(borrow)]`; a desen_serialización por préstamo é sen copia

## Regras de escrita de retorno

- A sangría fíxase a 2 espazos; as cadenas con saltos de liña ou espazos en extremos escríbense como bloques multi-liña `>`
- As chaves que non se poden escribir nunha liña (que conteñan `: `, espazos en extremos, saltos de liña, ou que comezen por un símbolo de sintaxe) reescríbense como chaves multi-liña `: `
- Unha lista baleira escríbase como `[]`, un dicionario baleiro como `{}`, e unha cadena baleira como `key:`
- `\r\n` e `\r` en solitario escríbense uniformemente como `\n`

## Erros

NestedText non ten restricións de esquema; os erros sintácticos anúncianse liña a liña.

As mensaxes son idénticas palabra a palabra á implementación oficial, por exemplo `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`

As descordanzas de tipo en `from_str` e `from_value` clasifícanse como `Error::Msg`, sen número de liña.

## Rendemento

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) proba real: 200 dicionarios anidados, `aarch64`, `--profile bench`, tempo por operación e número de asignacións no montón.

| Operación                   | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Número de alocacións |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Verificación da sintaxe     | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849          |
| Análise a árbore de valores | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849        |
| Desserialización (posesión) | 130 µs                   | 379 µs                                       | 2,438 vs 17,682      |
| Desserialización (préstamo) | 101 µs                   | 379 µs                                       | 638 vs 17,682        |
| Serialización               | 40 µs                    | 289 µs                                       | 2 vs 10,415          |

## Limitacións

- Non se admiten matrices de bytes; NestedText non ten tipos binarios
- As chaves dos dicionarios deben serializarse como cadenas; usar listas ou dicionarios como chave xera un erro

As probas de consistencia cubren 148 casos do conxunto de probas oficial; tras retroescribir un documento válido, a reanálise mantén a árbore de valores inalterada.

A comparación palabra a palabra das mensaxes de erro e dos números de liña vease nas probas de `nt_syntax`.
