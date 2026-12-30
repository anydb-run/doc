# lexf

Yn chwilio cyflawn, mae defnyddiwr sy'n chwilio am `cut` yn gobeiddio y bydd `cutting` yn cael ei darfu, mae un sy'n chwilio am `数据库` yn gobeiddio y bydd `數據庫` yn cael ei darfu, a mae un sy'n chwilio am `1000.5` yn gobeiddio y bydd `1,000.50` yn cael ei darfu.

Mae `lexf` yn ymestyn pob gair wedi'i drinodoli i sawl ffurf chwilio: yn gyntaf y ffurf safonol, yna'r gwn a'r amrywiadau.

Mae creu index a chwilio yn defnyddio'r un set o reolau i ymestyn, felly mae'r ddau ben yn alinio'n naturiol, gan darfu ar draws plygiant, trawsaddebu traddodiadol/sgwrt, a fformatau ysgrifennu.

Mae pob rheol yn seiliedig ar algorithmau a thabl cod mewnol; nid yw'n llwytho geiriadur na model, heb ddibyniaeth allanol, ac nid yw'n cynnwys `unsafe`.

Yn y dyluniad, defnyddir hwn gyda chanlyniadau torri geiriau `CutMode::Search` o [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md), a gellir ysgrifennu'r allbwn yn uniongyrchol i ffeindio testun llawn sy'n gydnaws â PostgreSQL.

## Defnyddio

