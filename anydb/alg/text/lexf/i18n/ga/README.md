# lexf

Sa lorg dréachte iomláin, nuair a lorgaíonn an t-úsáideoir `cut` beidh comhghreim ann le `cutting`, nuair a lorgaíonn sé `数据库` beidh comhghreim ann le `數據庫`, nuair a lorgaíonn sé `1000.5` beidh comhghreim ann le `1,000.50`.

Leagann `lexf` gach focal tar éis tógála focail as ina chuid fhoirmneanna lorgáin: tugann sé an bhunfhoirm normalaithe ar dtús, ansin an gúin agus na hathróga.

Úsáidtear an chéad phláta rialacha chun an t-innéacs a thógáil agus chun lorganna a dhéanamh, aontaimid an dá thaobh go nádúrtha, agus tá comhghreim ann thar choinnleacha, thar litreacha traidisiúnta agus shimplí, agus thar bhainise scríofa.

Tá na rialacha uile bunaithe ar algartaim agus ar tháblaí cód istigh, ní lódálfar foclóir ná samhlacha, gan spleáchais sheachtracha, gan `unsafe`.

Ar an dearadh, tá sé comhoiriúnaithe le torthaí gearraidh focail `CutMode::Search` ó [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md), agus is féidir an t-aschur a scríobh go díreach isteach in innéacs teacsa iomláin atá athchompordach le PostgreSQL.

## Úsáid

