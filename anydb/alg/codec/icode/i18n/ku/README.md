# icode

Pirtûkxaneya rêzkirî ya serialîzasyona bînarî ji bo Rust û JavaScript.

Li aliyê Rust, girêdana `serde` ne hewce ye; xebata kodkirin û vekodkirinê bi derxistina `icode::Encode` û `icode::Decode` ve tê pêk anîn; li aliyê JavaScript, [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) xebata kodkirin û vekodkirinê û hilberîna koda statîk dide, û bi formata xeta aliyê Rust ve li hev dikeve.

Hilber bi formata kodkirina little-endian a diyarkirî tê çêkirin; arşîtektûra cuda û rêça byte-ya cuda dîroka byte-yan a yekgirtî çêdikin.

Di heman formata çarçoveyê de, piştî ku di dawiya strukturê de qadên bi nirxên bingehîn tên zêdekirin, strukturên kevn û nû dikarin daneyên hev bixwînin. Rust piştgirî dide ku bi `&str` ji têketinê rêzefikan bên deynîn.

Dema ji forma çerxê kevn derbasî nû dike, berê bi decodekera kevn daneyên heyî derxe, paşê bi encodekera nû jî wê nû bike. Aliyên Rust û JavaScript bi hev re nû bike. Dema forma kevn û nû bi hev re hene, bi nîşana versiyona derve decodeker hilbijêre; tenê bi peyva dawî forma neyê diyarkirin.

## Nirxandina Performansê

${ ./bench.md }

## Bikaranîn

### Rust

Koda tevahî û xebitbar di [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs) de ye.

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

// Ji bo cureyên ku `Default` nêkane, dema vekodkirinê de vala bin, bi `#[icode(default = ...)]` ve tê destpêkkirin.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Rêza qadan a berê û cureyên wan bê guherîn dimînin, tenê qadên nû li dawiya struct-ê tên zêdekirin.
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

// `#[icode(default)]` a asta konteynerê ji bo qadên ku bi taybetî nehatine diyarkirin bi hêmanî `Default::default()` bikar tîne.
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
  // 1. Kodkirin û vekodkirina bingehîn a struct û enum-ê, derxistina `icode::Encode` û `icode::Decode`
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

  // 2. Aştiyandina Buffer, kêmkirina veqetandina heap di navbînên bixwazeyan de
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Vekodkirina qadên `&'a str` bi xweberî bê kopî (zero-copy)
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Pêkanîna du-alî ya guherîna qadên dawî yên struct-ê (bi struct-ên navxweyî re)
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

Ravekirina rûçeyan û taybetmendiyên derxistinê:

- `encode` / `decode`: Deriyên bingehîn ên serializekirin û deserializekirina yek carî.
- `Buffer`: Xweberiya buffer-ên stûnê yên navxweyî û rewşa encoder-ê di nav bixwazeyan de, ji veqetandina dubare ya bîrê dûr dikeve.
- `Encode` / `Decode<'a>` / `DecodeOwned`: Trait-ên kodkirin û vekodkirinê yên ku derxistina macro-ê piştgirî dikin; dema taybetmendiya `derive` a hêmanî neyê çalakkirin, tenê rûçeya bingehîn û pêkanînên bi dest têne berhevkirin.
- `#[derive(icode::Encode, icode::Decode)]`: Struct-ên navdar, tuple struct, unit struct û enum-ên piştgirî dike, û parametreyên jiyanê yên xweber (borrowed lifetime) piştgirî dike.

### JavaScript

Li aliyê JavaScript, [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) xebata kodkirin û vekodkirinê dide; mînaka temam li [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js) tê dîtin.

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

// 1. Bi rasterastî kombînator-an bikar tîne ji bo kodkirin û vekodkirina stûnî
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

// 2. Pêkanîna du-alî ya guherîna qadên dawî yên struct-ê
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Enum-ên rêzehevkirinê yên vala (valahî navgîniyên bê bar (payload) nîşan dide)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Li ser bingeha şiroveya hejmarî modûlên kodkirin û vekodkirina JS-ê yên ku li gorî hewceyê tên importkirin çêdike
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

