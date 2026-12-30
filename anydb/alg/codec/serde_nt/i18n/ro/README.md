# serde_nt

[NestedText](https://nestedtext.org) destinat fișierelor de configurare și textului editat manual.

La integrarea cu ecosistemul [serde](https://serde.rs), construirea unui arbore intermediar înainte de conversie adaugă costuri de alocare pe heap și de copiere.

`serde_nt` se bazează pe [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) pentru a oferi deserializare și serializare în flux.

Deserializarea acceptă împrumuturi fără copiere pentru `&str` și `Cow<str>`, iar valorile frunză sunt mapate ca șiruri la numere, booleeni, caractere și enum-uri.

## Utilizare

Pentru codul de exemplu, vezi [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Comandă de rulare: `cargo run -p serde_nt --example conf`

```rust
//! Deserializați NestedText într-o structură, apoi serializați înapoi în text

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

## Interfață

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Deserializați textul NestedText în `T` într-o singură trecere, în flux, fără a construi un arbore intermediar; se poate împrumuta direct `&str` sau `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserializați în `T` din arborele de valori `nt_syntax::Value` deja analizat.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Serializați într-o singură trecere, în flux, în text NestedText, fără a aloca un arbore `Value` intermediar; ieșirea are un newline la final.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serializați `T` într-un `nt_syntax::Value<'static>` deținut.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Scrieți arborele de valori `nt_syntax::Value` înapoi în text, cu aceleași reguli de formatare ca la `to_string`.

### Error și Result

`Error` conține `Syntax(nt_syntax::SyntaxError)` și `Msg(String)` și oferă `Error::msg` pentru a construi erori semantice.

`Result<T>` este alias pentru `Result<T, Error>`.

## Maparea tipurilor

- Șirurile sunt mapate ca atare; numerele, booleenii (`true`/`yes` și `false`/`no`, fără a ține cont de majuscule), `char` și tipurile `FromStr` sunt analizate din șiruri
- `Option<T>`: valoarea goală corespunde lui `None`, iar valoarea nevidă corespunde lui `Some`
- Listele, tuplurile, mapările și structurile corespund listelor și dicționarelor NestedText
- Enum-urile corespund șirurilor sau dicționarelor cu o singură cheie și acceptă variante unitare și variante cu date
- Acceptă `#[serde(untagged)]` și `#[serde(borrow)]`; deserializarea prin împrumut este fără copiere

## Reguli de scriere înapoi

- Indentare fixă de 2 spații; șirurile care conțin newline sau spații albe la început/sfârșit sunt scrise ca blocuri multiline `>`
- Cheile care nu pot fi scrise pe o singură linie (conțin `: `, spații albe la început/sfârșit, newline sau încep cu un caracter introductiv sintactic) sunt rescrise ca chei multiline `: `
- Lista goală se scrie `[]`, dicționarul gol se scrie `{}`, iar șirul gol se scrie `key:`
- `\r\n` și `\r` simplu sunt scrise uniform ca `\n`

## Erori

NestedText nu are constrângeri de schemă, iar erorile de sintaxă sunt raportate pe linie.

Mesajele sunt identice cu implementarea oficială, cuvânt cu cuvânt, de exemplu `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Neconcordanțele de tip pentru `from_str` și `from_value` sunt încadrate la `Error::Msg`, fără număr de linie.

## Performanță

Test real cu [`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): 200 de dicționare imbricate, `aarch64`, `--profile bench`; timpul per operație și numărul de alocări de heap.

| Operație                    | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Număr de alocări |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Validare sintaxă            | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 vs 13,849      |
| Analiză în arbore de valori | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 vs 13,849    |
| Deserializare (propriu)     | 130 µs                   | 379 µs                                       | 2,438 vs 17,682  |
| Deserializare (împrumutat)  | 101 µs                   | 379 µs                                       | 638 vs 17,682    |
| Serializare                 | 40 µs                    | 289 µs                                       | 2 vs 10,415      |

## Limitări

- Nu acceptă tablouri de octeți; NestedText nu are tip binar
- Cheile de dicționar trebuie serializate ca șiruri; folosirea unei liste sau a unui dicționar drept cheie produce eroare

Testele de conformitate acoperă 148 de cazuri din setul oficial de teste; după rescrierea în text și reanalizarea documentelor valide, arborele de valori rămâne neschimbat.

Comparația cuvânt cu cuvânt a mesajelor de eroare și a numerelor de linie se află în testele `nt_syntax`.
