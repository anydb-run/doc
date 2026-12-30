# lexf

Í fulltextarleit á notandi sem leitar að `cut` að fá `cutting` í niðurstöðum, sá sem leitar að `数据库` á að fá `數據庫`, og sá sem leitar að `1000.5` á að fá `1,000.50`.

`lexf` útvíkkar hvert orð eftir orðskiptingu í nokkur leitarform: fyrst er staðlaða grunnformið gefið, síðan orðstofn og afbrigði.

Við gerð vísitölu og fyrirspurna er sama reglusett notað til útvíkkunar, þannig að endarnir falla eðlilega saman og hægt er að sækja þvert á beygingar, þvert á hefðbundna og einfaldaða kínversku og þvert á skrifform.

Reglurnar byggja allar á reikniritum og innbyggðum kóðatöflum; hvorki orðabækur né líkön eru hlaðin inn, engar ytri háðir og ekkert `unsafe`.

Hönnunin er ætluð til að vinna saman við orðaskiptingarúrslit `CutMode::Search` úr [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) og úttakið má skrifa beint í fulltextavísanir sem eru samhæfar við PostgreSQL.

## Notkun

```rust
//! Útvíkka leitarorð í staðlað form og stofn.

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Vísitöluhlið: fyrir hvert orð eru gefin grunnform, orðstofn og afbrigði.
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("gagnagrunnur", cfg), ["gagnagrunnur", "gagnagrunnur"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Fyrirspurnarhlið: forskeytisfyrirspurnir og nákvæmar setningar draga ekki út orðstofn.
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Með mcut: greina tungumálið einu sinni fyrir allan textann; öll orð endurnýta sama biðminnið.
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

Úttak:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Útvikkunarreglur

Öll orð eru fyrst gerð almennri staðlun: breytt í lágstafi, fullbreiðum stöfum breytt í hálfbreiða, tölustöfum hvers skriftarkerfis breytt í ASCII-tölustafi, sveigðum gæsalöppum, ýmiss konar bandstrikum og bilum jafnað, og samsetningarmerki fjarlægð.

Síðan er unnið eftir því hvaða skriftarkerfi koma fyrir í orðinu:

| Skriftarkerfi | Staðlun | Orðstofn |
|---|---|---|
| Latneskt letur | Fjarlægja díakrítísk merki (`café` → `cafe`); þýsk umritun (`häuser` → `haeuser`); sameina tvískipt bandstrikuorð (`e-mail` → `email`) | Enska notar Snowball Porter2 auk lemmunar (`studies` → `study`); þýska, franska, spænska, portúgalska, ítalska, hollenska, sænska og tyrkneska nota einfaldaðar Snowball-reglur |
| Kínversk tákn | Hefðbundnu breytt í einfaldað (OpenCC-kóðatafla) | Ekkert |
| Japanskt kana | Hálfbreiðu katakana breytt í fullbreitt, katakana breytt í hiragana | Fjarlægja kurteis- og beygingarendingar (`ます`, `ました` o.s.frv.) |
| Kóreskt | Ekkert | Fjarlægja aðstoðarorð og endingar (`를`, `에서` o.s.frv.) |
| Kýrillískt letur | `ё` → `е` | Snowball-rússneska |
| Arabískt letur | Fjarlægja sérhljóðamerki, jafna afbrigði eins og alef og taa marbuta | Light10 afstripping forskeyta og viðskeyta |
| Grískt letur | Fjarlægja áherslumerki, `ς` → `σ` | Algengir beygingarviðskeytir |

Tölur og blönduð tölustafa- og bókstafaorð eru meðhöndluð sér:

- Hreinar tölur: fjarlægja þúsundaskiptikommu (aðeins þegar allir hópar á eftir kommu eru þrír tölustafir; `3,14` verður óbreytt), og fjarlægja núll í lok aukastafs.
- Blandaðir bókstafir og tölur (`gpt-4o`, `v1.2.0`): aðeins staðlað, enginn orðstofn dreginn út.

Latnesk orð með bandstriki fá ekki orðstofn dreginn út.

## Viðmót

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Þegar orði er útvíkkað er `emit` kallað fyrir hvert form sem myndast.

Úttaksröð er föst: staðlað grunnform fyrst, síðan staðluð afbrigði og að lokum orðstofn.

Búið er að fjarlægja tvítekningar úr úttakinu, tóm form eru ekki gefin út og að hámarki `cfg.max_form` form.

Bil fremst og aftast eru hunsuð; tómt orð gefur engin form.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Þægileg útgáfa af `expand_each`; niðurstöðunni er safnað í `Vec<String>`.

Við hvert kall er nýtt biðminni búið til; notaðu `expand_each` við runuvinnslu.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: tungumálavísbending, sjálfgefið `LangHint::Auto`. Kínversk tákn, kana, kóreskt o.s.frv. ákvarða meðferðina út frá skriftarkerfinu sjálfu; þetta svæði hefur aðallega áhrif á hvaða tungumálsorðstofnsreglur eru valdar fyrir latnesk orð.
- `max_form`: hámarksfjöldi forma sem gefin eru út fyrir hvert orð, sjálfgefið `DEFAULT_MAX_FORM` (6). Ef 0 er ekki gefið út neitt.
- `mode`: útvikkunardýpt, sjálfgefið `Mode::NormAndStem`.

Þegar `lang` er `Auto` er tungumál latneskra orða ákvarðað orð fyrir orð út frá díakrítískum merkjum þeirra; ef engin díakrítísk merki eru er þeim meðhöndluð sem enska.

Þegar `lang` er skilgreint sem kínverska, japanska eða önnur ólatnesk tungumál eru latnesk orð í textanum meðhöndluð sem enska.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: aðeins staðlun. Notað fyrir forskeytisfyrirspurnir (t.d. `'cutin':*`) og nákvæmar setningar til að koma í veg fyrir að orðstofn breyti forskeytinu.
- `NormAndStem`: staðlun auk orðstofns, notað við vísitölugerð og venjulegar fyrirspurnir.

### Scratch

```rust
pub struct Scratch
```

Endurnýtanlegt vinnubiðminni.

Með því að senda sama `Scratch` ítrekað í lykkju er ekki lengur úthlutað hrúguminni fyrir hvert orð.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Tungumálavísbending.

`LangHint::from_code` tekur við ISO-kóða eða heiti PostgreSQL-fulltextarleitarstillingar, án tillits til há-/lágstafs, t.d. `"de"` eða `"German"`; skilar `None` ef ekki er hægt að þekkja hann.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Greinir aðaltungumál textabrots; hentar að greina heila skjalið einu sinni og setja niðurstöðuna svo í `LexConfig::lang`.

Ólatneskt letur er talið eftir Unicode-blokkum sem stafirnir tilheyra, og sá flokkur sem er stærstur er valinn. Þegar hlutfall kana er nægilega hátt eru kínversk tákn í sama texta talin með japönsku.

Latneskt letur er metið út frá tungumálaeinkennandi díakrítískum merkjum og sérstökum aðgerðarorðum hvers tungumáls í Snowball-stopporðalistum.

Ef engir stafir úr studdum skriftarkerfum eru til staðar er `LangHint::Other` skilað; ef ekki er hægt að greina latneskt letur er `LangHint::En` skilað.