Ravekirina modûlên JavaScript:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: Kodkirin û vekodkirin wek kombînatorên serbixwe veqetandî ne; barê (payload) struct, tuple û enum-ê hemû wek rêzehevkirinên cihî tên guherandin, û bi bundle-ker re optimîzasyona dar-dar (tree-shaking) a li gorî hewceyê tê kirin.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: Bi şiroveya cureyên hejmarî modûlên kodkirin û vekodkirina statîk a JS-ê çêdike, û bi komuta `icode2js` ve bi komî derdikeve.
- Lîsteya temam a cureyan, kodên xeletiyê û ravekirina hilberîna koda li [bêhsena icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js) tê dîtin.

## Guherîn û Pêkanîna Struct-ê

Struktur qadên xwe li gorî cihê wan hevgirtî dike. Rêz, cure û şêweya kodkirina qadên kodkirî neguherîne, li dawî qadên bi nirxa destpêkê zêde bike; ev rê li xwendina navber-versiyonê derbasî ye. Ev rê li strukturên nestîyî û strukturên di nav koman de jî derbasî ye.

- Dema strukturê nû daneya kevn dixwîne, tenê ji bo stûnên dawî yên winda nirxa destpêkê dagirîne. Stûnên diyarkirî yên heyî kurt bên, xeletî dide vegerandin.
- Strukturê kevn dema daneya nû dixwîne, stûnên dawî yên nenas derbas dike û dema nû kod bike van stûnan avê dixe. Dema hewce be ku qadên firehkirî bên parastin, divê programa ku strukturê temam dizanibe wê vegerîne.
- Guherandina rêza qadên heman cure dikare bêdengî wateya biguherîne. Tîpleyên asayî û barê enuman sînorên strukturê serbixwe nînin; dema hewce be ku fireh bînin, bi strukturê wê derxin. Dema enumê pir-guherîn li dawî guherînek bi struktur zêde bike û hejmara guherînên nû sifir be, versiyonên kevn û nû li her du aliyan dikarin bixwînin; lê enumê yek-guherîn dema pir-guherîn dibe, rêza stûnê nîşana diguhere û ev qasem li vî neye.
- Yekbûna alêkên komê bişopîne. Heke piştî xwendinê alêkên cuda yek nirxê bidin, `BTreeMap` û `BTreeSet` `Error::DuplicateKey` dide vegerandin.

Ravekirina taybetmendiyên mîradkirinê:

- `#[icode(default)]` (qad): Qadên nû yên li dawiya struct-ê nîşan dide; dema vala bin, `Default::default()` tê bixwazandin; qadên ne-skîp ên piştî vê taybetmendiyê jî divê wek `default` an `skip` nîşan bên dan.
- `#[icode(default)]` (struct): Ji bo qadên vê struct-ê ku bi taybetî nehatine mîradkirin û ne-skîp in, `Default::default()` bi hêmanî çalak dike; cureya qadê divê `Default` bike.
- `#[icode(default = îfade)]`: Ji bo qadên winda îfada destpêkkirinê diyar dike; ji bo cureyên `Default` nekirî an senaryoyên ku nirxa destpêkê ya ne-sifir hewce dike. `Self` di îfadê de nîşana strukturê an enuma orîjînal e, `return` tenê nirxa destpêkê ya wî qadê vedigere.
- `#[icode(skip)]`: Kodkirin û vekodkirina vê qadê diavêje (ignore); dema vekodkirinê bi `Default::default()` ve tê pûrkirin, an bi `#[icode(skip, default = formûla)]` re nirxa destpêkê tê diyarkirin.
- `#[icode(crate = rêça)]`: Dema `icode` bi rêya crate-a pêçanê (wrapper) ve tê vegerandin (re-export), rêça vekirina macro-ê tê diyarkirin.

Dema qada nestîyî ya tevahî winda be, bi rêyên destpêkkirina qada derve objektê çêbike. Wekî mînak `EndpointV2` di nimûnê de, dema xwendina xalên kevn yên heyî, windabûna `port` dibe `8080`. Heke xala tevahî winda be û derve `#[icode(default)]` bi kar bîne, `EndpointV2::default()` a derxistî portê wekî `0` diyar dike.

## Forma Çerxê

