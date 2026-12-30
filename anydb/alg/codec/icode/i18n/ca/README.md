# icode

Biblioteca de serialització binària columnar per a Rust i JavaScript.

El costat de Rust no requereix dependència de `serde` i implementa la codificació i descodificació mitjançant el derivat de `icode::Encode` i `icode::Decode`; el costat de JavaScript disposa de la codificació, la descodificació i la generació estàtica de codi a través de [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), i és compatible amb el format de línia del costat de Rust.

El producte utilitza un format de codificació determinista en ordre little-endian, de manera que màquines amb arquitectures i ordres de bytes diferents produeixen el mateix flux de bytes.

En el mateix format de fotograma, després d'afegir al final de l'estructura camps amb valors per defecte, les estructures antiga i nova es poden llegir mútuament. Rust permet prendre en préstec les cadenes de l'entrada mitjançant `&str`.

En actualitzar des d'un format de fotograma antic, primer es llegeixen les dades existents amb el descodificador antic i després es reencodegen amb el codificador nou. Actualitzeu simultàniament tant el costat de Rust com el de JavaScript. Quan coexisteixen formats antics i nous, seleccioneu el descodificador mitjançant un identificador de versió extern; no podeu determinar el format només pel darrer byte.

## Avaluació del rendiment

${ ./bench.md }

## Ús

### Rust

