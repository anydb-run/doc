# icode

Kolona binara serigila biblioteko por Rust kaj JavaScript.

La Rust-flanko ne bezonas dependon de `serde`; la kodaĵo kaj malkodaĵo estas derivitaj per `icode::Encode` kaj `icode::Decode`. La JavaScript-flanko liveras kodaĵon, malkodaĵon kaj statikan kodigojgeneradon per [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), kun sama linia formato kiel la Rust-flanko.

La produkto uzas determinan malgrandendian kodformaton; maŝinoj kun malsamaj arkitekturoj kaj bajtordoj produktas samajn bajtfluojn.

En la sama kadra formato, kiam oni aldonas kampojn kun defaŭtaj valoroj ĉe la trako de strukturo, malnovaj kaj novaj strukturoj povas reciproke legi unu la alian. Rust ebligas uzi `&str` por preni ŝnurojn el la enigo.

Ĉe migrado de malnova kadra formato, unue legu la ekzistantajn datumojn per la malnova malkodilo, poste rekodu ilin per la nova kodilo. Samtempe aktualigu la Rust- kaj JavaScript-flankojn. Kiam malnovaj kaj novaj formatoj koekzistas, uzu eksternan versian identigilon por elekti la malkodilon; ne sufiĉas nur la lasta bajto por determini la formaton.

## Rendimentaj testoj

${ ./bench.md }

## Uzo

### Rust

