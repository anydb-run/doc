# lexf

Ann an luirg teacsa-iomlan, nuair a sgrùdaicheas `cut`, thathar an dòchas gun lorgar `cutting`; nuair a sgrùdaicheas `数据库`, gun lorgar `數據庫`; nuair a sgrùdaicheas `1000.5`, gun lorgar `1,000.50`.

Leudaicheas `lexf` gach facal air a sgaoileadh gu grunn chruthan luirg: an toiseach an cruth-tùsail normalaichte, an uair sin an moin is na cruthan eile.

Bidh togail a' chlàr-innse is luirg a' cleachdadh aon sheata riaghailtean airson leudachadh, 's mar sin tha na dà thaobh a' co-ionannachadh gu nàdarra, a' lorg thar figear, thar traidiseanta is shimplichte, agus thar cruth sgrìobhaidh.

Tha gach riaghailt stèidhichte air algairim agus clàran-còd a-staigh, gun dearbhachar no modail, gun eis-ghhabhail, gun `unsafe`.

Air a dhealbhadh gus a bhith a' co-obrachadh le toraidhean tokenachaidh `CutMode::Search` bho [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md), faodar an t-às-chur a sgrìobhadh gu dìreach gu innleagair teacsa-iomlan co-chosnaileach ri PostgreSQL.

## Cleachdadh

