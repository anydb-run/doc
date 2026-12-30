# lexf

U punom traženju korisnik pretražuje `cut` i očekuje pogađanje `cutting`, pretražuje `数据库` i očekuje pogađanje `數據庫`, pretražuje `1000.5` i očekuje pogađanje `1,000.50`.

`lexf` svaku riječ nakon segmentacije proširuje u nekoliko pretraznih oblika: prvo daje normaliziranu osnovnu formu, zatim korijen i varijante.

Izgradnja indeksa i upit koriste isti skup pravila za proširenje, pa se obje strane prirodno uskladuju – pogađanje je moguće preko fleksija, preko tradicionalnog i pojednostavljenog pisma te preko različitih pisanih formata.

Sva pravila temelje se na algoritmima i ugrađenim tablicama kôda, bez učitavanja rječnika ili modela, bez vanjskih ovisnosti i bez `unsafe`.

U svrhu integracije s rezultatima segmentacije riječi iz `CutMode::Search` alata [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md), izlaz se može izravno zapisati u indeks za puni tekst kompatibilan s PostgreSQLom.

## Uporaba

```rust
//! Rasklapa pretrazni pojam u normalizirane oblike i temelj

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Strana indeksa: svaka riječ daje osnovnu formu te korijen i varijante
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("baza podataka", cfg), ["baza podataka", "baza podataka"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Strana upita: upiti s prefiksom i točni frazi ne izdvajaju temelj
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Uz mcut: jezik se detektira jednom za cijeli tekst, a sve riječi koriste isti skup međuspremnika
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

## Pravila proširenja

Svaka riječ prvo prolazi kroz opću normalizaciju: pretvorba u mala slova, puni znakovi u polupune, decimalni brojevi u svim pismima u ASCII brojeve, ujednačavanje zaokruženih navodnika, raznih crtica i razmaka, uklanjanje kombiniranih dijakritičkih znakova.

Zatim se obrada odvaja prema pismu u riječi:

| Pismo | Normalizacija | Temelj |
|---|---|---|
| Latinično | Uklanjanje dijakritika (`café` → `cafe`); njemački dvostruki znakovi (`häuser` → `haeuser`); spajanje dvodijelnih riječi s crticom (`e-mail` → `email`) | Engleski koristi Snowball Porter2 s lematizacijom (`studies` → `study`); njemački, francuski, španjolski, portugalski, talijanski, nizozemski, švedski i turski koriste pojednostavljena Snowball pravila |
| Kineski znakovi | Tradicionalni u pojednostavljeni (OpenCC tablica kôda) | Nema |
| Japanski slogovi | Polupuni katakana u pune katakana, katakana u hiragana | Uklanjanje oblika uzvišene riječi i fleksijskih sufiksa (`ます`, `ました` itd.) |
| Korejski | Nema | Uklanjanje slučevnih obilježja i riječnih krajova (`를`, `에서` itd.) |
| Cirilično | `ё` → `е` | Snowball ruski |
| Arapsko | Uklanjanje vokalizacije, ujednačavanje varijanti alefa, taa marbuta itd. | Light10 uklanjanje prefiksa i sufiksa |
| Grčki | Uklanjanje akcenta, `ς` → `σ` | Česti fleksijski sufiksi |

Brojevi i alfanumeričke riječi tretiraju se odvojeno:

- Čisti brojevi: uklanjanje zareza za odvajanje tisućica (samo ako su iza zareza skupine od tri znamenke, `3,14` nije zahvaćeno), uklanjanje nulica na kraju decimalnog dijela.
- Alfanumeričke (`gpt-4o`, `v1.2.0`): samo normalizacija, bez izdvajanja temelja.

Latiničke riječi s crticom ne izdvajaju temelj.

## Sučelje

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Proširi jednu riječ; za svaki dobiveni oblik pozove se `emit`.

Redoslijed izlaza je fiksiran: prvo normalizirana osnovna forma, zatim normalizirane varijante, na kraju temelj.

Izlaz je deduplikiran, prazni oblici se ne izlažu, najviše `cfg.max_form` oblika.

Razmaci na početku i kraju se ignoriraju, riječ koja je samo razmak ne izlaže nijedan oblik.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Pogodna verzija `expand_each`, rezultati se prikupljaju u `Vec<String>`.

Svaki poziv stvara novi međuspremnik, za batch obradu koristite `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: jezička naznaka, zadano `LangHint::Auto`. Kineski znakovi, slogovi, korejski itd. određeni su samim pismom; ovo polje prvenstveno utječe na to koje jezičko pravilo za temelj se odabere za latiničke riječi.
- `max_form`: maksimalan broj oblika po riječi, zadano `DEFAULT_MAX_FORM` (6). Vrijednost 0 znači da se ne izlaže ništa.
- `mode`: razina proširenja, zadano `Mode::NormAndStem`.

Kada je `lang` `Auto`, latiničke riječi se po riječi klasificiraju prema vlastitim dijakriticima; ako ih nema, tretira se kao engleski.

Kada je `lang` zadano kao kineski, japanski ili drugo nelatinično pismo, latiničke riječi u njemu tretiraju se kao engleski.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: samo normalizacija. Koristi se za upite s prefiksom (npr. `'cutin':*`) i točne fraze, kako temelj ne bi promijenio prefiks.
- `NormAndStem`: normalizacija s temljem, za izgradnju indeksa i uobičajene upite.

### Scratch

```rust
pub struct Scratch
```

Ponovno koristiv radni međuspremnik.

Unutar petlje predajete isti `Scratch`, pri obradi svake riječi ne dodjeljuje se nova memorija na stogu.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Jezička naznaka.

`LangHint::from_code` prihvaća ISO kôd ili naziv konfiguracije punog traženja u PostgreSQL-u, neosjetljiv na velika/mala slova, npr. `"de"`, `"German"`; kada se ne može prepoznati, vraća `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Detektira dominantni jezik određenog teksta; prikladno je detektirati jednom za cijeli dokument i rezultat upisati u `LexConfig::lang`.

Nelatinično pismo se broji prema Unicode bloku kojem znakovi pripadaju, uzima se najzastupljeniji. Ako je udio slogova dovoljan, kineski znakovi u istom odjeljku uračunavaju se u japanski.

Latinično pismo se boduje kombinacijom dijakritika specifičnih za jezik i funkcionalnih riječi jedinstvenih za svaki jezik iz Snowball tablice stop-riječja.

Ako ne sadrži nijedan znak podržanog pisma, vraća `LangHint::Other`; kada se latinično pismo ne može razlikovati, vraća `LangHint::En`.