La kompleta funkcianta kodo troviĝas en [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Por tipoj kiuj ne implementas Default, mankantaj valoroj dum malkodaĵo estas initializitaj per `#[icode(default = ...)]`.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Konservu la originan kampordigon kaj kampotipojn nesambitaj; aldonu novajn kampojn nur ĉe la strukturofina parto.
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

// La ujnivela `#[icode(default)]` uzas Default::default() kiel defaŭltan valoron por kampoj ne aparte specifitaj.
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
  // 1. Baza kodaĵo kaj malkodaĵo de strukturoj kaj enumeracioj, derivante `icode::Encode` kaj `icode::Decode`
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

  // 2. Reuzu Buffer por redukti heap-aloĝigojn inter alvokoj
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Senkopia prunta malkodaĵo de `&'a str` kampoj
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Ambaŭdirekta kongrueco por kampa evoluo ĉe la strukturofina parto (inkluzive ennestitaj strukturoj)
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

Priskribo de interfacoj kaj derivaj ecoj:

- `encode` / `decode`: enirpunktoj por unuopa serigilo kaj malsurigilo.
- `Buffer`: reuzas la internan kolonean buferon kaj kodaĵilan staton inter operacioj, evitante ripetan memoraloĝigon.
- `Encode` / `Decode<'a>` / `DecodeOwned`: subtenas traitojn por kodaĵo kaj malkodaĵo generitaj per derivaj makroj; kiam la defaŭlta `derive`-eco estas malŝaltita, oni kompilas nur la kernajn interfacojn kaj manajn implementojn.
- `#[derive(icode::Encode, icode::Decode)]`: subtenas nomitajn strukturojn, tupajn strukturojn, unuelementajn strukturojn kaj enumeraciojn, kaj subtenas pruntajn vivdistan parametrojn.

### JavaScript

La JavaScript-flanko liveras kodaĵon kaj malkodaĵon per [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); kompleta ekzemplo troviĝas en [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Rekte uzu kombinatorojn por kolona kodaĵo kaj malkodaĵo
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

// 2. Ambaŭdirekta kongrueco por kampa evoluo ĉe la strukturofina parto
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Malabunda vektor-enumeraĵo (truo reprezentas varianton sen ŝarĝo)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Generu laŭbezon enportindajn JS-kodaĵajn kaj malkodaĵajn modulojn surbaze de nombraj priskriboj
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

Priskribo de JavaScript-moduloj:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: kodaĵo kaj malkodaĵo estas apartigitaj en sendependajn kombinatorojn; ŝarĝoj de strukturoj, tupoj kaj enumeracioj ĉiuj estas mapitaj al poziciaj vektoroj kaj, kun la pakaĵilo, estas optimumigitaj per laŭbezona arboranĝeto.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: generas statikajn JS-kodaĵajn kaj malkodaĵajn modulojn surbaze de priskriboj de nombraj tipoj, kaj la komandlinia ilo `icode2js` amase eligas ilin.
- La kompleta tipo-listo, erarkodoj kaj priskriboj pri kodigojgenerado troviĝas en la [icode.js-dokumentaro](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Evoluo kaj kongrueco de strukturoj

Strukturoj kongruas kampojn laŭ pozicio. Konservu la ordon, tipojn kaj kodmanieron de la jam koditaj kampoj senŝanĝe; simple aldonu kampojn kun defaŭtaj valoroj ĉe la trako por interversia legado. Tiu rego validas ankaŭ por strukturoj enkorpigitaj en aliaj strukturoj aŭ en kolektuoj.

- Kiam nova strukturo legas malnovajn datumojn, ĝi plenigas defaŭtajn valorojn nur por la mankantaj finaj kolumnoj. Se kolumno, kies ekzisto estas deklorita, estas trunkita, la legado donas eraron.
- Malnova strukturo, leganta novajn datumojn, transsaltas nekonatajn finajn kolumnojn; rekodado forĵos tiujn kolumnojn. Se plilongigaj kampoj devas konserviĝi, la programo, kiu konas la plenan strukturon, ilin rekribu.
- Interŝanĝi la ordon de samtipaj kampoj povas senaŭde ŝanĝi la signifon. Ordinaraj tuploj kaj enumaj ŝarĝoj ne havas sendependan strukturan limon; kiam plilongigo bezonas, oni povas uzi strukturan ĉirkaŭenon. Multvarianta enumo, aldonante variantojn kun strukturo ĉe la trako kaj kun la nova variantokvanto egala al nulo, ebligas reciprokecan legadon inter malnovaj kaj novaj versioj; etendo de unuvarianta enumo al multvarianta enumo ŝanĝas la etikedkolumnan disponejon, kio ne listiĝas ĉi tie.
- Konservu la unikecon de la kolektujoaj ŝlosiloj. Se post legado malsamaj ŝlosiloj kongruas al la sama valoro, `BTreeMap` kaj `BTreeSet` alportas `Error::DuplicateKey`.

Priskribo de agordaj atributoj:

- `#[icode(default)]` (kampo): markas novan kampon aldonitan ĉe la strukturofina parto; kiam ĝi mankas, oni alvokas `Default::default()`. Ankaŭ ĉiuj ne preterlasitaj kampoj post tiu atributo devas esti markitaj per `default` aŭ `skip`.
- `#[icode(default)]` (strukturo): unuebligas `Default::default()` por ĉiuj kampoj en la nuna strukturo kiuj ne estas aparte agorditaj kaj ne estas preterlasitaj; la kampotipoj devas implementi `Default`.
- `#[icode(default = esprimo)]`: specifas komencan expresion por mankantaj kampoj, taŭgan por tipoj, kiuj ne realigas `Default`, aŭ por situacioj, kiuj bezonas nefan defaŭtan valoron. La `Self` en la esprimo referencas la originalan strukturon aŭ enumon; `return` alportas nur la komencan valoron de tiu kampo.
- `#[icode(skip)]`: ignoras la kodaĵon kaj malkodaĵon de tiu kampo; dum malkodaĵo ĝi estas plenigita per `Default::default()`, aŭ per `#[icode(skip, default = esprimo)]` por specifi la initialan valoron.
- `#[icode(crate = vojo)]`: specifas la makroesplodan vojon kiam `icode` estas reeksportita per envolva crate.

Kiam tuta enkorpigita kampo mankas, la objekto konstruiĝas laŭ la komenco-reĝoj de la fora kampo. Prenezante `EndpointV2` el la ekzemplo, legado de ekzistanta malnova finpunto sen `port` donos `8080`. Se la tuta finpunto mankas kaj la fora kampo uzas `#[icode(default)]`, la derivita `EndpointV2::default()` metos la pordon al `0`.

## Kadra formato

Ĉia radica valoro kodiĝas kiel kadro, enhavante laŭorde: kolumndatumojn, strukturajn metadatumojn laŭ antaŭordo, kaj la tutan metadatan longon skribitan en inversa bajta ordo. Metadatintegroj kaj pakitaj kolumnaj anomaliaj nombroj ambaŭ uzas plej mallongan senmarkan LEB128.

Se ne ekzistas struktura nodo, la kadra trako skribas `0`-on. Ekzemple `()` kodiĝas al `[0]`, `7u8` kodiĝas al `[7, 0]`. Eĉ se nova enuma varianto unue enkondukas strukturon, longtempe tiu kadro ne uzas ĝin, la kadraro de la originalaj variantoj restas senŝanĝa.

Struktura kolumna grupo emas nodon nur kiam la elemento-kvanto superas nulon; malplenaj kolektuoj, `Option::None` kaj nulkuntaj enumaj variantoj ne produktas ŝarĝon kaj ne skribas nodon. Nodo unue skribas kompaktan kaŝon `(kampoj << 2) | (estas ŝarĝo << 1) | estas postuloj)`, poste, nur kiam la koncernaj flagoj estas 1, skribas la nefan ŝarĝobajtan nombron kaj la nefan postulan metadatumajn bajtojn. La kampnombro ekskludas `skip` kaj inkluzivas nulfajnajn kampojn; la postula longo ne enhavas la nunan nodon.

Estu la skribita kampnombro `w`, la legita kampnombro `r`, kaj la bezonata prefiksa longo `p`.

- Malpermesu malkodadon kiam `w < p`.
- Alie oni legas la unuajn `min(w, r)` kolonojn. Ĉiu enkorpigita nodo sendepende aplikas tiun reĝulon.
- Kiam `w <= r`, la ŝarĝo kaj la metadatumoj de la descendantoj ene de tiu nodo devus esti precize konsumitaj, kaj la restintaj `r - w` kampoj uzas defaŭltajn valorojn.
- Kiam `w > r`, oni superiras la nekonatan finon laŭ nodo-limoj, ne analizante la internan enhavon de nekonataj kolonoj.

Oni povas verifici tiun reĝulon laŭ arbo-alteco. Foliaj nodoj determinas la komunan prefikson laŭ la nombro de kampoj; eĉ se kolono okupas nul bajtojn, oni povas decidĵi ĉu ĝi ekzistas. Post kiam gepatra nodo legas la kapon de infana nodo, ĝi unue tranĉas la subarbron laŭ du longoj, poste rekurse minkodas ene de la tranĉaĵo. Do, ne gravu ĉu la infana nodo plenumas aŭ superiras kiom da finaj kolonoj, la gepatra nodo ĉiam legas la sekvantan fratan kolonon ekde la fino de la subarbo. Ĉiu vizitita nodo estas legita nur foje, kaj la tempo por superi nekonatan subarbron ne dependas de la grandeco de la subarbo.

Tiu garantio postulas ke eniraj kadroj estas validaj, kaj ke ambaŭ partoj interkonsentas komunan prefikson. Kadroj ne portas kampnomojn kaj tipojn, do ne eblas aŭtomate rekoni interŝanĝon de same larĝaj kampoj, nek verifici la internan semantikon de nekonataj finaj kolonoj.

## Kolona kontrolo

- Ĉiu inkremento en bitpakigita kolono devas kontenti `base + delta <= 255`, kaj la neuzitaj altaj bitoj de la lasta bajto devas nuliĝi. La minkodilo povas unue pruwi per bitlarĝo ke la tuta kolono ne supraflosas, alie kontrolante po elemento.
- `PFOR` uzas ringan fenestron. Estu `d = (value - base) mod 256`. Kiam `d < 15`, la duonbajto devas esti rekte skribita kiel `d`. Por la ceteraj valoroj, skribu la markon `15`, kaj konservu la originalajn bajtojn en la evitujo laŭ la ordo de la markoj. Markoj kaj tabeleroj devas esti unu-al-unu kongruaj.
- La longo en la longo-kolono estas markita per `255` kaj konservata en la helpa kolono. Unue kontrolu, ĉu ĉiu helpa valoro estas almenaŭ `255`, poste kontrolu la supran limon de la totala longo.
- Por la ĉena vortaro, unue kontrolu la UTF-8-kodon de ĉiu eniro, poste kontrolu duplikatojn. Kandidatajn enirojn kun sama hakaĵo komparu bajton post bajto. Novaj numeroj komenciĝas de `0` kaj kreskas laŭ la ordo de la unua apero; jam viditaj numeroj povas esti ripetataj. Dum malkodado, por ĉiu vico unue kontrolu la numeron, poste sumu la bajtojn de tiu vico kaj kontrolu la supran limon, kaj fine konfirmu, ke ĉiuj eniroj estis uzitaj.
- La kodilo povas elekti kompresan metodon laŭ la specimeno. La malkodilo juĝas laŭleĝecon nur surbaze de la kompleta datumo aŭ pruveblaj limoj.

## Supra limo de malĉifrado

`decode` kaj `Buffer::decode` defaŭlte limigas la malvolvan longon laŭ kolumnoj, kaj la defaŭlta valoro estas `DEFAULT_LIMIT` (`2^24`). Kolektoj estas kalkulataj laŭ la suma nombro de elementoj en ĉiuj linioj de la sama kolumno, fiksgrandaj tabeloj laŭ la nombro de elementoj post malvolvado, kaj signoĉenoj laŭ la suma nombro de UTF-8 bajtoj post malvolvado. Kunprema proporcio ne influas la limon.

`decode_with_limit(raw, max_len)` kaj `Buffer::decode_with_limit(raw, max_len)` nur ĝustigas ĉi tiun vokon. Sur 64-bita platformo oni povas specifi `0..=2^30-1`, sur 32-bita platformo la maksimumo estas `2^27-1`; preter la limo oni redonas `Error::Len`. Dum kodado oni ne aplikas la defaŭltan malkodan supran limon. Kiam oni traktas grandajn amasojn da datumoj, necesas agordi sufiĉan supran limon ĉe la legflanko aŭ kodi en partoj. La supra limo limigas nur la kolumnojn efektive malkoditajn en la kadro. Defaŭltajn valorojn de mankantaj kampoj konstruas la loka kodo; la vokanto devas aparte regi ilian koston kaj la totalan memorkonsumon de la rezulto.

## Kerna dizajno

- Determina malgrandenda ordo: ĉiuj entjeroj kaj flospunktoj estas koditaj laŭ fiksa malgrandenda ordo kaj bitlarĝa dispono; la produkta bajtfluko ne dependas de la platforma bajtordo nek de la pontlarĝo.
- Kolona stokado kaj bajtplanea disigo: kampoj kun la sama nomo estas kolektitaj kaj kontinue stokitaj; entjeroj (post kadra referenca subtraho) kaj flospunktoj estas disigitaj laŭ iliaj efektivaj bajtplanaroj, por plibonigi la lokan korelacion por `zlib` kaj `zstd`.
- Adaptiva kolumna kodaĵo: la bajtplanaro elektas konstantan kodaĵon, bitlarĝan pakaĵon, `PFOR`-eksterordinaran korektaĵon aŭ krudan kanalon laŭ la valorodistribuo; kolumnoj de ĉenoj ŝanĝas inter konstanta kodaĵo, nivelita vortaro kaj kruda tranĉaĵa kanalo laŭ la bazo.
- Izolado de vektoraj primitivoj: arkitekturelaj vektoraj implementoj estas kolektitaj en unu internan kernan traiton; malgrandendaj arkitekturoj estas direktitaj al la SIMD-pado, dum ceteraj arkitekturoj kaj postrestantaj longoj retroiras al skalaraj implementoj.
- Malkoda pleneco-validigo: laŭ determinismaj reguloj oni validigas la finon de la kadro, kanonikan LEB128, la bijekcion de ne-nulaj nodaj flagoj, kolumnajn limojn, la neuzatajn nulplenigaĵajn bitojn ĉe la fino de kunpremitaj kolumnoj, la valorojn de enumaj diskriminantoj kaj la validecon de UTF-8.

## Detaloj de rendimentaj testoj

${ ./bench/detail.md }
