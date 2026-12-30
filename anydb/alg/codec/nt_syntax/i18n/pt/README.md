# nt_syntax

Na análise do [NestedText](https://nestedtext.org), a segmentação léxica, a validação de indentação e a construção da árvore de valores divididas em múltiplas varreduras causam várias alocações de pilha e cópias.

`nt_syntax` conclui a validação sintática, a análise da árvore de valores sem cópia, a varredura em streaming por linha e a extração do subconjunto de internacionalização em uma única varredura.

Chaves e valores de linha única emprestam diretamente os fatias de entrada.

As camadas superiores [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) e [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) são todas baseadas nesta camada de sintaxe.

## Uso

O código de demonstração está em [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Comando de execução: `cargo run -p nt_syntax --example parse`

```rust
//! Valida e analisa o NestedText, extraindo a árvore do subconjunto i18n com números de linha

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("documento não vazio");
  assert!(matches!(value, Value::Dict(_)));
  let dict = value.as_dict().unwrap();
  assert_eq!(dict[0].1.as_str(), Some("example.com"));
  assert_eq!(dict[2].1.as_list().unwrap().len(), 2);

  let entry_li = parse_tree(src)?;
  assert_eq!(entry_li[0].key, "host");
  assert_eq!(entry_li[2].key, "tag_li");
  Ok(())
}
```

## Interface

### check

`pub fn check(src: &str) -> Result<()>`

Valida a sintaxe em uma única varredura e rejeita explicitamente CR solto na linha, evitando deslocamento na escrita por linha.

Erros de sintaxe têm prioridade sobre restrições do subconjunto; entradas não conformes não são erroneamente reportadas como restrição de CR solto.

### validate

`pub fn validate(src: &str) -> Result<()>`

Valida apenas a sintaxe do documento, sem construir contêineres nem concatenar strings de múltiplas linhas.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Analisa o documento como `Value`; documentos vazios ou entradas contendo apenas comentários e linhas em branco retornam `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Analisa a árvore do subconjunto de internacionalização, retornando uma lista de `Entry` com números de linha baseados em 1.

Suporta dicionário raiz, dicionários aninhados, strings de uma ou múltiplas linhas e listas de strings puras.

Sintaxes fora do subconjunto (nível superior não-dicionário, coleções inline, chaves de múltiplas linhas, listas aninhadas, CR solto na linha) primeiro completam a validação sintática.

Em seguida, é reportado `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Executa primeiro `check`, depois varre trechos de valores traduzíveis, retornando intervalos de bytes, indentação, estrutura de linha e texto; valores vazios não geram itens.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Analisa sem cópia coleções inline de uma linha `[...]` ou `{...}` como `Value`.

### line_iter e Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Produz em streaming `Line` não vazias e não comentários:

- `line_no`: número da linha
- `start` / `end` / `after`: offsets de início e fim da linha atual e offset de bytes do início da próxima linha
- `depth` / `rest`: número de espaços de indentação e corpo sem indentação

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Fornece os métodos `empty_str`, `as_str`, `as_list`, `as_dict` e `into_owned`.

### Entry e Node

`Entry<'a>` registra a chave de dicionário `key`, o número da linha `line_no` e o nó de valor `node`.

`Node<'a>` distingue `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` e `Dict(Vec<Entry<'a>>)`.

### Item e Kind

`Item<'a>` armazena o intervalo de bytes `span`, o número de espaços de indentação `indent`, a estrutura de linha `kind` e o texto `text`.

`Kind<'a>` distingue `Block` (bloco multilinha `>`), `List` (item de lista `-`) e `Dict(&'a str)` (etiqueta de dicionário com dois-pontos).

### render_inline, render_block e push_indent

Primitivas de escrita:

- `render_inline(out, indent, tag, text)`: escreve etiqueta e valor em uma linha; quando `text` contém quebra de linha ou item de lista no formato `key: val`, converte em bloco `>`
- `render_block(out, indent, text)`: escreve como bloco multilinha `>`, normalizando `\r\n` e `\r` para `\n`
- `push_indent(out, indent)`: escreve em lote os espaços de indentação pregressa

### SyntaxError e Result

`SyntaxError` é dividido em erro sintático `Line { line_no, msg }` e restrição do subconjunto `Unsupported { line_no, msg }`.

Fornece os métodos `line`, `unsupported`, `is_unsupported` e `dup_key`.

`Result<T>` é um alias para `Result<T, SyntaxError>`.

## Semântica

- A máquina de estados conclui a classificação de linhas, validação de indentação, verificação de chaves duplicadas e construção da árvore em uma única varredura; `validate` usa a mesma máquina de estados sem alocar contêineres
- Chaves e valores de linha única emprestam fatias de entrada; strings são alocadas apenas ao mesclar blocos multilinha `>`
- Os 148 casos do conjunto de testes oficial do NestedText passam integralmente; os 66 casos UTF-8 são verificados item a item quanto ao texto e ao número da linha, e os outros 2 casos não-UTF-8 são rejeitados na camada de decodificação
- Profundidade máxima de aninhamento de 256; ao exceder, é retornado um erro, sem estourar a pilha da chamada da thread
- Após remover linhas em branco e comentários, linhas adjacentes `>` com a mesma indentação são mescladas em um único valor; o `span` do `scan` cobre todo o bloco multilinha
- Suporte estendido para mapeamento inline de lista `- <key>: <value>` (chaves restritas a letras ASCII, dígitos e `_`/`-`/`.`); `parse_tree` e `scan` rejeitam essa sintaxe
