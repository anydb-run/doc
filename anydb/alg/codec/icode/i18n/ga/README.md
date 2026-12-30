# icode

Leabharlann sérialaithe binéire colúineach do Rust agus JavaScript.

Níl gá le spleáchas ar `serde` ar thaobh Rust; déantar codáil agus dhíchodáil a bhunú trí `icode::Encode` agus `icode::Decode` a dhíorthú; ar thaobh JavaScript, soláhtar codáil/dhíchodáil agus ginearáil chóide stataigh trí [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), comhoibrithe le formáid sreinge ar thaobh Rust.

Úsáideann an táirge formáid chódaithe bealaíochta bheig dhéanachtaigh; cruthaíonn maisíní éagsúla ailtíre agus ord báite an sreabh báite céanna.

Faoin bhformáid fhreáma chéanna, tar éis réimse le luach réamhshocraithe a chur ag deireadh an struchtúir, is féidir leis an seanstruchtúr agus leis an struchtúr nua léamh óna chéile. Tacaíonn Rust le `&str` a iasachtú chun sreanga san ionchur a úsáid.

Ag uasghrádú ón bhformáid sheanfhreáma, úsáid an t-idéascóir sean chun na sonraí atá ann cheana a léamh ar dtús, ansin úsáid an gcódóir nua chun iad a chódú arís. Nuashonraigh an dá thaobh, Rust agus JavaScript, ag an am céanna. Nuair a bhíonn na formáidí sean agus nua le chéile, roghnaíonn comhartha leagain seachtrach an t-idéascóir; ní féidir an fhoirmid a aithint bunaithe ar an mbait imeall amháin.

## Measúnú Feidhmíochta

${ ./bench.md }

## Úsáid

### Rust

