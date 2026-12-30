# lexf

I fulltekstsøk søkjer brukarar etter `cut` og forventar å treffe `cutting`, søkjer etter `数据库` og forventar å treffe `數據庫`, søkjer etter `1000.5` og forventar å treffe `1,000.50`.

`lexf` utvidar kvart ord etter tokenisering til fleire søkesformer: fyrst den normaliserte originaformen, deretter rot og variantar.

Indeksoppbygging og spøying brukar same regelsett for utviding, slik at begge endar naturleg samsvarar, og gjenkalling er mogleg over konjugasjon, tradisjonell/enkelforma og skriveformat.

Alle reglar er baserte på algoritmar og innebygde kode-tabellar, ingen ordbøker eller modellar lastast, ingen eksterne avhendingar, inneheld ikkje `unsafe`.

Utformingsmessig er det meint å brukast saman med orddelingsresultata frå `CutMode::Search` i [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md), og utdataa kan skrivast direkte inn i ein fulltekstindeks som er kompatibel med PostgreSQL.

## Bruk

```rust
//! Utvid søkeord til normaliserte former og stamme

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Indekssida: kvart ord gjev originaformen samt rot og variantar
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("database", cfg), ["database", "database"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Spøyingssida: prefiksspøyringar og eksakte frasar uttek ikkje stamme
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Saman med mcut: detekter språket ein gong for heile tekststykket, alle ord rebrukar same sett med bufferar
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

Utdata:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Utvidingsreglar

Alle ord blir fyrst normaliserte generelt: konverterast til småbokstavar, breie teikn blir til halve teikn, desimale siffer i ulike skriftsystem blir til ASCII-siffer, bukkedoblar, ulike strekar og mellomrom blir einheitta, kombinerande diakritiske teikn blir fjerna.

Deretter blir det rutet etter skriftsystemet som finst i ordet:

| Skriftsystem | Normalisering | Stamme |
|---|---|---|
| Latinske bokstavar | Fjern diakritiske teikn (`café` → `cafe`); tyske dobbelteikn (`häuser` → `haeuser`); todels strekord samla (`e-mail` → `email`) | Engelsk brukar Snowball Porter2 med lemmatisering (`studies` → `study`); tysk, fransk, spansk, portugisisk, italiensk, nederlandsk, svensk og tyrkisk brukar forenklade Snowball-reglar |
| Kinesiske karakterar | Tradisjonell til enkel (OpenCC-kode-tabellar) | Ingen |
| Japaniske kana | Halvbrei katakana til fullbrei, katakana til hiragana | Fjern formelle og konjugerte ordsluttingar (`ます`, `ました` osb.) |
| Koreansk | Ingen | Fjern partiklar og ordsluttingar (`를`, `에서` osb.) |
| Kirilliske bokstavar | `ё` → `е` | Snowball russisk |
| Arabiske bokstavar | Fjern vokalteikn, einheitt alef, taa marbuta og andre variantar | Light10 fjerning av prefiks og suffiks |
| Greske bokstavar | Fjern aksentar, `ς` → `σ` | Vanlege konjugasjonssuffiks |

Tal og alfanumeriske blandaord blir handterte for seg:

- Rent tal: fjern tusinkomma (berre når alle grupper etter komma er tre siffer, `3,14` påverkast ikkje), fjern ende-null i desimaltal.
- Alfanumeriske blandaord (`gpt-4o`, `v1.2.0`): berre normalisering, ingen uttjing av stamme.

Latinske ord med strek får ikkje stamme utteken.

## Grensesnitt

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Utvid eit ord, kallar `emit` for kvar form som blir generert.

Utdatarekkefølgen er fast: normalisert originaform fyrst, deretter normaliserte variantar, til slutt stamme.

Utdata er unika, tomme former blir ikkje utdata, maks `cfg.max_form` former.

Mellomrom i start og slutt blir ignorerte, ord som berre inneheld mellomrom gjev ingen former.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Bekvem variant av `expand_each`, resultatet blir samla som `Vec<String>`.

Kvart kall opprettar ein ny buffer, bruk `expand_each` ved bulkprosesserings.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: språkstyrring, standard `LangHint::Auto`. Kinesiske karakterar, kana, koreansk osv. har behandlingsmåten bestemt av skriftsystemet sjølve; dette feltet påverkar hovudsakleg kva språks stammereglar som blir brukte for latinske bokstavar.
- `max_form`: maksimalt tal på former som blir utdata per ord, standard `DEFAULT_MAX_FORM` (6). Ved 0 blir ikkje noko utdata.
- `mode`: utvidingsdjupn, standard `Mode::NormAndStem`.

Når `lang` er `Auto`, blir latinske bokstavar ord for ord vurderte etter eigne diakritiske teikn; utan diakritiske teikn blir dei behandla som engelsk.

Når `lang` er spesifisert som kinesisk, jappansk eller andre ikkje-latinske språk, blir latinske bokstavar innanfor behandla som engelsk.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: berre normalisering. Brukt for prefiksspøyringar (t.d. `'cutin':*`) og eksakte frasar, for å unngå at stamme endrar prefikset.
- `NormAndStem`: normalisering pluss stamme, brukast ved indeksoppbygging og vanlege spøyringar.

### Scratch

```rust
pub struct Scratch
```

Gjenbruksbar arbeidsbuffer.

Passer inn den same `Scratch` i løkka, og det blir ikkje lenger allokert heap-minne ved behandling av kvart ord.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Språkstyrring.

`LangHint::from_code` tek imot ISO-kodar eller PostgreSQL-fulltekstsøkkonfigurasjonsnamn, uavhengig av stor-/litenbokstav, t.d. `"de"`, `"German"`; gjev attende `None` ved ikkje å vere gjenkjenneleg.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Detekter hovudspråket i eit tekststykke, eigent for å detektere ein gong for heile dokumentet, deretter fylle resultatet inn i `LexConfig::lang`.

Ikkje-latinske skriftsystem blir telte etter kva Unicode-område teikna høyrer til, med flest som vinnar. Når andelen kana er stor nok, blir kinesiske karakterar i same avsnitt telde som jappansk.

Latinske skriftsystem blir vurderte ved hjelp av språkspesifikke diakritiske teikn og eigenartige funksjonsord frå Snowball-stopplistene for kvar respektive språk.

Gjev `LangHint::Other` når det ikkje finst bokstavar frå støtta skriftsystem; gjev `LangHint::En` når latinske skriftsystem ikkje kan skiljast.
