# nt_syntax

Prilikom parsiranja [NestedText](https://nestedtext.org), razbijanje leksičkog dijeljenja, provjere uvlaka i izgradnje stabla vrijednosti u više prolaza skeniranja uzrokuje višestruke alokacije na hrpi i kopiranje.

`nt_syntax` u jednom prolazu skeniranja dovršava provjeru sintakse, parsiranje stabla vrijednosti bez kopiranja, strujno skeniranje na razini redaka te izvlačenje međunarodizacijskog podskupa.

Jednoredni ključevi i vrijednosti izravno posuđuju ulazni isječak.

Viši slojevi [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) i [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) svi se temelje na tom sloju sintakse.

## Korištenje

Demo kod nalazi se u [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Komanda za pokretanje: `cargo run -p nt_syntax --example parse`

```rust
//! Provjerava i parsira NestedText, izvlači i18n podskup stabla s brojevima redaka

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("neprazan dokument");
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

## Sučelje

### check

`pub fn check(src: &str) -> Result<()>`

Jedan prolaz provjere sintakse; dodatno odbacuje goli CR unutar redaka, sprječavajući pomicanje pri pisanju nazad po retcima.

Greške sintakse imaju prednost nad prijavama ograničenja podskupa; neispravan ulaz se ne prijava kao greška golih CR.

### validate

`pub fn validate(src: &str) -> Result<()>`

Samo provjerava sintaksu dokumenta; ne gradi kontejnere niti spaja višeredne nizove znakova.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Parsira dokument u `Value`; prazan dokument ili ulaz s isključivo komentarima i praznim redcima vraća `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Parsira međunarodizacijsko podskupno stablo; vraća popis `Entry` s brojevima redaka koji počinju od 1.

Podržava korenski rječnik, ugniježdene rječnike, jednoredne ili višeredne nizove znakova te liste čisto tekstualnih vrijednosti.

Konstrukcije izvan podskupa (nepokoravni rječnik, inline skupovi, višeredni ključevi, ugnježđenje lista, goli CR u retku) prvo prolaze kompletnom provjerom sintakse.

Tek tada se javlja `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Prvo pokreće `check`, zatim skenira prijevodive vrijednosne segmente; vraća bajtni raspon, uvlak, strukturu retka i tekst. Prazne vrijednosti ne proizvode stavke.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Parsiranje bez kopiranja jednorednih `[...]` ili `{...}` inline skupova u `Value`.

### line_iter i Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Strujno proizvodi neprazne i nekomentarne `Line`:

- `line_no`: broj retka
- `start` / `end` / `after`: početna i završna pomaknutost trenutnog retka te bajtna pomaknutost početka sljedećeg retka
- `depth` / `rest`: broj prostora uvlaka i sadržaj bez uvlaka

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Pruža metode `empty_str`, `as_str`, `as_list`, `as_dict` i `into_owned`.

### Entry i Node

`Entry<'a>` bilježi ključ rječnika `key`, broj retka `line_no` i čvor vrijednosti `node`.

`Node<'a>` razlikuje `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` i `Dict(Vec<Entry<'a>>)`.

### Item i Kind

`Item<'a>` čuva bajtni raspon `span`, broj prostora uvlaka `indent`, strukturu retka `kind` i tekst `text`.

`Kind<'a>` razlikuje `Block` (višeredni `>` blok), `List` (`-` stavka liste) i `Dict(&'a str)` (etiketa rječnika s dvotočkom).

### render_inline, render_block i push_indent

Primitivi za pisanje nazad:

- `render_inline(out, indent, tag, text)`: piše jednorednu etiketu i vrijednost; ako `text` sadrži prelom ili stavka ima oblik `key: val`, pretvara se u `>` blok
- `render_block(out, indent, text)`: piše po višerednom `>` bloku, ujedinjujući `\r\n` i `\r` u `\n`
- `push_indent(out, indent)`: u seriji piše prednje razmake uvlaka

### SyntaxError i Result

`SyntaxError` dijeli se na grešku sintakse `Line { line_no, msg }` i ograničenje podskupa `Unsupported { line_no, msg }`.

Pruža metode `line`, `unsupported`, `is_unsupported` i `dup_key`.

`Result<T>` je alias za `Result<T, SyntaxError>`.

## Semantika

- Stroj stanja u jednom prolazu dovršava klasifikaciju redaka, provjeru uvlaka, provjeru dupliranih ključeva i izgradnju stabla; `validate` koristi isti stroj stanja, ali ne alokira kontejnere
- Jednoredni ključevi i jednoredne vrijednosti posuđuju ulazni isječak; nizovi znakova se alokiraju samo pri spajanju višerednih `>` blokova
- Službeni NestedText skup testova: sva 148 slučajeva uspješno je prošlo; 66 UTF-8 slučajeva po stavci je uspoređeno po tekstu i broju retka, a dodatna 2 nestručna UTF-8 slučaja odbijena su na sloju dekodiranja
- Gornja granica ugniježđenosti iznosi 256; prekoračenje vraća grešku i ne preplavljuje stack pozivnog potoka
- Nakon uklanjanja praznih redaka i komentara, susjedni `>` retci s istim uvlačem spajaju se u jednu vrijednost; `span` u `scan` obuhvaća cijeli višeredni blok
- Proširena podrška za `- <key>: <value>` inline mapiranje u listi (ključ ograničen na ASCII slova, znamenke i `_`/`-`/`.`); `parse_tree` i `scan` odbijaju tu konstrukciju
