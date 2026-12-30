# lexf

Täyshakussa käyttäjä hakee `cut` ja toivoo osuvan `cutting`:iin, hakee `数据库` ja toivoo osuvan `數據庫`:un, hakee `1000.5` ja toivoo osuvan `1,000.50`:iin.

`lexf` laajentaa sanoittamisen jälkeen jokaisen sanan useaksi hakumuodoksi: ensin normalisoitu perusmuoto, sitten vartalo ja muunnelmat.

Indeksin luonti ja haku käyttävät samoja laajennussääntöjä, joten molemmat päädyt kohtaavat luontevasti – osumia tuotetaan taivutusmuotojen, perinteisen ja yksinkertaistetun kiinan sekä eri kirjoitusasuisten yli.

Säännöt perustuvat kokonaan algoritmeihin ja sisäänrakennettuihin kooditaulukoihin; ei ladata sanastoa eikä malleja, ei ulkoisia riippuvuuksia, ei `unsafe`-koodia.

Suunnittelultaan tarkoitettu käytettäväksi yhdessä [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md):n `CutMode::Search`-tokenisaation tulosten kanssa, ja tulosta voidaan kirjoittaa suoraan PostgreSQL-yhteensopivaan kokotekstindeksiin.

## Käyttö

```rust
//! ! Laajenna hakuilmaukset normalisoiduiksi muodoiksi ja vartaloiksi

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Indeksin puolella: jokainen sana antaa perusmuodon sekä vartalon ja muunnelmat
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("tietokanta", cfg), ["tietokanta", "tietokanta"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Haku-puolella: etuliitehakut ja tarkat lausekkeet eivät poimi vartaloa
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // mcut:n kanssa: koko tekstiä tunnistetaan kieli kerran, kaikki sanat käyttävät samaa puskurien joukkoa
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

Tuloste:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Laajennussäännöt

Kaikki sanat normalisoidaan ensin: muutetaan pieniin kirjaimiin, täydenmerkit puolenmerkeiksi, kunkin kirjoitusjärjestelmän kymmenkannaiset numerot ASCII-numeroiksi, taivutetut lainausmerkit, erilaiset välilyönteet ja välilyönnit yhdenmukaistetaan sekä yhdistyslisämerkit poistetaan.

Sen jälkeen sanat ohjataan käsittelyyn niiden sisältämän kirjoitusjärjestelmän perusteella:

| Kirjoitusjärjestelmä | Normalisointi | Vartalo |
|---|---|---|
| Latiinalainen | Diakriittiset merkit poistetaan (`café` → `cafe`); saksan kaksoisääniä (`häuser` → `haeuser`); kahden osan välilyönteellä yhdistetyt sanat liitetään (`e-mail` → `email`) | Englannissa Snowball Porter2 ja perusmuotoon palautus (`studies` → `study`); saksan, ranskan, espanjan, portugalin, italian, hollannin, ruotsin ja turkin kielessä yksinkertaistettu Snowball-sääntö |
| Kiinalaiset merkit | Perinteinen → yksinkertaistettu (OpenCC-kooditaulukko) | Ei vartaloa |
| Japanin kana | Puolenmerkkikatakana täydenmerkkikatakanaaksi, katakana hiraganaaksi | Kunnioittavat muodot ja taivutusloput poistetaan (`ます`, `ました` jne.) |
| Korea | Ei normalisointia | Apulaussanat ja sananloput poistetaan (`를`, `에서` jne.) |
| Kiielinen | `ё` → `е` | Snowball venäjä |
| Arahabialainen | Vokaalimerkit poistetaan, alefin, taa marbutan ja muiden variantit yhdenmukaistetaan | Light10 etuliitteiden ja peräliitteiden poisto |
| Kreikkalainen | Painomerkit poistetaan, `ς` → `σ` | Yleiset taivutusperäliitteet |

Pelkät luvut ja alfanumeeriset sanat käsitellään erikseen:

- Pelkät luvut: tuhannesijamerkit poistetaan (vain jos komean jälkeen on kolmen numeron lohkot; `3,14` ei muutu), desimaalin loppunollat poistetaan.
- Alfanumeeriset sanat (`gpt-4o`, `v1.2.0`): vain normalisointia, ei vartalon poimintaa.

Vuottovetoja sisältäviä latinamerkkisiä sanoja ei vartaloida.

## Rajapinta

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Laajenna yksi sana: jokainen saatu muoto kutsuu `emit`:n kerran.

Tulostusjärjestys on kiinteä: normalisoitu perusmuoto ensin, sitten normalisoidut muunnelmat, lopuksi vartalo.

Tuloste on deduploitu, tyhjiä muotoja ei tulosteta, enintään `cfg.max_form` kappaletta.

Alku- ja loppuvalaajat ohitetaan; tyhjä sana ei tuota yhtään muotoa.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

`expand_each`:n kätevä versio, tulokset kerätään `Vec<String>`-listaan.

Jokainen kutsu luo uuden puskurin; massakäsittelyssä käytä `expand_each`:ää.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: kielivihje, oletus `LangHint::Auto`. Kiinalaiset merkit, kana ja korea määräävät käsittelyn kirjoitusjärjestelmän perusteella; tämä kenttä vaikuttaa pääasiassa siihen, minkä kielen vartalosääntöjä latinamerkkisiä sanoja varten käytetään.
- `max_form`: enimmäismäärä muotoja per sana, oletus `DEFAULT_MAX_FORM` (6). Arvo 0 ei tuota tulostetta.
- `mode`: laajennuksen syvyys, oletus `Mode::NormAndStem`.

Kun `lang` on `Auto`, latinamerkkisiä sanoja käsitellään kieleen omien diakriittisten merkkien perusteella; ilman diakriittisiä merkkejä käsitellään englanniksi.

Kun `lang` on määritetty kiinalaiseksi, japaniksi tai muuksi ei-latiinalaiseksi kieleksi, sen sisäiset latinamerkkiset sanat käsitellään englanniksi.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: vain normalisointi. Etuliitehakuun (esim. `'cutin':*`) ja tarkkaan lausekkeeseen, jotta vartalo ei muuta etuliitettä.
- `NormAndStem`: normalisointi + vartalo, indeksin luontoon ja tavallisiin hakuun.

### Scratch

```rust
pub struct Scratch
```

Toistokelpoinen työpuskuri.

Sikiössä toistuvasti sama `Scratch`: jokaisessa sanan käsittelyssä ei enää varata kasa-muistia.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Kielivihje.

`LangHint::from_code` hyväksyy ISO-koodin tai PostgreSQLin täyshakukonfiguraation nimen, kirjainkokoa ei huomioida, esim. `"de"`, `"German"`; tunnistamaton palauttaa `None`:n.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Tunnistaa tekstin pääkielen; sopii koko dokumentin kerran tunnistamiseen, sitten tulos syötetään `LexConfig::lang`:iin.

Ei-latiinalaiset merkit lasketaan merkkien Unicode-alueiden perusteella, valitaan eniten. Jos kana-osuus on riittävän suuri, samassa kappaleessa olevat kiinalaiset merkit lasketaan japaniksi.

Latiinalaiset merkit pisteytetään kielen omilla diakriittisillä merkeillä ja Snowball:n pysäytyslistoilla, joissa on kullekin kielelle omaa funktiosanoja.

Jos ei sisällä tuettujen kirjoitusjärjestelmien merkkejä, palautetaan `LangHint::Other`; jos latiinalaisia merkkejä ei voida erottaa, palautetaan `LangHint::En`.
