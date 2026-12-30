# icode

Kolonveida binārās serializācijas bibliotēka Rust un JavaScript.

Rust pusē nav nepieciešama `serde` atkarība — kodēšanas un dekodēšanas implementācijas tiek atvasinātas, izmantojot `icode::Encode` un `icode::Decode`; JavaScript pusē kodēšanu, dekodēšanu un statisko koda ģenerēšanu nodrošina [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), kas ir savietojama ar Rust puses datu plūsmas formātu.

Izstrādājumi izmanto deterministisku mazā galu secības kodēšanas formātu — dažādās arhitektūras un bajtu secības mašīnas ģenerē identisku bajtu plūsmu.

Ja vienā un tajā pašā kadra formātā struktūras beigās pievieno laukus ar noklusējuma vērtībām, vecās un jaunās struktūras var savā starpā lasīt. Rust atbalsta `&str` izmantošanu, lai aizņemtos ievadē esošās virknes.

Pārejot no vecā kadra formāta, vispirms ar veco dekoderi izlasa esošos datus, pēc tam tos atkārtoti kodē ar jauno kodētāju. Vienlaikus atjauno gan Rust, gan JavaScript pusi. Ja vecais un jaunais formāts pastāv blakus, dekodera izvēlei izmanto ārējo versijas identifikatoru, nevis formātu nosaka tikai pēc pēdējā baita.

## Veiktspējas izvērtējums

${ ./bench.md }

## Lietošana

### Rust

