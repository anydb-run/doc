# lexf

Pilnteksta meklēšanā lietotājs, meklējot `cut`, sagaida rezultātu `cutting`, meklējot `数据库`, sagaida rezultātu `數據庫`, meklējot `1000.5`, sagaida rezultātu `1,000.50`.

`lexf` katru no vārdīga sadalīšanas iegūto vārdi izvēla vairākās meklēšanas formās: vispirms normalizētā pamatforma, pēc tam sakne un varianti.

Indeksēšanai un vaicājumam izmanto vienus un tos paša izvēles noteikumus, abas puses dabiski sakrīt, un rezultāti tiek atrasti pāri inflexijām, tradicionālajām un vienkāršotajām rakstzīmēm, kā arī rakstīšanas formātiem.

Visi noteikumi balstīti uz algoritmiem un iebūvētajām kodu tabulām, netiek ielādēti vārdnīci vai modeļi, nav ārējo atkarību, nesatur `unsafe`.

Dizmā kopā ar [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) `CutMode::Search` vārdu sadalījuma rezultātiem; izvadi var tieši ierakstīt PostgreSQL saderīgā pilnteksta indeksā.

## Lietošana

```rust
//! Izvēla meklēšanas vārdus normalizētās formās un saknēs

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Indeksa puse: katram vārdam tiek dota pamatforma, sakne un varianti
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("datu bāze", cfg), ["datu bāze", "datu bāze"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Vaicājumu puse: prefiksa meklēšana un precīzas frāzes neizvelk sakni
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Kopā ar mcut: veselu tekstu nosaka vienu reizi valodu, visi vārdi izmanto to pašu buferu grupu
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

Izvads:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Izvēles noteikumi

Visiem vārdiem vispirms tiek veikta vispārējā normalizācija: pārvērš zemā reģistrā, pilna platuma rakstzīmes pārvērstas pusplata platuma, decimālie cipari visos rakstos pārvērsti par ASCII cipariem, līkās kāpiņas, dažāda veida saskāres un atstarpes vienādotas, noņemti kombinētie diakriskie zīmi.

Pēc tam vārdi tiek apstrādāti atkarībā no raksta, kas parādās vārdā:

| Raksts | Normalizācija | Sakne |
|---|---|---|
| Latīņu alfabets | Noņem diakriskie zīmi (`café` → `cafe`); vācu dubultie burti (`häuser` → `haeuser`); divu daļu saskāri apvienoti (`e-mail` → `email`) | Angļu valodā izmanto Snowball Porter2 saknes atgriešanu (`studies` → `study`); vācu, franču, spāņu, portugaliešu, itāļu, nīderlandiešu, zemeņu un turku valodās izmanto vienkāršotas Snowball noteikumi |
| Ķīniešu raksta zīmes | Tradicionālie raksti pārvērsti vienkāršotajos (OpenCC kodu tabulas) | Nav |
| Japāņu kana | Pusplatuma katakana pārvērsti pilnplatuma, katakana pārvērsti hiragana | Noņem cieņības formas un locījuma galotnes (`ます`, `ました` u.c.) |
| Korejiešu raksts | Nav | Noņem daēori un galotnes (`를`, `에서` u.c.) |
| Kirilica | `ё` → `e` | Snowball krievu |
| Ārābu raksts | Noņem vokālu simbolus, vienoti alef, taa marbuta un citu varianti | Light10 prefiksa un sufiksa noņemšana |
| Grieķu raksts | Noņem akcentus, `ς` → `σ` | Bieži sastopamās inflexijas galotnes |

Cipari un alfanumēriski vārdi tiek apstrādāti atsevišķi:

- Tīri cipari: noņem tūkstošu atdalītāju komatu (tikai tad, ja aiz komata ir trīs ciparu grupas, `3,14` netiek ietekmēta), noņem nulles decimāldaļas beigās.
- Alfanumēriski (`gpt-4o`, `v1.2.0`): tiek veikta tikai normalizācija, sakne netiek atgriezta.

Latīņu vārdi ar saskāri netiek atgriezti saknē.

## Interfeiss

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Vārdi izvēla, un katru reizi, kad tiek iegūta forma, izsauc `emit`.

Izvadu secība ir fiksēta: vispirms normalizētā pamatforma, tad normalizētie varianti, beigās sakne.

Izvadā dublējumi tiek noņemti, tukšas formas netiek izvadītas, maksimāli tiek izvadīti `cfg.max_form`.

Sākuma un beigu tukšās vietas tiek ignorētas, tukšais vārds neizved nekādu formu.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Ērtā `expand_each` versija, rezultāti tiek savākti `Vec<String>`.

Katru izsaukumu izveido jaunu buferi, masu apstrādei izmanto `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: valodas norāde, noklusējuma `LangHint::Auto`. Ķīniešu raksta zīmes, kana, korejiešu raksts u.c. apstrādes veidu nosaka pats raksts, šis lauks galvenokārt ietekmē, kuras valodas saknes noteikumi tiek izmantoti latīņu alfabeta vārdiem.
- `max_form`: maksimālais izvadāmo formu skaits katram vārdam, noklusējuma `DEFAULT_MAX_FORM` (6). Ar 0 netiek izvadīta neviena forma.
- `mode`: izvēles dziļums, noklusējuma `Mode::NormAndStem`.

Ja `lang` ir `Auto`, latīņu alfabeta vārdi tiek noteikti vārdi pa vārdam pēc paša diakriskajiem zīmiem, ja diakriskie zīmi nav, vārds tiek apstrādāts kā angļu.

Ja `lang` ir norādīta kā ķīniešu, japāņu vai cita ne-latīņu valoda, latīņu alfabeta vārdi tajā tiek apstrādāti kā angļu.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: tiek veikta tikai normalizācija. Lieto prefiksa meklēšanai (piem., `'cutin':*`) un precīzām frāzēm, lai sakne neizmainītu prefiksu.
- `NormAndStem`: normalizācija ar sakni, lietots indeksēšanai un parastajām meklēšanām.

### Scratch

```rust
pub struct Scratch
```

Atkārtoti izmantojams darba buferis.

Cikla iekšienē atkārtoti izmanto to pašu `Scratch`, apstrādājot katru vārdi, vairs netiek rezervēta krūtis atmiņa.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Valodas norāde.

`LangHint::from_code` pieņem ISO kodu vai PostgreSQL pilnteksta meklēšanas konfigūracijas nosaukumu, nešķiro lielos un mazos burtus, piem., `"de"`, `"German"`; nepazīstamus gadījumos atgriež `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Nosaka teksta galveno valodu, piemērots visam dokumentam noskaidrot vienu reizi, pēc tam rezultātu ievietot `LexConfig::lang`.

Ne-latīņu raksti tiek skaitīti pēc rakstzīmēm atbilstošajiem Unicode blokiem, tiek ņemts lielākais skaits. Ja kana ir pietiekama daļa, tajā pašā segmentā esošās ķīniešu raksta zīmes tiek skaitītas kā japāņu.

Latīņu raksti tiek vērtēti, ņemot vērā valodai raksturīgos diakriskie zīmi un Snowball izņēmumu vārdnīcās katra valoda unikālos funkcionālos vārdus.

Ja nav neviena atbalstītā raksta rakstzīmes, atgriež `LangHint::Other`; ja latīņu raksti nevar atšķirt, atgriež `LangHint::En`.
