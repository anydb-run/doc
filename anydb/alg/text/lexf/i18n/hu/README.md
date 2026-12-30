# lexf

Teljes szöveges keresésben a felhasználó `cut` keresésekor `cutting`-et szeretne találni, `数据库` keresésekor `數據庫`-t, `1000.5` keresésekor pedig `1,000.50`-t.

A `lexf` a szegmentálás utáni minden szót egy sor keresési formára bont: először a normalizált eredeti alakot adja, majd a tövet és a variánsokat.

Az indexelés és a lekérdezés ugyanazon szabályrendszerrel bontja ki a formákat, így a két végpont természetesen illeszkedik – a flexiót, a hagyományos–egyszerűsített kanjit és az írási formátumok közötti eltéréseket is képes kezelni.

Minden szabály algoritmuson és beépített karaktertáblázaton alapul, nem tölt be szótárat vagy modellt, nincs külső függősége, és nem tartalmaz `unsafe` kódot.

A tervezés során a [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) `CutMode::Search` funkciójának szótagolási eredményeivel együtt használható, a kimenet pedig közvetlenül beolvasható egy PostgreSQL-kompatibilis teljes szöveges indexbe.

## Használat

```rust
//! ! A keresési szót normalizált formákra és tövekre bontja

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Index-oldal: minden szó az eredeti alakot, a tövet és a variánsokat adja
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("adatbázis", cfg), ["adatbázis", "adatbázis"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Lekérdezés-oldal: az előtagos és a pontos kifejezéses keresés nem von tövet
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Az mcuttal együtt: az egész szövegrészt egyszer detektálja a nyelv, minden szó ugyanazt a puffercsoportot használja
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

Kimenet:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Kibontási szabályok

Minden szó először átmegy egy általános normalizáción: kisbetűre alakítás, teljes szélességű karakterek fél szélességűre alakítása, a különböző írásrendszeri tizedes számjegyek ASCII számjegyekre alakítása, az ívelt idézőjelek, a különböző kötőjelek és a szóközök egységesítése, valamint a kombinatorikus mellékjelek eltávolítása.

Ezután a szóban szereplő írásrendszer szerint kerül sor az átváltás:

| Írásrendszer | Normalizálás | Töv |
|---|---|---|
| Latin betű | Hangjel-eltávolítás (`café` → `cafe`); német kettőzetek (`häuser` → `haeuser`); kötőjellel osztott szavak összekapcsolása (`e-mail` → `email`) | Angolra a Snowball Porter2 plusz szófok-visszaalakítás (`studies` → `study`); német, francia, spanyol, portugál, olasz, holland, svéd és török nyelvre leegyszerűsített Snowball szabályok |
| Han-karakterek | Tradicionális → egyszerűsített alak (OpenCC karaktertábla) | Nincs |
| Japán kana | Fél szélességű katakana → teljes szélességű, katakana → hiragana | Az udvarias igealak és az igekötők eltávolítása (`ます`, `ました` stb.) |
| Hangul | Nincs | A névszói partikulák és az igekötők eltávolítása (`를`, `에서` stb.) |
| Cirill betű | `ё` → `е` | Snowball (orosz) |
| Arab írás | Magánhangzójelek eltávolítása, az alef, ta marbuta stb. változatainak egységesítése | Light10 elötag- és utótag-levágás |
| Görög betű | Hangsúlyjelek eltávolítása, `ς` → `σ` | Gyakori fűződő utótagok |

A tisztán számjegy- és betű–számjegy-kevert szavak külön kezeltetők:

- Tisztán számjegy: a szétválasztó vesszők eltávolítása (csak akkor, ha a vessző után minden esetben háromjegyű csoportok követik; a `3,14` nem érintett), a tizedestörtszám végződő nulláinak elhagyása.
- Betű–számjegy kevert (`gpt-4o`, `v1.2.0`): csak normalizálás történik, töv nem készül.

A kötőjellel írott latin szavaknál töv nem készül.

## Interfész

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Egy szó kibontása során minden egyes forma esetén egyszer hívódik meg az `emit`.

A kimeneti sorrend rögzített: először a normalizált eredeti alak, majd a normalizált variánsok, végül a töv.

A kimenet deduplikált, az üres formák nem jelennek meg, legfeljebb `cfg.max_form` elem kerül kimenetre.

Az eleji és végi üres karakterek figyelmen kívül maradnak; egy kizárólag üres karakterekből álló szó nem termel semmilyen formát.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Az `expand_each` kényelmi változata, az eredmények `Vec<String>`-be gyűjtve.

Minden hívásnál új puffert hoz létre; tömeges feldolgozáshoz az `expand_each` használata javasolt.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: nyelvi jelzés, alapértelmezetten `LangHint::Auto`. A han-karakterek, a kana, a hangul stb. saját jellege határozza meg a feldolgozási módot; ez a mező elsősorban azt befolyásolja, hogy a latin szavaknál melyik nyelv tövszabályai lépnek életbe.
- `max_form`: szónként maximalisan kimenetelt formák száma, alapértelmezetten `DEFAULT_MAX_FORM` (6). Ha 0, akkor nincs kimenet.
- `mode`: kibontás mélysége, alapértelmezetten `Mode::NormAndStem`.

`lang` `Auto` értéke esetén a latin szavaknál szónként, a saját diákritikus jelveinek alapján állapítja meg a nyelvet; ha nincs diákritikus, akkor angolnak kezeli.

`lang` értékének nem latin nyelvre (kínai, japán stb.) beállítása esetén a latin szavak angol nyelvként kezeltetnek.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: csak normalizálás. Előtagos kereséshez (pl. `'cutin':*`) és pontos kifejezéshez használható, hogy a töv ne változtassa meg az előtagot.
- `NormAndStem`: normalizálás és töv, indexeléshez és általános kereséshez.

### Scratch

```rust
pub struct Scratch
```

Újrahasznosítható munkapuffer.

Hurokban ugyanazt a `Scratch` példányt adja át; szónkénti feldolgozásnál nem kerül sor új heap-allocációra.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Nyelvi jelzés.

`LangHint::from_code` ISO-kódot vagy PostgreSQL-teljes szöveges keresési beállításnevet fogad el, nem különböztet kis- és nagybetűt, pl. `"de"`, `"German"`; felismerhetetlen értékre `None`-t ad vissza.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Egy szövegrész fő nyelvének azonosítása; egy teljes dokumentumhoz egyszeri detektálásra alkalmas, az eredményt majd a `LexConfig::lang` mezőbe kell tölteni.

A nem latin írásrendszeri karakterek Unicode-blokkok szerint számlálódnak, a legtöbbet kapó kategória nyer. Ha a kana aránya elegendő, az azonos szövegrészben szereplő han-karakterek a japán nyelvre vannak számolva.

A latin írásrendszernél a nyelvre jellemző diákritikus jelek és a Snowball stopword-listában szereplő, egyes nyelvekre egyedi funkcionálszavak alapján történik a pontozás.

Ha nem tartalmaz támogatott írásrendszeri betűt, `LangHint::Other`-t ad vissza; ha a latin betűk alapján nem lehet egy nyelvet megállapítani, `LangHint::En`-t ad vissza.
