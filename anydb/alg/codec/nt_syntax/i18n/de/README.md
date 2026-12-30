# nt_syntax

Beim Parsen von [NestedText](https://nestedtext.org) führen die Aufteilung von lexikalischer Zerlegung, Einrückungsprüfung und Aufbau des Wertbaums auf mehrere Scan-Durchläufe zu mehreren Heap-Allokationen und Kopien.

`nt_syntax` erledigt in einem einzigen Durchlauf die Syntaxprüfung, das Zero-Copy-Parsen des Wertbaums, das zeilenweise Streaming-Scannen und die Extraktion der Internationalisierungs-Teilmenge.

Einzeilige Schlüssel und Werte leihen direkt aus dem Eingabe-Slice.

Die übergeordneten Module [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) und [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) basieren alle auf dieser Syntaxebene.

## Verwendung

Demo-Code finden Sie in [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Ausführungsbefehl: `cargo run -p nt_syntax --example parse`

```rust
//! NestedText validieren und parsen, i18n-Teilbaum mit Zeilennummern extrahieren

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("Nicht leeres Dokument");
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

## Schnittstelle

### check

`pub fn check(src: &str) -> Result<()>`

Prüft die Syntax in einem einzigen Durchlauf und lehnt zusätzlich nackte CR innerhalb einer Zeile ab, um Verschiebungen beim zeilenweisen Zurückschreiben zu verhindern.

Syntaxfehler haben Vorrang vor Fehlern wegen Teilmengenbeschränkungen; bei nicht konformer Eingabe wird nicht fälschlich eine Beschränkung auf nackte CR gemeldet.

### validate

`pub fn validate(src: &str) -> Result<()>`

Validiert nur die Dokumentsyntax, baut keine Container und fügt auch keine mehrzeiligen Zeichenketten zusammen.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Parst das Dokument zu `Value`; leere Dokumente oder Eingaben, die nur Kommentare und Leerzeilen enthalten, geben `None` zurück.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Parst den i18n-Teilbaum und gibt eine `Entry`-Liste mit bei 1 beginnenden Zeilennummern zurück.

Unterstützt Wurzelwörterbücher, verschachtelte Wörterbücher, einzeilige oder mehrzeilige Zeichenketten sowie Listen aus reinen Zeichenketten.

Schreibweisen außerhalb der Teilmenge (Nicht-Wörterbuch auf oberster Ebene, Inline-Sammlungen, mehrzeilige Schlüssel, verschachtelte Listen, nackte CR innerhalb einer Zeile) durchlaufen zuerst die vollständige Syntaxprüfung.

Danach wird `SyntaxError::Unsupported` gemeldet.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Führt zuerst `check` aus, scannt dann übersetzbare Wertabschnitte und gibt Bytebereich, Einrückung, Zeilenstruktur und Text zurück; leere Werte erzeugen keine Einträge.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Parst einzeilige Inline-Sammlungen `[...]` oder `{...}` zero-copy zu `Value`.

### line_iter und Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Liefert nicht leere und nicht kommentierte `Line`-Werte als Stream:

- `line_no`:Zeilennummer
- `start` / `end` / `after`:Start- und Endoffset der aktuellen Zeile sowie Startbyteoffset der nächsten Zeile
- `depth` / `rest`:Anzahl der Einrückungsleerzeichen und Text ohne Einrückung

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Stellt die Methoden `empty_str`, `as_str`, `as_list`, `as_dict` und `into_owned` bereit.

### Entry und Node

`Entry<'a>` speichert den Wörterbuchschlüssel `key`, die Zeilennummer `line_no` und den Wertknoten `node`.

`Node<'a>` unterscheidet `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` und `Dict(Vec<Entry<'a>>)`.

### Item und Kind

`Item<'a>` speichert den Bytebereich `span`, die Anzahl der Einrückungsleerzeichen `indent`, die Zeilenstruktur `kind` und den Text `text`.

`Kind<'a>` unterscheidet `Block` (`>`-Mehrzeilenblock), `List` (`-`-Listeneintrag) und `Dict(&'a str)` (Wörterbuch-Label mit Doppelpunkt).

### render_inline, render_block und push_indent

Rückschreib-Primitiven:

- `render_inline(out, indent, tag, text)`:Schreibt einzeiliges Label und Wert; wenn `text` einen Zeilenumbruch enthält oder ein Listeneintrag die Form `key: val` hat, wird in einen `>`-Block umgewandelt
- `render_block(out, indent, text)`:Schreibt als mehrzeiligen `>`-Block und vereinheitlicht `\r\n` und `\r` zu `\n`
- `push_indent(out, indent)`:Schreibt führende Einrückungsleerzeichen in einem Batch

### SyntaxError und Result

`SyntaxError` gliedert sich in Syntaxfehler `Line { line_no, msg }` und Teilmengenbeschränkung `Unsupported { line_no, msg }`.

Stellt die Methoden `line`, `unsupported`, `is_unsupported` und `dup_key` bereit.

`Result<T>` ist ein Alias für `Result<T, SyntaxError>`.

## Semantik

- Die Zustandsmaschine erledigt in einem einzigen Durchlauf Zeilenklassifikation, Einrückungsprüfung, Prüfung auf doppelte Schlüssel und Baumbau; `validate` verwendet dieselbe Zustandsmaschine, allokiert aber keine Container
- Einzeilige Schlüssel und einzeilige Werte leihen aus dem Eingabe-Slice; Zeichenketten werden nur beim Zusammenführen mehrzeiliger `>`-Blöcke allokiert
- Alle 148 Fälle des offiziellen NestedText-Testsatzes bestehen; bei 66 UTF-8-Fällen werden Meldungstext und Zeilennummer einzeln verglichen, die anderen 2 Nicht-UTF-8-Fälle werden auf der Dekodierschicht abgelehnt
- Die maximale Verschachtelungstiefe beträgt 256; bei Überschreitung wird ein Fehler zurückgegeben, ohne den Stack des aufrufenden Threads zu überlaufen
- Nach dem Entfernen von Leerzeilen und Kommentaren werden benachbarte `>`-Zeilen gleicher Einrückung zu einem Wert zusammengeführt; der `span` von `scan` deckt den gesamten mehrzeiligen Block ab
- Die Erweiterung unterstützt Inline-Mappings in Listen der Form `- <key>: <value>` (Schlüssel beschränkt auf ASCII-Buchstaben, Ziffern sowie `_`/`-`/`.`); `parse_tree` und `scan` lehnen diese Schreibweise ab