Her nirxa kokê wekî çerxê yek tê kodkirin; bi rêz danên stûn, metadana strukturên rêza pêşîn, û dirêjahiya giştî ya metadana bi peyva berevajî tê nivîsîn. Hejmarên metadana û hejmarbanga barê xurtbarkirî her du bi LEB128-ê herî kurt ê bê-nîşan têne bikaranîn.

Dema madek strukturê hebe, li dawiya çerxê hîn jî yek `0` tê nivîsîn. Mînak `()` dibe `[0]`, `7u8` dibe `[7, 0]`. Her çend guherîna nû ya enumê carê yekem strukturê dixe jî, heke ev çerx wê neyê bikaranîn, forma çerxê guherînên heyî guherîn nake.

Komên stûnên strukturê tenê dema hejmara unsuran ji sifirê mezintir be nodeyek derdixe; komên vala, `Option::None` û guherînên enumê bi hejmar sifir ne barê çêdikin û nodeyan dinivîsin. Node berê serê firk `(hejmar_qad << 2) | (bar_heye << 1) | zêde_heye` dinivîse, paşê tenê dema nîşaneya lêgote 1 be, hejmara peyvan barê ne-sifir û hejmara peyvan metadana zêdeya ne-sifir dinivîse. Hejmara qadan `skip` derdixe, lê qadên peyv-sifir tê de hene; dirêjahiya zêde nodeya niha nîne.

Bila hejmara qadên nivîsandinê `w` be, hejmara qadên xwendinê `r` be, dirêjahiya pêşgira mecburî jî `p` be.

- Dema `w < p` be, decodekirin tê redkirin.
- Na, sê stûnên yekem `min(w, r)` bixwîne. Her nodeya nestîyî bi ser xwe ve vê rêyê tê bicîhkirin.
- Dema `w <= r` be, bar û metadana zêde di nav nodeya niha de divê bi rastî temam bibin; qadên mayî `r - w` nirxa destpêkê bikar tînin.
- Dema `w > r` be, li gorî sînorên nodeyê dawiyê nenas derbas bike, navxweya stûnên nenas analîz neke.

Ev rê dikare bi bilindahiya darê were piştrastkirin. Nodên dalkirinê bi hejmara qadan pêşgira hevpar diyar dike; her çend stûn peyv-sifir dagire jî heya wê hebeyî diyar dike. Nodeya bav piştî serê nodeya zarokê bixwîne, berê bi du dirêjahiyê darê jêr veqetîne, paşê di nav qutiya ve decodekirina recursion bikar tîne. Ji ber vê, bêyî ku çend stûnên dawî zarok dagire an derbas bike, nodeya bav ji dawiya darê jêr stûna bira yê din dixwîne. Her nodeya serkêftî tenê carek tê xwendin; dema derbasbûna darê nenas bi mezinahiya darê ve girêdayî nîne.

Ev garantî hewce dike ku çerxa wergirtî derbasdar be û her du aliyan pêşgira hevpar li hev birin. Çerx nav û cureyên qadan nîne; derveyî ku qadên heman firehî ya rêzguherandî otomatîk nas neke, û wateya navxweya stûnên dawî yên nenas piştrast neke.

## Pîvana Stûnan

- Her zêdekirina stûna bit-pakkirinê divê `base + delta <= 255` bicîh bîne; bitên bilind ên ne-bikarhatî yên peyva dawî divê sifir bin. Decodeker berê dikare bi firehahiya bitan piştrast bike ku stûna tevahî derbasî hêman nabe, na jî li ser xwedî pîv bike.
- `PFOR` pencereya herikînê bikar tîne. Bila `d = (value - base) mod 256` be. Dema `d < 15` be, nîv-peyv divê rasterast `d` binivîse. Nirxên din nîşana `15` dinivîsin; peyvên orîjînal li gorî rêza nîşanan di tabloya revşinê de tên danîn. Nîşan û beşên tabloyê divê yek-bi-yek li hev bigirin.
- Stûnên dirêjahiyê bi nîşana `255` dirêjahiya di stûna alîkar de diyar dike. Berê piştrast bike ku her nirxa alîkar ji `255` mezintir an wekhev e, paşê sînorê dirêjahiya giştî kontrol bike.
- Peymana stringê berê pîvana UTF-8 ya her beşê kontrol dike, paşê dubarebûnê kontrol dike. Beşên nûnerî yên heman hash bi peyv-ji-peyv berawirdî dibin. Hejmarên nû ji `0` ve bi rêza dîtina yekem zêde dibin; hejmarên dîtî dikarin dubare bibin. Dema decodekirinê, bi rêz berê hejmarê kontrol dike, paşê hejmara peyvan rêza vê komdar dihevwêne û sînorê kontrol dike, di dawiyê de piştrast dike ku hemû beşan hatine bikaranîn.
- Encodeker li gorî nimûneyan şêweya firehbûnê hilbijêre. Decodeker tenê bi daneya temam an sînorên piştrastbar wisa derbasdar nase.

