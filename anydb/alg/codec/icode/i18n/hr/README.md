# icode

Knjižnica za stupčanu binarnu serializaciju za Rust i JavaScript.

Na Rust strani nije potrebna ovisnost o `serde`; kodiranje i dekodiranje izvode se izvođenjem `icode::Encode` i `icode::Decode`. Na JavaScript strani [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) osigurava kodiranje, dekodiranje i statičko generiranje koda, uz međusobnu kompatibilnost linije s Rust stronom.

Izlaz koristi deterministički format kodiranja s malim krajem, pa na strojevima različitih arhitektura i redoslijeda bajtova generira se isti niz bajtova.

U istom formatu okvira, nakon što se na kraj strukture dodaju polja s početnim vrijednostima, stare i nove strukture mogu međusobno čitati podatke. Rust podržava pozajmljivanje nizova znakova iz ulaza pomoću `&str`.

Kod nadogradnje sa starijeg formata okvira, prvo se postojeći podaci očitaju starym dekodiranjem, a zatim ponovno kodiraju novim kodiranjem. Sinhrono ažurirajte obje strane – Rust i JavaScript. Kada stari i novi formati koeksistiraju, koristite vanjski identifikator verzije za odabir dekodera; format se ne može odrediti isključivo prema zadnjem bajtu.

## Procjena performansi

${ ./bench.md }

## Upotreba

### Rust