```rust
//! Leudaich teirmean luirg gu cruthan normalaichte is moin

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Taobh clàr-innse: bheir gach facal an cruth-tùsail còmhla ris an moin is na cruthan eile
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("bun-tùs", cfg), ["bun-tùs", "bun-tùs"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Taobh luirg: cha tèid moin a thogail airson luirg adhartach no frasan mionaideach
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Còmhla ri mcut: faigh a-mach cànan aon turas airson an teacsa slàn, bidh gach facal a' dèanamh ath-úsaid aon sheata bhùfar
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

Toradh:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Riaghailtean Leudachaidh

Bidh gach facal a' faighinn normalachadh coitcheann an toiseach: tionnd gu barral, caractaran làn-làir gu leth-làir, figearan deicheach ann an gach cruth-sgrìobhaidh gu figearan ASCII, luidhich lom, diofar sheòrsaichean de cheanglaichean is spàs a cho-ionannachadh, comharran co-thaobhach a thoirt air falbh.

An uair sin, pròiseas a rèir a' chruth-sgrìobhaidh a bhios anns an facal:

| Cruth-sgrìobhaidh | Normalachadh | Moin |
|---|---|---|
| Litreachan Laidineach | Comharran eadar-fuaimneach a thoirt air falbh (`café` → `cafe`); litreachan dùbailte Gearmailis (`häuser` → `haeuser`); facal dà-phàirteach ceangailte a cheangal (`e-mail` → `email`) | Beurla le Snowball Porter2 airson moin (`studies` → `study`); Gearmais, Fraingis, Spàinntis, Portagailis, Iùil, Holannais, Suidis, Turcais le riaghailtean Snowball shimplidh |
| Caractaran Sini | Traidiseanta gu simplichte (clàr-còd OpenCC) | Gun moin |
| Kana Japanaise | Katakana leth-làir gu làn-làir, katakana gu hiragana | Cruthan urraim is deireadh-facal figear a thoirt air falbh (`ます`, `ました` msaa) |
| Corais | Gun normalachadh | Comharran còmhla is deireadh-facal a thoirt air falbh (`를`, `에서` msaa) |
| Litreachan Cyrillic | `ё` → `е` | Snowball Ruisis |
| Litreachan Arabach | Comharran fuaimneach a thoirt air falbh, alef, taa marbuta is a sheòrsaichean eile a cho-ionannachadh | Light10 airson roinn adhartach is iarbhach |
| Litreachan Grèigis | Comharran tomhais a thoirt air falbh, `ς` → `σ` | Cruthan figear cumanta |

Thèid figearan is facalan litreachd-figearach a phròsachadh gu sònraichte:

- Figearan glan: toir air falbh camagan teudan (ma tha gach buaidh camagan na thrì figearan, `3,14` gun bhuaidh), toir air falbh neoni deiseach ann an deicsean.
- Litreachd-figearach (`gpt-4o`, `v1.2.0`): normalachadh a-mhàin, gun moin a thogail.

Cha tèid moin a thogail air facalan Laidineach le ceanglaichean.

## Eadar-aghaidh

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Leudaich facal aon, gach turas a gheibhear cruth, cuir a-steach gu `emit`.

Tha òrdugh an toraidh seasmhach: cruth-tùsail normalaichte an toiseach, an uair sin cruthan eile normalaichte, mu dheireadh moin.

Tha cruthan a dhà air an toirt air falbh, chan eil cruth falamh air a chur a-mach, agus chan eil barrachd na `cfg.max_form` a' chur a-mach.

Bidh spàs aig an toiseach is aig a' cheann gan call, chan eil cruth air a chur a-mach airson facal spàsach.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Dreach eòlach de `expand_each`, thuilleachadh gu `Vec<String>`.

Bidh gach gairm a' cruthachadh bùfar ùr, cleachd `expand_each` airson pròiseasadh mòr.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: comhla cànan, stèidh `LangHint::Auto`. Bidh caractaran Sini, kana, Corais is a sheòrsaichean eile a' cinnteachd ciamar a thathar gan pròsachadh; tha an raon seo a' toirt buaidh air dè na riaghailtean moin a thaghas dha facalan Laidineach.
- `max_form`: àireamh as motha de chruthan air gach facal, stèidh `DEFAULT_MAX_FORM` (6). Ma tha e 0, chan eil cruth air a chur a-mach.
- `mode`: doimhneachd leudachaidh, stèidh `Mode::NormAndStem`.

Nuair a tha `lang` mar `Auto`, bidh facalan Laidineach air an làimhseachadh a rèir nan comharran eadar-fuaimneach aca fhèin airson gach facal; ma tha comharran eadar-fuaimneach ann, thathar gan cur an aghaidh a' Bheilidh.

Ma tha `lang` air a shuidheachadh do Shìnis, Japanaise, no cànan eile nach e Laidineach, bidh facalan Laidineach a-staigh air an cur an aghaidh a' Bheilidh.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: normalachadh a-mhàin. Airson luirg adhartach (me. `'cutin':*`) is frasan mionaideach, gus nach tig buaidh air an adhartach.
- `NormAndStem`: normalachadh is moin, airson clàr-innse agus luirg àbhaisteach.

### Scratch

```rust
pub struct Scratch
```

Bùfar obrach ri ath-arrachd.

Ma churras tu an aon `Scratch` a-steach ann an cuairt, cha bhi cùl-ruintean a' toirt a-steach airson gach facal.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Comhla cànan.

Gabhaidh `LangHint::from_code` còd ISO no ainm s

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Faigh a-mach prìomh chànan aon dhiog teacsa, freagairtach airson aon dhòcas iomlan a dhearbhadh aon turas, an uair sin cuir an toradh a-steach do `LexConfig::lang`.

Airson cruth-sgrìobhaidh nach e Laidineach, tèid caractaran a chunntaadh a rèir blocaichean Unicode dhaibh, agus ghabhail ris a' charbad as àirde. Ma tha cuibheas kana gu leòr, chìtear caractaran Sini san aon phàirt mar phàirt den Japanaise.

Airson Laidineach, thathar a' toirt score le comharran eadar-fuaimneach sònraichte airson gach cànan is facalan gnìomha a tha anns na clàran stop-facal Snowball nach eil ri fhaighinn ach anns a' chànan sin.

Ma chan eil litreachan a' buntainn ri cruth-sgrìobhaidh taiceil, till `LangHint::Other`; ma chan urrainn Laidineach a dhiofarachadh, till `LangHint::En`.
