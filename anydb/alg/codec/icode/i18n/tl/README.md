# icode

Isang columnar binary serialization library para sa Rust at JavaScript.

Hindi kailangan ng Rust-side na umasa sa `serde`; ipinapatupad ang encoding at decoding sa pamamagitan ng pag-derive sa `icode::Encode` at `icode::Decode`. Sa JavaScript-side naman, ang encoding/decoding at static code generation ay ibinibigay ng [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), na interoperable sa wire format ng Rust-side.

Gumagamit ang output ng deterministic little-endian encoding format; pareho ang byte stream na nalilikha sa mga makina na may iba't ibang arkitektura at byte order.

Sa ilalim ng parehong frame format, pagkatapos magdagdag ng mga field na may default value sa dulo ng isang struct, maaaring basahin ng luma at bagong struct ang data ng isa't isa. Sinusuportahan ng Rust ang paghiram ng mga string mula sa input gamit ang `&str`.

Kapag nag-a-upgrade mula sa lumang frame format, basahin muna ang umiiral na data gamit ang lumang decoder, pagkatapos ay i-encode itong muli gamit ang bagong encoder. Sabay na i-update ang Rust at JavaScript na panig. Kapag magkasamang umiiral ang luma at bagong format, gamitin ang panlabas na version identifier para pumili ng decoder; hindi maaaring tukuyin ang format batay lamang sa huling byte.

## Pagsusuri sa Performance

${ ./bench.md }

## Paggamit

### Rust

