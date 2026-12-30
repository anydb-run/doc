# icode

Rust eta JavaScriptentzako zutabeko binario-sezionalizazio-liburutegia.

Rust aldeak ez du `serde` mendekotasunik behar; `icode::Encode` eta `icode::Decode` deribatuz kodetzea eta deskodetzea lortzen dira. JavaScript aldeak [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) eskaintzen ditu kodetzea, deskodetzea eta kode estatikoaren sorkuntza, Rust aldeko lineako formatuarekin elkarren artean bateragarria.

Produktuak little-endian ordena deterministako kodetze-formatua erabiltzen du; arkitektura eta byte-ordena desberdinetako makinak byte-fluxu bera sortzen dute.

Marko-formatu berean, egituraren amaieran balio lehenetsiko eremuak gehitu ondoren, egitura zaharrak eta berriak elkarren datuak irakur ditzakete. Rust-ek `&str` bidez sarrerako kateak maileguan erabiltzea ahalbidetzen du.

Marko-formatu zaharretik eguneratzean, lehenik datu existituak deskodetzaile zaharrarekin irakurri, eta ondoren kodetzaile berriarekin birkodetu. Rust eta JavaScript aldeak batera eguneratu behar dira. Formatu zaharrak eta berriak batera daudenean, kanpoko bertsio-identifikatzailea erabili behar da deskodetzailea aukeratzeko; ezin da formatua azken baitutik bakarrik bereizi.

## Errendimendu-balorazioa

${ ./bench.md }

## Erabilera

### Rust