```rust
//! Ymestynhewch gair chwilio i ffurfiau safonol a gwn

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Ond ar yr ochr index: rhoddwn y ffurf safonol ynghyd â'r gwn a'r amrywiadau
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("cronfa ddata", cfg), ["cronfa ddata", "cronfa ddata"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Ond ar yr ochr chwilio: nid yw ceisiadau blwch na chwestiynau manwl yn tynnu gwn
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Gyda mcut: archifir iaith unwaith ar gyfer y dweud cyfan, a mae pob gair yn aildefnyddio'r un set o fferch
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

Allbwd:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Rheolau Ymestyniad

Mae pob gair yn cael ei rhagosod yn gyffredinol yn gyntaf: newid i lythrennau bach, troi cymeriadau cyflawn i gymeriadau hanner, troi rhifau deisimal pob system ysgrifennu i rhifau ASCII, unffurfio dynnu dynaidd, amrywiaethau dynaidd a gofod, dileu symbolau ychwanegu cyfunol.

Yna rhannir yr ymarferiadau yn ôl y system ysgrifennu a welir yn y gair:

| System Ysgrifennu | Rhagosod | Gwn |
|---|---|---|
| Llythrennau | Dileu dynnu (`café` → `cafe`); dwbl llythrennau Almaeneg (`häuser` → `haeuser`); cyfuno geiriau dau ddarn â thdynaidd (`e-mail` → `email`) | Saesneg yn defnyddio Snowball Porter2 gydag ailgynhyrfio (`studies` → `study`); Almaeneg, Ffrangeg, Sbaeneg, Portiwgaleg, Eidaleg, Iseldireg, Suedeg, Twrceg yn defnyddio rheolau Snowball syml |
| Canion | Trawsadd o draddodiadol i sgrt (pwcriaith OpenCC) | Dim |
| Kana Japaneg | Troi kana hiragana hanner i gyflawn, kana hiragana i kana hiragana | Tynnu olwynion tebygol a ddefnydd (`ます`, `ました` ac ati) |
| Geirioeg | Dim | Tynnu geiriau a olwynion geiriau (`를`, `에서` ac ati) |
| Llythrennau Cyrilig | `ё` → `е` | Snowball Rwseg |
| Llythrennau Arabeg | Dileu cymeriadau sŵn, unffurfio amrywiadau alef, taa marbuta ac ati | Tynnu flaen- a chyn-nodau Light10 |
| Llythrennau Groeg | Dileu cymeriadau toni, `ς` → `σ` | Olwynion plygiant arferol |

Cair a gymysgeiddir rhifau a llythrennau yn cael eu prosesu yn annibynnol:

- Rhifau pur: dileu cromau mil (dim ond pan fo pob grŵp ar ôl y crom yn dri digid, `3,14` heb ei effeithio), dileu 0 ar ddiwedd rhifau degol.
- Cymysgedig llythrennau a rhifau (`gpt-4o`, `v1.2.0`): rhagosod yn unig, dim gwn yn cael ei dynnu.

Nid yw geiriau Lladin â thdynaidd yn cael gwn yn cael ei dynnu.

## Rhyngwyneb

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Ymestynhewch un gair; am bob ffurf a gysylltir, alwn `emit` unwaith.

Mae'r ddeddf allbwd yn sefydlog: y ffurf safonol gyntaf, yna amrywiadau safonol, yna'r gwn ddiwethaf.

Mae allbwd wedi'i ddilysoli; nid yw ffurfiau gwag yn cael eu gweithgynhyrchu, mae uchaf `cfg.max_form` o ffurfau.

Caiff gofod yn y pen a'r diwedd eu hanwybyddu; nid yw gair gwag yn gweithgynhyrchu unrhyw ffurf.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Fersiwn gyfleus o `expand_each`, gan gasglu canlyniad fel `Vec<String>`.

Caiff new fferch ei greu ar bob alwad; defnyddiwch `expand_each` ar gyfer prosesu rhwyd.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: awgrym iaith, yn ddynol `LangHint::Auto`. Mae Canion, kana, a Geirioeg yn cael eu penderfynu gan y system ysgrifennu ei hun; mae'r maes hwn yn bennaf yn effeithio pa iaith gwn sy'n cael ei defnyddio ar gyfer geiriau Llythrennau.
- `max_form`: nifer uchaf ffurfau a weithgynhyrchir ar gyfer pob gair, yn ddynol `DEFAULT_MAX_FORM` (6). Pan fo 0, nid oes allbwd.
- `mode`: dyfnder ymestyniad, yn ddynol `Mode::NormAndStem`.

Pan fo `lang` yn `Auto`, penderfynir iaith geiriau Llythrennau trwy eu dynnu eu hunain gair-wair; pan na fo dynnu, prosesir fel Saesneg.

Pan fydd `lang` wedi'i nodi fel Canion, Japaneg a theithiau eraill sy'n annibynnol, prosesir geiriau Llythrennau fel Saesneg.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: rhagosod yn unig. Defnyddir ar gyfer ceisiadau blwch (e.e. `'cutin':*`) a chwestiynau manwl, i atal i gwn newid y blwch.
- `NormAndStem`: rhagosod a gwn, defnyddir ar gyfer creu index a cheisiadau arferol.

### Scratch

```rust
pub struct Scratch
```

Fferch gweithio aildefnyddiol.

Wrth aildefnyddio yr un `Scratch` mewn cylch, nid yw'n rhannu hafal o gofder ar gyfer pob gair.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Awgrym iaith.

Mae `LangHint::from_code` yn derbyn codau ISO neu enwau gosod arholiad cyflawn PostgreSQL, heb wahaniaethu rhwng llythrennau mawr a bach, e.e. `"de"`, `"German"`; os na ellir ei adnabod, dychwylir `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Archif iaith brif un dweud testun, yn addas i archif unwaith ar gyfer canllaw cyfan, yna gosod y canlyniad i `LexConfig::lang`.

Rhifir systemau ysgrifennu nid Lladin yn ôl blociau Unicode a maent yn perthyn, gan ddewis y mwyaf. Pan fo canran kana yn ddigonol, cyfrifir canion yn yr un dweud fel Japaneg.

Rhifir Llythrennau gan ddefnyddio dynnu unigryw i iaith a geiriau gweithredu unigryw i bob iaith yn yr rhestr atal Snowball.

Os nad oes llythrennau o'r systemau ysgrifennu a gefnogir, dychwylir `LangHint::Other`; os na ellir gwahaniaethu Llythrennau, dychwylir `LangHint::En`.
