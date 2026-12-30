# nt_syntax

Parsowanie [NestedText](https://nestedtext.org) z podziałem na tokenizację leksykalną, walidację wcięć i budowę drzewa wartości na wiele przejść skanowania wiąże się z wieloma alokacjami sterty i kopiowaniem.

`nt_syntax` w jednym przejściu skanowania wykonuje walidację składni, zero-copy parsowanie drzewa wartości, strumieniowe skanowanie na poziomie wierszy i ekstrakcję podzbioru internacjonalizacji.

Jednowierszowe klucze i wartości bezpośrednio zapożyczają wycinki wejściowe.

Moduły wyższego poziomu [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) oraz [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) opierają się na tej warstwie składni.

## Użycie

Przykładowy kod znajduje się w [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Polecenie uruchomienia: `cargo run -p nt_syntax --example parse`

```rust
//! Waliduje i parsuje NestedText, wyodrębniając drzewo podzbioru i18n z numerami wierszy

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("niepusty dokument");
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

## Interfejs

### check

`pub fn check(src: &str) -> Result<()>`

Waliduje składnię w jednym przejściu i dodatkowo odrzuca samotny CR w wierszu, aby zapobiec przesunięciu przy zapisie z powrotem wierszy.

Błędy składni mają pierwszeństwo przed błędami ograniczeń podzbioru; gdy dane wejściowe są niezgodne, nie zostanie błędnie zgłoszony jako ograniczenie samotnego CR.

### validate

`pub fn validate(src: &str) -> Result<()>`

Tylko waliduje składnię dokumentu, nie buduje kontenerów ani nie łączy ciągów wielowierszowych.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Parsuje dokument do `Value`; pusty dokument lub dane wejściowe zawierające tylko komentarze i puste wiersze zwracają `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Parsuje drzewo podzbioru internacjonalizacji i zwraca listę `Entry` z numeracją wierszy zaczynającą się od 1.

Obsługuje słownik główny, zagnieżdżone słowniki, ciągi jedno- lub wielowierszowe oraz listy czystych ciągów.

Zapis wykraczający poza podzbiór (niedykcyjny najwyższy poziom, kolekcje w linii, klucze wielowierszowe, zagnieżdżone listy, samotny CR w wierszu) najpierw przechodzi pełną walidację składni.

Następnie zgłaszany jest `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Najpierw wykonuje `check`, następnie skanuje segmenty wartości podlegających tłumaczeniu, zwracając zakres bajtów, wcięcie, strukturę wiersza i tekst; puste wartości nie tworzą wpisów.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Parsuje zero-copy jednolinijkową kolekcję w linii `[...]` lub `{...}` do `Value`.

### line_iter i Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Strumieniowo produkuje niepuste i niebędące komentarzami `Line`:

- `line_no`: numer wiersza
- `start` / `end` / `after`: początkowe i końcowe przesunięcie bieżącego wiersza oraz przesunięcie bajtowe początku następnego wiersza
- `depth` / `rest`: liczba spacji wcięcia i treść po usunięciu wcięcia

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Udostępnia metody `empty_str`, `as_str`, `as_list`, `as_dict` i `into_owned`.

### Entry i Node

`Entry<'a>` przechowuje klucz słownika `key`, numer wiersza `line_no` i węzeł wartości `node`.

`Node<'a>` rozróżnia `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` i `Dict(Vec<Entry<'a>>)`.

### Item i Kind

`Item<'a>` przechowuje zakres bajtów `span`, liczbę spacji wcięcia `indent`, strukturę wiersza `kind` i tekst `text`.

`Kind<'a>` rozróżnia `Block` (`>` blok wielowierszowy), `List` (`-` element listy) i `Dict(&'a str)` (etykieta słownika z dwukropkiem).

### render_inline, render_block i push_indent

Prymitywy zapisu zwrotnego:

- `render_inline(out, indent, tag, text)`: zapisuje jednolinijkową etykietę i wartość; gdy `text` zawiera znak nowego wiersza lub element listy w postaci `key: val`, przekształca na blok `>`
- `render_block(out, indent, text)`: zapisuje jako wielowierszowy blok `>`, ujednolicając `\r\n` i `\r` do `\n`
- `push_indent(out, indent)`: zapisuje wsadowo wiodące spacje wcięcia

### SyntaxError i Result

`SyntaxError` dzieli się na błąd składni `Line { line_no, msg }` i ograniczenie podzbioru `Unsupported { line_no, msg }`.

Udostępnia metody `line`, `unsupported`, `is_unsupported` i `dup_key`.

`Result<T>` to alias `Result<T, SyntaxError>`.

## Semantyka

- Maszyna stanów w jednym przejściu wykonuje klasyfikację wierszy, walidację wcięć, sprawdzanie zduplikowanych kluczy i budowę drzewa; `validate` korzysta z tej samej maszyny stanów, ale nie alokuje kontenerów
- Jednowierszowe klucze i wartości zapożyczają wycinki wejściowe; ciągi są alokowane tylko podczas łączenia wielowierszowych bloków `>`
- Wszystkie 148 przypadków oficjalnego zestawu testów NestedText przechodzi; 66 przypadków UTF-8 jest porównywanych pozycja po pozycji pod kątem komunikatów i numerów wierszy, a 2 przypadki niebędące UTF-8 są odrzucane na warstwie dekodowania
- Górny limit zagnieżdżenia wynosi 256; po przekroczeniu zwracany jest błąd, bez przepełnienia stosu wątku wywołującego
- Po usunięciu pustych wierszy i komentarzy sąsiednie wiersze `>` o tym samym wcięciu są łączone w jedną wartość; `span` w `scan` obejmuje cały wielowierszowy blok
- Rozszerzenie obsługuje wbudowane mapowanie listy `- <key>: <value>` (klucz ograniczony do liter ASCII, cyfr oraz `_`/`-`/`.`); `parse_tree` i `scan` odrzucają ten zapis