Feiceann tú an cód iomlán in oibríocht in [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Do chineálacha nach bhfuil `Default` curtha i gcrích, déantar túsú trí `#[icode(default = ...)]` nuair atá réimse in easramad ag déchodáil.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Coinnigh ord agus cineál na réimsí bunaidh gan athrú; ní déan ach réimsí nua a bhreith ag deireadh an struchtair.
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

// Cuirtear `Default::default()` mar luach réamhshocraithe do réimsí nach bhfuil sainaitithe go aonair ag leibhéil an comhsheachta le `#[icode(default)]`.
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
  // 1. Codáil agus dhíchodáil bhunúsach do struchtúir agus ainmlí; díorthaigh `icode::Encode` agus `icode::Decode`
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

  // 2. Athúsáid `Buffer`; laghdaigh dáileáil stóca thar gairithe
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Déchodáil iarratasa gan chopaí do réimse `&'a str`
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Comhoibriú dé-threosach do fhorbairt réimsí ag deireadh an struchtair (áirítear struchtúir nistithe)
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

Míniú ar an gcomhéagrán agus ar na treithe díorthaithe:

- `encode` / `decode`: ionad isteach do shérialú agus do dhíshérialú aonair.
- `Buffer`: athúsáid an eatar-raon cholúin inmheánaigh agus staid an chéadaithe thar ghrádanna; seachnaidh sé dáileáil chumhachta dhúbailte.
- `Encode` / `Decode<'a>` / `DecodeOwned`: tacaíonn le trait chodála/dhíchodála a ginearálta ag macraí díorthaithe; nuair a chuirtear an tairís `derive` bhunaithe as feidhme, níl ach an comhéagrán lárnach agus na himpléaduithe lámha a chompailtear.
- `#[derive(icode::Encode, icode::Decode)]`: tacaíonn le struchtúir ainmnithe, struchtúir tuiple, struchtúir aonaid agus ainmlí; tacaíonn le paraiméad saolré iarratasa.

### JavaScript

Ar thaobh JavaScript, soláhtar codáil/dhíchodáil trí [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); féach ar [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js) do shampla iomlán.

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

// 1. Codáil agus dhíchodáil colúineach díreach le comhghabhach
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

// 2. Comhoibriú dé-threosach do fhorbairt réimsí ag deireadh an struchtair
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Ainmlí earráid scarach (léiríonn folamaí athróga gan uillinneacha)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Gineáil modúl cheada/dhíchodála JS ar iarratas bunaithe ar mhíniú uimhriúil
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

Míniú ar mhodúil JavaScript:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: ceada/dhíchodáil scartha ina n-uchtaigh neamhspleácha; máipeáiltear struchtúir, tuiple agus uillinneacha ainmlí go h-uillinneacha stáit, i gcomhar le pacálaí do thréamhaí crainne ar iarratas.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: gineáil modúil cheada/dhíchodála JS stataigh ó mhíniú cineál uimhriúil, agus astaíonn `icode2js` ar an gclár comharsánaigh i mbailí.
- Féach ar [dúch icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js) don liosta iomlán cineál, do chóid earaíochta agus do mhíniú ginearáil chóide.

## Forbairt Struchtúir agus Comhoibriú

Comhfhreagraítear réimsí struchtúir de réir suímh. Coinnigh ord, cineál agus modh códaithe na réimsí a chódadh cheana mar atá, agus cuir réimsí le luachanna réamhshocraithe ag an deireadh chun léamh trasleagan a dhéanamh. Tá an riail seo infheidhme ar struchtúir neadaithe agus ar struchtúir laistigh de thacair freisin.

- Nuair a léann struchtúr nua sonraí sean, ní líontar ach na colúin imeall atá in easnamh le luachanna réamhshocraithe. Má ghearrtar colún a raibh sé ráite go raibh ann, returnaítear earráid.
- Nuair a léann seanstruchtúr sonraí nua, scoiltear na colúin imeall anaithnide; agus iad á gcódú arís, cailltear na colúin sin. Má theastaíonn réimsí leathnaithe a choinneáil, níor cheart ach clár a thuigeann an struchtúr iomlán iad a scríobh ar ais.
- D'fhéadfadh ord réimsí den chineál céanna a mhalartú an chiall a athrú go ciúin. Níl teorainneacha struchtúir neamhspleácha ag gnáththupail ná luchtanna enum; má theastaíonn leathnú, is féidir struchtúr a chur timpeall orthu. Nuair a chuirtear leagan d'enum illeaganach isteach ag an deireadh a bhfuil struchtúr ionaidh aige agus an comhaireamh ar na leaganacha nua cothrom le nialas, is féidir le seanleagan agus leagan nua léamh i gceart i ngach treo; leathnú enum aonleaganach go enum illeaganach athraíonn leagan amach an cholúin lipéid, agus ní bhaineann an riail leis sin.
- Koinnigh uathúlacht eochair an tacair. Má thiteann eochraí éagsúla le chéile ina luach céanna tar éis léitheoireachta, returnaíonn `BTreeMap` agus `BTreeSet` `Error::DuplicateKey`.

Míniú ar airí socraithe:

- `#[icode(default)]` (réimse): marcáiltear na réimsí nua a bhreithear ag deireadh an struchtair; glaochann ar `Default::default()` nuair atá in easramad. Caithfear na réimsí neamhscipeacha tar éis an airí seo a mharcáil le `default` nó `skip` freisin.
- `#[icode(default)]` (struchtúr): cheadaítear `Default::default()` go hionannach do réimsí sa struchtúr reatha nach bhfuil socraithe go aonair ná scipthe; caithfidh cineál an réimse `Default` a chur i gcrích.
- `#[icode(default = slonn)]`: socraíonn sé slonn tionscnaimh do réimsí atá in easnamh; oiriúnach do chineálacha nach bhfuil `Default` curtha chun feidhme acu nó do chásanna ina bhfuil luach réamhshocraithe neamh-nialasach de dhíth. Tagraíonn `Self` sa slonn don struchtúr bunaidh nó don enum; ní returnaíonn `return` ach luach tosaigh an réimse sin.
- `#[icode(skip)]`: déantar an réimse a shéanmhaireachtú le codáil agus dhíchodáil; líonann le `Default::default()` ag déchodáil, nó ceanglaíonn le `#[icode(skip, default = slonn)]` chun luach tosaigh a shainiú.
- `#[icode(crate = cosán)]`: sainíonn cosán leathnú macra nuair a ath-aslaitear `icode` trí crate cuimsíochta.

Má tá réimse neadaithe iomlán in easnamh, cruthaítear an t-earra de réir rialacha tionscnaimh an réimse seachtrach. Mar shampla, i `EndpointV2` sa tseansampla, má léitear sean-ceanntásc atá ann cheana agus má tá `port` in easnamh, faightear `8080`. Má tá an ceanntásc iomlán in easnamh agus má úsáidtear `#[icode(default)]` ag an leibhéal seachtrach, socraíonn `EndpointV2::default()` a eascraíonn as an port ar `0`.

## Formáid fhreáma

Códáiltear gach luach fréamhach mar fhreáma, agus stóráiltear ar dtús sonraí colúin, ansin sonraíochtaí struchtúir i n-ord réamhordaithe, ansin fad iomlán na sonraíochtaí a scríobhtar ar ais de réir bait. Úsáidtear LEB128 gan comhartha is giorra do shlánuimhreacha sonraíochtaí agus do chomhaireamh neamhghnácha colún pacáilte araon.

Nuair nach bhfuil nód struchtúir ann, scríobhtar `0` ag deireadh an fhreáma fós. Mar shampla, códáiltear `()` mar `[0]` agus `7u8` mar `[7, 0]`. Fiú má thugann leagan nua enum struchtúr isteach den chéad uair, mura n-úsáidtear é sa fhreáma seo, fanann leagan amach fhréamh an leagain bhunaidh mar a bhí.

Ní sheolann grúpa colún struchtúir nód ach amháin má tá comhaireamh eilimintí níos mó ná nialas; ní chruthaíonn tacar folamh, `Option::None` ná leagan enum a bhfuil comhaireamh nialasach aige aon lucht ná nód. Scríobhtar ceann comhbhailithe an nód ar dtús: `(líon réimsí << 2) | (lucht ann << 1) | nód-éiceag ann`. Ansin, ní scríobhtar ach an líon bait lucht neamh-nialasach agus an líon bait sonraíochtaí éiceag neamh-nialasach má tá an comhartha comhfhreagrach socraithe ar 1. Ní áirítear `skip` i líon na réimsí, ach áirítear réimsí a bhfuil nialas bait iontu; ní áirítear fad na n-éiceag sa fhad reatha.

Bíodh `w` mar líon na ré

- Nuair a bhíonn `w < p`, diúltaítear don dhíchódú.
- Murab ionann agus sin, léigh na `min(w, r)` colún ar dtús. Cuir an riail seo i bhfeidhm go neamhspleách ar gach nód nestaithe.
- Nuair a bhíonn `w <= r`, ní mór don lucht agus don mhetashonraí sa nód seo a bheith úsáidte go hiomlán; bain úsáid as luachanna réamhshocraithe do na `r - w` réimse atá fágtha.
- Nuair a bhíonn `w > r`, scipeáil an deireadh anaithnid de réir theorainneacha an nóid agus ná déan an t-ábhar laistigh de cholúin anaithnid a pharsáil.

Is féidir an riail seo a fhíorú de réir airde an chrainn. Sainíonn líon na réimsí i nóid duilleoga an rogha chomhchoiteann; fiú má ghlacann colún nialas bait, is féidir a chinneadh an bhfuil sé ann. Tar éis do nód athar ceanncheannbhreac a nóid fho a léamh, gearrann sé an crann fo ar dtús de réir an dá fhad, agus ansin déanann sé díchódú athchúrsach laistigh den sleamhnán. Dá bhrí sin, is cuma cé mhéad colún deiridh a chuireann nóid fho leis nó a scipeálann siad, léann an t-athar an chéad cholún deartháireach eile ó dheireadh an chrainn fho. Ní léitear gach nód a cuirtear isteach ach uair amháin, agus níl an t-am a chaitear ag scipeáil crann fo anaithnid ag brath ar mhéid an chrainn fho.

Éilíonn an ráthaíocht seo go bhfuil an fráma ionchuir bailí agus go bhfuil rogha chomhchoiteann comhaontaithe ag an dá thaobh. Ní bhíonn ainmneacha réimsí ná cineálacha i bhfrámaí, mar sin ní féidir athordú réimsí ar aon fhad a aithint go huathoibríoch, ná ní féidir semantach laistigh cholúin deiridh anaithnid a fhíorú.

## Fíorú cholún

- Ní mór do gach méadú i gcolún bitphacáilte `base + delta <= 255` a chomhlíonadh, agus ní mór do na bit ard atá gan úsáid sa bhait dheireanach a bheith nialasach. Is féidir leis an díchódaithe a chruthú ar dtús, trí leathanach bit, nach rachaidh an colún iomlán thar fóir; murab ionann agus sin, déan seiceáil ar gach eintiteas.
- Úsáideann `PFOR` fuinneog chiorclach. Bíodh `d = (value - base) mod 256`. Nuair a bhíonn `d < 15`, ní mór an leathbhait a scríobh go díreach mar `d`. I gcás luachanna eile, scríobh an comhartha `15` agus stóráil an bhait bhunaidh sa tábla eisiamh de réir ord na gcomharthaí. Ní mór comhfhreagras aon-aroimh a bheith idir na comharthaí agus na heintitis sa tábla.
- Úsáidtear `255` chun fadanna a chomharthaíodh i gcolún cúnta a stóráil. Ar dtús, seiceáil go bhfuil gach luach cúnta ar a laghad `255`; ansin seiceáil teorainn uachtair an fhad iomláin.
- I gcás stór focal teaghrán, fíorúitear ar dtús códú UTF-8 gach iontrála agus ansin déantar seiceáil ar dhúbláin. Déantar comparáid bait ar bhait idir iontrálacha iarrthacha a bhfuil an hash céanna acu. Tosaíonn uimhreacha nua ag `0` agus méadaítear iad de réir ord a gcéad le feiceáil; is féidir uimhreacha a feicheadh cheana a athúsáid. Le linn díchóduithe, seiceáiltear an t-uimhir gach sraithe ar dtús, ansin comhiompraítear líon na mbait sa sraith agus seiceáiltear an teorainn uachtair; ar deireadh, deimhnítear go bhfuil gach iontráil úsáidte.
- Is féidir leis an gcódaithe modh comhbhrúite a roghnú de réir an tsamplála. Ní dhéanann an díchódaithe bailíocht a mheas ach ar bhonn na sonraí iomlána nó teorainneacha is féidir a chruthú.

## Teorainn díchóduithe

De réir réamhshocraithe, cuireann `decode` agus `Buffer::decode` teorainn le fad na sínte de réir cholún; is é `DEFAULT_LIMIT` (`2^24`) an luach réamhshocraithe. Ríomhtar an tsraith de réir líon iomlán na n-eilimintí sna sraitheanna ar fad den cholún céanna; ríomhtar arrachtaí fadseasta de réir líon na n-eilimintí tar éis na sínte; agus ríomhtar teaghráin de réir líon iomlán na mbait UTF-8 tar éis na sínte. Ní dhéanann an ráta comhbhrúite difear do na teorainneacha.

Ní athraíonn `decode_with_limit(raw, max_len)` ná `Buffer::decode_with_limit(raw, max_len)` ach an glao seo. Ar ardáin 64-bit, is féidir `0..=2^30-1` a shonrú; ar ardáin 32-bit, is é `2^27-1` an uasteorainn. Má sháraítear an raon, returnaítear `Error::Len`. Ní chuirtear an teorainn díchóduithe réamhshocraithe i bhfeidhm le linn chóidithe. Agus sonraí móra á láimhseáil, ní mór teorainn leordhóthanach a shocrú ag an taobh léitheoireachta nó an cóidíocht a roinnt ina scataí. Ní chuireann an teorainn srian ach ar na colúin a dhíchódaítear go fíor sa fráma. Cruthaítear luachanna réamhshocraithe do réimsí a bhíonn in easnamh ag an gcód áitiúil; ní mór don ghlaoiteoir costais agus úsáid iomlán cuimhne na dtorthaí a rialú ar leithligh.

## Dearadh Lárnach

- Bealaithe bheig dhéanachtach: codlaítear gach slonn agus uimhir shléata de réir bealaíochta bheig chomhsheasmhaigh agus leithéid réamhshuite; is neamhrábha an sreabh báite a thagann as i leith ord báite an phlátfóra nó leithéid na n-aighíne.
- Stóráil cholúineach agus sliothadh plána báite: stóráiltear réimsí aonainmne go leanúnach agus grúpáilte; briseann slonna (tar éis díorthú bonn an fhraime) agus uimhreacha sléata de réir plána báite éifeachtaí, ag méadú comhghaolraithe áitiúil do `zlib` agus `zstd`.
- Codáil cholúine shocaithe: roghnaíonn plána báite tairseach, pacáil leithéid, deisiú `PFOR` nó cainéal amh bunaithe ar dháileadh luachanna; roghnaíonn colúin sreanganna tairseach, focalraí grádaithe agus cainéal ghearráin amh bunaithe ar bhوناíocht.
- Soicéad aonad veicteoireach: cuirear na himpléaduithe veicteoireacha ailtíre-cheangailte i mtrait achomhnaithe inmheánach; seoltaíonn ailtíre bealaíochta bheig chuig bealach SIMD, agus tiaraíonn ailtíre eile agus fad deireach chuig impléadú scéalaigh.
- Fíorú iomláine díchóduithe: fíorú deireadh an fhráma de réir rialacha cinntitheacha, LEB128 caighdeánaithe, détharchur na comharthaí neamh-nialasacha nóid, teorainneacha cholún, bití líonta nialasacha gan úsáid ag deireadh cholúin chomhbhrúite, luachanna idirdhealaithe eintéiseanna, agus bailíocht UTF-8.

## Mionsonraí Measúnaithe Feidhmíochta

${ ./bench/detail.md }