Kompletan radiv kod nalazi se u [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Za tipove koji ne implementiraju Default, nedostajuće vrijednosti pri dekodiranju inicijiraju se pomoću `#[icode(default = ...)]`.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Očuvati redoslijed i tipove postojećih polja, a nova polja dodavati samo na kraj strukture.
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

// `#[icode(default)]` na razini kontejnera primjenjuje `Default::default()` na polja za koja nije navedena zasebna vrijednost.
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
  // 1. Osnovno kodiranje i dekodiranje struktura i enumeracija izvođenjem `icode::Encode` i `icode::Decode`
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

  // 2. Ponovna upotreba Buffera radi smanjenja alokacija na hrpi između poziva
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Dekodiranje polja `&'a str` bez kopiranja, samo posudbom
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Dvosmjerna kompatibilnost evolucije polja na kraju strukture, uključujući ugniježđene strukture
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

Objašnjenje sučelja i značajki izvođenja:

- `encode` / `decode`: ulazne točke za jednokratnu serializaciju i deserializaciju.
- `Buffer`: ponovna upotreba unutarnjih stupčanih predmemorija i stanja kodera između poziva, izbjegavajući ponovljene alokacije memorije.
- `Encode` / `Decode<'a>` / `DecodeOwned`: traitovi za kodiranje i dekodiranje koje izvodite putem izvodnih makronaredbi; kada je značajka `derive` onemogućena, kompiliraju se samo osnovna sučelja i ručne implementacije.
- `#[derive(icode::Encode, icode::Decode)]`: podržane su imenovane strukture, tupl-strukture, unit-strukture i enumeracije, kao i parametri životnog vijeka za posudbu.

### JavaScript

Na JavaScript strani kodiranje i dekodiranje osigurava [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), a potpuni primjer nalazi se u [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Izravna upotreba kompozitora za stupčano kodiranje i dekodiranje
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

// 2. Dvosmjerna kompatibilnost evolucije polja na kraju strukture
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Enumeracije rijetkih nizova (praznine predstavljaju varijante bez korisnog opterećenja)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Generiranje JS modulâ za kodiranje i dekodiranje prema zahtjevu na temelju numeričkih opisa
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

Objašnjenje JavaScript modulâ:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: kodiranje i dekodiranje odvojeni su u zasebne kompozitore; strukture, tuplove i korisna opterećenja enumeracija preslikavaju se u nizove po položajima, uz optimizaciju uklanjaanja nepotrebnog koda prema zahtjevu uz pomoć pakera.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: statički JS moduli za kodiranje i dekodiranje generiraju se na temelju opisa numeričkih tipova, a zatim se masovno izvoze pomoću naredbenog retka `icode2js`.
- Potpuni popis tipova, kodovi pogrešaka i upute za generiranje koda nalaze se u [dokumentaciji icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Evolucija i kompatibilnost struktura

Strukture podudaraju polja prema poziciji. Zadržavanjem poretka, tipova i načina kodiranja već kodiranih polja nepromijenjenima, dodavanjem polja s početnim vrijednostima na kraj omogućuje čitanje između verzija. Ovo pravilo vrijedi i za ugrađene strukture i za strukture unutar kolekcija.

- Kada nova struktura čita stare podatke, za nedostajuće repne stupce ispuni se samo početna vrijednost. Ako je deklarirani stupac odsječen, vraća se pogreška.
- Kada stara struktura čita nove podatke, preskače nepoznate repne stupce, a pri ponovnom kodiranju ti se stupci odbacuju. Kada treba zadržati proširena polja, program koji pozna potpunu strukturu treba ih zapisati natrag.
- Zamjena poretka polja istog tipa može tiho promijeniti značenje. Obični tuple i opterećenja enuma nemaju neovisnu granicu strukture; kad je potrebna ekstenzija, omotajte ih u strukturu. Kod enuma s više varijanti, dodavanje varijante koja sadrži strukturu na kraj, s brojačem novih varijanti nula, omogućuje dvosmjerno čitanje između starih i novih verzija; proširenje enuma s jednom varijantom u enum s više varijanti mijenja raspored stupca oznaka i nije obuhvaćeno ovim popisom.
- Očuvajte jedinstvenost ključeva kolekcija. Ako se nakon čitanja različiti ključevi spreme u istu vrijednost, `BTreeMap` i `BTreeSet` vraćaju `Error::DuplicateKey`.

Objašnjenje konfiguracijskih atributa:

- `#[icode(default)]` (polje): označava novo polje dodano na kraj strukture; ako nedostaje, poziva se `Default::default()`. Sva polja nakon ovog atributa koja se ne preskaču također moraju biti označena s `default` ili `skip`.
- `#[icode(default)]` (struktura): za sve polja u trenutnoj strukturi koja nisu zasebno konfigurirana i ne preskaču se omogućuje `Default::default()`. Tipovi tih polja moraju implementirati `Default`.
- `#[icode(default = izraz)]`: Navodi se izraz za inicializaciju nedostajućeg polja, primjenjivo na tipove koji ne implementiraju `Default` ili situacije koje zahtijevaju neničnu početnu vrijednost. U izrazu `Self` označava izvornu strukturu ili enum, a `return` vraća samo početnu vrijednost tog polja.
- `#[icode(skip)]`: zanemaruje kodiranje i dekodiranje tog polja; pri dekodiranju ono se popunjava pozivom `Default::default()` ili, u kombinaciji s `#[icode(skip, default = izraz)]`, zadanim početnim vrijednostima.
- `#[icode(crate = putanja)]`: pri ponovnom izvoženju `icode` putem omotavajućeg cratea zadaje putanju za proširenje makronaredbe.

Kada cijelo ugrađeno polje nedostaje, objekt se konstruira prema pravilima inicializacije vanjskog polja. U primjeru s `EndpointV2`, čitanje postojećeg starog kraja bez `port` daje `8080`. Ako cijeli kraj nedostaje a vanjsko polje koristi `#[icode(default)]`, izvedeni `EndpointV2::default()` postavlja port na `0`.

## Format okvira

Svaka korenska vrijednost kodira se kao okvir, uzastopno sadržeći: podatke stupaca, metapodatke struktura u pre-redoslijedu, i ukupnu duljinu metapodataka upisanu u obrnutom bajtnom redoslijedu. Cjelobrojne vrijednosti metapodataka i brojači anomalija u pakiranim stupcima koriste najkraći bezpredznačni LEB128.

Kad nema čvorova struktura, na kraju okvira i dalje se upisuje `0`. Primjerice, `()` kodira se kao `[0]`, a `7u8` kao `[7, 0]`. Čak i ako nova varijanta enuma prvi put uvodi strukturu, sve dok taj okvir ne koristi strukturu, raspored okvira postojećih varijanti ostaje nepromijenjen.

Skupovi stupaca struktura emitiraju čvorove samo kad je broj elemenata veći od nule; prazne kolekcije, `Option::None` i varijante enuma s brojačem nule ne proizvode opterećenje niti se upisuje čvor. Čvor prvo upisuje kompaktan zaglavlje `(broj_polja << 2) | (ima_opterećenje << 1) | ima_potomaka`, zatim piše nenuleni broj bajtova opterećenja i nenuleni broj bajtova metapodataka potomaka samo kad je odgovarajuća zastavica 1. Broj polja isključuje `skip` i uključuje polja nula bajtova; duljina potomaka ne uključuje trenutačni čvor.

Neka je `w` broj upisanih polja, `r` broj očitanih polja, a `p` duljina obaveznog prefiksa.

- Ako je `w < p`, dekodiranje se odbija.
- Inače, očituju se prvi `min(w, r)` stupaca. Svaki ugrađeni čvor primjenjuje ovo pravilo neovisno.
- Ako je `w <= r`, opterećenje i metapodaci potomaka unutar ovog čvora moraju biti točno iscrpljeni, a preostalih `r - w` polja koriste početne vrijednosti.
- Ako je `w > r`, nepoznat rep preskače se na granicama čvorova, bez parsiranja unutarnjeg sadržaja nepoznatih stupaca.

Ovo pravilo može se provjeriti prema visini stabla. Listovi određuju zajednički prefiks prema broju polja; čak i ako stupac zauzima nula bajtova, može se utvrditi postoji li. Nakon što roditeljski čvor očitava zaglavlje djetinskog čvora, prvo izdvaja potstablo prema dvije duljine, zatim rekurzivno dekodira unutar isječka. Stoga, bez obzira koliko repnih stupaca potomak popuni ili preskoči, roditelj čita sljedeći sestrinski stupac s kraja potstabla. Svaki posjećeni čvor očita se samo jednom, a vrijeme za preskakanje nepoznatog potstabla neovisno je o njegovoj veličini.

Ovo jamčenje zahtijeva da je ulazni okvir valjan i da obje strane dogovore zajednički prefiks. Okvir ne nosi nazive polja ni tipove, pa ne može automatski prepoznati zamjenu poretka polja iste širine, niti provjeriti unutarnju semantiku nepoznatih repnih stupaca.

## Validacija stupaca

- Svaka inkrementalna vrijednost u bitno pakiranom stupcu mora zadovoljiti `base + delta <= 255`, a nekorišteni visoki bitovi u zadnjem bajtu moraju biti nula. Dekoder može prvo na temelju širine bitova dokazati da cijeli stupac neće prijeći granicu; inače provjerava stavku po stavku.
- `PFOR` koristi kružni prozor. Neka je `d = (value - base) mod 256`. Kada je `d < 15`, nibble mora direktno upisati `d`. Ostale vrijednosti upisuju oznaku `15`, a izvorni bajtovi spremaju se u tablicu bijega po redoslijedu oznaka. Oznake i stavke tablice moraju biti u odnosu jedan-na-jedan.
- Stupci duljine koriste `255` kao oznaku za spremanje duljine u pomoćnom stupcu. Prvo provjerite da je svaka pomoćna vrijednost barem `255`, zatim provjerite gornju granicu ukupne duljine.
- Rječnik nizova znakova prvo validira UTF-8 kodiranje svake stavke, zatim provjerava duplikate. Kandidatne stavke s istim hešom upoređuju se bajt po bajt. Novi indeksi počinju od `0` i rastu po redoslijedu prve pojave; već viđeni indeksi mogu se ponavljati. Pri dekodiranju se po retku prvo provjerava indeks, zatim se akumulira broj bajtova tog retka i provjerava granica, na kraju se potvrđuje da su sve stavke korištene.
- Kodiratelj može na temelju uzorkovanja odabrati način kompresije. Dekoder određuje valjanost isključivo na temelju potpunih podataka ili dokazljivih granica.

## Granice dekodiranja

`decode` i `Buffer::decode` po zadanoj postavci ograničavaju proširenu duljinu po stupcu, s zadanom vrijednošću `DEFAULT_LIMIT` (`2^24`). Kolekcije se izračunavaju po ukupnom broju elemenata kroz sve retke istog stupca, nizovi fiksne veličine po broju proširenih elemenata, a nizovi znakova po ukupnom broju proširenih UTF-8 bajtova. Omjer kompresije ne utječe na ograničenje.

`decode_with_limit(raw, max_len)` i `Buffer::decode_with_limit(raw, max_len)` prilagode samo trenutni poziv. Na 64-bitnim platformama može se specificirati `0..=2^30-1`, na 32-bitnim platformama maksimum je `2^27-1`; izvan raspona vraća se `Error::Len`. Pri kodiranju se ne primjenjuje zadana granica dekodiranja. Pri obradi velikih zaprema podataka, na čitajućoj strani treba postaviti dovoljnu granicu ili kodirati u serijama. Granica ograničava samo stupce koji se zapravo dekodiraju u okviru. Početne vrijednosti nedostajućih polja konstruira lokalni kod; pozivač treba zasebno kontrolirati njihov trošak i ukupnu upotrebu memorije rezultata.

## Osnovni dizajn

- Deterministički mali kraj: svi cijeli i pomični brojevi kodiraju se prema fiksnom redoslijedu malog kraja i širini bita, pa generirani niz bajtova ne ovisi o redoslijedu bajtova ni širini pokazivača platforme.
- Stupčani spremišta i razdvajanje ravnina bajtova: polja s istim imenom pohranjuju se neprekidno zajedno, dok se cijeli brojevi (nakon oduzimanja referentne vrijednosti okvira) i pomični brojevi razdvajaju prema ravninama učinkovitih bajtova, čime se poboljšava lokalna korelacija za `zlib` i `zstd`.
- Adaptivno kodiranje stupaca: za ravnine bajtova odabire se konstanta, pakiranje određene širine bita, `PFOR` s ispravcima za iznimke ili izvorni kanal, ovisno o raspodjeli vrijednosti; za stupce nizova odabire se konstanta, razvrstani rječnik ili izvorni odsječak, ovisno o bazi.
- Izolacija vektorskih primitiva: implementacije vektora ovisne o arhitekturi svedene su na jedinstveni unutarnji jezgreni trait; arhitekture s malim krajem upućuju se na SIMD putanje, dok se ostale arhitekture i ostaci duljine vraćaju na skalarne implementacije.
- Kompletna validacija dekodiranja: Prema determinističkim pravilima provjerava se rep okvira, kanonični LEB128, bijekcija nenulih zastavica čvorova, granice stupaca, zadnji neiskorišteni bitovi dopune nulama u komprimiranim stupcima, diskriminatorne vrijednosti enuma i valjnost UTF-8.

## Detalji procjene performansi

${ ./bench/detail.md }
