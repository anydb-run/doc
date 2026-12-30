# lexf

Täistekstihingamisel otsides `cut` loodab kasutaja tabada `cutting`i, otsides `数据库` loodab tabada `數據庫`, otsides `1000.5` loodab tabada `1,000.50`i.

`lexf` laiendab iga sõnaeraldamisel saadud sõna mitmeks otsinguvormiks: esmalt normaliseeritud algvorm, seejärel juured ja variandid.

Indekseerimine ja pärimine kasutavad sama reeglistikku laiendamiseks, mõlemad otsad kattuvad loomulikult; inflektiivi, traditsioonilise ja lihtsustatud kirja ning kirjutamisvormide ületamisel tagastatakse tulemusi.

Kõik reeglid põhinevad algoritmidel ja sisseehitatud kooditabelitel, sõnastikke ega mudeleid ei laeta, väliseid sõltuvusi puudub ja `unsafe`-i ei kasutata.

Disaini seisukohalt on see mõeldud kasutamiseks koos [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) tööriista `CutMode::Search` sõnajaotuse tulemustega ning väljundi saab otse kirjutada PostgreSQL-iga ühilduvasse täistekstiindeksisse.

## Kasutus

```rust
//! Laiendab otsingusõna normaliseeritud vormideks ja juureks

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Indeksi pool: iga sõna annab algvormi ning juured ja variandid
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("andmebaas", cfg), ["andmebaas", "andmebaas"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Päringu pool: eesliidupäringud ja täpsed fraasid ei tükelda juuri
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Koos mcut: kogu teksti keel määratakse üks kord, kõik sõnad kasutavad sama puhverkotti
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

Väljund:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Laiendamise reeglid

Iga sõna läbib esmalt üldise normaliseerimise: muuta väiketähtedeks, täislehe tähed poollehe tähtedeks, kõigi kirjavormide kümnendsihud ASCII numbriteks, kõverkääbised, mitmesortid hüfendid ja tühikud ühtsustatakse, koondlisvormid eemaldatakse.

Seejärel suunatakse töötlemine sõnas esineva kirjavormi järgi:

| Kirjavorm | Normaliseerimine | Juur |
|---|---|---|
| Ladinakeelne kiri | Diakriitiliste märkide eemaldamine (`café` → `cafe`); saksa kaksiktähed (`häuser` → `haeuser`); kahest osast hüfengejade ühendamine (`e-mail` → `email`) | Inglise keeleks Snowball Porter2 koos vormijuurtega (`studies` → `study`); saksa, prantsuse, hispaania, portugali, itaalia, hollandi, rootsi ja türgi keeleks lihtsustatud Snowball reeglid |
| Hiina tähed | Traditsiooniline lihtsustatuks (OpenCC kooditabel) | Ei ole |
| Jaapani kana | Poollehe katakana täislehe katakanaks, katakana hiraganaks | Aulikujade ja muundatud lõppude eemaldamine (`ます`, `ました` jt) |
| Korea kirjavorm | Ei ole | Sõnaosakeste ja sõnalõppude eemaldamine (`를`, `에서` jt) |
| Kirillits | `ё` → `е` | Snowball vene keele jaoks |
| Araabia kiri | Vokaalmärkide eemaldamine, alef, taa marbuta jt variantide ühtlustamine | Light10 eel- ja järelliide eemaldamine |
| Kreeka kiri | Dünaatiliste märkide eemaldamine, `ς` → `σ` | Levinud inflektionaalsed lõpud |

Numbrite ja alphanumeriliste segasõnu töötatakse eraldi:

- Puhtnumbrid: tuhandekoha komade eemaldamine (ainult kui koma järel on kõik rühmad kolmest numbrist, `3,14` ei muutu), kümnendosa lõpus olevad nullid eemaldatakse.
- Alphanumerilised segasõnad (`gpt-4o`, `v1.2.0`): ainult normaliseerimine, juuri ei tükelda.

Hüfendiga ladinakeelsed sõnad ei tükelda juuri.

## Liides

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Sõna laiendamisel kutsutakse iga vormi saamisel üks kord `emit`.

Väljundi järjekord on fikseeritud: normaliseeritud algvorm esimesena, seejärel normaliseeritud variandid, lõpuks juured.

Väljund on duplikaatideta, tühja vorme ei kirjutata, maksimaalselt `cfg.max_form` tükki.

Alg- ja lõputühised ignoreeritakse, tühisõna vorme ei tooda.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

`expand_each` mugav variant; tulemused kogutakse `Vec<String>`-ina.

Iga kutsu loob uue puhvri; partii töötlemisel kasuta `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: keeleviide, vaikimisi `LangHint::Auto`. Hiina tähed, kana, kirjavormid jt töötlemisviis määrab kiri ise; see väli mõjutab peamiselt, millise keele juureehituse reegleid ladinakeelsetele sõnadele kasutada.
- `max_form`: iga sõna maksimaalne vormide arv väljundis, vaikimisi `DEFAULT_MAX_FORM` (6). Väärtusel 0 ei kirjutata midagi.
- `mode`: laiendamise sügavus, vaikimisi `Mode::NormAndStem`.

Kui `lang` on `Auto`, määratakse ladinakeelsed sõnad keel sõna kaupa nende diakriitiliste märkide järgi; diakriitilised puudumisel töötatakse inglisena.

Kui `lang` on määratud hiina, jaapani jt mittenladiinakeelseks, töötatakse selles ladinakeelsed sõnad inglisena.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: ainult normaliseerimine. Kasutatakse eesliidupäringutes (nt `'cutin':*`) ja täpsetes fraasides, et vältida juure poolt eesliitu muutmist.
- `NormAndStem`: normaliseerimine koos juurega; kasutatakse indekseerimisel ja tavalistel päringutel.

### Scratch

```rust
pub struct Scratch
```

Taaskasutatav tööpuhver.

Tsüklis edastatakse korduvalt sama `Scratch`; iga sõna töötlemisel ei eraldata enam kogu mälumassi.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Keeleviide.

`LangHint::from_code` aktsepteerib ISO koodi või PostgreSQLi täistekstihingamise konfiguratsiooni nime, tähe suurust ei eristata (nt `"de"`, `"German"`); äramääramisel tagastatakse `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Määrab tekstilõigu peamise keele; sobib kogu dokumendi jaoks üheks tuvastuseks, mille tulemus kirjutatakse `LexConfig::lang`-i.

Mittenladiinakeelsed kirjavormid loetakse sümboleeride Unicode plokkide järgi, valitakse kõige arvukam. Kui kana osakaal on piisav, loetakse samas lõigus olevad hiina tähed jaapani keeleks.

Ladinakeelne kiri punkteeritakse, kombineerides keelele omased diakriitilised märgid ja Snowball stoplist-tabelis iga keelele omased funktsionaalsed sõnad.

Kui tähed ei sisalda ühtki toetatud kirjavormi, tagastatakse `LangHint::Other`; kui ladinakeelset kirja ei saa eristada, tagastatakse `LangHint::En`.
