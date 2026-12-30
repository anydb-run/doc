# lexf

У потпуном претраживању корисник тражи `cut` и очекује поклапање са `cutting`, тражи `数据库` и очекује поклапање са `數據庫`, тражи `1000.5` и очекује поклапање са `1,000.50`.

`lexf` сваку реч после сегментације проширује у више претраживачких облика: прво се даје нормализовани основни облик, затим корен и варијанте.

Градња индекса и упит користе исти скуп правила за проширење, па се оба краја природно уск

Sva pravila zasnivana su isključivo na algoritmu i ugrađenim tablama znakova; ne učitava se nijedan rečnik niti model, nema spoljnih zavisnosti, nema `unsafe`.

Дизајн је усклађен са употребом резултата сегментације из `CutMode::Search` [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md); излаз се може директно уписати у пунотекстни индекс компатибилан са PostgreSQL-ом.

## Korišćenje

```rust
//! Širi pojmove za pretragu u normalizovane oblike i koren

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Strana indeksa: svaka reč dobija osnovni oblik, koren i varijante
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("база података", cfg), ["база података", "база података"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Strana upita: pretraga po prefiksu i tačne fraze ne izdvajaju koren
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // U kombinaciji sa mcut: ceo pasus teksta se detektuje jednom po jeziku, sve reči dele istu grupu bafera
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

Izlaz:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Pravila širenja

Sve reči prvo prolaze kroz opštu normalizaciju: pretvaranje u mala slova, znaci pune širine u znake polovine širine, decimalni brojevi u svim pismima u ASCII brojeve, ujednačavanje krivih navodnika, različitih crtica i razmaka, uklanjanje složenih dijakritičkih znakova.

Zatim se obrada usmerava prema pismu koje se pojavljuje u reči:

| Pismo | Normalizacija | Koren |
|---|---|---|
| Latinično pismo | Uklanjanje dijakritika (`café` → `cafe`); nemački dvostruki znakovi (`häuser` → `haeuser`); spajanje reči u dva dela povezane crticom (`e-mail` → `email`) | Engleski: Snowball Porter2 uz lematizaciju (`studies` → `study`); nemački, francuski, španski, portugalski, italijanski, holandski, švedski i turski: pojednostavljena Snowball pravila |
| Kineski znakovi | Tradicionalno u pojednostavljeno pismo (OpenCC tabela) | Nema |
| Japanski kana | Polukanji katakana u polukanji, katakana u hiragana | Uklanjanje oblika poštovanja i fleksivnih završetaka (`ます`, `ました` itd.) |
| Korejsko pismo | Nema | Uklanjanje pogrbičnih zamenica i završetaka (`를`, `에서` itd.) |
| Ćirilično pismo | `ё` → `е` | Snowball ruski |
| Arapsko pismo | Uklanjanje vokalizacije, ujednačavanje varijanti alefa, ta marbuta i sl. | Odlupčivanje prefiksa i sufiksa metodom Light10 |
| Grčko pismo | Uklanjanje tonova, `ς` → `σ` | Česti fleksivni sufiksi |

Reči koje sadrže brojeve i alfanumeričke kombinacije obraduju se posebno:

- Čisti brojevi: uklanjanje zarednika za odvajanje hiljada (samo kada se nakon zarednika uvek pojavljuje grupa od tri cifre; `3,14` nije pogođen), uklanjanje ničeh na kraju decimalnog dela.
- Alfanumeričke kombinacije (`gpt-4o`, `v1.2.0`): samo normalizacija, bez izdvajanja korena.

Latinične reči sa crticom ne prolaze kroz izdvajanje korena.

## Interfejs

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Širi jednu reč; za svaku dobijenu varijantu poziva se `emit`.

Redosled izlaza je fiksiran: prvo normalizovani osnovni oblik, zatim normalizovane varijante, na kraju koren.

Izlaz je deduplikovan, prazni oblici se ne emituju, najviše se emituje `cfg.max_form` oblika.

Razmaci na početku i kraju se ignorišu; reči sa samim razmacima ne emituju nijedan oblik.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Praktična verzija `expand_each`, rezultat se sakuplja u `Vec<String>`.

Svaki poziv kreira novi bifer; za procesuiranje u partijama koristi se `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: jezička nagovestica, podrazumevano `LangHint::Auto`. Kineski znakovi, kana, korejsko pismo i sl. određuju način obrade svojom samom prirodom; ovo polje uglavnom utiče na to koja pravila za koren se biraju za latinične reči.
- `max_form`: maksimalan broj oblika po reči, podrazumevano `DEFAULT_MAX_FORM` (6). Ako je 0, ne emituje se ništa.
- `mode`: dubina širenja, podrazumevano `Mode::NormAndStem`.

Kada je `lang` postavljen na `Auto`, latinične reči se obrađuju reč po reč prema sopstvenim dijakriticima; kada dijakritika nema, primenjuje se engleski.

Kada je `lang` zadan na kineski, japanski ili neko drugo nelatinsko pismo, latinične reči u njemu obrađuju se po engleskom.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: samo normalizacija. Koristi se za pretragu po prefiksu (npr. `'cutin':*`) i tačne fraze, da koren ne izmeni prefiks.
- `NormAndStem`: normalizacija i koren, koristi se za izgradnju indeksa i obične upite.

### Scratch

```rust
pub struct Scratch
```

Ponovno upotrebljivi radni bifer.

Unutar petlje se ponovo prosleđuje isti `Scratch`; pri obradi svake reči ne alokira se dodatni memorijski prostor na gomili.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Jezička nagovestica.

`LangHint::from_code` prihvata ISO kodove ili nazive konfiguracije potpune pretrage u PostgreSQL-u, ne razlikuje velika i mala slova, npr. `"de"`, `"German"`; kada se ne može prepoznati, vraća `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Detektuje dominantni jezik u datom tekstu; pogodno je da se za ceo dokument detektuje jednom, a zatim se rezultat upiše u `LexConfig::lang`.

Nelatinična pisma se broje prema Unicode blokovima kojima pripadaju znakovi; uzima se onaj sa najvećim udelom. Kada je udeo kana dovoljno veliki, kineski znakovi u istom pasusu uračunavaju se u japanski.

Za latinično pismo, ocenjuje se kombinacijom dijakritika karakterističnih za svaki jezik i funkcionalnih reči jedinstvenih za svaki jezik iz Snowball liste reči za odbacivanje.

Kada ne sadrži znakove podržanih pisama, vraća `LangHint::Other`; kada se latinično pismo ne može razlikovati, vraća `LangHint::En`.
