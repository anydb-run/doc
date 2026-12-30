# lexf

W pełnoksłaczowym wyszukiwaniu użytkownik wpisując `cut` oczekuje trafienia `cutting`, wpisując `数据库` — trafienia `數據庫`, a wpisując `1000.5` — trafienia `1,000.50`.

`lexf` rozwija każdy token po segmentacji na kilka form wyszukiwania: najpierw podaje znormalizowaną formę pierwotną, a następnie rdzeń i warianty.

Indeksowanie i zapytania używają tych samych zasad rozwijania — obie strony są naturalnie zsynchronizowane: formy odmiankowe, tradycyjny/uproszczony chiński oraz różne formaty zapisu są trafiane.

Zasady są w całości oparte na algorytmach i wbudowanych tabelach kodów; nie ładują słowników ani modeli, nie mają zewnętrznych zależności i nie zawierają `unsafe`.

Zaprojektowany do użycia z wynikami segmentacji `CutMode::Search` z [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md); wynik może być bezpośrednio zapisywany w pełnotekstowym indeksie zgodnym z PostgreSQL.

## Użycie

```rust
//! Rozwija wyszukiwaną formę do znormalizowanej postaci i rdzenia

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Strona indeksu: każdy token dostarcza formę pierwotną oraz rdzeń i warianty
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("baza danych", cfg), ["baza danych", "baza danych"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Strona zapytań: zapytania prefiksowe i dokładne frazy nie wyodrębniają rdzeni
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // W połączeniu z mcut: język całego fragmentu tekstu jest wykrywany raz, wszystkie tokeny współdzielą tę samą grupę buforów
  let doc = "Die Häuser und der Wald";
  let cfg = LexConfig {
    lang: detect_lang(doc),
    ..cfg
  };
  assert_eq!(cfg.lang, LangHint::De);
  let mut scratch = Scratch::new();
  for tok in MCUT.cut(doc, CutMode::Search) {
    let mut form_li = Vec::new();
    expand_each(tok.text, cfg, &mut scratch, |form| form_li.push(form.to_owned()));
    println!("{} -> {form_li:?}", tok.text);
  }
}
```

```bash
cargo run -p lexf --example basic
```

Wyjście:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Zasady rozwijania

Wszystkie tokeny najpierw przechodzą ogólną normalizację: konwersja do małych liter, znaków pełnej szerokości na półszerokie, cyfr dziesiętnych różnych systemów pisma na cyfry ASCII, ujednolicenie cudzysłowów, różnych myślników i spacji, usunięcie znaków diakrytycznych łączonych.

Następnie przetwarzanie jest kierowane według systemu pisma występującego w tokenie:

| System pisma | Normalizacja | Rdzeń |
|---|---|---|
| Litery łacińskie | Usunięcie diakrytyków (`café` → `cafe`); niemieckie pary znaków (`häuser` → `haeuser`); scalenie słów dwuczęściowych z łącznikiem (`e-mail` → `email`) | Angielski: Snowball Porter2 + deklinacja (`studies` → `study`); niemiecki, francuski, hiszpański, portugalski, włoski, holenderski, szwedzki, turecki: uproszczone reguły Snowball |
| Znaki kanji | Konwersja z tradycyjnych na uproszczone (tabele kodów OpenCC) | Brak |
| Katakana/hiragana | Konwersja katakany półszerokości na pełną szerokość, katakana na hiraganę | Usunięcie końcówek grzecznościowych i fleksyjnych (`ます`, `ました` itp.) |
| Hangeul | Brak | Usunięcie cząstek i końcówek fleksyjnych (`를`, `에서` itp.) |
| Litery cyryliczne | `ё` → `е` | Snowball rosyjski |
| Litery arabskie | Usunięcie znaków samogłoskowych, ujednolicenie wariantów alef, taa marbuta itp. | Odbieranie przedrostków i przyrostków Light10 |
| Litery greckie | Usunięcie akcentów, `ς` → `σ` | Częste przyrostki fleksyjne |

