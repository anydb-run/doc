# lexf

Di lêgerîna tevahî-navdar de, dema bikarhêner `cut` lê dike hêvî dike ku `cutting` bibîne; dema `数据库` lê dike hêvî dike ku `數據庫` bibîne; dema `1000.5` lê dike hêvî dike ku `1,000.50` bibîne.

`lexf` her peyvê piştî parçekerinê berfireh dike bo çend şêweyên lêgerînê: pêşî forma aslî ya standardîzekirî dide, paşê bingeh û guherînan dide.

Avakirina indexê û pirsê heman rêzeya qaîdanan bikar tîne ji bo berfirehkirinê; her du alî xweber li hev digihîjin, li ser guherînên flexion, li ser xeta klasîkî û hêsanî, û li ser formatên nivîsînê hemû caran têne dîtin.

Hemû qaîde ser algorîtmî û tabloyên kodên bînavî ne; ne peyvname an model tê barkirin, bînaberxeyên derve tune, `unsafe` tê de tune.

Di sêwiranê de, encamên parçekirina peyvan ên bi [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) ya `CutMode::Search` re tê bikaranîn, û derxistin dikare rasterast were nivîsandin di nîşandana tevahiya textê ya lihevhatî bi PostgreSQL de.

## Bikaranîn

```rust
//! Peyvên lêgerînê berfireh dike bo forma standardîzekirî û bingeh

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Alîyê indexê: her peyv forma aslî û bingeh, guherînan dide
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("bazanînge", cfg), ["bazanînge", "bazanînge"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Alîyê pirsê: lêgerîna pêşgoyî û neşterên rastîn bingehê naderxînin
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Bi mcut re: ziman li ser tevahiya nivîsarê carekî tê dîtin, hemû peyv heman komê bufferan dubare bikar tînin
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

Encam:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Rêyên berfirehkirinê

Hemû peyv pêşî standardîzekirina giştî: veguherandina biçûk, alîkûra giştî veguherîna nîma, hejmarên desîmal ên her zimanî veguherîna hejmarên ASCII, nîşanên qiribeyî, cûre cûda girêdan û valahî yekgirtin, nîşanên zêdeyên komîn tên derxistin.

Paşê li gorî nivîsa ku di peyv de xuya dike, rêbazên cûda têne bikaranîn:

| Nivîs | Standardîzkirin | Bingeh |
|---|---|---|
| Pîrtûgeyî | Derxistina diyaqên guherînê (`café` → `cafe`); du tîpa almanyî (`häuser` → `haeuser`); peyvên du qatî yên bi girêdanê yekkirin (`e-mail` → `email`) | Jiyar bi Snowball Porter2 û veguherandina fîrîstînkirinê (`studies` → `study`); almanî, frensî, spanî, portûgezî, îtalî, hollendî, swedî, tirkî bi qaîdeyên Snowball hêsanî |
| Kanjî | Klasîkî bo hêsanî (tabloya kod a OpenCC) | Tu
| Kana yê Japonî | Katakana nîma bo katakana giştî, katakana bo hiragana | Derxistina forma qelase û diqêlên guherînê (`ます`, `ました` hwd.)
| Korî | Tu | Derxistina peyvvasan û diqêlên peyvan (`를`, `에서` hwd.)
| Sîlîfeyî | `ё` → `е` | Snowball a rûsî |
| Arabe | Derxistina nîşanên deng, yekkirina guherînên alif, tawê marbuta hwd. | Derxistina pêşgoyî û paşgoyiyê Light10
| Yûnanî | Derxistina zîlkirinê, `ς` → `σ` | Paşgoyiyên guherînên navdar

Peyvên hejmar û tîpa-hejmarî yên tevlihev bi taybetî tên birêvebirin:

- Hejmarê safî: derxistina vîrgula hezarî (tenê dema piştî vîrgulê hemû sê hejmarekî kom in, `3,14` bandorê lê nake), derxistina 0-an di qada desîmal de.
- Tevlihevkirina tîpa-hejmarî (`gpt-4o`, `v1.2.0`): tenê standardîzkirin, bingeh nayê derxistin.

Peyvên pîrtûgeyî bi girêdanê bingeh nayê derxistin.

## Navber

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Berfirehkirina peyvek, ji bo her şêweyê ku tê dîtin carek `emit` tê birîjîn.

Rêza encamê sabît e: forma aslî ya standardîzekirî pêş e, paşê guherînên standardîzekirî, dawî bingeh.

Encamên dubare hatine derxistin, şêweyên vala nayên derxistin, herî zêde `cfg.max_form` tê derxistin.

Valahiyên destpêkê û dawîyê tên paşguhkirin, peyvên vala tu şêweyê naderxînin.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Versiyona hêsan a `expand_each`, encam wek `Vec<String>` tên birûn.

Her birîjînê buffera nû çêdike; ji bo xebata mezin `expand_each` bikar bînin.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: nîşana zimanê, ji destpêkê `LangHint::Auto`. Kanjî, Kana, Korî û hwd. bi xweya nivîs ve rêbaz tê diyarkirin; vê qadê sereke bandorê li ser ka peyvên pîrtûgeyî bi qaîdeya bingehê kîjan zimanî ve tên hilbijartin.
- `max_form`: hejmara herî zêde ya şêweyan ji bo her peyvê, ji destpêkê `DEFAULT_MAX_FORM` (6). Dema 0 be, tu neyê derxistin.
- `mode`: kûrahîya berfirehkirinê, ji destpêkê `Mode::NormAndStem`.

Dema `lang` `Auto` be, peyvên pîrtûgeyî li gorî diyaqên guherînê yên xwe peyv bi peyv ziman tê diyarkirin; dema diyaq tune bin wek îngilîyî tên birêvebirin.

Dema `lang` wek Çînî, Japonî û zimanên nepîrtûgeyî tête diyarkirin, peyvên pîrtûgeyî di nav de wek îngilîyî tên birêvebirin.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: tenê standardîzkirin. Ji bo lêgerîna pêşgoyî (wek `'cutin':*`) û neşterên rastîn, ji bo ku bingeh pêşgoyî neguherîne.
- `NormAndStem`: standardîzkirin û bingeh, ji bo avakirina indexê û lêgerînên asayî.

### Scratch

```rust
pub struct Scratch
```

Buffera karê dubare-bikaranîn.

Di loop de heman `Scratch` wezê car caran tê danîn; dema her peyv tê birêvebirin bîra heap nayê dabeşkirin.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Nîşana zimanê.

`LangHint::from_code` kodên ISO an navê sazandina lêgerîna tevahî-navdar a PostgreSQL qebûl dike, li gorî mezin û biçûkî ne (wek `"de"`, `"German"`); dema nayê nasîn `None` vedigere.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Zimana sereke ya beşeke nivîsarê tê dîtin; guncaw e ku tevahiya belgeyekî carekî were dîtin, paşê encam di `LexConfig::lang` de were nivîsîn.

Nivîsên nepîrtûgeyî li gorî qadên Unicode yên tîpan tên hejmartin, yê herî zêde tê girtin. Dema rêjeya kana bes be, kanjî yên heman beşê wek Japonî tên hesibandin.

Nivîsa pîrtûgeyî bi diyaqên guherînê yên zimanê taybet û peyvên fonksiyonên bingehîn ên her zimanî di tabloya peyvên bêkar ên Snowball de tên nirxandin.

Dema tîpên nivîsên piştgirîkirî bên nebe `LangHint::Other` vedigere; dema nivîsa pîrtûgeyî nayê cudakirin `LangHint::En` vedigere.
