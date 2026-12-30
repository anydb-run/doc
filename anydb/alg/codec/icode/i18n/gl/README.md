# icode

Biblioteca de serialización binaria columnar para Rust e JavaScript.

No lado de Rust non se require depender de `serde`; a implementación de codificación e decodificación realízase mediante a derivación de `icode::Encode` e `icode::Decode`. No lado de JavaScript, [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) proporciona a codificación, a decodificación e a xeración de código estático, sendo compatible co formato de liña do lado de Rust.

O produto emprega un formato de codificación determinista en orde little-endian, polo que máquinas con distintas arquitecturas e orde de bytes xeran o mesmo fluxo de bytes.

No mesmo formato de fotograma, engadidos campos con valores predeterminados ao final dunha estrutura, as estruturas nova e antiga poden lerse mutuamente. Rust permite tomar prestadas as cadeas de texto da entrada mediante `&str`.

Ao actualizar desde un formato de fotograma antigo, primeiro lé

## Avaliación de rendemento

${ ./bench.md }

## Uso

### Rust

O código completo e executábel está dispoñible en [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Para os tipos que non implementan Default, cando falta información na decodificación utilízase `#[icode(default = ...)]` para inicializalos.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Mantense a orde e o tipo orixinais dos campos, engadindo novos campos unicamente ao final da estrutura.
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

// `#[icode(default)]` a nivel de contedor fai que os campos non especificados individualmente empreguen por defecto Default::default().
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
  // 1. Codificación e decodificación básicas de estruturas e enumeracións, derivando `icode::Encode` e `icode::Decode`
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

  // 2. Reutilización de Buffer para reducir as asignacións de montón entre chamadas
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Decodificación mediante préstamo sen copia de campos `&'a str`
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Evolución bidireccionalmente compatible dos campos situados ao final dunha estrutura (incluídas estruturas anidadas)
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

Descrición das interfaces e características derivadas:

- `encode` / `decode`: puntos de entrada para unha única serialización e deserialización.
- `Buffer`: reutiliza entre chamadas o búfer columnar interno e o estado do codificador, evitando asignacións de memoria repetidas.
- `Encode` / `Decode<'a>` / `DecodeOwned`: soportan os traits de codificación e decodificación xerados mediante macros de derivación; cando se desactiva a característica `derive` por defecto, só se compilan as interfaces principais e as implementacións manuais.
- `#[derive(icode::Encode, icode::Decode)]`: soporta estruturas con nome, estruturas de tupla, estruturas unitarias e enumeracións, así como parámetros de vida útil para préstamos.

### JavaScript

No lado de JavaScript, a codificación e a decodificación fórnanse mediante [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); o exemplo completo atópase en [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Emprego directo de combinadores para a codificación e decodificación columnar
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

// 2. Evolución bidireccionalmente compatible dos campos situados ao final dunha estrutura
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Enumeracións mediante arrays dispersos (as variantes sen carga útil represéntanse como ocos)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Xeración, a partir de descricións numéricas, de módulos JS de codificación e decodificación importados segundo sexa necesario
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

Descrición dos módulos de JavaScript:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: a codificación e a decodificación divídense en combinadores independentes; tanto as estruturas e tuplas como as cargas útiles das enumeracións mapeánse a arrays posicionais, optimizándose segundo sexa necesario mediante tree-shaking con empaquetadores.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: xeran módulos estáticos de codificación e decodificación de JS a partir de descricións de tipos numéricos, e `icode2js` prodúceos por lotes desde a liña de comandos.
- A lista completa de tipos, os códigos de erro e as instrucións de xeración de código atópanse na [documentación de icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Evolución e compatibilidade das estruturas

As estruturas emparellan os campos segundo a súa posición. Mantendo inalterados a orde, o tipo e a codificación dos campos xa codificados, abonda con engadir ao final campos con valores predeterminados para permitir a lectura entre versións. Esta regra aplícase tamén ás estruturas anidadas e ás estruturas contidas en conxuntos.

- Cando unha estrutura nova le datos antigos, só enche con valores predeterminados as columnas finais que faltan. Se se trunca unha columna declarada como existente, devólvese un erro.
- Cando unha estrutura antiga le datos novos, omite as columnas finais descoñecidas e descártaas ao recodificar. Cando cómpre conservar os campos de extensión, deben ser devoltos por un programa que coñeza a estrutura completa.
- Cambiar a orde de campos do mesmo tipo pode alterar o significado de xeito silencioso. As tuplas comúns e as cargas útiles das enumeracións non teñen límites de estrutura independentes; cando cómpre estendelas, pódense envolver nunha estrutura. Nunha enumeración multivariante, se se engade ao final unha variante que contén unha estrutura e o número de novas variantes é cero, as versións nova e antiga poden lerse en ambos sentidos; porén, ampliar unha enumeración monovariante para convertela en multivariante altera a disposición da columna de etiquetas, e non queda incluída neste caso.
- Mantense a unicidade das claves do conxunto. Se tras a lectura distintas claves se xuntan no mesmo valor, `BTreeMap` e `BTreeSet` devolven `Error::DuplicateKey`.

Descrición dos atributos de configuración:

- `#[icode(default)]` (campo): marca un campo engadido ao final dunha estrutura; cando falte, invócase `Default::default()`. Os campos posteriores que non se omitan tamén deben marcarse con `default` ou `skip`.
- `#[icode(default)]` (estrutura): activa uniformemente `Default::default()` para os campos da estrutura actual que non teñan unha configuración específica e non estean omitidos; o tipo de cada campo debe implementar `Default`.
- `#[icode(default = expresión)]`: especifica unha expresión de inicialización para os campos ausentes, axeitada para tipos que non implementan `Default` ou cando se require un valor predeterminado distinto de cero. Dentro da expresión, `Self` refírese á estrutura ou enumeración orixinal, e `return` só devolve o valor inicial dese campo.
- `#[icode(skip)]`: omite a codificación e a decodificación deste campo; durante a decodificación, rechéntase con `Default::default()` ou, combinado con `#[icode(skip, default = expresión)]`, cun valor inicial especificado.
- `#[icode(crate = ruta)]`: especifica a ruta de expansión da macro cando se reexporta `icode` mediante un crate envolvente.

Cando falta todo un campo anidado, constrúese o obxecto segundo as regras de inicialización do campo exterior. Tomando como exemplo o `EndpointV2` do exemplo, ao ler un endpoint antigo existente que carece de `port` obtense `8080`. Se falta o endpoint enteiro e o campo exterior usa `#[icode(default)]`, o `EndpointV2::default()` derivado establecerá o porto en `0`.

## Formato do fotograma

Cada valor raíz codifícase nun fotograma que almacena, por orde, os datos das columnas, os metadatos da estrutura en percorrido previo e a lonxitude total dos metadatos escrita en orde inversa por bytes. Tanto os enteiros dos metadatos como a contaxe de excepcións das columnas empaquetadas empregan o LEB128 sen signo máis curto posible.

Cando non hai nodos de estrutura, ao final do fotograma escríbese igualmente un `0`. Por exemplo, `()` codifícase como `[0]` e `7u8` como `[7, 0]`. Aínda que unha variante de enumeración nova introduza por primeira vez unha estrutura, mentres esta non se use neste fotograma, a disposición do fotograma das variantes existentes permanece inalterada.

O grupo de columnas dunha estrutura só emite un nodo cando a contaxe de elementos é maior ca cero; os conxuntos baleiros, `Option::None` e as variantes de enumeración con contaxe cero non producen carga útil nin se escriben como nodos. No nodo escríbese primeiro o cabeceiro compacto `(número de campos << 2) | (hai carga útil << 1) | hai descendentes`, e despois só se escriben, cando o indicador correspondente é 1, a lonxitude non nula en bytes da carga útil e a lonxitude non nula en bytes dos metadatos dos descendentes. O número de campos exclúe `skip` e inclúe os campos de cero bytes; a lonxitude dos descendentes non inclúe o nodo actual.

Sexan `w` o número de campos escritos, `r` o número de campos lidos e `p` a lonxitude do prefixo obrigatorio.

- Cando `w < p`, rexeítase a descodificación.
- En caso contrario, léense as primeiras `min(w, r)` columnas. Esta regra aplícase de xeito independente a cada nodo aniñado.
- Cando `w <= r`, a carga útil e os metadatos descendentes deste nodo deben esgotarse exactamente; os `r - w` campos restantes usan o valor predeterminado.
- Cando `w > r`, omítese a cola descoñecida segundo os límites do nodo e non se analiza o contido interno das columnas descoñecidas.

Pódese verificar esta regra segundo a altura da árbore. Nos nodos folla, o número de campos determina o prefixo común; mesmo cando unha columna ocupa cero bytes, pódese determinar se existe. Despois de ler a cabeceira do nodo fillo, o nodo pai divide primeiro a subárbore segundo as dúas lonxitudes e, a continuación, descodifica recursivamente dentro da porción. Así, independentemente de cantas columnas finais completen ou omitan os nodos fillos, o nodo pai le a seguinte columna irmá desde o final da subárbore. Cada nodo visitado léese unha soa vez, e o tempo necesario para omitir subárbores descoñecidas non depende do seu tamaño.

Esta garantía require que o fotograma de entrada sexa válido e que ambas as partes concorden sobre o prefixo común. O fotograma non inclúe nomes nin tipos de campos, polo que non pode identificar automaticamente a reordenación de campos da mesma anchura nin verificar a semántica interna das columnas finais descoñecidas.

## Verificación de columnas

- Cada incremento dunha columna empaquetada en bits debe cumprir `base + delta <= 255`, e os bits superiores non utilizados do último byte deben ser cero. O descodificador pode demostrar primeiro, mediante o ancho de bits, que a columna enteira non desbordará; en caso contrario, compróbase cada elemento.
- `PFOR` utiliza unha xanela circular. Sexa `d = (value - base) mod 256`. Cando `d < 15`, o semibyte debe escribirse directamente como `d`. Os valores restantes escríbense coa marca `15`, e o byte orixinal almacénase na táboa de escape segundo a orde das marcas. As marcas e as entradas da táboa deben corresponderse un a un.
- As columnas de lonxitude almacenan, mediante a marca `255`, as lonxitudes situadas nunha columna auxiliar. Primeiro compróbase que cada valor auxiliar sexa polo menos `255` e, despois, compróbase o límite superior da lonxitude total.
- No dicionario de cadeas, primeiro compróbase a codificación UTF-8 de cada entrada e, a continuación, elimínanse duplicados. As entradas candidatas con idéntico hash compáranse byte a byte. Os identificadores novos comezan en `0` e aumentan segundo a orde da primeira aparición; os identificadores xa vistos poden repetirse. Durante a descodificación, compróbase primeiro o identificador de cada liña, despois acumúlase o número de bytes desa liña e compróbase o límite superior e, finalmente, confírmase que todas as entradas foron utilizadas.
- O codificador pode escoller o método de compresión segundo a mostraxe. O descodificador só determina a validez baseándose nos datos completos ou en límites demostrables.

## Límites de descodificación

`decode` e `Buffer::decode` expanden por defecto a lonxitude segundo os límites por columna, cun valor predeterminado de `DEFAULT_LIMIT` (`2^24`). Nos conxuntos, o cálculo baséase no número total de elementos de todas as liñas da mesma columna; nos arrays de tamaño fixo, no número de elementos tras a expansión; e nas cadeas, no número total de bytes UTF-8 tras a expansión. A taxa de compresión non afecta os límites.

`decode_with_limit(raw, max_len)` e `Buffer::decode_with_limit(raw, max_len)` só axustan a chamada corrente. Nas plataformas de 64 bits pódese especificar `0..=2^30-1`; nas de 32 bits, o máximo é `2^27-1`. Os valores fóra deste intervalo devolven `Error::Len`. Durante a codificación non se aplica o límite predeterminado de descodificación. Ao procesar grandes volumes de datos, cómpre establecer un límite suficiente no lado da lectura ou codificar por lotes. O límite só restrinxe as columnas efectivamente descodificadas no fotograma. Os valores por defecto dos campos ausentes constrúeos o código local; a parte que realiza a chamada debe controlar por separado o seu custo e o uso total de memoria do resultado.

## Deseño principal

- Little-endian determinista: todos os enteiros e os números en coma flotante codifícanse segundo unha orde little-endian fixa e un ancho de bits determinado, polo que o fluxo de bytes xerado non depende nin da orde de bytes da plataforma nin da anchura dos punteiros.
- Almacenamento columnar e división en planos de bytes: os campos co mesmo nome agrúpanse de forma contigua; os enteiros (despois de aplicar a subtracción respecto do valor de referencia do fotograma) e os números en coma flotante divídense en planos de bytes efectivos, mellorando a correlación local con `zlib` e `zstd`.
- Codificación columnar adaptativa: os planos de bytes escollen, segundo a distribución dos valores, entre constantes, compactación por ancho de bits, parches de excepción `PFOR` ou o canal bruto; as columnas de cadeas alternan, segundo a base, entre constantes, dicionarios por intervalos e o canal de cortes brutos.
- Illamento das primitivas vectoriais: as implementacións vectoriais dependentes da arquitectura concéntranse nun trait núcleo interno unificado; as arquitecturas little-endian enrútanse á vía SIMD, mentres que o resto das arquitecturas e os casos de lonxitude residual recurren a implementacións escalares.
- Verificación completa da descodificación: compróbase, segundo regras deterministas, o final do fotograma, a normalización de LEB128, a correspondencia biunívoca dos indicadores non nulos dos nodos, os límites das columnas, os bits de recheo non utilizados ao final das columnas comprimidas, os valores de discriminación das enumeracións e a validez de UTF-8.

## Detalles da avaliación de rendemento

${ ./bench/detail.md }
