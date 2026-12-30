# icode

O bibliotecă de serializare binară columnară pentru Rust și JavaScript.

Partea Rust nu necesită dependența `serde`; implementarea de codificare/decodificare se realizează prin derivarea `icode::Encode` și `icode::Decode`. Partea JavaScript oferă codificare/decodificare și generare statică de cod prin [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), fiind interoperabilă cu formatul de linie al părții Rust.

Produsul folosește un format de codificare determinist little-endian, generând un flux de biți identic pe mașini cu arhitecturi și ordini de biți diferite.

În același format de cadru, după adăugarea unui câmp cu valoare implicită la finalul structurii, structurile noi și cele vechi pot fi citite reciproc. Rust permite împrumutarea șirurilor din intrare prin `&str`.

La miglarea de la un format de cadru vechi, se citește mai întâi datele existente cu decodorul vechi, apoi se recodează cu encoderul nou. Capetele Rust și JavaScript trebuie actualizate simultan. Când coexistă formatul vechi și cel nou, decodorul se alege printr-un identificator de versiune extern; formatul nu se poate determina doar în funcție de ultimul octet.

## Evaluarea performanței

${ ./bench.md }

## Utilizare

### Rust

Codul complet, gata de rulare, este disponibil în [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Pentru tipurile care nu implementează Default, lipsa datelor la decodare este tratată prin inițializarea cu `#[icode(default = ...)]`.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Se păstrează ordinea și tipurile câmpurilor existente; noile câmpuri se adaugă doar la finalul structurii.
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

// `#[icode(default)]` la nivel de container face ca, pentru câmpurile nespecificate, să se utilizeze implicit `Default::default()`.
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
  // 1. Codificare/decodificare de bază pentru structuri și enumuri, prin derivarea `icode::Encode` și `icode::Decode`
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

  // 2. Reutilizarea Buffer-ului pentru a reduce alocările de heap între apeluri
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Decodarea prin împrumut fără copiere a câmpurilor de tip `&'a str`
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Evoluția bidirecțională a câmpurilor adăugate la finalul structurilor (inclusiv structuri imbricate)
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

Descrierea interfețelor și a caracteristicilor derivate:

- `encode` / `decode`: puncte de intrare pentru o singură serializare și, respectiv, deserializare.
- `Buffer`: reutilizează pe parcursul mai multor apeluri buffer-ul intern de coloane și starea codificatorului, evitând alocările repetate de memorie.
- `Encode` / `Decode<'a>` / `DecodeOwned`: suportă trait-urile de codificare/decodificare generate prin macro-uri derivate; când caracteristica implicită `derive` este dezactivată, se compilează doar interfețele de bază și implementările manuale.
- `#[derive(icode::Encode, icode::Decode)]`: suportă structuri numite, structuri tuplu, structuri unit și enumuri, precum și parametri de viață pentru împrumut.

### JavaScript

Partea JavaScript oferă codificare/decodificare prin [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); un exemplu complet se găsește în [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Utilizarea directă a combinatorilor pentru codificare și decodificare columnară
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

// 2. Evoluție bidirecțională compatibilă a câmpurilor adăugate la finalul structurilor
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Enumuri cu tablouri rare (golurile reprezintă variante fără payload)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Generarea, pe baza descrierilor numerice, a modulelor JS de codificare/decodificare importate la cerere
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

Descrierea modulelor JavaScript:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: codificarea și decodificarea sunt separate în combinatori independenți; structurile, tuplurile și payload-urile enumurilor sunt mapate ca tablouri poziționale, optimizate la cerere prin tree-shaking cu ajutorul unui packager.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: generează module JS statice de codificare/decodificare pe baza descrierilor de tip numerice, fiind exportate în masă prin comanda `icode2js`.
- Lista completă a tipurilor, codurile de eroare și instrucțiunile de generare a codului se găsesc în [documentația icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Evoluția și compatibilitatea structurilor

Structurile înlțuiesc câmpurile pe poziție. Păstrând nemodificate ordinea, tipul și modul de codare ale câmpurilor deja codificate, adăugarea de câmpuri cu valori implicite la final permite citirea între versiuni. Această regulă se aplică și structurilor imbricate, precum și structurilor din colecții.

- Când o structură nouă citește date vechi, se completează cu valori implicite doar coloanele de coadă lipsă. Dacă o coloană declarată ca existentă este trunchiată, se returnează o eroare.
- O structură veche care citește date noi va ignora coloanele de coadă necunoscute, iar la recodificare le va elimina. Când este necesară păstrarea câmpurilor extinse, programul care cunoaște structura completă trebuie să le rescrie.
- Schimbarea ordinii a două câmpuri de același tip poate modifica în mod silențios semnificația. Tuplurile simple și încărcăturile de enumerări nu au granițe de structură independente; pentru extindere se poate utiliza o structură de înfășurare. O enumerare cu mai multe variante poate fi citită bidirecțional între versiuni dacă varianta nouă (care conține o structură) este adăugată la final și numărarea instanțelor variantei noi este zero. Extinderea unei enumerări cu o singură variantă în una cu mai multe variante modifică layout-ul coloanei de etichete și nu este acoperită de această regulă.
- Se menține unicitatea cheilor în colecții. Dacă, după citire, chei distincte sunt îmbinate într-o aceeași valoare, `BTreeMap` și `BTreeSet` returnează `Error::DuplicateKey`.

Descrierea atributelor de configurare:

- `#[icode(default)]` (câmp): marchează un câmp nou adăugat la finalul structurii; în caz de lipsă, se apelează `Default::default()`. Câmpurile ulterioare care nu sunt omise trebuie, de asemenea, să fie marcate cu `default` sau `skip`.
- `#[icode(default)]` (structură): activează `Default::default()` pentru toate câmpurile din structura curentă care nu au o configurare separată și nu sunt omise; tipurile câmpurilor trebuie să implementeze `Default`.
- `#[icode(default = expresie)]`: specifică o expresie de inițializare pentru câmpurile lipsă, utilă pentru tipuri care nu implementează `Default` sau pentru scenarii care necesită valori implicite nule. `Self` din expresie se referă la structura sau enumerația originală, iar `return` returnează doar valoarea inițială a acelui câmp.
- `#[icode(skip)]`: ignoră codificarea și decodificarea acestui câmp; la decodare, acesta este completat cu `Default::default()` sau, combinat cu `#[icode(skip, default = expresie)]`, cu valoarea specificată.
- `#[icode(crate = cale)]`: specifică calea de expansiune a macro-ului atunci când `icode` este reexportat printr-un crate de tip wrapper.

Când un câmp imbricat este lipsă în totalitate, obiectul este construit conform regulilor de inițializare ale câmpului exterior. Luând ca exemplu `EndpointV2` din exemplificare, citirea unui vechi endpoint existent în care lipsește `port` va produce `8080`. Dacă întregul endpoint este lipsă și câmpul exterior folosește `#[icode(default)]`, `EndpointV2::default()` derivat va seta portul la `0`.

## Format de cadru

Fiecare valoare rădăcină este codificată într-un cadru, stocând pe rând: datele coloanelor, metadatele structurilor în preordine și lungimea totală a metadatelor, scrisă invers pe octeți. Integerele de metadate și numărarea excepțiilor din coloanele impachetate folosesc LEB128 fără semn, în forma cea mai scurtă.

Când nu există noduri de structură, la finalul cadrului se scrie totuși un `0`. De exemplu, `()` se codifică `[0]`, iar `7u8` se codifică `[7, 0]`. Chiar dacă o variantă nouă de enumerare introduce pentru prima dată o structură, atâta timp cât acest cadru nu o folosește, layout-ul cadrului pentru variantele existente rămâne neschimbat.

Grupurile de coloane ale structurii emit noduri doar când numărul de elemente este mai mare decât zero; colecțiile goale, `Option::None` și variantele de enumerare cu numărare zero nu produc payload și nu scriu noduri. Nodul scrie mai întâi antetul compact `(număr_câmpuri << 2) | (are_payload << 1) | are_descendenți`, apoi, doar dacă flagul corespunzător este 1, scrie numărul de octeți ai payloadului nenul și numărul de octeți ai metadatelor descendenților nenul. Numărul de câmpuri exclude `skip`, dar include câmpurile cu zero octeți; lungimea descendenților nu include nodul curent.

Fie `w` numărul de câmpuri scrise, `r` numărul de câmpuri citite, iar `p` lungimea prefixului obligatoriu.

- Dacă `w < p`, decodificarea este respinsă.
- În caz contrar, se citesc primele `min(w, r)` coloane. Fiecare nod imbricat aplică independent această regulă.
- Dacă `w <= r`, payload-ul și metadatele descendenților din acest nod trebuie să fie exact epuizate, iar cele `r - w` câmpuri rămase folosesc valori implicite.
- Dacă `w > r`, coada necunoscută se sare pe baza granițelor de nod, fără a se analiza conținutul intern al coloanelor necunoscute.

Această regulă poate fi verificată în funcție de înălțimea arborelui. Un nod frunză determină prefixul comun prin numărul de câmpuri; poate fi stabilit dacă acesta există chiar dacă coloana ocupă zero octeți. După ce nodul părinte citește antetul nodului copil, taie mai întâi subarborele în funcție de cele două lungimi, apoi decodează recursiv în interiorul fragmentului. Astfel, indiferent de câte coloane de coadă a completat sau sărit nodul copil, nodul părinte citește următoarea coloană frate din punctul final al subarborelui. Fiecare nod vizitat este citit o singură dată, iar timpul necesar săriturii unui subarbor necunoscut este independent de mărimea subarborelui.

Această garanție presupune că cadrul de intrare este valid și că ambele părți au convenit un prefix comun. Cadru nu conține numele și tipurile câmpurilor, deci nu poate identifica automat permuția câmpurilor de aceeași lățime și nu poate verifica semantica internă a coloanelor de coadă necunoscute.

## Validare a coloanelor

- Fiecare increment al unei coloane impachetate pe biți trebuie să satisfacă `base + delta <= 255`, iar biții superioari neutilizați din ultimul octet trebuie să fie zero. Decodorul poate demonstra mai întâi, pe baza lățimii pe biți, că coloana nu depășește limita, altfel verifică element cu element.
- `PFOR` folosește o fereastră circulară. Fie `d = (value - base) mod 256`. Când `d < 15`, semioctetul trebuie să conțină direct `d`. Celelalte valori scriu marcajul `15`, iar octetul original este stocat în tabelul de evadare, în ordinea marcajelor. Marcajele și intrările din tabel trebuie să corespundă biunivoc.
- Coloana de lungime marchează lungimile stocate în coloana auxiliară cu valoarea `255`. Se verifică mai întâi că fiecare valoare auxiliară este cel puțin `255`, apoi se verifică limita superioară a lungimii totale.
- Dicționarul de șiruri validează mai întâi codificarea UTF-8 a fiecărei intrări, apoi verifică duplicarea. Intrările candidate cu aceeași sumă de control se compară octet cu octet. Numerele noi cresc de la `0`, în ordinea apariției primului exemplu; numerele deja văzute pot fi repetate. La decodificare, pentru fiecare rând se verifică mai întâi numărul, apoi se acumulează numărul de octeți ai rândului și se verifică limita, iar la final se confirmă că toate intrările au fost utilizate.
- Encoderul poate alege metoda de compresie pe baza unui eșantion. Decodorul stabilește validitatea exclusiv pe baza datelor complete sau a limitelor demonstrabile.

## Limite de decodificare

`decode` și `Buffer::decode` limitează implicit lungimea de dezvoltare per coloană, valoarea implicită fiind `DEFAULT_LIMIT` (`2^24`). Colecțiile se calculează după numărul total de elemente din toate rândurile aceleiași coloane, array-urile de lungime fixă după numărul de elemente după dezvoltare, iar șirurile de caractere după numărul total de octeți UTF-8 după dezvoltare. Raportul de compresie nu afectează limita.

`decode_with_limit(raw, max_len)` și `Buffer::decode_with_limit(raw, max_len)` ajustează doar apelul curent. Pe platformele de 64 de biți se poate specifica `0..=2^30-1`, pe cele de 32 de biți maximul este `2^27-1`; o valoare în afara intervalului returnează `Error::Len`. La codificare nu se aplică limita implicită de decodificare. La procesarea unor loturi mari, trebuie stabilită o limită suficientă la capătul de citire sau se codifică pe loturi. Limita restricționează doar coloanele efectiv decodificate din cadru. Valorile implicite pentru câmpurile lipsă sunt construite de codul local, iar apelantul trebuie să controleze separat costul lor și consumul total de memorie al rezultatului.

## Designul de bază

- Little-endian determinist: toate numerele întregi și în virgulă mobilă sunt codificate într-o ordine little-endian fixă și cu lățimi de biți standardizate, rezultând un flux de biți independent de ordinea de biți și de lățimea pointerilor platformei.
- Stocare columnară și divizarea în planuri de biți: câmpurile cu același nume sunt grupate continuu; numerele întregi (după scăderea valorii de referință a cadrului) și numerele în virgulă mobilă sunt împărțite în planuri de biți eficienți, îmbunătățind corelația locală pentru `zlib` și `zstd`.
- Codificare columnară adaptivă: planurile de biți selectează, în funcție de distribuția valorilor, între valori constante, codificare cu lățime de biți variabilă, corecții de excepții `PFOR` sau canale brute; coloanele de șiruri alternează între valori constante, dicționare pe intervale și canale brute de tip slice, în funcție de cardinalitate.
- Izolarea primitivelor vectoriale: implementările vectoriale specifice arhitecturii sunt centralizate într-un trait intern unificat; arhitecturile little-endian sunt direcționate către căile SIMD, în timp ce restul arhitecturilor și lungimile reziduale revin la implementări scalare.
- Validarea exhaustivă a decodificării: verificare conformă cu reguli deterministice a cozii cadrului, LEB128 normat, bijectia flagurilor nenule ale nodurilor, granițele coloanelor, biții de completare zero neutilizați din coada coloanelor compresate, valorile discriminante ale enumerărilor și validitatea UTF-8.

## Detalii privind evaluarea performanței

${ ./bench/detail.md }
