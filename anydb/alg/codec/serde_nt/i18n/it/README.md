# serde_nt

[NestedText](https://nestedtext.org) per file di configurazione e testi modificabili manualmente.

Quando si integra con l'ecosistema [serde](https://serde.rs), costruire prima un albero intermedio e poi convertirlo aumenta i costi di allocazione heap e copia.

`serde_nt` si basa su [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) per la deserializzazione e la serializzazione in streaming.

La deserializzazione supporta prestiti zero-copy di `&str` e `Cow<str>`; i valori foglia vengono mappati come stringhe a numeri, booleani, caratteri ed enum.

## Utilizzo

Per il codice di esempio, vedere [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Comando di esecuzione: `cargo run -p serde_nt --example conf`

```rust
//! Deserializza NestedText in una struct e poi la serializza di nuovo in testo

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

## Interfaccia

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Deserializza il testo NestedText in `T` in un'unica passata streaming, senza costruire un albero intermedio; può prendere in prestito direttamente `&str` o `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserializza in `T` da un albero di valori `nt_syntax::Value` già analizzato.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Serializza in testo NestedText in un'unica passata streaming, senza allocare un albero `Value` intermedio; l'output termina con un carattere di nuova riga.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serializza `T` in un `nt_syntax::Value<'static>` con ownership.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Riscrive su testo l'albero di valori `nt_syntax::Value`, con le stesse regole di formattazione di `to_string`.

### Error e Result

`Error` contiene `Syntax(nt_syntax::SyntaxError)` e `Msg(String)`, e fornisce `Error::msg` per costruire errori semantici.

`Result<T>` è un alias di `Result<T, Error>`.

## Mappatura dei tipi

- Le stringhe vengono mappate così come sono; numeri, booleani (`true`/`yes` e `false`/`no`, senza distinzione tra maiuscole e minuscole), `char` e tipi `FromStr` vengono analizzati come stringhe
- `Option<T>`: il valore vuoto corrisponde a `None`, il valore non vuoto corrisponde a `Some`
- Liste, tuple, mappe e struct corrispondono a liste e dizionari NestedText
- Le enum corrispondono a stringhe o a dizionari a chiave singola; sono supportate varianti unitarie e varianti con dati
- Supporta `#[serde(untagged)]` e `#[serde(borrow)]`; la deserializzazione in prestito è zero-copy

## Regole di riscrittura

- Indentazione fissa di 2 spazi; le stringhe che contengono nuove righe o spazi bianchi iniziali/finali vengono scritte come blocchi multiriga `>`
- Le chiavi che non possono essere scritte su una sola riga (contenenti `: `, spazi bianchi iniziali/finali, nuove righe o che iniziano con un carattere introduttivo della sintassi) vengono riscritte come chiavi multiriga `: `
- Le liste vuote vengono scritte come `[]`, i dizionari vuoti come `{}`, le stringhe vuote come `key:`
- `\r\n` e `\r` nudi vengono scritti uniformemente come `\n`

## Errori

NestedText non ha vincoli di schema; gli errori di sintassi vengono segnalati per riga.

I messaggi sono identici parola per parola all'implementazione ufficiale, ad esempio `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Le discrepanze di tipo in `from_str` e `from_value` vengono classificate come `Error::Msg`, senza numero di riga.

## Prestazioni

Test pratico con [`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): 200 dizionari annidati, `aarch64`, `--profile bench`, tempo per operazione e numero di allocazioni in heap.

| Operazione                   | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Numero di allocazioni |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Validazione sintassi         | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849           |
| Parsing in albero di valori  | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849         |
| Deserializzazione (owned)    | 130 µs                   | 379 µs                                       | 2,438 vs 17,682       |
| Deserializzazione (borrowed) | 101 µs                   | 379 µs                                       | 638 vs 17,682         |
| Serializzazione              | 40 µs                    | 289 µs                                       | 2 vs 10,415           |

## Limitazioni

- Le matrici di byte non sono supportate; NestedText non ha un tipo binario
- Le chiavi dei dizionari devono essere serializzate come stringhe; usare una lista o un dizionario come chiave genera un errore

I test di conformità coprono 148 casi del set di test ufficiale; i documenti validi, dopo la riscrittura e la nuova analisi, mantengono invariato l'albero dei valori.

Il confronto parola per parola dei messaggi di errore e dei numeri di riga è disponibile nei test di `nt_syntax`.
