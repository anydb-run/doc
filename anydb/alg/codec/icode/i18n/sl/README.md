# icode

Knjižnica za stolpčno binarno serializacijo za Rust in JavaScript.

Na strani Rusta ni potrebe po odvisnosti `serde`; implementaciji kodiranja in dekodiranja se izpeljeta z `icode::Encode` in `icode::Decode`. Na strani JavaScripta kodiranje, dekodiranje in generiranje statične kode zagotavlja [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), pri čemer je format linij združljiv s stranjo Rusta.

Končni izdelek uporablja deterministični format kodiranja z maloendijanskim vrstnim redom, zato se na strojih z različnimi arhitekturami in vrstnimi redukti bajtov ustvari enak bajtni tok.

V istem formatu sličice je mogoče na konec strukte dodati polja z privzetimi vrednostmi, pri čemer lahko nova in stara struktura medsebojno berejo podatke. Rust podpira izposojo nizov iz vhoda z `&str`.

Pri nadgradnji iz starega formata sličice najprej s starim dekodiralcem preberite obstoječe podatke, nato pa jih znova kodirajte z novim kodiralcem. Hkrati posodobite tako Rust kot JavaScript. Ko oba formata obstajata hkrati, dekodiralec izberite z zunanjo oznako različice; formata ni mogoče določiti zgolj na podlagi zadnjega bajta.

## Meritve zmogljivosti

${ ./bench.md }

## Uporaba

### Rust