```rust
//! Leag an téarma lorgáin as ina fhoirm normalaithe agus ina gúin

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Taobh innéics: tugann gach focal a bhunfhoirm chomh maith le gúin agus le hathróga
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("chúlaí sonraí", cfg), ["chúlaí sonraí", "chúlaí sonraí"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Taobh lorgáin: ní bhaintear gúin as lorganna réamhán ná as gearrthéaranna beachta
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // In aghaidh mcut: aimsigh teanga amháin don ábhar iomlán, athúsáideann gach focal an chéad ghrúpa buafáir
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

Aschur:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Rialacha leathana

Déantar normalú ginearálta ar gach focal ar dtús: athrofar go minúscail, athrofar comharthaí iomláin go comharthaí leathleath, athrofar uimhreacha deichiúla i gcineálacha litreacha éagsúla go huimhreacha ASCII, aontófar cainnigh caoracha, éagsúla céanna agus spásanna, bainfear comharthaí cuimhnitheacha.

Ansin roinntear próiseáil de réir an litreacha a fheictear sa fhocal:

| Litir | Normalú | Gúin |
|---|---|---|
| Litir Laidineach | Bain comharthaí cuimhnitheacha (`café` → `cafe`); dualaithe Gearmáin (`häuser` → `haeuser`); focal dá leath le céanna a choinneal (`e-mail` → `email`) | Úsáidtear Snowball Porter2 chomh maith le laghdú morfeolaíoch don Bhéarla (`studies` → `study`); úsáidtear rialacha Snowball shimplithe don Ghearmáinis, don Fhraincis, don Spáinis, don Phortaisis, don Iodáilis, don Ollainnis, don tSualainnis, don Tuircis |
| Litreacha Síneacha | Tráidiúnta go simplí (tábla cód OpenCC) | Níl aon cheann ann |
| Ceirnéadaí Seapánach | Katacana leathleath go katacana iomlán, katacana go hiragana | Bain críochracha politeacha agus iolraíochtaí (`ます`, `ました`, srl.) |
| Cóiréanach | Níl aon cheann ann | Bain páirticí agus críochracha (`를`, `에서`, srl.) |
| Liteartha Ciorclach | `ё` → `е` | Snowball Ruisis |
| Arabach | Bain comharthaí gluaiséin, aontóir alef, taa marbuta agus athróga eile | Stríopadh réamhán agus suíomh Light10 |
| Gréigis | Bain comharthaí tomhais, `ς` → `σ` | Suíomh phláití coitianta |

Aistrítear focail uimhriúla agus alfa-uimhriúla ar leith:

- Uimhreacha glana: bain comharscaí mílta (ach amháin nuair a bhíonn grúpaí trí dhigit i ndiaidh an chomharscaí, ní bhíonn `3,14` inbhraite), bain nialais deireanacha.
- Alfa-uimhriúla (`gpt-4o`, `v1.2.0`): normalú amháin, gan gúin a bhaint.

Ní bhaintear gúin as focail Laidineacha le céanna.

## Inneachar

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Leag focal amháin, glaoch ar `emit` uair amháin do gach foirm a fhaightear.

Tá an t-ord aschuir seanmhar: an bhunfhoirm normalaithe ar dtús, ansin na hathróga normalaithe, agus ansin an gúin.

Tá an t-aschur díghéara, ní aschuirtear foirm fhola, go hiomlán `cfg.max_form` ag an mbarr.

Déanfar dearmad ar spásanna tosaigh agus deireanacha, ní aschuirtear aon fhoirm do fhocal fholamh.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Leagan éascaíochta de `expand_each`, bailítear an toradh mar `Vec<String>`.

Cruthófar buafar nua ar gach glao, úsáid `expand_each` le haghaidh próiseáil bailte.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: comhartha teanga, réamhshocrú `LangHint::Auto`. Cinneann an litir féin an modh próiseáil do litreacha Síneacha, ceirnéadaí, cóiréanach, srl. Braitheann an réimse seo go príomha ar an teanga a roghaítear do rialacha gúin fhorfocail Laidineacha.
- `max_form`: líon uasta na bhfoirmneanna aschuirte do gach focal, réamhshocrú `DEFAULT_MAX_FORM` (6). Ní aschuirtear aon cheann nuair atá sé 0.
- `mode`: doimhneacht leathana, réamhshocrú `Mode::NormAndStem`.

Nuair atá `lang` mar `Auto`, cinntear teanga gach focal Laidineach de réir a chomharthaí cuimhnitheacha féin, agus nuair nach bhfuil comharthaí ann, déantar é a mhanáil mar Bhéarla.

Nuair a shonraítear `lang` mar Shínis, Seapánis, nó teanga eile neamh-Laidineach, déantar fhorfocail Laidineacha a mhanáil mar Bhéarla.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: normalú amháin. Úsáidtear le lorganna réamhán (mar shampla `'cutin':*`) agus gearrthéaranna beachta, chun kineál a choinneáil ón réamhán.
- `NormAndStem`: normalú chomh maith le gúin, úsáidtear le tógáil innéics agus lorganna gnáthacha.

### Scratch

```rust
pub struct Scratch
```

Buafar oibre atá in-athúsáid.

Cuir an ceann céanna `Scratch` isteach i gcuar arís agus arís eile, ní dhílsítear cuimhne táinn níos mó nuair a phróiseáiltear gach focal.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Comhartha teanga.

Glacann `LangHint::from_code` cód ISO nó ainm saincheaptha lorg dréachte iomláin PostgreSQL, gan difear ag meáchain agus minúscail, mar shampla `"de"`, `"German"`; nuair nach féidir a aithint, filleann `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Aimsigh príomhthearanga an téacs, oiriúnach do dhoiciméad iomlán a aimsiú amháin, ansin líon an toradh isteach i `LexConfig::lang`.

Aireamh na litreacha neamh-Laidineacha de réir an Unicode-bhloc a dtagann an carachtar, glac an ceann is mó. Nuair a bhíonn an ráta ceirnéadach ar an leibhéal a bhaineann, aithníonn litreacha Síneacha sa pharagraf céanna mar Sheapánis.

Scóráiltear litreacha Laidineacha chomh maith le comharthaí cuimhnitheacha ar leith don teanga agus focal gnéasacha a bhíonn ar leith ag gach teanga san liosta stopaird Snowball.

Filltear `LangHint::Other` nuair nach n-áithníonn sé litir na litreacha tacaíonta; filltear `LangHint::En` nuair nach féidir an litir Laidineach a dhéanamh.
