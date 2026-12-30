# lexf

Testu-osoko bilaketan, erabiltzaileak `cut` bilatzen duenean `cutting` aurkitu nahi du, `数据库` bilatzen duenean `數據庫` aurkitu nahi du, eta `1000.5` bilatzen duenean `1,000.50` aurkitu nahi du.

`lexf`-k tokenizatutako hitz bakoita bilaketa-forma batzuetan garatzen du: lehenik jatorrera normalizatua ematen du, gero erraiza eta aldagaiek.

Indizeak sortzeko eta kontsultak egiteko arau-batura bera erabiltzen da bi aldeetan; modu naturalean lerrokatzen dira, fleksio desberdinen, tradizional-sinplifikaio artekoen eta idazketa-formatu desberdinen artean ere berreskuratu da.

Arau guztiak algoritmoen eta kode-taula barnekoen oinarrian daude; ez da hiztegi edo modelurik kargatzen, ez du kanpoko menpekerik, ez du `unsafe`.

Diseinuan, [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) tresnaren `CutMode::Search` aukerak emandako hitz-banaketa-emaitzekin batera erabiltzeko da; irteera zuzenean idatz daiteke PostgreSQL-rekin bateragarria den testu-osoko indize batean.

## Erabilera

```rust
//! Bilaketa-hitzak forma normalizatuak eta erraizok bihurtzen ditu

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Indize-aldea: hitz bakoitzak jatorra eta erraiza, aldagaiek ematen ditu
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("datu-basea", cfg), ["datu-basea", "datu-basea"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Kontsulta-aldea: aurrizki-bilaketek eta esan-aldaketa zehatzek ez dute erraizoa ateratzen
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // mcut-kin batera: testu-atal osoa hizkuntza detektatu behar da behin, eta hitz guztiek bufer-multzo bera erabiltzen dute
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

Irteera:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Garapen-arauak

Hitz guztiek lehenbailen normalizazio orokorra jasaten dute: minuskuluetara, karaktere angulu-osotik erdi-angulutara, idazketa bakoitzeko zenbaki hamartarrak ASCII zenbakietara, koma kurbatuak, ligadur mota desberdinak eta zuriuneak batetik, konposatutako sinbolo gehigarriak kenduta.

Ondoren, hitzan agertzen den idazkiaren arabera, tratamendu desberdinak egiten dira:

| Idazkia | Normalizazioa | Erriaiza |
|---|---|---|
| Latinoko letrek | Aldaileak kenduta (`café` → `cafe`) ; Alemaniarraren bi-letrekoak (`häuser` → `haeuser` ) ; Ligadurazko bi zatiko hitzak batzen (`e-mail` → `email` ) | Ingelesak Snowball Porter2 eta lexikografia erabiltzen ditu (`studies` → `study` ) ; Alemaniar, frantses, gaztelania, portuges, italiera, nederlands, suediar eta turkierak Snowball arau sinplifikatuak erabiltzen dituzte |
| Kanar karaktereak | Tradizionaletatik sinplifikatuetara (OpenCC kode-taula) | Ez |
| Japoniar kanaak | Erdi-angulu katakanak osatu-angulutik, katakana hiraganara | Ohiko forma eta hitz-amaiera kenduta (`ます`, `ました` etab.) |
| Koreaner | Ez | Laguntzaileak eta hitz-amaierak kenduta (`를`, `에서` etab.) |
| Zirkiliko letrek | `ё` → `е` | Snowball errusiarra |
| Arabiar letrek | Bocal-sinboloak kenduta, alef, taa marbuta etab. aldagaiek batetik | Light10 aurrizki eta atzizkiak kentzea |
| Greziar letrek | Azentoak kenduta, `ς` → `σ` | Flekzio-atzizki ohikoak |

Zenbakiak eta alfafabetiko-zenbakiak nahastutako hitzak banaka tratatzen dira:

- Zenbaki puruak: mila-zati koma kenduta (komaren ondorengo hiru-irudiko taldeak badira soilik; `3,14` ez da eragiten), hamartar atalpeko 0ak kenduta.
- Alfa-zenbaki nahasita (`gpt-4o`, `v1.2.0`): soilik normalizazioa, ez da erraiza ateratzen.

Ligadurazko latinoko hitzek ez dute erraiza ateratzen.

## Interfazea

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Hitz bat garatzean, forma bakoitza lortzean `emit` deitzen da behin.

Irteera-ordenak finkatuta dago: jatorrera normalizatua lehen, gero normalizatu-aldagaiek, eta azkenik erraiza.

Irteera desdupidua dago; huts-formak ez dira irten; gehienez `cfg.max_form` irten daitezke.

Hasierako eta amaierako zuriuneak baztertzen dira; huts-hitzak ez du formaunik irten.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

`expand_each` ren bertsio errazena, emaitzak `Vec<String>` bezala bilduta.

Deitu bakoitzean bufer berria sortzen da; talaka-prozesatzean `expand_each` erabili.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: hizkuntza-iragarkia, lehenetsita `LangHint::Auto`. Kanar karaktereak, japa-kanak, korear, etab.: idazkia berak erabakitzen du tratamendua; eremuak batez ere latinoko hitzen hizkuntzaren erraiza-araua aukeratzeko eragiten du.
- `max_form`: hitz bakoitzeko gehienez irten daitezkeen forma kopurua, lehenetsita `DEFAULT_MAX_FORM` (6). 0 denean ez da ezer irten.
- `mode`: garapen sakonera, lehenetsita `Mode::NormAndStem`.

`lang` `Auto` denean, latinoko hitzen hizkuntza aldaileen bidez hitz bat-bat erabakitzen da; aldaileik ez bada, ingelesez tratatzen da.

`lang` txineraz, japonieraz, etab. ez-latinoko hizkuntzetzat zehaztuta badago, horietako latinoko hitzak ingelesez tratatzen dira.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: soilik normalizazioa. Aurrizki-bilaketetarako (adib., `'cutin':*`) eta esan-aldaketa zehatzetarako, erraiza aurrizkia aldatzea saihesteko.
- `NormAndStem`: normalizazioa eta erraiza, indizeak sortzeko eta kontsulta ohikoetarako.

### Scratch

```rust
pub struct Scratch
```

Lanean erabiltzeko bufer berrerabilgarria.

Zikloan `Scratch` bera berriz-berriz sartzen da; hitz bakoitza prozesatzean ez da memori-pila berririkatzen.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Hizkuntza-iragarkia.

`LangHint::from_code` ISO kodeak edo PostgreSQL testu-osoko konfigurazio-izenak onartzen ditu, maiuskulak/beheuskulak desberdintasunik, adib., `"de"`, `"German"`; ezagutu ezin badu, `None` itzultzen du.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Atal baten hizkuntza nagusia detektatzeko; egokia dokumentu osoa behin detektatzeko, eta emaitza `LexConfig::lang` eremura sartu.

Ez-latinoko idazkiak karaktereen Unicode blokearen arabera zenbatzen dira, gehien duena hartzen da. Kanaen ehunaketa nahikoa bada, atal bereko kanar karaktereak japoniarretzat kontatzen dira.

Latinoko idazkiak hizkuntza beraen aldaileak eta Snowball geldo-hitz zerrendan hizkuntza bakoitzaren funtzi-hitz espezifikoak konbinatuta puntuatzen dira.

Eutsita diren idazkien letterak ez badituzte, `LangHint::Other` itzultzen du; latinokoak ez badira bereizten, `LangHint::En` itzultzen du.