Ang kumpleto at tumatakbong code ay makikita sa [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Para sa mga type na hindi nag-implementa ng Default, i-initialize ang nawawalang data gamit ang `#[icode(default = ...)]` kapag nagde-decode.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Panatilihin ang orihinal na pagkakasunod-sunod at type ng mga field; magdagdag lamang ng mga bagong field sa dulo ng struct.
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

// Ang `#[icode(default)]` sa antas ng container ay awtomatikong gagamitin ang `Default::default()` para sa mga field na hindi partikular na tinukoy.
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
  // 1. Pangunahing encoding/decoding para sa struct at enum, sa pamamagitan ng pag-derive sa `icode::Encode` at `icode::Decode`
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

  // 2. Muling gamitin ang Buffer para mabawasan ang heap allocation sa pagitan ng mga tawag
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Zero-copy na pag-borrow at pag-decode ng `&'a str` field
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Bidirectional compatibility ng pag-evolve ng mga field sa dulo ng struct (kasama ang nested struct)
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

Mga paliwanag sa interface at derived trait:

- `encode` / `decode`: Entry point para sa isang beses na serialization at deserialization.
- `Buffer`: Muling ginagamit ang internal column buffer at encoder state sa pagitan ng mga tawag para maiwasan ang paulit-ulit na memory allocation.
- `Encode` / `Decode<'a>` / `DecodeOwned`: Mga encoding/decoding trait na sinusuportahan ng derive macro; kapag naka-disable ang default na `derive` feature, ang core interface at manual implementation lamang ang iko-compile.
- `#[derive(icode::Encode, icode::Decode)]`: Sinusuportahan ang named struct, tuple struct, unit struct, at enum, pati na rin ang mga lifetime parameter para sa borrowing.

### JavaScript

Ang JavaScript-side ay nagbibigay ng encoding/decoding sa pamamagitan ng [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); ang kumpletong halimbawa ay makikita sa [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Direktang gamitin ang mga combinator para sa columnar encoding at decoding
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

// 2. Bidirectional compatibility ng pag-evolve ng mga field sa dulo ng struct
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Sparse array enum (ginagamit ang mga puwang para kumatawan sa mga variant na walang payload)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Bumuo ng JS encoding/decoding module na i-i-import ayon sa pangangailangan batay sa numerical description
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

Mga paliwanag sa JavaScript module:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: Hinihiwalay ang encoding at decoding bilang magkahiwalay na combinator; ang mga payload ng struct, tuple, at enum ay nire-map lahat sa mga positional array, at isinasama sa bundler para sa on-demand tree-shaking optimization.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: Bumubuo ng static JS encoding/decoding module gamit ang numerical type description, at naglalabas nito nang maramihan sa pamamagitan ng command-line tool na `icode2js`.
- Ang kumpletong listahan ng type, mga error code, at mga paliwanag sa code generation ay makikita sa [icode.js documentation](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Pag-evolve at Compatibility ng Struct

Itinutugma ang mga field ng struct ayon sa posisyon. Panatilihin ang pagkakasunod-sunod, uri, at paraan ng pag-encode ng mga na-encode nang field, at magdagdag lamang ng mga field na may default value sa dulo para mabasa ang data sa pagitan ng mga bersyon. Nalalapat din ang panuntunang ito sa mga nested struct at sa mga struct sa loob ng mga koleksyon.

- Kapag binabasa ng bagong struct ang lumang data, punan lamang ng default value ang mga nawawalang field sa dulo. Magbabalik ng error kapag naputol ang isang field na idineklara nang umiiral.
- Kapag binabasa ng lumang struct ang bagong data, lalampasan nito ang mga hindi kilalang field sa dulo, at itatapon ang mga ito kapag muling ini-encode. Kung kailangang mapanatili ang mga extension field, dapat itong isulat pabalik ng isang programang nakakaunawa sa buong istraktura.
- Ang pagpapalit ng pagkakasunod-sunod ng mga field na may parehong uri ay maaaring tahimik na magbago sa kahulugan. Ang mga ordinaryong tuple at enum payload ay walang hiwalay na hangganan ng struct; kung kailangan ng extension, maaaring i-wrap ang mga ito sa isang struct. Para sa isang multi-variant enum, kapag nagdagdag ng variant na naglalaman ng struct sa dulo at zero ang bilang ng mga bagong variant, maaaring basahin ng luma at bagong bersyon ang data sa magkabilang direksyon. Ang pagpapalawig ng isang single-variant enum para maging multi-variant enum ay magbabago sa layout ng label column at hindi sakop ng panuntunang ito.
- Panatilihin ang pagiging natatangi ng mga key sa koleksyon. Kung pagkatapos basahin ay magiging iisang value ang magkaibang key, ibabalik ng `BTreeMap` at `BTreeSet` ang `Error::DuplicateKey`.

Mga paliwanag sa configuration attribute:

- `#[icode(default)]` (field): Minamarkahan ang bagong idinagdag na field sa dulo ng struct; kapag nawawala, tatawagin ang `Default::default()`. Ang mga field pagkatapos nito na hindi naka-skip ay kailangan ding markahan ng `default` o `skip`.
- `#[icode(default)]` (struct): Pinapagana ang `Default::default()` para sa lahat ng field sa kasalukuyang struct na hindi partikular na na-configure at hindi naka-skip; kailangang mag-implementa ng `Default` ang type ng field.
- `#[icode(default = ekspresyon)]`: Tinutukoy ang initialization expression para sa mga nawawalang field. Angkop ito para sa mga type na hindi nagpapatupad ng `Default` o sa mga sitwasyong nangangailangan ng default value na hindi zero. Ang `Self` sa ekspresyon ay tumutukoy sa orihinal na struct o enum; ang `return` ay nagbabalik lamang ng paunang value para sa field na iyon.
- `#[icode(skip)]`: Hindi isinasama sa encoding at decoding ang field na ito; kapag nagde-decode, pupunan ito gamit ang `Default::default()`, o maaaring tukuyin ang initial value gamit ang `#[icode(skip, default = expression)]`.
- `#[icode(crate = path)]`: Tinutukoy ang path para sa macro expansion kapag nire-re-export ang `icode` sa pamamagitan ng isang wrapper crate.

Kapag nawawala ang buong nested field, bubuuin ang object ayon sa initialization rule ng panlabas na field. Halimbawa, sa `EndpointV2` sa halimbawa, kapag binabasa ang isang umiiral na lumang endpoint at nawawala ang `port`, makukuha ang `8080`. Kung nawawala ang buong endpoint at gumagamit ang panlabas na field ng `#[icode(default)]`, itatakda ng `EndpointV2::default()` na nagmula rito ang port sa `0`.

## Format ng frame

Ang bawat root value ay ini-encode bilang isang frame, na naglalaman nang sunud-sunod ng data ng mga column, metadata ng mga naunang nakaayos na struct, at ang kabuuang haba ng metadata na isinulat nang reverse-byte order. Ang mga integer sa metadata at ang bilang ng mga anomalya sa naka-package na column ay parehong gumagamit ng pinakamaikling unsigned LEB128.

Kahit walang struct node, isusulat pa rin ang isang `0` sa dulo ng frame. Halimbawa, ang `()` ay ini-encode bilang `[0]`, at ang `7u8` ay `[7, 0]`. Kahit na unang ipinakilala ng isang bagong enum variant ang isang struct, hangga't hindi ito ginagamit sa frame na ito, mananatiling hindi nagbabago ang layout ng frame para sa mga dating variant.

Naglalabas lamang ng node ang isang grupo ng mga field ng struct kapag mas malaki sa zero ang bilang ng mga elemento. Ang mga empty collection, `Option::None`, at mga enum variant na may zero na bilang ay hindi lumilikha ng payload o nagsusulat ng node. Isinusulat muna ng node ang compact header `(bilang ng field << 2) | (may payload << 1) | may descendant`, at pagkatapos ay isinusulat lamang ang non-zero na bilang ng payload byte at non-zero na bilang ng descendant metadata byte kung ang kaukulang flag ay 1. Hindi kasama sa bilang ng field ang `skip`, ngunit kasama ang mga field na may zero byte; hindi kasama sa haba ng descendant ang kasalukuyang node.

Itakda ang bilang ng mga isinulat na field bilang `w`, ang bilang ng mga binasang field bilang `r`, at ang haba ng kinakailangang prefix bilang `p`.

- Kapag `w < p`, tanggihan ang pag-decode.
- Kung hindi, basahin ang unang `min(w, r)` na mga column. Ang panuntunang ito ay inilalapat nang hiwalay sa bawat nested node.
- Kapag `w <= r`, dapat na eksaktong maubos ang payload at descendant metadata sa node na ito; ang natitirang `r - w` na mga field ay gagamit ng mga default value.
- Kapag `w > r`, lalampasan ang hindi kilalang dulo ayon sa hangganan ng node, at hindi i-parse ang panloob na nilalaman ng mga hindi kilalang column.

Maaaring i-verify ang panuntunang ito ayon sa taas ng tree. Tinutukoy ng bilang ng field sa leaf node ang common prefix; kahit na zero byte lang ang inookupa ng isang column, matutukoy pa rin kung umiiral ito. Pagkatapos basahin ng parent node ang header ng child node, hahatiin muna nito ang child tree gamit ang dalawang haba, at pagkatapos ay i-decode nang recursive ang slice. Kaya, gaano man karaming trailing column ang idinagdag o nilampasan ng child node, babasahin pa rin ng parent node ang susunod na sibling column mula sa dulo ng child tree. Isang beses lamang binabasa ang bawat node na na-access, at ang oras para lampasan ang isang hindi kilalang child tree ay hindi nakadepende sa laki nito.

Kinakailangan ng garantiyang ito na balido ang input frame at na napagkasunduan na ng magkabilang panig ang common prefix. Hindi nagdadala ang frame ng mga pangalan ng field o uri, kaya hindi nito awtomatikong makikilala ang pagpapalit ng pagkakasunod-sunod ng mga field na may parehong lapad, at hindi rin nito mabe-verify ang panloob na semantika ng mga hindi kilalang trailing column.

## Pagpapatunay ng column

- Ang bawat pagtaas sa isang bit-packed column ay dapat sumunod sa `base + delta <= 255`, at ang mga hindi ginamit na high-order bit sa huling byte ay dapat zero. Maaaring unang patunayan ng decoder na hindi mag-o-overflow ang buong column batay sa bit width; kung hindi, suriin ito nang paisa-isa.
- Gumagamit ang `PFOR` ng isang circular window. Itakda ang `d = (value - base) mod 256`. Kapag `d < 15`, dapat direktang isulat ang `d` sa half-byte. Para sa ibang mga value, isulat ang marker na `15`, at ilagay ang orihinal na byte sa escape table ayon sa pagkakasunod-sunod ng marker. Dapat magkatugma ang bawat marker at ang kaukulang entry sa table.
- Ang mga length column ay gumagamit ng `255` marker para itago ang haba sa isang auxiliary column. Unang suriin na ang bawat auxiliary value ay hindi bababa sa `255`, pagkatapos ay suriin ang maximum na kabuuang haba.
- Para sa string dictionary, unang i-verify ang UTF-8 encoding ng bawat entry, pagkatapos ay suriin ang mga duplicate. Ang mga kandidatong entry na may parehong hash ay ikukumpara nang byte-by-byte. Ang mga bagong numero ay nagsisimula sa `0` at tumataas ayon sa pagkakasunod-sunod ng unang paglitaw; maaaring ulitin ang mga numerong nakita na. Sa pag-decode, suriin muna ang numero sa bawat linya, pagkatapos ay i-kumulat ang bilang ng byte sa linyang iyon at suriin ang limitasyon, at sa huli ay kumpirmahin na nagamit na ang lahat ng entry.
- Maaaring pumili ang encoder ng paraan ng compression batay sa sampling. Ang decoder ay magpapasya lamang sa pagiging balido batay sa kumpletong data o sa mga hangganang mapapatunayan.

## Mga limitasyon sa pag-decode

Ang `decode` at `Buffer::decode` ay awtomatikong naglilimita sa haba ng expansion ayon sa column, na may default na `DEFAULT_LIMIT` (`2^24`). Para sa mga koleksyon, kinakalkula ito batay sa kabuuang bilang ng elemento sa lahat ng row sa parehong column; para sa mga fixed-size array, batay sa bilang ng elemento pagkatapos ng expansion; at para sa mga string, batay sa kabuuang bilang ng UTF-8 byte pagkatapos ng expansion. Hindi naaapektuhan ng compression rate ang limitasyon.

Ang `decode_with_limit(raw, max_len)` at `Buffer::decode_with_limit(raw, max_len)` ay nag-a-adjust lamang sa kasalukuyang tawag. Sa mga 64-bit platform, maaaring tukuyin ang `0..=2^30-1`; sa mga 32-bit platform, ang maximum ay `2^27-1`. Kung lampas sa saklaw, ibabalik ang `Error::Len`. Hindi inilalapat ang default na limitasyon sa pag-decode kapag nag-e-encode. Kapag nagpoproseso ng malaking dami ng data, kailangang magtakda ng sapat na limitasyon sa panig ng pagbasa o mag-encode nang paunti-unti. Ang limitasyon ay sumasaklaw lamang sa mga column na aktwal na na-decode mula sa frame. Ang mga default value para sa mga nawawalang field ay binubuo ng lokal na code; kailangang kontrolin ng tumatawag na panig ang gastos nito at ang kabuuang memory usage ng resulta nang hiwalay.

## Pangunahing Disenyo

- Deterministic little-endian: Ang lahat ng integer at floating-point number ay ini-encode ayon sa isang fixed little-endian at bit-width layout, kaya ang output byte stream ay hindi nakadepende sa byte order o pointer width ng platform.
- Columnar storage at paghihiwalay ng byte plane: Ang mga field na may parehong pangalan ay magkakasamang iniimbak nang magkakasunod; ang mga integer (matapos ang frame-baseline subtraction) at floating-point number ay hinihiwalay ayon sa kanilang effective byte plane para mapabuti ang local correlation para sa `zlib` at `zstd`.
- Adaptive column encoding: Pinipili ng byte plane ang paraan batay sa distribusyon ng data—constant, bit-width packing, `PFOR` exception patch, o raw channel; para naman sa string column, pinipili nito ang constant, tiered dictionary, o raw slice channel batay sa cardinality.
- Paghihiwalay ng vector primitive: Ang mga arkitektura-specific na vector implementation ay pinag-iisa sa isang internal core trait; para sa mga little-endian na arkitektura, ipinapasa ito sa SIMD path, habang ang ibang arkitektura at tail lengths ay bumabalik sa scalar implementation.
- Pagpapatunay ng kumpletong pag-decode: i-verify ang dulo ng frame, ang wastong LEB128, ang one-to-one na ugnayan ng mga non-zero flag ng node, ang mga hangganan ng column, ang mga zero padding bit sa dulo ng mga compressed column, ang mga discriminant value ng enum, at ang pagiging balido ng UTF-8, lahat ayon sa mga deterministic na panuntunan.

## Detalye ng Pagsusuri sa Performance

${ ./bench/detail.md }