## Sînorên Decodekirinê

`decode` û `Buffer::decode` bi awayekî bingehîn dirêjahiya firehbûnê li gorî stûnan sînordar dike; nirxa bingehîn `DEFAULT_LIMIT` (`2^24`) ye. Kom bi hejmara giştî ya unsuran hemû rêzan li heman stûnê têne hesabkirin; rêzvalê dirêjahî bi hejmara unsuran piştî firehbûnê têne hesabkirin; string bi hejmara giştî ya peyvan UTF-8 piştî firehbûnê têne hesabkirin. Rêjeya firehbûnê bandorê li hêman nake.

`decode_with_limit(raw, max_len)` û `Buffer::decode_with_limit(raw, max_len)` tenê ji bo vê destpêkekê guherîn dike. Ser platformên 64-bit `0..=2^30-1` tê diyarkirin; ser platformên 32-bit herî zêde `2^27-1` ye; derveyî vê qadê `Error::Len` dide vegerandin. Dema kodkirinê sînora bingehîn ya decodekirinê nayê bikaranîn. Dema daneya mezin bi hev re were derbarîn, li aliyê xwendinê sînora bes tê diyarkirin an kodkirina bi beşan tê kirin. Sînor tenê stûnên di çerxê de tê decodekirin sînordar dike. Nirxa destpêkê ya qadên winda ji kodê navxweyî tê çêkirin; serbixwe bikarhêner divê lêçûn û mezinahiya bîranîna encamê bi awayekî serbixwe kontrol bike.

## Pêkanîna Bingehîn

- Little-endian a diyarkirî: Hemû hejmar û float-ên bi rêça little-endian a sar û pîvana bit-a sar têne kodkirin; dîroka byte-yan a derketî ji rêça byte-ya platform-ê û pîvana pointer-ê serbixwe ye.
- Hilgirtina stûnî û parvekirina rûyên byte-ê: Qadên weknav li dû hev tên komkirin û hilanîn; hejmar (piştî kêmkirina bingehê çarçoveyê) û float-ên bi rûyên byte-yan ên girîng tên parvekirin, têkiliya cihêreng a ji bo `zlib` û `zstd` zêde dike.
- Kodkirina stûnî ya xweber: Rûyên byte-ya li gorî belavbûna nirxan di navbera sabit, pakkirina bit-pîvanê, paçînên awayî yên `PFOR` an kanala bingehîn de hilbijêre; stûnên string-ê li gorî kardînalîteyê di navbera sabit, lexîkona parçeyî û kanala çepkan-bingehîn de diguhere.
- Aîslasyona prvîtiyên vektorî: Pêkanînên vektoriyên girêdayî arşîtektûrê di nav trait-a bingehîn a navxweyî ya yekgirtî de tên komkirin; arşîtektûrên little-endian li rêça SIMD-ê tên şandin, arşîtektûrên din û dirêjahiya dawî vegerin pêkanîna skalerî.
- Pîvana temam a decodekirinê: Li gorî rêyên diyar, dawiya çerxê, LEB128-a normal, bijîyandina nîşaneya ne-sifir a nodeyan, sînorên stûnan, bitên valakirina ne-bikarhatî li dawiya stûnên firehbûyî, nirxa cûdahîkera enumê û derbasdarbûna UTF-8 piştrast dike.

## Detayên Nirxandina Performansê

${ ./bench/detail.md }
