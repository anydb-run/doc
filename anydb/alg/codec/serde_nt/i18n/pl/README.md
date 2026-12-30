# serde_nt

[NestedText](https://nestedtext.org) przeznaczony dla plików konfiguracyjnych i tekstów edytowanych ręcznie.

Przy integracji z ekosystemem [serde](https://serde.rs) najpierw zbudowanie drzewa pośredniego, a następnie konwersja zwiększają narzut alokacji na stercie i kopiowania.

`serde_nt` opiera się na [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) i zapewnia strumieniową deserializację oraz serializację.

Deserializacja obsługuje pożyczanie bez kopiowania `&str` i `Cow<str>`; wartości liści są mapowane jako łańcuchy znaków na liczby, wartości logiczne, znaki i typy wyliczeniowe.

## Użycie

Przykładowy kod znajduje się w [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Polecenie uruchomienia: `cargo run -p serde_nt --example conf`

```rust
//! Deserializuje NestedText do struktury, a następnie serializuje z powrotem do tekstu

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

## Interfejs

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

W jednym przebiegu strumieniowo deserializuje tekst NestedText do `T`, nie budując drzewa pośredniego; można bezpośrednio pożyczać `&str` lub `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserializuje do `T` z już sparsowanego drzewa wartości `nt_syntax::Value`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

W jednym przebiegu strumieniowo serializuje do tekstu NestedText, nie alokując pośredniego drzewa `Value`; na końcu wyjścia znajduje się znak nowej linii.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serializuje `T` do `nt_syntax::Value<'static>` z własnością.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Zapisuje drzewo wartości `nt_syntax::Value` z powrotem do tekstu; zasady formatowania są takie same jak w `to_string`.

### Error i Result

`Error` zawiera `Syntax(nt_syntax::SyntaxError)` i `Msg(String)`; udostępnia `Error::msg` do konstruowania błędów semantycznych.

`Result<T>` to alias `Result<T, Error>`.

## Mapowanie typów

- Łańcuchy znaków są mapowane bez zmian; liczby, wartości logiczne (`true`/`yes` i `false`/`no`, bez rozróżniania wielkości liter), `char` oraz typy `FromStr` są parsowane jako łańcuchy znaków
- `Option<T>`: pusta wartość odpowiada `None`, niepusta wartość odpowiada `Some`
- Listy, krotki, mapy i struktury odpowiadają listom i słownikom NestedText
- Typy wyliczeniowe odpowiadają łańcuchom znaków lub słownikom z jednym kluczem; obsługiwane są warianty jednostkowe i warianty z danymi
- Obsługa `#[serde(untagged)]` i `#[serde(borrow)]`; deserializacja pożyczająca odbywa się bez kopiowania

## Zasady zapisu zwrotnego

- Wcięcie ma stałą szerokość 2 spacji; łańcuchy znaków zawierające znak nowej linii lub początkowe/końcowe białe znaki są zapisywane jako wielowierszowy blok `>`
- Klucze, których nie można zapisać w jednym wierszu (zawierające `: `, początkowe/końcowe białe znaki, znaki nowej linii lub rozpoczynające się od znaku prowadzącego składnię), są przekształcane na wielowierszowy klucz `: `
- Pusta lista jest zapisywana jako `[]`, pusty słownik jako `{}`, a pusty łańcuch znaków jako `key:`
- `\r\n` i samo `\r` są ujednolicane do `\n`

## Błędy

NestedText nie ma ograniczeń schematu; błędy składni są raportowane wierszami.

Komunikaty są zgodne słowo w słowo z oficjalną implementacją, np. `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Niezgodność typów w `from_str` i `from_value` jest klasyfikowana jako `Error::Msg`, bez numeru wiersza.

## Wydajność

Test w [`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): 200 zagnieżdżonych słowników, `aarch64`, `--profile bench` – czas każdej operacji i liczba alokacji na stercie.

| Operacja                   | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Liczba alokacji |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Walidacja składni          | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849     |
| Analiza do drzewa wartości | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849   |
| Deserializacja (własna)    | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| Deserializacja (pożyczona) | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| Serializacja               | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## Ograniczenia

- Tablice bajtów nie są obsługiwane, NestedText nie ma typu binarnego
- Klucze słownika muszą być serializowane jako łańcuchy znaków; użycie listy lub słownika jako klucza powoduje błąd

Testy zgodności obejmują 148 przypadków z oficjalnego zestawu testów; po zapisaniu zwrotnym prawidłowego dokumentu i ponownym sparsowaniu drzewo wartości pozostaje niezmienione.

Dosłowne porównanie komunikatów błędów i numerów wierszy znajduje się w testach `nt_syntax`.
