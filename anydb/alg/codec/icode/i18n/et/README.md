# icode

Veergude baasil binäärse serialiseerimise teek Rusti ja JavaScripti jaoks.

Rusti poolel pole vaja sõltuda `serde`-st; kodeerimise ja dekodeerimise rakendus toimub `icode::Encode` ja `icode::Decode` tuletamise teel. JavaScripti poolel pakub [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) kodeerimist, dekodeerimist ja staatilist koodigeneratsiooni ning on Rusti poolega sama joonformaadi järgi vastastikku ühilduv.

Tulemuseks on deterministlik väikese lõpukomakoha kodeeringuvorming, mis toodab erinevatel arhitektuuridel ja baitijärjestustel masinatel identse baitivoogu.

Sama raami formaadis saab pärast vaikimisi väärtusega väljade lisamist struktuuri lõppu vanad ja uued struktuurid vastastikku lugeda. Rust toetab sisendi stringide laenamist `&str` abil.

Vanast raami formaadist üleminekul loe esmalt olemasolevad andmed vana dekodeerijaga välja ja kodeeri need seejärel uue kodeerijaga uuesti. Värskenda korraga nii Rusti kui ka JavaScripti poolt. Kui vanad ja uued formaadid koos eksisteerivad, vali dekodeerija välise versioonitunnuse põhjal; formaati ei saa määrata üksnes viimase baiti järgi.

## Tõhususvõrdlus

${ ./bench.md }

## Kasutamine

### Rust

Terviklikult töötava koodi leiate [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs) failist.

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

// Tüüpidele, mis ei rakenda `Default`-i, määratakse puuduvate väärtuste dekodeerimisel algväärtus `#[icode(default = ...)]` kaudu.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Säilitage olemasolevate väljade järjestuse ja tüübid ning lisage uusi välje ainult struktuuri lõppu.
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

// Konteineritasandi `#[icode(default)]` kasutab eraldi määramata väljade jaoks vaikimisi `Default::default()`-i.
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
  // 1. Struktuuride ja liitliikmete põhiline kodeerimine ja dekodeerimine, tuletades `icode::Encode` ja `icode::Decode`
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

  // 2. `Buffer`i taaskasutamine kõnede vahel, et vähendada heap-eraldusi
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Nullkopeerimise laenatud dekodeerimine `&'a str` väljade jaoks
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Struktuuri lõpuväli arengu kahesuunaline ühilduvus (kaasa arvatud pesastatud struktuurid)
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

Liidese ja tuletatud omaduste selgitus:

- `encode` / `decode`: ühekordse serialiseerimise ja deserialiseerimise sissepääsud.
- `Buffer`: sisemise veergude puhvri ja kodeerija oleku taaskasutamine kõnede vahel, vältides korduvaid mälueraldusi.
- `Encode` / `Decode<'a>` / `DecodeOwned`: tuletatud makrodega genereeritavad kodeerimise ja dekodeerimise traitid; vaikimisi `derive`-omaduse keelamisel kompileeritakse ainult põhiliidesed ja käsitsi rakendused.
- `#[derive(icode::Encode, icode::Decode)]`: toetab nimetatud struktuure, tupelstruktuure, ühikstruktuure ja liitliikmeid ning laenatud elutsükliparameetreid.

### JavaScript