Kode oso eta exekuta daitekearen helbidea: [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// `Default` ez duten motak deskodetzean falta direnean `#[icode(default = ...)]` bidez hasieratzen dira.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Jatorrizko eremuen ordena eta mota mantenduta, egitura-amaieran eremu berriak soilik gehitu.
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

// Kontainer-mailako `#[icode(default)]` banaka zehaztutako ez diren eremuetan lehenetsita `Default::default()` erabiltzen du.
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
  // 1. Egituren eta enumeratuen kodetze eta deskodetze oinarriak; `icode::Encode` eta `icode::Decode` deribatuz.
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

  // 2. `Buffer` berrerabiltzen, deialdi arteko heap-esleipenak murrizteko.
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Zero-kopia maileguan `&'a str` eremuak deskodetzen.
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Egitura-amaierako eremuen bilakaera bi noranzkoan bateragarria (egitura nestatuak barne).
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

Interfazeen eta deribazio-ezaugarrien azalpena:

- `encode` / `decode`: kodetze eta deskodetze bakarreko sarrera-puntuak.
- `Buffer`: barruko zutabeko buferra eta kodetzailearen egoera deialdi artean berrerabiltzen ditu, memoria-esleipen errepikatuak saihesteko.
- `Encode` / `Decode<'a>` / `DecodeOwned`: deribazio-makroek sortutako kodetze eta deskodetze traitak onartzen dituzte; `derive` ezaugarria desaktibatuta, interfaze nagusiak eta eskuzko implementazioak soilik konpilatzen dira.
- `#[derive(icode::Encode, icode::Decode)]`: egitura izendunak, tupla-egiturak, unitate-egiturak eta enumeratuak onartzen ditu, baita mailegu-bizitza-parametroak dituztenak ere.

### JavaScript

JavaScript aldeak [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) bidez eskaintzen ditu kodetzea eta deskodetzea; adibide osoa [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js) fitxategian ikusi.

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

// 1. Erabili zuzenean konbinatzaileak zutabeko kodetze eta deskodetzeko.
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

// 2. Egitura-amaierako eremuen bilakaera bi noranzkoan bateragarria.
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Array esparsoetako enumeratuak (hutsuneak payload-ik gabeko bariantzak adierazteko).
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Balio numerikoen deskribapenetan oinarrituta, JS kodetze eta deskodetze moduluak beharren arabera inportatzeko.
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

JavaScript moduluaren azalpena:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: kodetzea eta deskodetzea konbinatzaile independenteetan banatzen dira; egituren, tuplen eta enumeratuen payload-ak posizio-arrayetara mapeatzen dira, paketatzailearekin batera beharren arabera tree-shaking optimizazioa egiteko.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: balio numerikoen mota-deskribapenetatik JS kodetze eta deskodetze modulu estatikoak sortzen dituzte, eta `icode2js` komando-linetako tresnak multzoko irteera egiten du.
- Moten zerrenda osoa, akats-kodeak eta kode-sorkuntzaren azalpena [icode.js dokumentazioan](https://atomgit.com/i18n-site/rs/tree/main/icode.js) ikusi.

## Egituraren bilakaera eta bateragarritasuna

Egiturak eremuen posizioaren arabera parekatzen ditu. Kodetutako eremuen ordena, mota eta kodetze-modua aldatu gabe mantenduz, amaieran balio lehenetsiko eremuak gehitzea nahikoa da bertsio desberdinen artean irakurtzeko. Arau hau egitura nestatuetan eta bildumetako egituretan ere aplikatzen da.

- Egitura berriak datu zaharrak irakurtzean, falta diren amaierako zutabeetarako balio lehenetsiak baino ez ditu betetzen. Dagoeneko deklaraturiko zutabe bat moztuz gero, errorea itzultzen da.
- Egitura zaharrak datu berriak irakurtzean, amaierako zutabe ezezagunak baztertzen ditu; birkodetzean, zutabe horiek galdu egiten dira. Eremu gehigarriak gorde behar badira, egitura osoa ezagutzen duen programak berriro idatzi behar ditu.
- Motaren berberako eremuen ordena aldatzeak esanahia isilean aldatu dezake. Tupla arruntek eta enumeraileen kargak ez dute egitura-mugarik bereizirik; hedapenak behar direnean, egitura batez inguratu daitezke. Bariante anitzeko enumeraile baten amaieran egitura bat barne hartzen duen bariante bat gehitu eta bariante berriaren kopurua zero bada, bertsio zaharrak eta berriak bi noranzkoetan irakur ditzakete elkar; bariante bakarreko enumeraile bat bariante anitzeko bat bihurtzeak etiketa-zutabearen antolamendua aldatzen duenez, ez da kasu honetan sartzen.
- Gorde bildumako giltzen bakartasuna. Irakurketaren ondoren giltza desberdinak balio berean bateratzen badira, `BTreeMap`-ek eta `BTreeSet`-ek `Error::DuplicateKey` itzultzen dute.

Konfigurazio-atributuen azalpena:

- `#[icode(default)]` (eremua): egitura-amaieran gehitutako eremua markatzen du; falta denean, `Default::default()` deitzen da. Atributu honen ondorengo ez-saltatutako eremuek ere `default` edo `skip` markatu behar dute.
- `#[icode(default)]` (egitura): egitura honetan banakako konfiguraziorik ez duten eta ez saltatzen diren eremuetan `Default::default()` aktibatzen du; eremuen motak `Default` implementatu behar dute.
- `#[icode(default = adierazpena)]`: falta diren eremuetarako hasieratze-adierazpen bat zehazten du; `Default` ez duten motetarako edo zeroez bestelako balio lehenetsi bat behar den egoeretarako da. Adierazpenean agertzen den `Self` egitura edo enumeraile jatorrerantz erreferentzia egiten du, eta `return`-ek eremu horren hasierako balioa baino ez du itzultzen.
- `#[icode(skip)]`: eremuaren kodetzea eta deskodetzea baztertzen ditu; deskodetzean `Default::default()` bidez betetzen da, edo `#[icode(skip, default = adierazpena)]` bidez hasierako balioa zehaztu daiteke.
- `#[icode(crate = bidea)]`: cratea bilduz `icode` berrargitaratzean, makroaren hedapen-bidea zehazten du.

Nestaturiko eremu osoa falta denean, objektua kanpoko eremuaren hasieratze-arauen arabera eraikitzen da. Adibideko `EndpointV2` hartuta, ohiko mutur zahar bat irakurtzean `port` falta bada, `8080` lortzen da. Mutur osoa falta bada eta kanpokoak `#[icode(default)]` erabiltzen badu, ondorioztatutako `EndpointV2::default()`-ek portua `0`-ra ezartzen du.

## Marko-formatua

Errotako balio bakoitza marko gisa kodetzen da, ordenan gordeta: zutabe-datuak, aurre-ordenako egitura-metadataak eta baietako ordena alderantzikatuz idatzitako metadaten guztizko luzera. Metadaten zenbaki osoek eta zutabe paketatuen anormaltasun-kontuak LEB128 sinetsi gabeko laburra erabiltzen dute.

Egitura-nodurik ez dagoenean ere, markoaren amaieran `0` bat idazten da. Adibidez, `()` `[0]` gisa kodetzen da, eta `7u8` `[7, 0]` gisa. Enumerailearen bariante berri batek lehen aldiz egitura bat sartzen badu ere, marko horretan erabiltzen ez bada, bariante zaharren marko-diseinua aldatu gabe geratzen da.

Egitura-zutabeen taldeek nodo bat bakarrik sortzen dute elementuen kopurua zero baino handiagoa denean; bilduma hutsak, `Option::None` eta zero kopuruko enumeraile-barianteek ez dute kargarik sortzen, ezta nodorik idazten ere. Nodorik lehenik buru trinko bat idazten da: `(eremuen kopurua << 2) | (karga badago << 1) | ondorengoak badaude`. Ondoren, dagokion bandera 1 balioa duenean bakarrik idazten dira kargaren baitu ez-zero kopurua eta ondorengoen metadaten baitu ez-zero kopurua. Eremuen kopuruan ez da `skip` sartzen, baina baitu zero duten eremuak bai; ondorengoen luzerak ez du nodo honen luzera barne hartzen.

Izan bedi `w` idatzitako eremuen kopurua, `r` irakurritako eremuen kopurua, eta `p` beharrezko prefiksoaren luzera.

- `w < p` denean, deskodetzea ukatu egiten da.
- Bestela, lehen `min(w, r)` zutabeak irakurtzen dira. Arau hau nodo nestatu bakoitzean independente aplikatzen da.
- `w <= r` denean, nodo honetako karga eta ondorengoen metadatak zehazki agortu behar dira; gainerako `r - w` eremuek balio lehenetsiak hartzen dituzte.
- `w > r` denean, nodoaren mugaren arabera amaierako zati ezezaguna baztertzen da, eta zutabe ezezagunen barne-edukia ez da aztertzen.

Arau hau zuhaitzaren altueraren arabera egiaztatu daiteke. Hosto-noduek eremuen kopuruaren arabera zehazten dute prefikso komuna; zutabeak baitu zero okupatzen badu ere, haren presentzia zehaztu daiteke. Guraso-nodoak seme-nodoaren burua irakurri ondoren, lehenik bi luzeren arabera seme-zuhaitza moztu, eta ondoren mozketa barruan deskodetze errekurtsiboa egiten du. Horrela, seme-nodoak amaierako zenbat zutabe betetzen edo baztertzen dituen gorabehera, guraso-nodoak seme-zuhaitzaren amaieratik irakurtzen du hurrengo anaia-zutabea. Bisitatutako nodo bakoitza behin bakarrik irakurtzen da, eta nodo seme ezezagunak baztertzean ematen den denbora ez da nodo semearen tamainaren araberakoa.

Bermak honek eskatzen du sarrerako markoak baliozkoa izatea eta bi alderdiek prefikso komun bat adostea. Markoek ez dute eremuen izenik edo motarik daramaten; beraz, ezin dira zabalera bera duten eremuen ordena-aldaerak automatikoki identifikatu, ezta amaierako zutabe ezezagunen barne-semantika egiaztatu ere.

## Zutabeen egiaztapena

- Bitetan paketatutako zutabeetako gehikuntza bakoitzak `base + delta <= 255` bete behar du, eta azken baituko erabilgabeko bit gorenak zeroak izan behar dira. Deskodetzaileak lehenik zutabe osoak gaindituko ez duela bit-zabaleraren arabera frogatu dezake; bestela, elementu bakoitza banan-banan egiaztatu behar du.
- `PFOR`-ek leiho biribilekoa erabiltzen du. Izan bedi `d = (value - base) mod 256`. `d < 15` denean, erdi-baitua zuzenean `d` gisa idatzi behar da. Gainerako balioetarako, `15` markatzailea idazten da, eta jatorrizko baitua markatzailearen ordenaren arabera ihes-taulan gordetzen da. Markatzaileek eta taulako sarrerak elkarren artean bakoitza-bakoitza izan behar dute.
- Luzera-zutabeek `255` markatzailearen bidez gordetzen dute laguntza-zutabean dagoen luzera. Lehenik egiaztatu behar da laguntza-balio bakoitza gutxienez `255` dela, eta ondoren luzera osoaren gehiegizko muga.
- Kateen hiztegian, lehenik sarrera bakoitzaren UTF-8 kodetzea egiaztatzen da, eta ondoren bikoizketak bilatzen dira. Hash bera duten hautagaiak baitu-baitu konparatzen dira. Zenbaki berriak `0`-tik hasi eta lehen agerpenaren arabera handitzen dira; dagoeneko agertutako zenbakiak berrerabil daitezke. Deskodetzean, ilara bakoitzean lehenik zenbakia egiaztatzen da, ondoren ilarako baituen kopurua metatu eta haren muga egiaztatzen da, eta azkenik sarrera guztiak erabili direla baieztatzen da.
- Kodetzaileak konpresio-modua laginketaren arabera aukera dezake. Deskodetzaileak datu osoaren edo frogagarriak diren mugen arabera bakarrik egiaztatzen du baliozkotasuna.

## Deskodetzearen muga

`decode` eta `Buffer::decode` funtzioek, lehenetsita, zutabeen arabera luzera-muga aplikatzen dute zabaltzean; balio lehenetsia `DEFAULT_LIMIT` da (`2^24`). Bildumak zutabe bereko errenkada guztietako elementu-kopuru osoaren arabera kalkulatzen dira; luzera finkoko arrayak zabaltze ondorengo elementu-kopuruaren arabera, eta kateak zabaltze ondorengo UTF-8 baietako kopuru osoaren arabera. Konpresio-tasak ez du mugari eragiten.

`decode_with_limit(raw, max_len)` eta `Buffer::decode_with_limit(raw, max_len)` funtzioek deialdi honetarako soilik egokitzen dute muga. 64 biteko plataformetan `0..=2^30-1` tartea zehaztu daiteke; 32 biteko plataformetan, berriz, gehienez `2^27-1`. Tarteaz kanpoko balioak `Error::Len` itzultzen dute. Kodetzean ez da deskodetzearen lehenetsitako muga aplikatzen. Datu-kopuru handiak prozesatzean, irakurketa-aldean nahikoa muga ezarri behar da, edo datuak zatika kodetu. Mugak markoan benetan deskodatutako zutabeak soilik murrizten ditu. Sektore falta diren balio lehenetsiak tokiko kodeak sortzen ditu; deitzaileak bere kabuz kontrolatu behar ditu haien kostua eta emaitzen memoria-erabilera osoa.

## Diseinu nagusia

- Little-endian ordena determinista: zenbaki oso eta flotagarri guztiak little-endian ordena finkoan eta bit-zabalera zehatzetan kodetzen dira; sortutako byte-fluxua ez da plataformaren byte-ordenaren edo puntadore-zabaleraren mende.
- Zutabeko biltegiratzea eta byte-planoen banaketa: izen bereko eremuak jarraian biltzen dira; zenbaki osoak (fotograma-erreferentziaren arabera kendu ondoren) eta zenbaki flotagarriak byte erabilgarrien planoen arabera banatzen dira, `zlib` eta `zstd`-rentzako kokalekuko korrelazioa hobetzeko.
- Zutabeko kodetze adaptatiboa: byte-planok balioen banaketaren arabera aukeratzen dute konstanteak, bit-zabalerazko paketatzea, `PFOR`-ren salbuespen-patchak edo kanal jatorra; kateen zutabeek konstanteak, mailakatutako hiztegiak eta jatorrizko ebakidura-kanalak aukeratzen dituzte oinarriaren arabera.
- Bektore-primitiboen isolamendua: arkitekturarekin lotutako bektore-implementazioak barruko `core` trait bateratu batean biltzen dira; little-endian arkitekturek SIMD bideak jasotzen dituzte, eta gainerako arkitekturek eta amaierako luzerak implementazio eskalarretara itzultzen dira.
- Deskodetzearen osotasun-egiaztapena: arau deterministenen arabera egiaztatzen dira markoaren amaiera, LEB128 normalizatua, nodoen zeroez bestelako ikurraren bijekzioa, zutabeen mugak, konprimitutako zutabeen amaierako erabilgabeko bete-beteak, enumerazioen bereizketa-balioak eta UTF-8 baliozkotasuna.

## Errendimendu-balorazioaren xehetasunak

${ ./bench/detail.md }