Podeu consultar el codi complet i executable a [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Per als tipus que no implementen `Default`, quan falta informació durant la descodificació, es fa la inicialització mitjançant `#[icode(default = ...)]`.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Es mantenen inalterats l'ordre i els tipus dels camps existents, i només s'afegeixen nous camps al final de l'estructura.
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

// L'atribut a nivell de contenidor `#[icode(default)]` fa que els camps no especificats individualment utilitzin per defecte `Default::default()`.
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
  // 1. Codificació i descodificació bàsiques d'estructures i enumeracions, mitjançant el derivat de `icode::Encode` i `icode::Decode`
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

  // 2. Reutilització de `Buffer` per reduir les allocacions de pila entre crides
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Descodificació per préstec sense còpia de camps de tipus `&'a str`
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Evolució compatible en ambdues direccions dels camps afegits al final d'una estructura, incloses les estructures niuades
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

Descripció de les interfícies i les característiques derivades:

- `encode` / `decode`: punts d'entrada per a una única serialització i deserialització.
- `Buffer`: reutilitza entre crides els búfers interns de columnes i l'estat del codificador per evitar allocacions de memòria repetides.
- `Encode` / `Decode<'a>` / `DecodeOwned`: admeten els traits de codificació i descodificació generats per macros derivades; quan es desactiva la característica predeterminada `derive`, només es compilen les interfícies principals i les implementacions manuals.
- `#[derive(icode::Encode, icode::Decode)]`: admet estructures amb nom, estructures de tupla, estructures unit i enumeracions, així com paràmetres de vida de préstec.

### JavaScript

El costat de JavaScript proporciona codificació i descodificació mitjançant [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); l'exemple complet es troba a [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Ús directe de combinadors per a la codificació i la descodificació per columnes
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

// 2. Evolució compatible en ambdues direccions dels camps afegits al final d'una estructura
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Enumeració d'arrays dispersos (els buits representen variants sense càrrega útil)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Generació, a partir de descripcions numèriques, de mòduls de codificació i descodificació de JS importats segons calgui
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

Descripció dels mòduls de JavaScript:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: separen la codificació i la descodificació en combinadors independents; les càrregues útils d'estructures, tuples i enumeracions es mapegen totes a arrays de posicions i s'optimitzen mitjançant tree shaking del maquetador segons calgui.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: generen mòduls estàtics de codificació i descodificació de JS a partir de descripcions de tipus numèrics, i els produeixen en lots mitjançant l'eina de línia d'ordres `icode2js`.
- La llista completa de tipus, els codis d'error i les instruccions de generació de codi es troben a la [documentació de icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Evolució i compatibilitat de les estructures

Els camps de l'estructura es corresponen per posició. Manteniu inalterats l'ordre, el tipus i el mètode de codificació dels camps ja codificats, i afegiu al final camps amb valors per defecte per poder llegir-los entre versions. Aquesta regla també s'aplica a les estructures imbricades i a les estructures contingudes en col·leccions.

- Quan una estructura nova llegeix dades antigues, només omple les columnes finals que falten amb els valors per defecte. Si una columna declarada com a existent queda truncada, es retorna un error.
- Quan una estructura antiga llegeix dades noves, omet les columnes finals desconegudes i, en reencodegar-les, les descarta. Si cal conservar els camps d'extensió, els ha de tornar a escriure un programa que conegui l'estructura completa.
- Canviar l'ordre de camps del mateix tipus pot alterar silenciosament el significat. Les tuples ordinaris i les càrregues d'enumeració no tenen límits d'estructura independents; quan cal ampliar-los, es poden empaquetar dins d'una estructura. En una enumeració multivariant, si s'afegeix al final una variant que conté una estructura i el recompte de variants noves és zero, les versions antiga i nova es poden llegir en ambdues direccions; però, convertir una enumeració monovariant en una multivariant canvia la disposició de la columna d'etiquetes i no queda inclosa en aquesta regla.
- Manteniu l'unicitat de les claus de la col·lecció. Si, després de llegir-les, claus diferents es fusionen en el mateix valor, `BTreeMap` i `BTreeSet` retornen `Error::DuplicateKey`.

Descripció dels atributs de configuració:

- `#[icode(default)]` (camp): marca un camp nou afegit al final d'una estructura; quan falta, es crida `Default::default()`. Els camps posteriors que no s'ometin també s'han de marcar amb `default` o `skip`.
- `#[icode(default)]` (estructura): activa uniformement `Default::default()` per als camps de l'estructura actual que no estiguin configurats individualment ni estiguin omesos; els tipus dels camps han d'implementar `Default`.
- `#[icode(default = expressió)]`: especifica una expressió d'inicialització per als camps absents. És útil per a tipus que no implementen `Default` o quan cal un valor per defecte diferent de zero. En l'expressió, `Self` fa referència a l'estructura o enumeració original, i `return` només retorna el valor inicial d'aquest camp.
- `#[icode(skip)]`: ignora la codificació i la descodificació d'aquest camp; durant la descodificació, s'omple amb `Default::default()` o, combinat amb `#[icode(skip, default = expressió)]`, amb el valor inicial especificat.
- `#[icode(crate = camí)]`: especifica el camí d'expansió de la macro quan es reexporta `icode` mitjançant un crate envoltant.

Quan falta tot un camp imbricat, l'objecte es construeix segons les regles d'inicialització del camp exterior. Per exemple, en el cas de `EndpointV2` de l'exemple, si es llegeix un endpoint antic existent i falta `port`, s'obté `8080`. Si falta l'endpoint sencer i el camp exterior utilitza `#[icode(default)]`, `EndpointV2::default()` assigna el port a `0`.

## Format de fotograma

Cada valor d'arrel es codifica com un fotograma que conté successivament les dades de les columnes, les metadades de les estructures ordenades prèviament i la longitud total de les metadades escrita en ordre invers de bytes. Tant els enteros de metadades com el recompte d'anomalies de les columnes empaquetades utilitzen LEB128 sense signe de longitud mínima.

Quan no hi ha cap node d'estructura, al final del fotograma encara s'escriu un `0`. Per exemple, `()` es codifica com `[0]` i `7u8` com `[7, 0]`. Encara que una variant d'enumeració nova introduïsqui per primera vegada una estructura, si aquest fotograma no la utilitza, la disposició del fotograma de les variants existents es manté inalterada.

Un grup de columnes d'estructura només emet un node quan el recompte d'elements és superior a zero; les col·leccions buides, `Option::None` i les variants d'enumeració amb recompte zero no generen càrrega útil ni escriuen cap node. El node escriu primer un capçal compacte `(nombre_de_camps << 2) | (té_càrrega << 1) | té_descendents`, i després, només si el bit corresponent és 1, escriu el nombre no nul de bytes de càrrega útil i el nombre no nul de bytes de metadades dels descendents. El nombre de camps exclou `skip` però inclou els camps de zero bytes; la longitud dels descendents no inclou el node actual.

Sigui `w` el nombre de camps escrits, `r` el nombre de camps llegits i `p` la longitud del prefix obligatori.

- Si `w < p`, es rebutja la descodificació.
- En cas contrari, es llegeixen les primeres `min(w, r)` columnes. Aquesta regla s'aplica independentment a cada node imbricat.
- Si `w <= r`, la càrrega útil i les metadades dels descendents d'aquest node han d'esgotar-se exactament; els `r - w` camps restants reben els valors per defecte.
- Si `w > r`, s'ometen les parts finals desconegudes segons els límits del node, sense analitzar el contingut intern de les columnes desconegudes.

Aquesta regla es pot verificar segons l'altura de l'arbre. Els nodes fulla determinen el prefix comú a partir del nombre de camps; fins i tot si una columna ocupa zero bytes, es pot determinar si és present. Després de llegir el capçal del node fill, el node parell talla primer el subarbre segons les dues longituds i després el descodifica recursivament dins del tall. Per tant, independentment de quantes columnes finals completi o ometi el node fill, el node parell llegeix la columna germà següent des del final del subarbre. Cada node visitat es llegeix una sola vegada, i el temps necessari per ometre un subarbre desconegut no depèn de la seva mida.

Aquesta garantia requereix que el fotograma d'entrada sigui vàlid i que ambdues parts hagin acordat un prefix comú. Els fotogrames no inclouen noms de camps ni tipus, de manera que no es pot detectar automàticament el canvi d'ordre de camps de la mateixa amplada ni validar la semàntica interna de les columnes finals desconegudes.

## Validació de columnes

- Cada increment d'una columna empaquetada per bits ha de satisfer `base + delta <= 255`, i els bits no utilitzats del byte final han de ser zero. El descodificador pot comprovar primer, mitjançant l'amplada de bit, que tota la columna no desbordi; en cas contrari, ho comprova element per element.
- `PFOR` utilitza una finestra circular. Sigui `d = (value - base) mod 256`. Si `d < 15`, el nibble s'ha d'escriure directament com `d`. Els valors restants s'escriuen amb l'etiqueta `15`, i els bytes originals s'emmagatzemen en la taula d'escapament segons l'ordre de les etiquetes. Les etiquetes i els elements de la taula han de correspondre's un a un.
- Les columnes de longitud emmagatzemen la longitud en una columna auxiliar amb l'etiqueta `255`. Primer es comprova que cada valor auxiliar sigui almenys `255` i, després, es comprova el límit superior de la longitud total.
- El diccionari de cadenes primer valida la codificació UTF-8 de cada entrada i després comprova les duplicacions. Les entrades candidates amb el mateix hash es comparen byte per byte. Els identificadors nous comencen a `0` i augmenten segons l'ordre de la primera aparició; els identificadors ja existents es poden reutilitzar. Durant la descodificació, es comprova primer l'identificador de cada fila, després s'acumula el nombre de bytes d'aquesta fila i es comprova el límit, i finalment es confirma que s'hagin utilitzat totes les entrades.
- El codificador pot triar el mètode de compressió segons les mostres. El descodificador només determina la validesa basant-se en les dades completes o en límits que es puguin demostrar.

## Límits de descodificació

`decode` i `Buffer::decode` expandeixen per defecte la longitud segons els límits per columna, amb un valor per defecte de `DEFAULT_LIMIT` (`2^24`). Per a les col·leccions, el càlcul es basa en el nombre total d'elements de totes les files de la mateixa columna; per als arrays de longitud fixa, es basa en el nombre d'elements després de l'expansió; i per a les cadenes, es basa en el nombre total de bytes UTF-8 després de l'expansió. La taxa de compressió no afecta els límits.

`decode_with_limit(raw, max_len)` i `Buffer::decode_with_limit(raw, max_len)` només ajusten aquesta invocació. En plataformes de 64 bits es pot especificar un valor entre `0..=2^30-1`; en plataformes de 32 bits, el màxim és `2^27-1`. Si el valor queda fora d'aquest interval, es retorna `Error::Len`. Durant la codificació no s'aplica el límit de descodificació per defecte. En processar grans volums de dades, cal establir un límit suficient al costat de lectura o codificar-les per lots. El límit només restringeix les columnes efectivament descodificades del fotograma. Els valors per

## Disseny principal

- Ordre little-endian determinista: tots els enters i els nombres en flotant es codifiquen segons un ordre little-endian fix i un ample de bit determinat; el flux de bytes resultant no depèn de l'ordre de bytes ni de l'amplada dels punters de la plataforma.
- Emmagatzematge per columnes i divisió en plans de bytes: els camps amb el mateix nom s'agrupen de manera contigua; els enters (després de restar-ne el valor de referència del marc) i els nombres en flotant es divideixen en plans de bytes vàlids per millorar la correlació local amb `zlib` i `zstd`.
- Codificació adaptativa per columnes: els plans de bytes seleccionen, segons la distribució dels valors, entre constants, codificació per amplada de bit, solucions d'excepcions `PFOR` o canals bruts; les columnes de cadenes alternen entre constants, diccionaris per rangs i canals de talls bruts segons la cardinalitat.
- Aïllament de les primitives vectorials: les implementacions vectorials dependents de l'arquitectura es concentren en un trait intern unificat; les arquitectures little-endian es dirigeixen a les vies SIMD, mentre que la resta d'arquitectures i les longituds residuals recorren a implementacions escalars.
- Verificació de completitud de descodificació: es verifiquen, segons regles deterministes, el peu de marc, el LEB128 canònic, la bijectivitat de les bandes no nul·les dels nodes, els límits de columna, els bits de farciment zero no utilitzats al final de la columna compressa, els valors discriminants d'enumeració i la validesa de UTF-8.

## Detalls de l'avaluació del rendiment

${ ./bench/detail.md }