Tokeny czysto liczbowe i alfanumeryczne są przetwarzane osobno:

- Czyste liczby: usunięcie przecinków tysięcy (tylko gdy po przecinku grupy po trzy cyfry, `3,14` pozostaje bez zmian), usunięcie zer na końcu części dziesiętnej.
- Znaczniki alfanumeryczne (`gpt-4o`, `v1.2.0`): wyłącznie normalizacja, bez wyodrębniania rdzenia.

Słowa łacińskie z łącznikiem nie podlegają wyodrębnianiu rdzenia.

## Interfejs

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Rozwinięcie jednego tokenu — dla każdej uzyskanej formy wywoływane jest `emit`.

Kolejność wyjścia jest stała: znormalizowana forma pierwotna na początku, następnie znormalizowane warianty, na końcu rdzenie.

Wyjście jest deduplikowane, puste formy nie są wypisywane, maksymalna liczba to `cfg.max_form`.

Białe znaki na początku i końcu są ignorowane; token składający się wyłącznie z białych znaków nie wypisuje żadnych form.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Wygodna wersja `expand_each`, wyniki zbierane do `Vec<String>`.

Każde wywołanie tworzy nowy bufor; do przetwarzania partii użyj `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: podpowiedź językowa, domyślnie `LangHint::Auto`. Kanji, kana, hangul itp. — sposób przetwarzania jest określany przez sam system pisma; to pole wpływa głównie na to, reguły rdzeni w jakim języku zostaną zastosowane do znaków łacińskich.
- `max_form`: maksymalna liczba form wypisywanych per token, domyślnie `DEFAULT_MAX_FORM` (6). Wartość 0 oznacza brak wypisywania.
- `mode`: głębokość rozwijania, domyślnie `Mode::NormAndStem`.

Gdy `lang` to `Auto`, język znaków łacińskich jest określany per token na podstawie ich diakrytyków; brak diakrytyków oznacza traktowanie jako angielski.

Gdy `lang` jest ustawione na język niełaciński (chiński, japoński itp.), znaki łacińskie w jego ramach są traktowane jako angielskie.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: wyłącznie normalizacja. Stosowane w zapytaniach prefiksowych (np. `'cutin':*`) i dokładnych frazach, aby rdzeń nie modyfikował prefiksu.
- `NormAndStem`: normalizacja plus rdzenie, stosowane przy indeksowaniu i zwykłych zapytaniach.

### Scratch

```rust
pub struct Scratch
```

Bufor roboczy do wielokrotnego użytku.

Przekazywanie tego samego `Scratch` w pętli — przy przetwarzaniu kolejnych tokenów nie ma alokacji pamięci dynamicznej.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Podpowiedź językowa.

`LangHint::from_code` akceptuje kod ISO lub nazwę konfiguracyjną pełnoksłaczowego wyszukiwania PostgreSQL, bez rozróżniania wielkości liter, np. `"de"`, `"German"`; w przypadku nieznanej wartości zwraca `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Wykrywanie głównego języka fragmentu tekstu; nadaje się do jednorazowego wykrycia w całym dokumencie, a następnie wypełnienia wyniku w `LexConfig::lang`.

Systemy pisma niełacińskie są liczone według bloków Unicode, do których należą znaki — bierze się ten o najwyższej liczbie. Gdy udział kana jest wystarczający, kanji w tym samym fragmencie są zaliczane do japońskiego.

System pisma łacińskiego jest oceniany na podstawie specyficznych dla danego języka diakrytyków oraz unikalnych słów funkcjonalnych z list słów przepadających Snowball.

Gdy brak liter obsługiwanych systemów pisma, zwracane jest `LangHint::Other`; gdy system pisma łacińskiego nie da się jednoznacznie rozpoznać — `LangHint::En`.
