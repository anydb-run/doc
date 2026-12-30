# serde_nt

[NestedText](https://nestedtext.org) ist für Konfigurationsdateien und von Menschen bearbeitete Texte ausgelegt.

Beim Anbinden an das [serde](https://serde.rs)-Ökosystem führt das Erstellen eines Zwischenbaums vor der Umwandlung zu zusätzlichen Heap-Zuweisungen und Kopierkosten.

`serde_nt` bietet auf Basis von [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) Streaming-Deserialisierung und -Serialisierung.

Die Deserialisierung unterstützt Zero-Clone-Verwendung von `&str` und `Cow<str>`; Blätterwerte werden als Strings auf Zahlen, Boolesche Werte, Zeichen und Enumerationswerte abgebildet.

## Verwendung

Beispielcode: [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Befehl zum Ausführen: `cargo run -p serde_nt --example conf`

```rust
//! NestedText in eine Struktur deserialisieren und zurück in Text serialisieren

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

## Schnittstelle

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Deserialisiert NestedText-Text in einem Durchgang streamend zu `T`, ohne einen Zwischenbaum aufzubauen; `&str` oder `Cow<'_, str>` können direkt geliehen werden.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserialisiert aus einem bereits geparsten `nt_syntax::Value`-Wertbaum zu `T`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Serialisiert in einem Durchgang streamend zu NestedText-Text, ohne einen Zwischen-`Value`-Baum zuzuweisen; die Ausgabe endet mit einer Zeilenumbrechung.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serialisiert `T` zu einem `nt_syntax::Value<'static>` mit Ownership.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Schreibt den `nt_syntax::Value`-Wertbaum zurück in Text; die Formatierungsregeln entsprechen denen von `to_string`.

### Error und Result

`Error` enthält `Syntax(nt_syntax::SyntaxError)` und `Msg(String)`; `Error::msg` dient zum Konstruieren semantischer Fehler.

`Result<T>` ist ein Alias für `Result<T, Error>`.

## Typzuordnung

- Strings werden unverändert abgebildet; Zahlen, Boolesche Werte (`true`/`yes` und `false`/`no`, unterscheidungslos nach Groß- und Kleinschreibung), `char` sowie `FromStr`-Typen werden als Strings geparst
- `Option<T>`: Leere Werte entsprechen `None`, nicht leere Werte `Some`
- Listen, Tupel, Abbildungen und Strukturen entsprechen NestedText-Listen und -Wörterbüchern
- Enumerationen entsprechen Strings oder Ein-Tasten-Wörterbüchern; Unit-Varianten und Datenvarianten werden unterstützt
- Unterstützt `#[serde(untagged)]` und `#[serde(borrow)]`; geliehene Deserialisierung ohne Kopie

## Rückschreibregeln

- Einzug fixiert auf 2 Leerzeichen; Strings mit Zeilenumbrüchen oder vorangestellten/nachgestellten Leerzeichen werden als `>`-Mehrzeilenblock geschrieben
- Tasten, die sich nicht in einer Zeile schreiben lassen (enthalten `: `, vorangestellte/nachgestellte Leerzeichen, Zeilenumbrüche oder beginnen mit einem Syntax-Leitzeichen), werden als `: `-Mehrzeilen-Tasten umgeschrieben
- Leere Listen werden als `[]` geschrieben, leere Wörterbücher als `{}`, leere Strings als `key:`
- `\r\n` und nackte `\r` werden einheitlich als `\n` geschrieben

## Fehler

NestedText hat keine Schema-Einschränkungen; Syntaxfehler werden zeilenweise gemeldet.

Die Fehlermeldungen entsprechen der offiziellen Implementierung wortwörtlich, z. B. `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`

Typunverträglichkeiten in `from_str` und `from_value` werden als `Error::Msg` eingeordnet, ohne Zeilennummer.

## Leistung

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) Benchmark: 200 verschachtelte Dictionaries, `aarch64`, `--profile bench` – jeweils Laufzeit pro Operation und Anzahl der Heap-Allokationen.

| Operation                        | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Allokationen    |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Syntaxvalidierung                | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849     |
| Parsing zum Wertebaum            | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849   |
| Deserialisierung（eigene Daten） | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| Deserialisierung（geliehen）     | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| Serialisierung                   | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## Einschränkungen

- Keine Unterstützung für Byte-Arrays; NestedText besitzt keinen Binärtyp
- Wörterbuchschlüssel müssen als Strings serialisiert werden; Listen oder Wörterbücher als Schlüssel verursachen einen Fehler

Konsistenztests decken 148 Fälle des offiziellen Testsets ab; das erneute Parsen gültiger Dokumente nach dem Zurückschreiben verändert den Wertbaum nicht.

Wörtlicher Vergleich der Fehlermeldungen und Zeilennummern siehe die `nt_syntax`-Tests.