Popolnoma delujočo kodo si oglejte v [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Za tipe, ki ne implementirajo `Default`, se ob manjkajoči vrednosti med dekodiranjem uporabi `#[icode(default = ...)]` za inicializacijo.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Ohranite prvotni vrstni red in tipe polj ter nova polja dodajajte samo na konec strukture.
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

// `#[icode(default)]` na ravni vsebnika privzeto uporablja `Default::default()` za polja, za katera ni posebej določene nastavitve.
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
  // 1. Osnovno kodiranje in dekodiranje struktur ter enumeracij z izpeljavo `icode::Encode` in `icode::Decode`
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

  // 2. Ponovna uporaba predpomnilnika `Buffer` za zmanjšanje alokacij na kupu med klici
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Dekodiranje polj `&'a str` brez kopiranja z neposredno izposojo
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Dvosmerno združljiva evolucija polj na koncu strukture (vključno z gnezdenimi strukturami)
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

Opis vmesnikov in izpeljanih značilnosti:

- `encode` / `decode`: vhodni točki za enkratno serializacijo in deserializacijo.
- `Buffer`: notranji stolpčni predpomnilnik in stanje kodirnika se ponovno uporabljata med zaporednimi klici, s čimer se preprečijo ponavljajoče se alokacije pomnilnika.
- `Encode` / `Decode<'a>` / `DecodeOwned`: podpirajo traita za kodiranje in dekodiranje, ki ju generirajo makri za izpeljavo; ko je privzeta značilnost `derive` onemogočena, se prevedejo le osnovni vmesniki in ročne implementacije.
- `#[derive(icode::Encode, icode::Decode)]`: podpira imenovane strukture, tuple strukture, enotne strukture in enumeracije ter omogoča uporabo parametrov življenjskega cikla za izposojo.

### JavaScript

Na strani JavaScripta kodiranje in dekodiranje zagotavlja [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); celoten primer najdete v [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Neposredna uporaba kombinatorjev za stolpčno kodiranje in dekodiranje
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

// 2. Dvosmerno združljiva evolucija polj na koncu strukture
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Enumeracije z redkimi polji (praznine predstavljajo variante brez podatkov)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Generiranje modulov JS za kodiranje in dekodiranje po meri na podlagi numeričnih opisov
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

Opis modulov JavaScript:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: kodiranje in dekodiranje sta ločena na neodvisna kombinatorja; podatki struktur, tuplejev in enumeracij se preslikajo v polične matrike, ki jih pakiralec po potrebi optimizira z odstranjevanjem neuporabljenega kode.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: statične module JS za kodiranje in dekodiranje generirata na podlagi opisov numeričnih tipov, nato pa jih ukazno orodje `icode2js` množično izpiše.
- Celoten seznam tipov, kode napak in navodila za generiranje kode najdete v [dokumentaciji icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Razvoj strukture in združljivost

Polja strukte se ujemajo glede na položaj. Če ohranite vrstni red, tip in način kodiranja že kodiranih polj ter na konec dodate polja z privzetimi vrednostmi, je mogoče podatke brati med različicami. To pravilo velja tudi za gnezdene strukte in strukte v zbirkah.

- Ko nova struktura bere stare podatke, manjkajočim poljem na koncu doda le privzete vrednosti. Če se polje, ki je bilo že deklarirano, skrajša, se vrne napaka.
- Stara struktura pri branju novih podatkov preskoči neznana polja na koncu, pri ponovnem kodiranju pa jih zavrne. Če je treba razširitvena polja ohraniti, jih mora nazaj zapisati program, ki pozna celotno strukturo.
- Zamenjava vrstnega reda polj istega tipa lahko neopazno spremeni njihov pomen. Navadni tupli in podatki enumeracij nimajo ločenih mej strukte; kadar jih je treba razširiti, jih je mogoče oviti v strukturo. Pri večvariantni enumeraciji je med staro in novo različico mogoče obojestransko brati podatke, če se na konec doda variant, ki vsebuje strukturo, in je število novih variant enako nič; razširitev enovariantne enumeracije v večvariantno enumeracijo pa spremeni postavitev polja oznak in zato ne spada med te primere.
- Ohranite edinstvenost ključev zbirke. Če se po branju različni ključi združijo v isto vrednost, `BTreeMap` in `BTreeSet` vrneta `Error::DuplicateKey`.

Opis nastavitev:

- `#[icode(default)]` (polje): označi novo polje, dodano na konec strukture; ob manjkajoči vrednosti se pokliče `Default::default()`. Tudi vsa polja po tem atributu, ki niso označena s `skip`, morajo biti označena z `default` ali `skip`.
- `#[icode(default)]` (struktura): za vsa polja v trenutni strukturi, ki niso posebej konfigurirana in niso označena s `skip`, omogoči uporabo `Default::default()`. Tipi polj morajo implementirati `Default`.
- `#[icode(default = izraz)]`: za manjkajoča polja določa izraz za inicializacijo. Uporablja se za tipe, ki ne implementirajo `Default`, ali v primerih, ko je potrebna privzeta vrednost, ki ni nič. `Self` v izrazu kaže na prvotno strukturo ali enumeracijo, `return` pa vrača zgolj začetno vrednost tega polja.
- `#[icode(skip)]`: preskoči kodiranje in dekodiranje tega polja; med dekodiranjem se polje zapolni z `Default::default()` ali z vrednostjo, določeno z `#[icode(skip, default = izraz)]`.
- `#[icode(crate = pot)]`: določi pot za razširitev makra pri ponovnem izvažanju `icode` prek ovojnega crate-a.

Če manjka celotno gnezdeno polje, se objekt ustvari po pravilih inicializacije zunanjega polja. V zgledu `EndpointV2` se na primer pri branju obstoječega starega končnega točka zaradi manjkajočega `port` dobi `8080`. Če manjka celotna končna točka in se zunanje polje uporablja `#[icode(default)]`, bo `EndpointV2::default()` nastavil vrata na `0`.

## Format sličice

Vsaka korenska vrednost se kodira kot sličica, ki zaporedoma vsebuje podatke polj, metapodatke o predhodno razporejenih strukturah ter skupno dolžino metapodatkov, zapisano v obrnjenem bajtnem vrstnem redu. Celoštevilske metapodatke in število izjem pri pakiranju polj se predstavlja z najkrajšim neoznačenim LEB128.

Tudi kadar ni vozlišč strukte, se na konec sličice še vedno zapiše `0`. Tako se `()` kodira kot `[0]`, `7u8` pa kot `[7, 0]`. Tudi če nova variant enumeracije prvič uvede strukturo, se postavitev sličice za obstoječe variante ne spremeni, dokler se v tej sličici ne uporablja.

Skupina polj strukte ustvari vozlišče le, če je število elementov večje od nič; prazne zbirke, `Option::None` in varianti enumeracije z ničelnim številom ne ustvarijo podatkovnega tovora in ne zapišejo vozlišča. V vozlišču se najprej zapiše stisnjen glavnik `(število polj << 2) | (tovor obstaja << 1) | obstajajo potomci`, nato pa se le, če je ustrezna zastavica enaka 1, zapišeta neničelno število bajtov tovora in bajtov metapodatkov potomcev. Število polj ne vključuje `skip`, vključuje pa polja z ničelnim številom bajtov; dolžina potomcev ne vključuje trenutnega vozlišča.

Naj bo število zapisanih polj `w`, število prebranih polj `r`, dolžina obvezne predpone pa `p`.

- Če je `w < p`, dekodiranje zavrnite.
- Sicer preberite prvih `min(w, r)` polj. To pravilo se neodvisno uporabi za vsako gnezdeno vozlišče.
- Če je `w <= r`, morata tovor in metapodatki potomcev v tem vozlišču natanko porabiti vso razpoložljivo dolžino; preostanim `r - w` poljem se dodelijo privzete vrednosti.
- Če je `w > r`, se neznana polja na koncu preskočijo ob meji vozlišča, notranja vsebina neznanih polj pa se ne razčleni.

To pravilo je mogoče preveriti glede na globino drevesa. Listna vozlišča določijo skupno predpono na podlagi števila polj; tudi če polje zavzame nič bajtov, je mogoče ugotoviti, ali obstaja. Ko starševsko vozlišče prebere glavnik podvozlišča, najprej glede na obe dolžini izreže poddrevo, nato pa ga rekurzivno dekodira znotraj izrezka. Zato starševsko vozlišče ne glede na to, koliko polj na koncu podvozlišče dopolni ali preskoči, naslednje bratsko polje prebere od konca poddrevesa. Vsako obiskano vozlišče se prebere le enkrat, čas za preskok neznanih poddreves pa ni odvisen od njihove velikosti.

Ta zagotovitev zahteva, da je vhodna sličica veljavna in da se obe strani dogovorita za skupno predpono. Sličica ne vsebuje imen polj niti tipov, zato ni mogoče samodejno prepoznati zamenjave polj enake širine niti preveriti notranjega pomena neznanih polj na koncu.

## Preverjanje polj

- Vsak dodatek v bitno zapakiranem polju mora izpolnjevati `base + delta <= 255`, neporabljeni visoki biti zadnjega bajta pa morajo biti nič. Dekodiralec lahko najprej z uporabo širine bitov dokaže, da celotno polje ne bo preseglo meje; sicer preverja posamezne elemente.
- `PFOR` uporablja krožno okno. Naj bo `d = (value - base) mod 256`. Če je `d < 15`, se polbajt neposredno zapiše kot `d`. Preostale vrednosti se zapišejo z oznako `15`, izvorni bajti pa se po vrstnem redu oznak shranijo v lestvico izstopov. Oznake in vnosi v lestvici morajo biti v enoznačni korespondenci.
- Dolžine polj se z oznako `255` shranjujejo v pomožnem polju. Najprej preverite, ali je vsaka pomožna vrednost vsaj `255`, nato pa preverite zgornjo mejo skupne dolžine.
- Pri slovarju nizov se najprej preveri UTF-8 kodiranje vsakega vnosa, nato pa se preverijo podvajanja. Kandidatski vnosi z enako hashtovnico se primerjajo bajt po bajt. Novi identifikatorji se začnejo pri `0` in se povečujejo glede na vrstni red prvega pojava; že videne identifikatorje je mogoče ponoviti. Pri dekodiranju se najprej po vrsticah preveri identifikator, nato se seštejejo bajti te vrstice in preveri zgornja meja, nazadnje pa se potrdi, da so bili uporabljeni vsi vnosi.
- Kodiralec lahko glede na vzorčenje izbere način stiskanja. Dekodiralec veljavnost določa zgolj na podlagi celotnih podatkov ali dokazljivih mej.

## Meje dekodiranja

`decode` in `Buffer::decode` privzeto omejujeta razširjeno dolžino glede na polja; privzeta vrednost je `DEFAULT_LIMIT` (`2^24`). Pri zbirkah se izračuna skupno število elementov v vseh vrsticah istega polja, pri poljih s stalno dolžino pa število elementov po razširitvi; pri nizih se upošteva skupno število bajtov UTF-8 po razširitvi. Stopnja stiskanja ne vpliva na mejo.

`decode_with_limit(raw, max_len)` in `Buffer::decode_with_limit(raw, max_len)` prilagodita mejo le za ta klic. Na 64-bitnih platformah je mogoče določiti `0..=2^30-1`, na 32-bitnih pa največ `2^27-1`; vrednosti zunaj tega območja povzročijo `Error::Len`. Pri kodiranju se privzeta meja de

## Osnovna zasnova

- Deterministični maloendijanski vrstni red: vsa cela in pomična števila se kodirajo v skladu s fiksnim maloendijanskim vrstnim redom in bitno širino, zato je ustvarjeni bajtni tok neodvisen od platformnega vrstnega reda bajtov in širine kazalcev.
- Stolpčno shranjevanje in razčlenjevanje bajtnih ravnin: polja z enakimi imeni se shranjujejo zbirno; cela števila (po odštevanju referenčne vrednosti okvirja) in pomična števila se razčlenijo na ravni učinkovitih bajtov, kar izboljša lokalno korelacijo pri stiskanju z `zlib` in `zstd`.
- Prilagodljivo stolpčno kodiranje: za ravni bajtov se glede na porazdelitev vrednosti izberejo konstante, bitno pakiranje, popravki za izjeme PFOR ali izvirni kanali; za stolpce z nizovi se glede na osnovo izbirajo konstante, slovarji po razredih in izvirni kanali rezov.
- Ločevanje primitivov za vektorje: implementacije, odvisne od arhitekture, so zbrane v enotnem notranjem jedrnem traitu; maloendijanske arhitekture se usmerjajo v pot SIMD, preostale arhitekture in preostale dolžine pa uporabljajo skalarne implementacije.
- Popolna validacija dekodiranja: z determinističnimi pravili preverjanje konca okvirja, standardiziranega LEB128, bijektivnega preslikovanja neničelnih zastavk vozlišč, mej stolpcev, neuporabljenih dopolnilnih bitov na koncu stisnjenih stolpcev, diskriminacijskih vrednosti enumeracij in veljavnosti UTF-8.

## Podrobnosti meritev zmogljivosti

${ ./bench/detail.md }
