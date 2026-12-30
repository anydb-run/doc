# lexf

Katika utafutaji kamili, mtumiaji anataka kutafuta `cut` aweze kupata `cutting`, kutafuta `数据库` aweze kupata `數據庫`, na kutafuta `1000.5` aweze kupata `1,000.50`.

`lexf` inapanua kila neno baada ya kutenganisha maneno kuwa maumbo kadhaa ya utafutaji: kwanza inatoa umbo la asili liloandikwa kikamilifu, kisha mzizi na tofauti.

Kufunga indexi na utafutaji hutumia seti ya kanuni moja za kupanua; mabegwi yote mawili yanaolingana kwa asili, na vinavyopita mabadilisho ya vituvi, kanji zenza na kanji rahisi, pamoja na umbo tofauti la kuandika vinaweza kupata matokeo.

Kanuni zote zimeshusika kwa algoriti na jedwali la ndani; halitumii kamusi au modeli, hakuna mtegemeo wa nje, hakiwani na `unsafe`.

Kwa upande wa usanifu, inafaa kutumia pamoja na matokeo ya ugawaji wa maneno ya `CutMode::Search` ya [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md), na tokeo lake linaweza kuandikwa moja kwa moja kwenye fahirisi ya maandishi kamili inayolingana na PostgreSQL.

## Matumizi

```rust
//! Kupandua neno la utafutaji kuwa umbo liloandikwa kikamilifu na mzizi

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Upande wa indexi: kila neno linatoa umbo la asili, mzizi, na tofauti
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("hifadhi ya data", cfg), ["hifadhi ya data", "hifadhi ya data"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Upande wa utafutaji: utafutaji wa kuanzisho na maneno kamili hakiandaa mzizi
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Pamoja na mcut: tumbua lugha mara moja kwa maandishi yote, maneno yote yanarudia buffer ile ile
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

Matokeo:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Kanuni za Kupandua

Kila neno huanza kwa kuandikwa kikamilifu: kubadilishwa kuwa herufi ndogo, alama za jumla kubadilishwe kuwa nusu-jumla, namba za desimali za kitabu kila moja kubadilishwe kuwa namba za ASCII, alama za kuruka, mabati tofauti na nafasi ziliyounganishwa, na alama za usambazaji kuziwe.

Kisha inagawanywa kulingana na kitabu kinachotokea neno:

| Kitabu | Umeandikwa | Mzizi |
|---|---|---|
| Herufi za Latini | Kuziwa alama za kubadilisha (`café` → `cafe`); herufi mbili za Kijerumani (`häuser` → `haeuser`); maneno ya mabati mawili yaliyounganishwa (`e-mail` → `email`) | Kiingereza kutumia Snowball Porter2 na kurejesha vituvi (`studies` → `study`); Kijerumani, Kifaransa, Kihispani, Kireno, Kiitaliano, Kiholandi, Kirusia na Kituruki kutumia kanuni ziliorahisishwa za Snowball |
| Kanji | Kanji zenza kubadilishwe kuwa kanji rahisi (jedwali la OpenCC) | Hakuna |
| Kana ya Kijapani | Katakana nusu-jumla kubadilishwe kuwa jumla, Katakana kubadilishwe kuwa Hiragana | Kuziwa mwisho wa kiheshima na vituvi (`ます`, `ました`, n.k.) |
| Kikorea | Hakuna | Kuziwa nyongesa na mwisho wa neno (`를`, `에서`, n.k.) |
| Herufi za Kirili | `ё` → `е` | Snowball Kirusia |
| Herufi za Kiarabu | Kuziwa alama za viumbe, kuunganisha tofauti za alef, taa marbuta n.k. | Light10 kuziwa mabegwi |
| Herufi za Kigiriki | Kuziwa alama za sauti, `ς` → `σ` | Mwisho wa vituvi wa kawaida |

Maneno ya namba na namba-harufi yanachanganyikiwa yanaendeshwa peke yake:

- Namba safi: kuziwa koma ya maelfu (ikiwa tu baada ya koma ni makundi ya taratibu tatu, `3,14` haiathiriwe), kuziwa sifuri za mwisho wa namba.
- Harufi-namba chanya (`gpt-4o`, `v1.2.0`): kuandikwa kikamilifu tu, hakiandaa mzizi.

Maneno ya Latini yaliyoshikwa mabati hakiandaa mzizi.

## Kifaa

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Kupandua neno, kila umbo linaposikiwa `emit` inanunuliwa mara moja.

Mpanga wa matokeo ni thabiti: umbo la asili liloandikwa kikamilifu kwanza, kisha tofauti zilizoundikwa kikamilifu, mwisho mzizi.

Matokeo yameondokana, umbo tupu halitozwe, jumla ya matokeo inakaribu `cfg.max_form`.

Nafasi za mwanzoni na mwishoni hazitumii, neno lenye nafasi tu halitoi umbo lolote.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Toleo rahisi la `expand_each`, matokeo yanasokwa kama `Vec<String>`.

Kila wakati inapoiwa inatengeneza buffer mpya; unapotumia mchakato wa kikundi tumia `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: ishara ya lugha, chaguo-msingi ni `LangHint::Auto`. Kanji, kana, Kikorea n.k. inatajwa na kitabu chenyewe; sehemu hii inathiri hasa lugha gani ya kanuni za mzizi chaguliwa kwa maneno ya Latini.
- `max_form`: idadi juu ya maumbo inayoweza kutolewa kwa neno, chaguo-msingi `DEFAULT_MAX_FORM` (6). Ikiwa ni 0, hakuna chini.
- `mode`: unali wa kupanua, chaguo-msingi `Mode::NormAndStem`.

