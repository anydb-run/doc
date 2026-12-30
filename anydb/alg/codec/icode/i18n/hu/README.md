# icode

Oszlopos bináris sorosítási könyvtár Rust és JavaScript számára.

A Rust-oldal nem igényel `serde`-függőséget; a kódolást és dekódolást az `icode::Encode` és `icode::Decode` derive trait-ekkel valósítja meg. A JavaScript-oldalon a [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) biztosítja a kódolást,

A termék determinisztikus little-endian kódolási formátumot használ, így különböző architektúrájú és byte-rendű gépeken is azonos bájtfolyam keletkezik.

Ugyanazon keretformátum esetén, ha a struktúra végéhez alapértelmezett értékkel rendelkező mezőket adunk hozzá, a régi és

Az öreg keretformátum felbontásakor először a régi dekóderrel olvassuk ki a meglévő adatokat, majd az új kódolóval kódljuk újra. A Rust és a JavaScript oldalt egyszerre frissítsük. Amíg az öreg és az új formátum párhuzamosan létezik, egy külső verzióazonosítóval válasszunk dekódert; a formátum nem dönthető el kizárólag az utolsó bájt alapján.

## Teljesítményértékelés

${ ./bench.md }

## Használat

### Rust

A teljes, futtatható kód megtalálható itt: [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

```rust
use icode::{Buffer, decode, encode};

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
enum Kind {
  Sensor,
  Gateway,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct Metric {
  id: u32,
  kind: Kind,
  label: String,
  value: f32,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct BorrowedLog<'a> {
  host: &'a str,
  code: u16,
}

// Azok a típusok, amelyek nem implementálják a `Default` traitet, hiányzó mező dekódolásakor a `#[icode(default = ...)]` segítségével inicializálhatók.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// A meglévő mezők sorrendje és típusa változatlan marad; új mezők kizárólag a struktúra végéhez kerülnek hozzá.
#[derive(Debug, Default, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV2 {
  host: String,
  #[icode(default = 8080)]
  port: u16,
  #[icode(default)]
  tls: bool,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct ProfileV1 {
  name: String,
  endpoint: EndpointV1,
}

// A konténerszintű `#[icode(default)]` a külön nem megadott mezők esetén alapértelmezettként a `Default::default()` értéket használja.
#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
#[icode(default)]
struct ProfileV2 {
  name: String,
  endpoint: EndpointV2,
  retry: u16,
  #[icode(default = "guest".to_owned())]
  role: String,
  #[icode(default = Limit(100))]
  quota: Limit,
  #[icode(skip, default = Limit(1))]
  local_limit: Limit,
  #[icode(skip)]
  cached: bool,
}

fn main() {
  // 1. Struktúrák és enumok alapvető kódolása és dekódolása, az `icode::Encode` és `icode::Decode` traitek deriválása
  let metric_li = vec![
    Metric {
      id: 1001,
      kind: Kind::Sensor,
      label: "temp".into(),
      value: 23.5,
    },
    Metric {
      id: 1002,
      kind: Kind::Gateway,
      label: "uplink".into(),
      value: 99.0,
    },
  ];
  let raw = encode(&metric_li);
  let back: Vec<Metric> = decode(&raw).unwrap();
  assert_eq!(metric_li, back);
  println!("encoded bytes: {}", raw.len());

  // 2. A `Buffer` újrahasználata a hívások közti heap-allokációk csökkentésére
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Nullaköltségű kölcsönzéses dekódolás `&'a str` mezők esetén
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. A struktúra végi mezők kétirányúan kompatibilis fejlesztése (beágyazott struktúrákkal együtt)
  let v1 = ProfileV1 {
    name: "node".into(),
    endpoint: EndpointV1 {
      host: "10.0.0.1".into(),
    },
  };
  let v1_raw = encode(&v1);
  let v2_from_v1: ProfileV2 = decode(&v1_raw).unwrap();
  assert_eq!(
    v2_from_v1,
    ProfileV2 {
      name: "node".into(),
      endpoint: EndpointV2 {
        host: "10.0.0.1".into(),
        port: 8080,
        tls: false,
      },
      retry: 0,
      role: "guest".into(),
      quota: Limit(100),
      local_limit: Limit(1),
      cached: false,
    }
  );

  let v2 = ProfileV2 {
    name: "worker".into(),
    endpoint: EndpointV2 {
      host: "10.0.0.2".into(),
      port: 9000,
      tls: true,
    },
    retry: 3,
    role: "admin".into(),
    quota: Limit(500),
    local_limit: Limit(8),
    cached: true,
  };
  let v2_raw = encode(&v2);
  let v1_from_v2: ProfileV1 = decode(&v2_raw).unwrap();
  assert_eq!(
    v1_from_v2,
    ProfileV1 {
      name: "worker".into(),
      endpoint: EndpointV1 {
        host: "10.0.0.2".into(),
      },
    }
  );
}
```

Az interfészek és a derivált traitek ismertetője:

- `encode` / `decode`: az egyszeri szerializálás és deszerializálás belépési pontjai.
- `Buffer`: a belső oszloppuffer és a kódolási állapot újrahasználata több hívás között, az ismételt memóriafoglalás elkerülése érdekében.
- `Encode` / `Decode<'a>` / `DecodeOwned`: a deriváló makró által generált kódolási és dekódolási traitek támogatása; az alapértelmezett `derive` funkció letiltásakor kizárólag a maginterfészek és a kézzel írt implementációk kerülnek fordításra.
- `#[derive(icode::Encode, icode::Decode)]`: névvel ellátott struktúrákat, tuple-struktúrákat, egységstruktúrákat és enumokat támogat, valamint kölcsönzési életciklus-paraméterekkel is használható.

### JavaScript

A JavaScript-oldal a [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) csomaggal biztosít kódolást és dekódolást; a teljes példa itt található: [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

```js
import {
  bool as boolE,
  def as defE,
  enu as enuE,
  enuVal as enuValE,
  f32 as f32E,
  str as strE,
  struct as structE,
  u16 as u16E,
  u32 as u32E,
  vec as vecE
} from '@i18n.site/icode/encode.js'
import {
  bool as boolD,
  def as defD,
  enu as enuD,
  enuVal as enuValD,
  f32 as f32D,
  str as strD,
  struct as structD,
  u16 as u16D,
  u32 as u32D,
  vec as vecD
} from '@i18n.site/icode/decode.js'
import { DEF, ENUM, STR, STRUCT, U16, VEC } from '@i18n.site/icode/const.js'
import gen from '@i18n.site/icode/gen.js'

// 1. Oszlopos kódolás és dekódolás közvetlenül kombinatorok használatával
const metricE = structE([u32E, enuE(2), strE, f32E]),
  metricD = structD([u32D, enuD(2), strD, f32D]),
  listE = vecE(metricE),
  listD = vecD(metricD),
  metric_li = [
    [1001, 0, 'temp', 23.5],
    [1002, 1, 'uplink', 99.0]
  ],
  raw = listE(metric_li)

console.log('decoded metrics:', listD(raw))

// 2. A struktúra végi mezők kétirányúan kompatibilis fejlesztése
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Ritka tömbök és enumok (üres helyek a payload nélküli variánsok jelölésére)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Szükség szerinti JS-kódolási és -dekódolási modulok generálása numerikus leírások alapján
const schema = {
    Kind: [ENUM, ['Sensor', 'Gateway']],
    Endpoint: [
      STRUCT,
      [
        ['host', STR],
        ['port', [DEF, U16, 8080]],
        ['tags', [VEC, STR]]
      ]
    ],
    Node: [
      STRUCT,
      [
        ['kind', 'Kind'],
        ['tags', [VEC, STR]],
        ['endpoint', 'Endpoint']
      ]
    ]
  },
  file_li = gen(schema)

console.log(
  'generated files:',
  file_li.map(([path]) => path + '.js')
)
```

JavaScript-modulok ismertetője:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: a kódolást és dekódolást különálló kombinatorokra bontja; a struktúrák, tuple-k és enumok payloadjai pozíciós tömbökké leképezve, a csomagolóval együtt szükség szerinti tree-shaking optimalizálást tesz lehetővé.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: numerikus típusleírások alapján statikus JS-kódolási és -dekódolási modulokat generál, amelyeket a parancssori `icode2js` eszköz tömegesen ír ki.
- A teljes típuslista, a hibakódok és a kódgenerálás ismertetője itt található: [icode.js dokumentáció](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Struktúrafejlesztés és kompatibilitás

A struktúrák mezőit pozíció szerint illeszti. A már kódolt mezők sorrendjének, típusának és kódolásának változatlanul kell maradnia; a verzióközöti olvasáshoz a végére elegendő hozzáadni alapértelmezett értékű mezőket. Ez a szabály a rekurzív (beágyazott) struktúrákra és a gyűjtéseken belüli struktúrákra is érvényes.

- Az új struktúra régi adatok olvasásakor csak a hiányzó végi oszlopokhoz tölti alapértelmezett értéket. Ha egy deklaráltan meglévő oszlop levágódik, hibaértékű a visszaadás.
- A régi struktúra új adatok olvasásakor átskippeli a nem ismert végi oszlopokat, újbóli kódoláskor pedig eldobja azokat. Kiterjesztett mezők megőrzéséhez azt a programot kell használni, amely ismerni a teljes struktúrát, és ő írja vissza.
- Ugyanazon típusú mezők sorrendjének felcserélése csendben megváltoztathatja az értelemtartalmat. A sima tuple-k és az enum terhei nincsenek saját struktúra-határolással; bővítéshez struktúra-burkolót használjunk. Több változatú enumnál, ha a végére olyan változatot adunk, amely struktúrát tartalmaz, és az új változat száma nulla, akkor a régi és az új verzió kölcsönösen olvashatja egymást. Az egyváltozatú enum többváltozatúvá bővítése a címkéoszlop elhelyezkedését módosítja, ez nem tartozik ebbe a kategóriába.
- Gyűjtések kulcsainak egyediségét fenntartani. Ha olvasás után két különböző kulcs ugyanarra az értékre fúziódik, a `BTreeMap` és a `BTreeSet` `Error::DuplicateKey` hibat ad vissza.

Konfigurációs tulajdonságok ismertetője:

- `#[icode(default)]` (mező): a struktúra végéhez hozzáadott mezőket jelöli; hiányzás esetén a `Default::default()` kerül meghívásra. Az e tulajdonság után szereplő, nem átugrott mezőknek szintén meg kell jelölniük a `default` vagy a `skip` attribútumot.
- `#[icode(default)]` (struktúra): az adott struktúrában nem külön beállított és nem átugrott mezők számára egységesen a `Default::default()` értéket alkalmazza; a mezők típusainak meg kell valósítaniuk a `Default` traitet.
- `#[icode(default = kifejezés)]`: hiányzó mezőkhöz inicializálási kifejezést ad meg; olyan típusokhoz használható, amelyek nem implementálják a `Default` traitet, illetve olyan esetekhez, ahol nem nulla alapértelmezett érték szükséges. A kifejezésben a `Self` az eredeti struktúrát vagy enumot jelöli, a `return` csak az adott mező kezdőértékét adja vissza.
- `#[icode(skip)]`: a mező kódolását és dekódolását kihagyja; dekódoláskor a `Default::default()` értékkel tölti ki, vagy a `#[icode(skip, default = kifejezés)]` segítségével egyedi inicializáló értéket adhat meg.
- `#[icode(crate = út)]`: ha az `icode` modult egy csomagoló crate-ben keresztül exportálják, megadja a makró kiterjesztésének elérési útját.

Ha egy beágyazott mező teljes egészében hiányzik, a külső mező inicializálási szabályai szerint alakítjuk ki az objektumot. Például az `EndpointV2` esetén egy meglévő régi végpont beolvasásakor a hiányzó `port` helyett `8080`-t kapunk. Ha a teljes végpont hiányzik, és a külső mező `#[icode(default)]`-t használ, a levezetett `EndpointV2::default()` a portot `0`-ra állítja.

## Keretformátum

Minden gyökértérték egy keretként kódolódik, amely sorban tartalmazza az oszlopadatokat, az előrendezés szerinti struktúra-metaadatokat, majd a metaadat teljes hosszát, amelyet bájtonkénti fordított sorrendben írunk. A metaadat-egésszámok és a csomagolt oszlopok anomáliaszámlálói a legrövidebb unsigned LEB128-kódolást használják.

Ha nincs struktúra-csomópont, a keret végébe egy `0`-t írunk. Például a `()` → `[0]`, a `7u8` → `[7, 0]`. Még ha egy új enum-változat hozza be először a struktúrát, addigig az eredeti változatok keretelrendezése változatlan marad, amíg az adott keret nem használja.

A struktúra-oszlopok csupán akkor adnak ki csomópontot, ha az elemszám nagyobb nullánál; a üres gyűjtések, az `Option::None` és a nulla számlálóval rendelkező enum-változatok nem termelnek terhet, és csomópontot sem írnak. A csomópont először a kompakt fejléct írja: `(mezősám << 2) | (terhet_visz << 1) | (utód_van)`, majd csak akkor rögzíti a nem nulla terhetbájtszámot és a nem nulla utód-metaadat-bájtszámot, ha a megfelelő jelző 1-es. A mezősám a `skip`-et nem tartalmazza, de a nulla bájtos mezőket igen; az utódhossz a jelenlegi csomópontot nem foglalja magában.

Legyen az írt mezők száma `w`, az olvasott mezők száma `r`, a kötelező prefix hossza pedig `p`.

- Ha `w < p`, a dekódolás elutasításra kerül.
- Ellenkezi esetben az első `min(w, r)` oszlopot olvassuk be. Minden beágyazott csomópont ezt a szabályt önállóan alkalmazza.
- Ha `w <= r`, a csomóponton belüli terhet és az utódok metaadata pontosan kimerül, a maradék `r - w` mező alapértelmezett értéket kap.
- Ha `w > r`, a csomópont-határ szerinti ismeretlen végződést átskippeljük, az ismeretlen oszlopok belső tartalmát nem elemezzük.

Ezt a szabályt a fa magassága alapján ellenőrizhetjük. A levélcsomópontoknál a mezők száma határozza meg a közös prefixet; még ha egy oszlop nullábajt is foglal, eldönthető, hogy létezik-e. A szülőcsomópont a gyerekcsomópont feje beolvasása után a két hossz szerint kivágja az alafát, majd a kivágáson belül rekurzívan dekódolja. Így függetlenül attól, hogy a gyerekcsomópont hány végi oszlopot pótol vagy kihagy, a szülő mindig az alfa végén olvassa a következő testvér-oszlopot. Minden látogatott csomópontot egyszer olvasunk; az ismeretlen alfák kihagyásának ideje nem függ az alfa méretétől.

Ezzel a garanciával az input keretnek érvényesnek kell lennie, és mindkét félnek ugyanarra a közös prefixre kell egyeznie. A keret nem tartalmazza a mezőneveket és típusokat, így automatikusan nem felismerhető azonos szélességű mezők felcserélése, és nem ellenőrizhető az ismeretlen végi oszlopok belső jelentéstartalmi egyenlősége sem.

## Oszlop-ellenőrzés

- A bit-csomagolt oszlopok minden inkrementumának teljesítenie kell: `base + delta <= 255`, és az utolsó bájtnak használaton kívüli felső bitei nullának lenniük kell. A dekódelő először a biteszélesség alapján bizonyíthatja, hogy az egész oszlop nem áradhat, egyébként elemenként kell ellenőrizni.
- A `PFOR` köralkalmazó ablakot használ. Legyen `d = (value - base) mod 256`. Ha `d < 15`, a félbájtnak közvetlenül `d`-t kell tartalmaznia. A többi értékhez a `15`-ös markert írjuk, az eredeti bájtokat pedig a marker-sorrendben az escape-táblába tesszük. A markerek és a tábelbejegyzések között egy-egy egyezésnek kell lenni.
- A hosszú-ság oszlopban a `255` marker a segédoszlopban tárolt hosszakat jelöli. Először ellenőrizzük, hogy minden segédérték legalább `255`, majd a teljes hossz felső korlátját.
- A sztring-szótár először az egyes bejegyzések UTF-8 kódolását ellenőrzi, majd a duplikátumokat kerese. Azonos hash-értékű jelölt bejegyzéseket bájt-sorrendben hasonlítjuk össze. Az új sorszámozás a `0`-tól indul első előfordulási sorrendben növekvően; a már láthatott sorszámok ismétlődhetnek. Dekódoláskor soronként először a sorszámat ellenőrizzük, majd az adott sor bájtjainak összegét és a felső korlátot, végül azt, hogy minden bejegyzést felhasználták.
- A kódoló a mintavételezés alapján választhat tömörítési módot. A dekódoló csak a teljes adaton vagy bizonyítható korlátokon alapozva dönthet az érvényességről.

## Dekódolási felső korlátok

A `decode` és a `Buffer::decode` alapértelmezetten oszlonként korlátozza a kibontott hosszát, az alapérték `DEFAULT_LIMIT` (`2^24`). A gyűjtéseknél az adott oszlop összes sorának elemszáma alapján, rögzített hosszúságú tömböknél a kibontott elemszám alapján, sztringeknél a kibontott UTF-8 bájt-összeg alapján számít. A tömörítési arány nem befolyásolja a korlátot.

A `decode_with_limit(raw, max_len)` és a `Buffer::decode_with_limit(raw, max_len)` csak a jelenlegi hívást állítja be. 64 bites platformon `0..=2^30-1` határig adható meg, 32 bites platformon a maximum `2^27-1`; a tartományon kívüli érték `Error::Len`-t ad vissza. Kódoláskor a dekódolási alapértelmezett felső korlát nem alkalmazandó. Nagy adathalmazok feldolgozásakor az olvasási oldalon kell elegendő korlátot beállítani vagy csoportosan kódolni. A felső korlát csak a keretben ténylegesen dekódolt oszlopokat korlátozza. A hiányzó mezők alapértelmezett értékeit a helyi kód állítja elő; a hívó félnek külön kell kezelnie a költséget és az eredmény teljes memóriaszükségletét.

## Alapvető tervezés

- Determinisztikus little-endian rend: minden egész és lebegőpontos szám rögzített little-endian rendben és bitméret-elrendezésben kerül kódolásra, így a keletkező bájtfolyam független a platform byte-rendjétől és a mutatók szélességétől.
- Oszlopos tárolás és bájtsíkokra bontás: az azonos nevű mezők folyamatosan, egymás mellett kerülnek tárolásra; az egészek (keretreferencia alapján végzett kivonás után) és a lebegőpontos számok ténylegesen használt bájtsíkok szerint bontásra kerülnek, ezzel javítva a `zlib` és `zstd` számára elérhető lokális korrelativitást.
- Adaptív oszlopkódolás: a bájtsíkok az értékek eloszlása alapján választanak konstans-kódolást, bitméret-alapú csomagolást, `PFOR`-kivételi javítást vagy nyers csatornát; a karakterlánc-oszlopok pedig a kardinalitás alapján váltanak konstans-kódolás, kategóriás szótár és nyers szelet között.
- Vektorprimitívek elkülönítése: az architektúrafüggő vektorimplementációkat belső, egységes mag-traitbe vonják; little-endian architektúrákon SIMD-útvonalra terelik, míg a többi architektúra és a maradék hossz esetén skaláris implementációra térnek vissza.
- Dekódolási teljességi ellenőrzés: determinisztikus szabályok szerint ellenőrizzük a keret végét, a kanonikus LEB128-at, a csomópontok nem nulla jelzőjének bijekcióját, az oszlophatárokat, a tömörített oszlop végén nem használt pótbiteket, az enum diszkrimináns értékeit és a UTF-8 érvényességét.

## Teljesítményértékelés részletei

${ ./bench/detail.md }
