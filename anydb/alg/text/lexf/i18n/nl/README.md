# lexf

Bij zoeken in volledige tekst wil een gebruiker die zoekt op `cut` ook `cutting` vinden, wie zoekt op `数据库` wil `數據庫` vinden en wie zoekt op `1000.5` wil `1,000.50` vinden.

`lexf` vouwt elk woord na tokenisatie uit tot verschillende zoekvormen: eerst de genormaliseerde oorspronkelijke vorm, daarna de woordstam en varianten.

Voor indexering en zoekopdrachten worden dezelfde uitvouwregels gebruikt, zodat beide kanten vanzelf op elkaar aansluiten en resultaten ook worden gevonden bij verschillen in verbuiging, traditioneel en vereenvoudigd schrift en schrijfwijze.

Alle regels zijn gebaseerd op algoritmen en ingebouwde codetabellen; er worden geen woordenboeken of modellen geladen, er zijn geen externe afhankelijkheden en de code bevat geen `unsafe`.

Ontworpen om te worden gebruikt in combinatie met de tokeniseringsresultaten van `CutMode::Search` uit [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md); de uitvoer kan rechtstreeks worden geschreven naar een full-text index die compatibel is met PostgreSQL.

## Gebruik

```rust
//! Zoektermen uitvouwen tot genormaliseerde vormen en woordstammen

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Indexzijde: geef voor elk woord de oorspronkelijke vorm, de woordstam en varianten
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("database", cfg), ["database", "database"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Zoekzijde: bij prefixzoekopdrachten en exacte woordgroepen worden geen woordstammen afgeleid
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // In combinatie met mcut: detecteer de taal eenmaal voor de hele tekst en hergebruik dezelfde set buffers voor alle woorden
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

Uitvoer:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Uitvouwregels

Alle woorden worden eerst algemeen genormaliseerd: omzetting naar kleine letters, tekens van volle breedte naar halve breedte en decimale cijfers uit alle schriften naar ASCII-cijfers; typografische aanhalingstekens, verschillende koppeltekens en witruimte worden genormaliseerd en combinerende diakritische tekens worden verwijderd.

Vervolgens worden ze verwerkt volgens het schrift dat in het woord voorkomt:

| Schrift | Normalisatie | Woordstam |
|---|---|---|
| Latijns alfabet | Diakritische tekens verwijderen (`café` → `cafe`); Duitse tekens naar twee letters omzetten (`häuser` → `haeuser`); tweedelige woorden met koppelteken samenvoegen (`e-mail` → `email`) | Engels met Snowball Porter2 en lemmatisering (`studies` → `study`); vereenvoudigde Snowball-regels voor Duits, Frans, Spaans, Portugees, Italiaans, Nederlands, Zweeds en Turks |
| Chinese tekens | Traditioneel naar vereenvoudigd (OpenCC-codetabel) | Geen |
| Japanse kana | Katakana van halve breedte naar volle breedte, katakana naar hiragana | Beleefde en vervoegde uitgangen verwijderen (`ます`, `ました` enz.) |
| Koreaans schrift | Geen | Partikels en uitgangen verwijderen (`를`, `에서` enz.) |
| Cyrillisch alfabet | `ё` → `е` | Snowball voor Russisch |
| Arabisch alfabet | Klinkertekens verwijderen, varianten van alef, taa marbuta enz. verenigen | Voor- en achtervoegsels verwijderen met Light10 |
| Grieks alfabet | Accenten verwijderen, `ς` → `σ` | Veelvoorkomende verbuigingsuitgangen |

Numerieke en alfanumerieke woorden worden afzonderlijk behandeld:

- Alleen cijfers: verwijder komma's als scheidingsteken voor duizendtallen (alleen als alle groepen na een komma uit drie cijfers bestaan; `3,14` blijft ongewijzigd) en verwijder nullen aan het einde van het decimale gedeelte.
- Gemengd alfanumeriek (`gpt-4o`, `v1.2.0`): alleen normaliseren, geen woordstam afleiden.

Voor Latijnse woorden met een koppelteken wordt geen woordstam afgeleid.

## API

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Vouwt één woord uit en roept `emit` voor elke resulterende vorm eenmaal aan.

De uitvoervolgorde is vast: eerst de genormaliseerde oorspronkelijke vorm, daarna genormaliseerde varianten en tot slot de woordstammen.

De uitvoer is ontdubbeld, lege vormen worden niet uitgevoerd en er worden maximaal `cfg.max_form` vormen uitgevoerd.

Witruimte aan het begin en einde wordt genegeerd; een woord dat alleen uit witruimte bestaat, levert geen vormen op.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Een handige versie van `expand_each` die de resultaten verzamelt in een `Vec<String>`.

Bij elke aanroep worden nieuwe buffers gemaakt; gebruik `expand_each` voor batchverwerking.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: taalhint, standaard `LangHint::Auto`. Voor Chinese tekens, kana, Koreaans enz. bepaalt het schrift zelf de verwerking; dit veld bepaalt vooral welke taalspecifieke regels voor woordstamvorming op woorden in het Latijnse alfabet worden toegepast.
- `max_form`: maximaal aantal uit te voeren vormen per woord, standaard `DEFAULT_MAX_FORM` (6). Bij 0 wordt niets uitgevoerd.
- `mode`: de mate waarin wordt uitgevouwen, standaard `Mode::NormAndStem`.

Wanneer `lang` op `Auto` staat, wordt de taal van woorden in het Latijnse alfabet per woord bepaald aan de hand van hun eigen diakritische tekens; zonder dergelijke tekens worden ze als Engels behandeld.

Als `lang` is ingesteld op een niet-Latijnse taal zoals Chinees of Japans, worden woorden in het Latijnse alfabet daarin als Engels behandeld.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: alleen normaliseren. Voor prefixzoekopdrachten (zoals `'cutin':*`) en exacte woordgroepen, om te voorkomen dat woordstamvorming het prefix verandert.
- `NormAndStem`: normalisatie plus woordstamvorming, voor indexering en gewone zoekopdrachten.

### Scratch

```rust
pub struct Scratch
```

Herbruikbare werkbuffers.

Geef in een lus steeds dezelfde `Scratch` opnieuw door; bij de verwerking van elk woord wordt dan geen heapgeheugen meer toegewezen.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Taalhint.

`LangHint::from_code` accepteert ISO-codes of namen van PostgreSQL-configuraties voor fulltekst zoeken, zonder onderscheid tussen hoofdletters en kleine letters, zoals `"de"` en `"German"`; als de waarde niet wordt herkend, wordt `None` geretourneerd.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Detecteert de hoofdtaal van een tekst; geschikt om de taal van een volledig document eenmaal te detecteren en het resultaat vervolgens in `LexConfig::lang` in te vullen.

Bij niet-Latijnse schriften worden tekens geteld volgens het Unicode-blok waartoe ze behoren en wordt het blok met de meeste tekens gekozen. Als het aandeel kana groot genoeg is, worden Chinese tekens in hetzelfde fragment bij het Japans geteld.

Voor tekst in het Latijnse alfabet wordt een score berekend op basis van taalspecifieke diakritische tekens en functiewoorden die in de Snowball-stopwoordenlijsten uniek zijn voor een bepaalde taal.

Als er geen letters uit ondersteunde schriften aanwezig zijn, wordt `LangHint::Other` geretourneerd; als de taal van tekst in het Latijnse alfabet niet kan worden bepaald, wordt `LangHint::En` geretourneerd.