Ikiwa `lang` ni `Auto`, maneno ya Latini yanachukuliwa kwa kila neno kulingana na alama zake za kubadilisha; bila alama za kubadilisha, yanachukuliwa kama Kiingereza.

Ikiwa `lang` imethibitishwa kuwa Kichina, Kijapani n.k. lugha zisizo Latini, maneno ya Latini ndani yanachukuliwa kama Kiingereza.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: kuandikwa kikamilifu tu. Hutumika kwa utafutaji wa kuanzisho (k.m. `'cutin':*`) na maneno kamili, ili kuepesha mzizi kubadilisha kuanzisho.
- `NormAndStem`: kuandikwa kikamilifu na mzizi, hutumika kwa kufunga indexi na utafutaji wa kawaida.

### Scratch

```rust
pub struct Scratch
```

Buffer inayoweza kurudiwepwa.

Katika mzunguko, kuingiza ile ile `Scratch` tena na tena; wakati wa kuchuja kila neno haitumiwi kuweka heshima.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Ishara ya lugha.

`LangHint::from_code` inakubali kodi za ISO au jina la seti la utafutaji kamili wa PostgreSQL, isiwezi herufi ndogo na kubwa, k.m. `"de"`, `"German"`; ikiwa haijamtambuliwa, inarudisha `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Kutambua lugha kuu ya sehemu ya maandishi, inafaa kutambua mara moja kwa kitabu chote, kisha matokeo yaliwekwe ndani ya `LexConfig::lang`.

Herufi zisizo Latini zinahesabiwa kulingana na bloku ya Unicode ambayo herufu inatoka; chaguliwa ile inayozidi. Ikiwa sehemu ya kana ni kutoshe, kanji katika sehemu ile huchukuliwa kama Kijapani.

Herufi za Latini zinapangwa kwa kuchanganya alama za kubadilisha zinazokubalika na lugha na maneno ya huduma ambayo ni ya lugha moja tu katika orodha ya maneno ya kutokumbuka ya Snowball.

Ikiwa haijashikili herufu za herufi zinazotumika, inarudisha `LangHint::Other`; ikiwa herufi za Latini haziwezi kutofautishwa, inarudisha `LangHint::En`.
