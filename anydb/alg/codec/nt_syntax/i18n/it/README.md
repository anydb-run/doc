# nt_syntax

Quando si analizza [NestedText](https://nestedtext.org), suddividere la tokenizzazione lessicale, la validazione dell'indentazione e la costruzione dell'albero dei valori in più passate di scansione comporta numerose allocazioni heap e copie.

`nt_syntax` completa in un'unica passata la validazione sintattica, l'analisi dell'albero dei valori a copia zero, la scansione in streaming a livello di riga e l'estrazione del sottoinsieme i18n.

Le chiavi e i valori su singola riga prendono in prestito direttamente la slice di input.

I moduli superiori [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) e [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) si basano tutti su questo livello di sintassi.

## Uso

Per il codice dimostrativo, si veda [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Comando di esecuzione: `cargo run -p nt_syntax --example parse`

```rust
//! Valida e analizza NestedText, estrae l'albero del sottoinsieme i18n con numeri di riga

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("documento non vuoto");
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

## Interfaccia

### check

`pub fn check(src: &str) -> Result<()>`

Valida la sintassi in un'unica passata e rifiuta inoltre i CR nudi all'interno delle righe, per evitare disallineamenti nella scrittura delle righe.

Gli errori di sintassi hanno priorità rispetto agli errori di limitazione del sottoinsieme; con input non conforme non viene segnalato erroneamente come limite di CR nudi.

### validate

`pub fn validate(src: &str) -> Result<()>`

Valida solo la sintassi del documento, senza costruire contenitori né concatenare stringhe multiriga.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Analizza il documento come `Value`; un documento vuoto o un input contenente solo commenti e righe vuote restituisce `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Analizza l'albero del sottoinsieme i18n e restituisce un elenco di `Entry` con numeri di riga a partire da 1.

Supporta il dizionario radice, dizionari annidati, stringhe su una o più righe ed elenchi di sole stringhe.

Le forme che esulano dal sottoinsieme (top level non dizionario, collezioni inline, chiavi multiriga, liste annidate, CR nudi all'interno delle righe) completano prima la validazione sintattica.

Successivamente viene segnalato `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Esegue prima `check`, poi scansiona i segmenti di valore traducibili, restituendo intervallo di byte, indentazione, struttura di riga e testo; i valori vuoti non producono elementi.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Analizza a copia zero una collezione inline su singola riga `[...]` o `{...}` come `Value`.

### line_iter e Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Produce in streaming oggetti `Line` non vuoti e non commenti:

- `line_no`: numero di riga
- `start` / `end` / `after`: offset di inizio e fine della riga corrente e offset in byte di inizio della riga successiva
- `depth` / `rest`: numero di spazi di indentazione e corpo senza indentazione

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Fornisce i metodi `empty_str`, `as_str`, `as_list`, `as_dict` e `into_owned`.

### Entry e Node

`Entry<'a>` registra la chiave di dizionario `key`, il numero di riga `line_no` e il nodo valore `node`.

`Node<'a>` distingue `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` e `Dict(Vec<Entry<'a>>)`.

### Item e Kind

`Item<'a>` memorizza l'intervallo di byte `span`, il numero di spazi di indentazione `indent`, la struttura di riga `kind` e il testo `text`.

`Kind<'a>` distingue `Block` (blocco multiriga `>`), `List` (elemento di elenco `-`) e `Dict(&'a str)` (etichetta di dizionario con i due punti).

### render_inline, render_block e push_indent

Primitive di riscrittura:

- `render_inline(out, indent, tag, text)`: scrive l'etichetta e il valore su una singola riga; quando `text` contiene un ritorno a capo o un elemento di elenco nella forma `key: val`, passa a un blocco `>`
- `render_block(out, indent, text)`: scrive come blocco multiriga `>`, uniformando `\r\n` e `\r` a `\n`
- `push_indent(out, indent)`: scrive in blocco gli spazi di indentazione iniziali

### SyntaxError e Result

`SyntaxError` si divide in errore di sintassi `Line { line_no, msg }` e limitazione del sottoinsieme `Unsupported { line_no, msg }`.

Fornisce i metodi `line`, `unsupported`, `is_unsupported` e `dup_key`.

`Result<T>` è un alias di `Result<T, SyntaxError>`.

## Semantica

- La macchina a stati completa in un'unica traversata la classificazione delle righe, la validazione dell'indentazione, il controllo delle chiavi duplicate e la costruzione dell'albero; `validate` usa la stessa macchina a stati ma non alloca contenitori
- Le chiavi e i valori su singola riga prendono in prestito la slice di input; le stringhe vengono allocate solo durante la fusione di blocchi `>` multiriga
- I 148 casi di test della suite ufficiale NestedText passano tutti; 66 casi UTF-8 confrontano puntualmente messaggi e numeri di riga, mentre altri 2 casi non UTF-8 vengono rifiutati a livello di decodifica
- Il limite massimo di annidamento è 256; superato tale limite viene restituito un errore, senza overflow dello stack del thread chiamante
- Dopo aver rimosso righe vuote e commenti, le righe `>` adiacenti con la stessa indentazione vengono fuse in un unico valore; lo `span` di `scan` copre l'intero blocco multiriga
- Estensione che supporta la mappatura inline di elenchi `- <key>: <value>` (chiavi limitate a lettere ASCII, cifre e `_`/`-`/`.`); `parse_tree` e `scan` rifiutano questa forma