Pilnu darbīgo kodu skatiet [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Tipiem, kas neimplementē `Default`, dekodējot trūkstošus laukus tiek lietota inicializācija ar `#[icode(default = ...)]`.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Sākotnējā lauku secība un tipi paliek nemainīti; jauni lauki tiek pievienoti tikai struktūras beigās.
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

// Konteinera līmeņa `#[icode(default)]` laukiem, kuriem nav atsevišķi noteikta vērtība, noklusējuma veidā lieto `Default::default()`.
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
  // 1. Struktūru un iekšrakstu pamatkodešņa/idekodēšana, atvasinot `icode::Encode` un `icode::Decode`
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

  // 2. `Buffer` atkārtota izmantošana, samazinot kaudes atmiņas piešķīšanu starp izsaukumiem
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Nulle kopiju aizņēmuma dekodēšana `&'a str` laukiem
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Struktūras beigu lauku attīstības divvirziena savietojamība (ieskaitot iekļautās struktūras)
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

Interfeisu un atvasinājuma iezīmju apraksts:

- `encode` / `decode`: vienreizējas serializācijas un deserializācijas ieejas punkti.
- `Buffer`: iekšējo kolonnu buferu un kodētāja stāvokļa atkārtota izmantošana starp izsaukumiem, lai izvairītos no atkārtotas atmiņas piešķiršanas.
- `Encode` / `Decode<'a>` / `DecodeOwned`: atbalsta atvasinājuma makro ģenerētos kodēšanas/idekodēšanas traitus; izslēdzot noklusējuma `derive` iezīmi, tiek kompilēti tikai kodola interfeisi un manuālas implementācijas.
- `#[derive(icode::Encode, icode::Decode)]`: atbalsta nosauktās struktūras, korpeles struktūras, elementārās struktūras un iekšrakstus, kā arī aizņēmuma dzīves cikla parametrus.

### JavaScript

JavaScript pusē kodēšanu un dekodēšanu nodrošina [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); pilns piemērs: [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Tieša kolonnu kodēšana un dekodēšana, izmantojot kompozītus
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

// 2. Struktūras beigu lauku attīstības divvirziena savietojamība
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Reti masīvu iekšraksti (tukšas pozīcijas apzīmē variācijas bez ielādes)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. JS kodēšanas/idekodēšanas moduļu ģenerēšana pēc skaitliskā apraksta ar nepieciešamības gadījuma iekļaušanu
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

JavaScript moduļu apraksts:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: kodēšana un dekodēšana atdalītas kā neatkarīgi kompozīti; struktūru, korpeļu un iekšrakstu ielāde tiek kartota kā pozīciju masīvi, ko iepakotājs optimizē ar nepieciešamības gadījuma `tree-shaking`.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: statisku JS kodēšanas/idekodēšanas moduļu ģenerēšana pēc skaitliskā tipu apraksta, ar komandrindas rīka `icode2js` partijas izvadi.
- Pilns tipu saraksts, kļūdu kodi un koda ģenerēšanas apraksti: [icode.js dokumentācija](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Struktūru attīstība un savietojamība

Struktūras lauki tiek saskaņoti pēc pozīcijas. Ja kodēto lauku secība, tipi un kodēšanas veids tiek saglabāti nemainīgi, struktūras beigās pievienojot laukus ar noklusējuma vērtībām, nodrošina starpversiju nolasīšanu. Šis noteikums attiecas arī uz iekšēji iestrādātām struktūrām un kolekcijās esošām struktūrām.

- Ja jaunā struktūra lasa vecus datus, trūkstošajām pēdējo daļu kolonnām tiek piešķirtas tikai noklusējuma vērtības. Ja deklarēta kolonna tiek apgriezta, tiek atgriezta kļūda.
- Veca struktūra, lasot jaunus datus, izlaiž nezināmās pēdējo daļu kolonnas, un, veicot atkārtotu kodēšanu, tās tiek atmestas. Ja paplašinājuma lauki ir jāpatur, tos jāieraksta programmai, kurai ir zināma pilnā struktūra.
- Vienāda tipa lauku secības maiņa var klusējot mainīt nozīmi. Parastiem tupeliem un enumerāciju datiem nav atsevišķu struktūru robežu; ja nepieciešama paplašināšana, tos var ietvert struktūrā. Ja mainīgai enumerācijai beigās tiek pievienots variants ar struktūru un jaunā variantu skaits ir nulle, vecā un jaunā versija var lasīt abos virzienos; vienvariantu enumerācijas paplašināšana līdz mainīgai enumerācijai maina atzīmju kolonnu izkārtojumu, tāpēc tas neietilpst šajā noteikumā.
- Saglabājiet kolekcijas atslēgu unikālumu. Ja pēc nolasīšanas dažādas atslēgas tiek apvienotas vienā vērtībā, `BTreeMap` un `BTreeSet` atgriež `Error::DuplicateKey`.

Konfigurācijas atribūtu apraksts:

- `#[icode(default)]` (lauks): apzīmē struktūras beigu jaunpievienotos laukus; trūkumā tiek izsaukts `Default::default()`. Pēc šī atribūta sekojošie neskātie lauki arī jāapzīmē ar `default` vai `skip`.
- `#[icode(default)]` (struktūra): pašreizējā struktūrā laukiem, kuriem nav atsevišķi konfigurēta un nav atzīmēti ar `skip`, vienotā veidā aktivizē `Default::default()`; lauka tipam jāimplementē `Default`.
- `#[icode(default = izteiksme)]`: norāda inicializācijas izteiksmi trūkstošajiem laukiem. To var izmantot tipiem, kas neīsteno `Default`, vai gadījumos, kad nepieciešama nemulas noklusējuma vērtība. Izteiksmē `Self` norāda uz sākotnējo struktūru vai enumerāciju, bet `return` atgriež tikai attiecīgā lauka sākumvērtību.
- `#[icode(skip)]`: ignorē šī lauka kodēšanu un dekodēšanu; dekodējot lauks tiek aizpildīts ar `Default::default()`, vai, kombinējot ar `#[icode(skip, default = izteiksme)]`, tiek norādīta sākotnējā vērtība.
- `#[icode(crate = ceļš)]`: norāda makro paplašināšanas ceļu, pārdefiniējot `icode` caur apvalka crate.

Ja visa iekšēji iestrādātā lauka trūkst, objekts tiek konstruēts saskaņā ar ārējā lauka inicializācijas noteikumiem. Piemēram, ja, nolasot veco `EndpointV2` piemērā esošo galapunktu, trūkst `port`, tiek iegūta vērtība `8080`. Ja trūkst viss galapunkts un ārējais lauks izmanto `#[icode(default)]`, atvasinātais `EndpointV2::default()` portu iestatīs uz `0`.

## Kadra formāts

Katra saknes vērtība tiek kodēta kā kadrs, kurā secīgi tiek glabāti kolonnu dati, priekšējā kārtā sakartotie struktūru metadati un metadatu kopējais garums, ierakstīts baitu apgrieztā secībā. Gan metadatu veseli skaitļi, gan kodēto kolonnu anomāliju skaits tiek izmantoti ar īsāko bezzīmju LEB128 kodējumu.

Ja struktūras mezgla nav, kadra beigās tik un tā tiek ierakstīts `0`. Piemēram, `()` tiek kodēts kā `[0]`, bet `7u8` — kā `[7, 0]`. Pat ja jauns enumerācijas variants pirmo reizi ievieš struktūru, ja šajā kadrā tas netiek izmantots, iepriekšējo variantu kadra izkārtojums paliek nemainīgs.

Struktūras kolonnu grupa izraisa mezgla radīšanu tikai tad, ja elementu skaits ir lielāks par nulli. Tukšas kolekcijas, `Option::None` un enumerācijas varianti ar nulli elementu nerada ne datu slodzi, ne mezglu. Mezglā vispirms tiek ierakstīts kompaktais virsraksts `(lauku skaits << 2) | (datu slodzes esamība << 1) | pēcteču esamība`, un pēc tam tikai tad, ja attiecīgā karoga vērtība ir 1, tiek ierakstīti nullei neskaitoši datu slodzes baitu skaits un pēcteču metadatu baitu skaits. Lauku skaitā netiek iekļauti `skip` lauki, taču tiek iekļauti nulles baitu lauki; pēcteču garums neietver pašreizējā mezgla datus.

Lai `w` apzīmē ierakstīto lauku skaitu, `r` — izlasīto lauku skaitu, bet `p` — obligātā prefiksa garumu.

- Ja `w < p`, dekodēšana tiek atteikta.
- Pretējā gadījumā tiek izlasītas pirmās `min(w, r)` kolonnas. Šis noteikums tiek neatkarīgi piemērots katram iekšēji iestrādātam mezglam.
- Ja `w <= r`, šajā mezglā datu slodzei un pēcteču metadatiem ir precīzi jāizlieto pieejamais apjoms; atlikušajiem `r - w` laukiem tiek izmantotas noklusējuma vērtības.
- Ja `w > r`, nezināmās pēdējās daļas tiek izlaistas saskaņā ar mezgla robežām, un nezināmo kolonnu iekšējais saturs netiek analizēts.

Šo noteikumu var pārbaudīt atbilstoši koka augstumam. Lapu mezglu kopīgo prefiksu nosaka lauku skaits; pat ja kolonna aizņem nulles baitus, var noteikt tās esamību. Vecākam mezglam, lasot apakšmezgla virsrakstu, vispirms jānošķir apakškoks, pamatojoties uz abiem garumiem, pēc tam rekursīvi dekodēt iegūtajā fragmentā. Tādēļ neatkarīgi no tā, cik pēdējo kolonnu apakšmezgls aizpilda vai izlaiž, vecākam mezglam nākamās brāļa kolonnas nolasīšana sākas no apakškoka beigām. Katrs apmeklētais mezgls tiek izlasīts tikai vienreiz, un laiks, kas nepieciešams nezināma apakškoka izlaišanai, nav atkarīgs no apakškoka lieluma.

Šī garantija prasa, lai ievades kadrs būtu derīgs un abām pusēm būtu vienošanās par kopīgo prefiksu. Kadrs nesatur lauku nosaukumus vai tipus, tāpēc tas nevar automātiski atpazīt tādu pašu platumu lauku secības maiņu un nevar pārbaudīt nezināmo pēdējo kolonnu iekšējo semantiku.

## Kolonnu validācija

- Katram bitu kodēto kolonnu inkrementam jāatbilst nosacījumam `base + delta <= 255`, un pēdējā baita neizmantotajiem augstākajiem bitiem jābūt nullei. Dekodera var vispirms ar bitu platumu pierādīt, ka visa kolonna nepārsniegs pārrāvuma robežu; pretējā gadījumā pārbauda katru elementu atsevišķi.
- `PFOR` izmanto apļveida logu. Lai `d = (value - base) mod 256`. Ja `d < 15`, pusbaitam ir tieši jāieraksta `d`. Pārējām vērtībām tiek ierakstīta atzīme `15`, bet oriģinālie baiti tiek glabāti izvairīšanās tabulā atbilstoši atzīmju secībai. Atzīmēm un tabulas ierakstiem ir jābūt savstarpēji viennozīmīgi atbilstošiem.
- Garuma kolonnas izmanto `255` atzīmi, lai glabātu garumu palīgkolonnā. Vispirms pārbauda, vai katra palīgvērtība ir vismaz `255`, un pēc tam pārbauda kopējā garuma augšējo robežu.
- Virkņu vārdnīcā vispirms tiek pārbaudīta katras ieraksta UTF-8 kodēšana, pēc tam — unikālums. Kandidāti ar vienādu hašu tiek salīdzināti baitu pa baitam. Jaunajām atslēgām tiek piešķirti numuri, sākot ar `0`, secībā, kādā tās pirmo reizi parādās; jau redzēti numuri var tikt atkārtoti. Dekodējot rindu pa rindai, vispirms pārbauda numuru, pēc tam uzkrāj šīs rindas baitu skaitu un pārbauda tā augšējo robežu, un beigās pārliecinās, ka visi ieraksti ir izmantoti.
- Kodētājs var izvēlēties saspiešanas veidu, pamatojoties uz izlasi. Dekoders derīgumu nosaka tikai pēc pilniem datiem vai pierādāmām robežām.

## Dekodēšanas augšējā robeža

`decode` un `Buffer::decode` pēc noklusējuma ierobežo izplešanās garumu atbilstoši kolonnām; noklusējuma vērtība ir `DEFAULT_LIMIT` (`2^24`). Kolekcijām aprēķins balstās uz visu rindu elementu kopējo skaitu tajā pašā kolonnā, nemainīga garuma masīviem — uz elementu skaitu pēc izplešanās, bet virknēm — uz kopējo UTF-8 baitu skaitu pēc izplešanās. Saspiešanas pakāpe uz robežu neietekmē.

`decode_with_limit(raw, max_len)` un `Buffer::decode_with_limit(raw, max_len)` groza robežu tikai šim izsaukumam. 64 bitu platformās var norādīt vērtību diapazonā `0..=2^30-1`, bet 32 bitu platformās — ne vairāk kā `2^27-1`; ja vērtība pārsniedz šo diapazonu, tiek atgriezta `Error::Len`. Kodēšanas laikā noklusējuma dekodēšanas augšējā robeža netiek piemērota. Apstrādājot lielus datu apjomus, lasīšanas pusē jāiestata pietiekama augšējā robeža vai dati jākodē pa daļām. Augšējā robeža attiecas tikai uz kadrā faktiski dekodētajām kolonnām. Trūkstošo lauku noklusējuma vērtības konstruē vietējā koda daļa, tāpēc izsaukuma pusei tās izmaksas un rezultāta kopējais atmiņas patēriņš jākontrolē atsevišķi.

## Kodola arhitektūra

- Deterministiska mazā galu secība: visi veselie skaitļi un peldošā komata skaitļi tiek kodēti ar fiksētu mazā galu secību un biti platumu izkārtojumu; ģenerētā bajtu plūsma ir neatkarīga no platformas bajtu secības un rādītāja platumu.
- Kolonnu glabāšana un bajtu plakņu sadalīšana: vienādi nosaukti lauki tiek uzglabāti kā secīgs kopsavilkums; veselie skaitļi (pēc ietves bāzes atņemšanas) un peldošā komata skaitļi tiek sadalīti pēc aktīvajām bajtu plakanēm, uzlabojot lokālo korelāciju `zlib` un `zstd` kompresijai.
- Adaptīva kolonnu kodēšana: bajtu plaknes, balstoties uz vērtību sadalījumu, izvēlas konstanti, biti platumu iepakošanu, `PFOR` izņēmumu plānsājus vai izejas kanālu; virkņu kolonnas, balstoties uz kardinalitāti, pārslēdz starp konstanti, sadalītu vārdnīcu un izejas šķēles kanālu.
- Vektoru primitīvu izolācija: arhitektūras atkarīgas vektoru implementācijas ir koncentrētas iekšējā vienotā kodola trait; mazā galu arhitektūrās tiek izmantots SIMD ceļš, pārējās arhitektūrās un pabeidgos garumos — skalārā implementācija.
- Dekodēšanas pilnīguma pārbaude: saskaņā ar deterministiskiem noteikumiem pārbauda kadra beigas, standartizētu LEB128 kodējumu, mezglu nullei neskaitīgo karogu savstarpēji viennozīmīgo atbilstību, kolonnu robežas, neizmantoto papildu bitu nulli kompresijas kolonnu beigās, enumerāciju atšķirības vērtības un UTF-8 derīgumu.

## Veiktspējas izvērtējuma detaļas

${ ./bench/detail.md }
