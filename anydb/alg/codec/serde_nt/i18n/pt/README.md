# serde_nt

[NestedText](https://nestedtext.org) para arquivos de configuração e textos editados manualmente.

Ao integrar com o ecossistema [serde](https://serde.rs), construir primeiro uma árvore intermediária e depois converter aumenta a sobrecarga de alocação no heap e de cópia.

`serde_nt` oferece desserialização e serialização em fluxo com base em [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax).

A desserialização oferece empréstimo sem cópia de `&str` e `Cow<str>`, e valores folha são mapeados a partir de strings para números, booleanos, caracteres e enums.

## Uso

O código de demonstração está em [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Comando para executar: `cargo run -p serde_nt --example conf`

```rust
//! Desserializa NestedText em uma struct e depois serializa de volta para texto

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

Desserializa texto NestedText em `T` em streaming de passagem única, sem construir uma árvore intermediária, podendo emprestar diretamente `&str` ou `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Desserializa para `T` a partir da árvore de valores `nt_syntax::Value` já analisada.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Serializa em streaming de passagem única para texto NestedText, sem alocar uma árvore `Value` intermediária; a saída termina com uma quebra de linha.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serializa `T` em um `nt_syntax::Value<'static>` com ownership.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Grava a árvore de valores `nt_syntax::Value` de volta em texto, com as mesmas regras de formatação de `to_string`.

### Error e Result

`Error` contém `Syntax(nt_syntax::SyntaxError)` e `Msg(String)`, e oferece `Error::msg` para construir erros semânticos.

`Result<T>` é um alias de `Result<T, Error>`.

## Mapeamento de tipos

- Strings são mapeadas como estão; números, booleanos (`true`/`yes` e `false`/`no`, sem diferenciar maiúsculas de minúsculas), `char` e tipos `FromStr` são analisados a partir de strings
- `Option<T>`: valor vazio corresponde a `None`, valor não vazio corresponde a `Some`
- Listas, tuplas, mapas e structs correspondem a listas e dicionários do NestedText
- Enums correspondem a strings ou dicionários de chave única, com suporte a variantes unitárias e variantes com dados
- Suporta `#[serde(untagged)]` e `#[serde(borrow)]`; a desserialização por empréstimo é sem cópia

## Regras de escrita

- Indentação fixa de 2 espaços; strings que contêm quebras de linha ou espaços em branco no início/fim são escritas como blocos multilinha `>`
- Chaves que não podem ser escritas em uma única linha (contêm `: `, espaços em branco no início/fim, quebras de linha, ou começam com um caractere de introdução da sintaxe) são reescritas como chaves multilinha `: `
- Listas vazias são escritas como `[]`, dicionários vazios como `{}`, e strings vazias como `key:`
- `\r\n` e `\r` isolado são uniformemente escritos como `\n`

## Erros

NestedText não tem restrições de esquema; erros de sintaxe são reportados por linha.

As mensagens são idênticas palavra por palavra às da implementação oficial, como `invalid indentation.`, `duplicate key: name.` e `expected ‘:’, found ‘}’.`.

Incompatibilidades de tipo em `from_str` e `from_value` são classificadas como `Error::Msg`, sem número de linha.

## Desempenho

Teste prático com [`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): 200 dicionários aninhados, `aarch64`, `--profile bench`, tempo por operação e número de alocações no heap.

| Operação                        | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Nº de alocações |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Validação de sintaxe            | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 vs 13.849     |
| Parse para árvore de valores    | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 vs 13.849   |
| Deserialização (com posse)      | 130 µs                   | 379 µs                                       | 2.438 vs 17.682 |
| Deserialização (por empréstimo) | 101 µs                   | 379 µs                                       | 638 vs 17.682   |
| Serialização                    | 40 µs                    | 289 µs                                       | 2 vs 10.415     |

## Limitações

- Não suporta arrays de bytes; NestedText não tem tipo binário
- Chaves de dicionário devem ser serializadas como strings; usar listas ou dicionários como chave gera erro

Os testes de conformidade cobrem 148 casos do conjunto de testes oficial; documentos válidos, após gravação de volta e nova análise, mantêm a árvore de valores inalterada.

A comparação palavra por palavra das mensagens de erro e dos números de linha está nos testes de `nt_syntax`.