JavaScripti poole kodeerimist ja dekodeerimist pakub [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); täieliku näite leiate [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Veergude baasil kodeerimiseks ja dekodeerimiseks kasutatakse otse kombinaatoreid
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

// 2. Struktuuri lõpuväli arengu kahesuunaline ühilduvus
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Harvaesinevate väärtustega massiivide liitliikmed (tühjad kohad tähistavad koormiseta variante)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Numbriliste kirjelduste põhjal genereeritakse vajaduse järgi importitavad JS-kodeerimise ja -dekodeerimise moodulid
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

JavaScripti moodulite selgitus:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: kodeerimine ja dekodeerimine on eraldatud sõltumatuteks kombinaatoriteks; struktuurid, tupled ja liitliikmete koormised kaardistatakse positsioonimassiivideks ning optimeeritakse pakendaja abil vajaduse järgi.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: genereerivad numbriliste tüüpide kirjelduste põhjal staatilised JS-kodeerimise ja -dekodeerimise moodulid ning väljastavad need partiidena käsurea `icode2js` abil.
- Täieliku tüübilisti, veakoodide ja koodigeneratsiooni selgitust leiate [icode.js dokumentatsioonist](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Struktuuri areng ja ühilduvus

Struktuurid sobitavad väljad positsiooni järgi. Säilita juba kodeeritud väljade järjekord, tüüp ja kodeerimisviis ning lisa lõppu vaikimisi väärtusega väljad, et võimaldada versioonidevahelist lugemist. See reegel kehtib ka pesastatud struktuuride ja kollektsioonides sisalduvate struktuuride kohta.

- Kui uus struktuur loeb vanu andmeid, täidetakse puuduvad lõpuveerud ainult vaikimisi väärtustega. Kui olemasolevaks deklareeritud veerg lõpetatakse enne tähtaega, tagastatakse viga.
- Vana struktuur jätab uute andmete lugemisel tundmatud lõpuveerud vahele ning uuesti kodeerimisel need veerud visatakse ära. Laiendatud väljade säilitamiseks peab need tagasi kirjutama programmis, mis tunneb kogu struktuuri.
- Sama tüüpi väljade järjekorra vahetamine võib vaikimisi tähendust muuta. Tavalistel tuplidel ja enumide kandmetel puuduvad eraldi struktuuripiirid; laiendamiseks saab need ümbristada struktuuriga. Mitme
- Säilita kogumi võtmete unikaalsus. Kui pärast lugemist erinevad võtmed ühinevad samaks väärtuseks, tagastavad `BTreeMap` ja `BTreeSet` `Error::DuplicateKey`.

Konfiguratsiooniomaduste selgitus:

- `#[icode(default)]` (väli): märgib struktuuri lõppu lisatud uut välja; puudumise korral kutsutakse `Default::default()`. Sellest omadusest järgnevad mittehüppatavad väljad peavad samuti olema märgistatud `default` või `skip`-iga.
- `#[icode(default)]` (struktuur): lubab käesolevas struktuuris kõigil eraldi konfigureerimata ja mittehüppatavatel väljadel kasutada `Default::default()`-i; väljade tüübid peavad rakendama `Default`-i.
- `#[icode(default = avaldis)]`：määrab puuduva välja jaoks lähtestamisavaldise; sobib tüüpidele, mis ei implementeeri `Default`, või olukordadeks, kus on vaja nullist erinevat vaikeväärtust. Avaldises viitab `Self` algsele struktuurile või enumile ning `return` tagastab ainult selle välja algväärtuse.
- `#[icode(skip)]`: ignoreerib välja kodeerimist ja dekodeerimist; dekodeerimisel täidetakse see `Default::default()`-ga või määratakse algväärtus koos `#[icode(skip, default = avaldis)]`-ga.
- `#[icode(crate = tee)]`: määrab makro laienemise tee, kui `icode`-i ümberpakitakse crate kaudu.

Kui kogu pesastatud väli on puudu, konstrueeritakse objekt välimise välja lähtestamisreeglite järgi. Näites toodud `EndpointV2` puhul saadakse olemasoleva vana lõpp-punkti lugemisel puuduva `port` korral `8080`. Kui kogu lõpp-punkt on puudu ja välimine kasutab `#[icode(default)]`, seab tuletatud `EndpointV2::default()` pordiks `0`.

## Kaadri vorming

Iga juurväärtus kodeeritakse üheks kaadriks, milles on järjest veergude andmed, struktuuride metaandmed eelläbimise järjekorras ja metaandmete kogupikkus, mille baidid on kirjutatud tagurpidi järjekorras. Nii metaandmete täisarvude kui ka pakitud veergude erandite arvude puhul kasutatakse lühimat märgita LEB128-i.

Kui struktuurisõlmi pole, kirjutatakse kaadri lõppu ikkagi `0`. Näiteks `()` kodeeritakse kujul `[0]` ja `7u8` kujul `[7, 0]`. Isegi kui uus enumivariant toob esimest korda kasutusele struktuuri, jääb olemasolevate variantide kaadripaigutus muutumatuks, kui seda selles kaadris ei kasutata.

Struktuuriväljade rühm genereerib sõlme ainult siis, kui elementide arv on suurem kui null; tühi hulk, `Option::None` ja nullarvuline enumeratsiooni variant ei genereeri kasutandrit ega kirjuta sõlme. Sõlm kirjutab esmalt kompaktse päise `(väljade arv << 2) | (kasutandri olemasolu << 1) | järeltulijate olemasolu)` ning seejärel kirjutab nullist erineva kasutandri baitide arvu ja nullist erineva järeltulijate metadeta andmete baitide arvu ainult siis, kui vastav lipp on 1. Väljade arv ei hõlma `skip`-i, kuid hõlmab nullibaidilisi välju; järeltulijate pikkus ei hõlma praegust sõlme.

Olgu kirjutatud väljade arv `w`, loetud väljade arv `r` ja kohustusliku eesliite pikkus `p`.

- Kui `w < p`, lükatakse dekodeerimine tagasi.
- Vastasel juhul loetakse esimesed `min(w, r)` veergu. Iga pesastatud sõlme puhul rakendatakse seda reeglit eraldi.
- Kui `w <= r`, peavad selle sõlme kasutandri ja järeltulijate metadeta andmed täpselt ära kasutama kogu varu; ülejäänud `r - w` välja täidetakse vaikeväärtustega.
- Kui `w > r`, hüppatakse sõlme piiri alusel tundmatu lõpuosa üle, ilma tundmatute veergude sisu analüüsimata.

Seda reeglit saab kontrollida puu kõrguse järgi. Lehtsõlmede ühine eesliide määratakse kindlaks väljade arvu põhjal ning isegi kui veerg hõivab null baiti, saab kindlaks teha, kas see on olemas. Pärast alamsõlme päise lugemist lõikab emasõlm esmalt kahe pikkuse järgi välja alampuu ja dekodeerib seejärel lõike rekursiivselt. Seega sõltumata sellest, kui palju lõppveerge alamsõlm täiendab või vahele jätab, loeb emasõlm järgmise õeveo alampuu lõpust. Iga külastatud sõlme loetakse ainult üks kord ning tundmatu alampuu vahelejätmiseks kuluva aja puhul pole alampuu suurusest vahet.

See tagatis eeldab, et sisendkaader on kehtiv ja mõlemad pooled on kokku leppinud ühises eesliites. Kaader ei sisalda väljade nimesid ega tüüpe, mistõttu ei saa see automaatselt tuvastada sama laiusega väljade järjekorra vahetust ega kontrollida tundmatute lõppveergude sisemist semantikat.

## Veergude kontrollimine

- Bittidega pakitud veeru iga suurenemine peab rahuldama tingimust `base + delta <= 255` ning viimase baiti kasutamata kõrgemad bitid peavad olema nullid. Dekodeerija võib esmalt bitilaiuse põhjal tõendada, et kogu veerg ei ületa ülepiiri; vastasel juhul tuleb kontrollida iga üksikut elementi.
- `PFOR` kasutab ringikujulist akent. Olgu `d = (value - base) mod 256`. Kui `d < 15`, tuleb poolbait kirjutada otse väärtusena `d`. Ülejäänud väärtused kirjutatakse märgisena `15` ning algne bait salvestatakse märgiste järjestuse järgi põgenemistabelisse. Märgised ja tabeli elemendid peavad vastama ük ühele.
- Pikkusveerus kasutatakse väärtust `255` abiveerus salvestatud pikkuste tähistamiseks. Esmalt tuleb kontrollida, et iga abiväärtus oleks vähemalt `255`, seejärel kontrollida kogupikkuse ülempiiri.
- Tähendusloendit tuleb kontrollida nii, et esmalt kontrollitakse iga kirje UTF-8-kodeeringut ja seejärel leitakse duplikaadid. Sama hašiga kandidaatkirjed võrreldakse baiti haaval. Uued numbrid algavad väärtusest `0` ja suurenevad esmaesinemise järjekorras; juba nähtud numbreid võib kasutada korduvalt. Dekodeerimise ajal kontrollitakse esmalt iga rea numbrit, seejärel liidetakse kokku rea baitide arv ja kontrollitakse ülempiiri ning lõpuks kinnitatakse, et kõik kirjed on kasutatud.
- Kodeerija võib valiku põhjal valida kompressioonimeetodi. Dekodeerija hindab kehtivust ainult täieliku andmestiku või tõestatavate piiride alusel.

## Dekodeerimise ülempiirid

`decode` ja `Buffer::decode` piiravad laiendamispikkust vaikimisi veeru kaupa ning vaikimisi väärtus on `DEFAULT_LIMIT` (`2^24`). Kogumite puhul arvutatakse see sama veeru kõigi ridade elementide koguarvu põhjal, fikseeritud pikkusega massiivide puhul laiendatud elementide arvu põhjal ning stringide puhul laiendatud UTF-8-baitide koguarvu põhjal. Kompressioonimäär ülempiire ei mõjuta.

`decode_with_limit(raw, max_len)` ja `Buffer::decode_with_limit(raw, max_len)` muudavad ainult selle kõne ülempiiri. 64-bitisel platvormil võib määrata väärtuse vahemikus `0..=2^30-1`, 32-bitisel platvormil on maksimaalne väärtus `2^27-1`; ülempiirist väljapoole jääv väärtus tagastab `Error::Len`. Kodeerimisel vaikimisi dekodeerimispiirangut ei rakendata. Suurte andmemahtude töötlemisel tuleb lugemispooles määrata piisav ülempiir või kodeerida andmed partiidena. Ülempiir kehtib ainult kaadris tegelikult dekodeeritavatele veergudele. Puuduvate väljade vaikimisi väärtused loob kohalik kood ning kõneleja peab nende kulu ja tulemuse üldise mälukasutuse eraldi kontrollima.

## Põhiline disain

- Deterministlik väikese lõpukomakoha järjestus: kõik täisarvud ja komaarvud kodeeritakse kindla väikese lõpukomakoha järjestuse ja bitilaiusega, mistõttu tulemuseks olev baitivoog ei sõltu platvormi baitijärjestusest ega viitaja laiusest.
- Veergude baasil salvestus ja baititasandite jaotus: samanimelised väljad salvestatakse järjestikku; täisarvud (pärast raami baasväärtuse lahutamist) ja komaarvud jaotatakse efektiivsete baititasandite vahel, et parandada kohalikku seotust `zlib`-i ja `zstd`-ga.
- Kohandatav veergude kodeerimine: baititasandid valivad väärtuste jaotuse põhjal konstantide, bitilaiusega pakkimise, `PFOR` erandparanduse või algse kanali; stringiveerud vahetavad kardinaalsuse põhjal konstantide, astmeliste sõnastike ja algsete lõigete kanalite vahel.
- Vektorprimitiivide isoleerimine: arhitektuurisõltuvad vektorrakendused on koondatud ühtsesse sisemisse põhitraiti; väikese lõpukomakoha arhitektuurid suunatakse SIMD-rada, ülejäänud arhitektuurid ja jääkpikkused taganevad skalaarrakendusele.
- Dekodeerimise täielikkuse kontrollimine: kontrollige kindlaksmääratud reeglite kohaselt kaadri lõppu, standardset LEB128-d, sõlmede nullist erinevate märgiste bijektiivset vastavust, veerupiire, kompressiooniveergude lõpus kasutamata täitemittebiteid, enumeratsiooni eristusväärtusi ja UTF-8 kehtivust.

## Tõhususvõrdluse üksikasjad

${ ./bench/detail.md }
