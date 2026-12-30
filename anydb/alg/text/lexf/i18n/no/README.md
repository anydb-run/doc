# lexf

I fulltekstsøk søker brukere `cut` og forhåper å treffe `cutting`, søker `数据库` og forhåper å treffe `數據庫`, og søker `1000.5` og forhåper å treffe `1,000.50`.

`lexf` utvider hvert ord etter tokenisering til flere søkeformer: først den normaliserte stammformen, deretter rot og varianter.

Indeksbygging og spørring bruker samme regler for utvidelse, slik at begge ender naturlig justeres – treff over fleksjon, tradisjonelt/enkelt kinesisk og skriftformat.

Alle regler er basert på algoritmer og innebygde kodetabeller; det lastes ingen ordbok eller modell, ingen eksterne avhengigheter, og inneholder ikke `unsafe`.

I designen brukes den sammen med ordresultatene fra [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) sin `CutMode::Search`, og utdataene kan skrives direkte til et fulltekstindeks som er kompatibelt med PostgreSQL.

## Bruk

```rust
//! Utvid søkeord til normaliserte former og stammer

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Indeks-side: hvert ord gir stammform, rot og varianter
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("database", cfg), ["database", "database"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Spørringsside: prefixsøk og eksakte fraser ekstraherer ikke stammer
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Sammen med mcut: språkdeteksjon for hele tekstsegmentet én gang, alle ord deler samme buffergruppe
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

## Utvidelsesregler

Alle ord gjennomgår først en generell normalisering: konvertering til små bokstaver, fullbredde tegn konverteres til halvbredde, desimaltall i ulike skrifter konverteres til ASCII-sifre, kurvede anførselstegn, ulike bindestreker og mellomrom unifiseres, kombinerende diakritiske tegn fjernes.

Deretter sorteres ord basert på skriftsystem som forekommer:

| Skrift | Normalisering | Stamme |
|---|---|---|
| Latinsk alfabet | Fjerning av diakritiske tegn (`café` → `cafe`); tysk dobbeltbokstaver (`häuser` → `haeuser`); sammenslåing av todelte bindestrekkord (`e-mail` → `email`) | Engelsk bruker Snowball Porter2 med lemmatisering (`studies` → `study`); tysk, fransk, spansk, portugisisk, italiensk, nederlandsk, svensk og tyrkisk bruker forenklede Snowball-regler |
| Kinesiske tegn | Tradisjonell til enkel (OpenCC-kodetabell) | Ingen |
| Japanske kana | Halvbredde katakana konverteres til fullbredde, katakana konverteres til hiragana | Fjerning av høflige former og fleksjonssletter (`ます`, `ました` osv.) |
| Koreanske tegn | Ingen | Fjerning av partikler og ordendelser (`를`, `에서` osv.) |
| Kyriellisk alfabet | `ё` → `е` | Snowball russisk |
| Arabisk alfabet | Fjerning av vokaltegn, unifisering av varianter som alef, taa marbuta osv. | Light10 prefix/suffix-stripping |
| Gresk alfabet | Fjerning av akkenter, `ς` → `σ` | Vanlige fleksjonssletter |

Tall og alfanumeriske ord behandles separat:

- Rense tall: fjern tusenskiller (bare når siffer etter komma alltid er i grupper på tre, `3,14` påvirkes ikke), fjern endelige nuller etter desimaltegnet.
- Alfanumerisk blanding (`gpt-4o`, `v1.2.0`): bare normalisering, ingen stammeekstraksjon.

Latinske ord med bindestrek ekstraherer ikke stammer.

## Grensesnitt

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Utvider ett ord; hver gang en form genereres, kalles `emit` én gang.

Utdatarekkefølgen er fast: normalisert stammform først, deretter normaliserte varianter, til slutt stammer.

Utdata er deduplisert, tomme former skrives ikke ut, maksimalt `cfg.max_form` former.

Mellomrom ved begynnelse og slutt ignoreres, tomme ord genererer ingen former.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Behjelpsligheterversjon av `expand_each`, resultat samltes i en `Vec<String>`.

Hvert kall oppretter en ny buffer; ved bulkbehandling brukes `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: språkindikator, standard `LangHint::Auto`. Kinesiske tegn, kana, koreanske tegn osv. bestemmes av skriftsystemet selv; feltet påvirker hovedsakelig hvilke stammereglene som brukes for latinske ord.
- `max_form`: maksimalt antall former per ord, standard `DEFAULT_MAX_FORM` (6). Ved 0 skrives ingen former.
- `mode`: utvidelsens dybde, standard `Mode::NormAndStem`.

Når `lang` er `Auto`, bestemmes språket for latinske ord ord for ord basert på egnets diakritiske tegn; uten diakritiske tegn behandles de som engelsk.

Når `lang` er angitt som kinesisk, japansk eller annet ikke-latinsk språk, behandles latinske ord i teksten som engelsk.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: bare normalisering. Brukes for prefixsøk (f.eks. `'cutin':*`) og eksakte fraser, for å unngå at stammeekstraksjon endrer prefixet.
- `NormAndStem`: normalisering og stammeekstraksjon, brukes for indeksbygging og vanlige spørringer.

### Scratch

```rust
pub struct Scratch
```

Gjenbrukbar arbeidsbuffer.

Når den samme `Scratch` gjentas i en løkke, allokeres ikke ny haugminne ved behandling av hvert ord.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Språkindikator.

`LangHint::from_code` aksepterer ISO-koder eller PostgreSQL-fulltekstkonfigurasjonsnavn, uavhengig av store/små bokstaver, f.eks. `"de"`, `"German"`; returnerer `None` ved ukjent verdi.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Detekterer hovedspråket i en tekst, egnet for å sjekke et dokument én gang og deretter fylle resultatet inn i `LexConfig::lang`.

Ikke-latinske skrifter telles etter de Unicode-blokkene tegnene tilhører, og den med flest forekomster velges. Når andel kana er tilstrekkelig, telles kinesiske tegn i samme segment som japansk.

Latinske skrifter skåreres med språkspesifikke diakritiske tegn og funksjonsord unike for hvert språk i Snowballs stopplist.

Returnerer `LangHint::Other` når ingen understøttede skriftsystemer er til stede; returnerer `LangHint::En` når latinsk skrift ikke kan skilles ut.
