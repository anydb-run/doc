# icode

Biblioteca de serialización binaria columnar para Rust y JavaScript.

En Rust no se requiere dependencia de `serde`: la codificación y decodificación se implementan mediante el derivado de `icode::Encode` e `icode::Decode`. En JavaScript, [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) proporciona codificación, decodificación y generación estática de código, con interoperabilidad de formato de línea con el lado de Rust.

El producto utiliza un formato de codificación determinista en little-endian, de modo que máquinas con distintas arquitecturas y órdenes de bytes producen un flujo de bytes idéntico.

Bajo el mismo formato de trama, tras añadir al final de un struct campos con valores predeterminados, los structs nuevos y antiguos pueden leerse entre sí. Rust permite tomar prestadas las cadenas de la entrada mediante `&str`.

Al actualizar desde un formato de trama antiguo, se leen primero los datos existentes con el decodificador antiguo y luego se vuelven a codificar con el codificador nuevo. Actualice de forma sincronizada tanto el lado de Rust como el de JavaScript. Cuando coexistan los formatos antiguo y nuevo, utilice un identificador de versión externo para seleccionar el decodificador; no basta con determinar el formato únicamente por el último byte.

## Evaluación de rendimiento

${ ./bench.md }

## Uso

### Rust

Véase el código completo y ejecutable en [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Para los tipos que no implementan Default, cuando faltan datos en la decodificación, se inicializan mediante `#[icode(default = ...)]`.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Se conservan el orden y los tipos originales de los campos; solo se añaden nuevos campos al final de la estructura.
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

// El atributo a nivel de contenedor `#[icode(default)]` hace que los campos no especificados individualmente utilicen por defecto `Default::default()`.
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
  // 1. Codificación y decodificación básicas de estructuras y enumeraciones, derivando `icode::Encode` e `icode::Decode`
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

  // 2. Reutilización de Buffer para reducir las asignaciones de heap entre llamadas
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Decodificación por préstamo sin copia de campos de tipo `&'a str`
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Evolución compatible en ambos sentidos de los campos añadidos al final de una estructura (incluidas las estructuras anidadas)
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

Descripción de la interfaz y de los rasgos derivados:

- `encode` / `decode`: puntos de entrada para una única serialización y deserialización.
- `Buffer`: reutiliza internamente el búfer columnar y el estado del codificador entre llamadas, evitando asignaciones de memoria repetidas.
- `Encode` / `Decode<'a>` / `DecodeOwned`: traits de codificación y decodificación generados mediante macros derivadas; al desactivar el rasgo `derive` predeterminado, solo se compilan las interfaces principales y las implementaciones manuales.
- `#[derive(icode::Encode, icode::Decode)]`: admite estructuras con nombre, estructuras de tupla, estructuras unit y enumeraciones, así como parámetros de vida útil para préstamos.

### JavaScript

En JavaScript, [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) proporciona codificación y decodificación; el ejemplo completo está disponible en [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Uso directo de combinadores para la codificación y decodificación columnar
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

// 2. Evolución compatible en ambos sentidos de los campos añadidos al final de una estructura
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Enumeraciones mediante arreglos dispersos (los huecos representan variantes sin carga útil)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Generación, a partir de descripciones numéricas, de módulos de codificación y decodificación de JS importados bajo demanda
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

Descripción de los módulos de JavaScript:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: la codificación y la decodificación se separan en combinadores independientes; las cargas útiles de estructuras, tuplas y enumeraciones se mapean todas a arreglos posicionales y se optimizan bajo demanda mediante tree-shaking con el empaquetador.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: generan módulos estáticos de codificación y decodificación de JS a partir de descripciones de tipos numéricos, y los producen por lotes mediante la utilidad de línea de comandos `icode2js`.
- La lista completa de tipos, los códigos de error y las instrucciones de generación de código están disponibles en la [documentación de icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Evolución y compatibilidad de estructuras

Los structs emparejan sus campos por posición. Manteniendo inalterados el orden, el tipo y el método de codificación de los campos ya codificados, basta añadir al final campos con valores predeterminados para permitir la lectura entre versiones. Esta regla también se aplica a structs anidados y a los structs contenidos en colecciones.

- Cuando un struct nuevo lee datos antiguos, solo rellena con valores predeterminados las columnas finales que faltan. Si una columna declarada como existente se ve truncada, se devuelve un error.
- Un struct antiguo que lee datos nuevos omite las columnas finales desconocidas; al recodificar, esas columnas se descartan. Si es necesario conservar los campos de extensión, deben ser escritos de nuevo por un programa que conozca la estructura completa.
- Intercambiar el orden de campos del mismo tipo puede alterar el significado de forma silenciosa. Las tuplas ordinarias y las cargas de enumeración no poseen límites de struct independientes; si se necesita ampliarlas, puede envolverlas en un struct. En una enumeración multivariante, al añadir al final una variante que contiene un struct cuyo recuento de nuevas variantes es cero, las versiones nueva y antigua pueden leerse en ambos sentidos. Sin embargo, ampliar una enumeración monovariante a multivariante modifica el diseño de la columna de etiquetas y queda excluido de esta regla.
- Mantenga la unicidad de las claves de la colección. Si, tras la lectura, claves distintas se fusionan en un mismo valor, `BTreeMap` y `BTreeSet` devuelven `Error::DuplicateKey`.

Descripción de los atributos de configuración:

- `#[icode(default)]` (campo): marca un campo recién añadido al final de la estructura; si falta, se llama a `Default::default()`. Los campos posteriores que no se omitan también deben marcarse con `default` o `skip`.
- `#[icode(default)]` (estructura): activa `Default::default()` de forma unificada para todos los campos de la estructura que no estén configurados individualmente ni se omitan; los tipos de los campos deben implementar `Default`.
- `#[icode(default = expresión)]`: especifica una expresión de inicialización para los campos ausentes. Es aplicable a tipos que no implementan `Default` o a escenarios que requieren un valor predeterminado distinto de cero. En la expresión, `Self` hace referencia al struct o enumeración original, y `return` solo devuelve el valor inicial de ese campo.
- `#[icode(skip)]`: omite la codificación y la decodificación de este campo; durante la decodificación, se rellena con `Default::default()` o, combinado con `#[icode(skip, default = expresión)]`, con el valor inicial especificado.
- `#[icode(crate = ruta)]`: especifica la ruta de expansión de la macro cuando se reexporta `icode` mediante un crate envolvente.

Si falta todo un campo anidado, el objeto se construye según las reglas de inicialización del campo exterior. Tomando `EndpointV2` del ejemplo como referencia, al leer un punto de conexión antiguo existente y ausente `port`, se obtiene `8080`. Si falta todo el punto de conexión y el campo exterior usa `#[icode(default)]`, `EndpointV2::default()` derivado establecerá el puerto en `0`.

## Formato de trama

Cada valor raíz se codifica como una trama que almacena, en orden, los datos de columnas, los metadatos de structs en orden de recorrido previo y la longitud total de los metadatos escrita en orden inverso de bytes. Tanto los enteros de metadatos como el recuento de anomalías de columnas empaquetadas emplean LEB128 sin signo de longitud mínima.

Cualquiera que sea el caso de no existir nodos de struct, al final de la trama se escribe un `0`. Por ejemplo, `()` se codifica como `[0]` y `7u8` como `[7, 0]`. Aun cuando una variante nueva de enumeración introduzca por primera vez un struct, mientras la trama no lo utilice, el diseño de trama de las variantes originales permanece inalterado.

Un grupo de columnas de struct solo emite un nodo si el recuento de elementos es mayor que cero; las colecciones vacías, `Option::None` y las variantes de enumeración con recuento cero no generan carga útil ni escriben nodos. El nodo escribe primero un encabezado compacto `(número de campos << 2) | (hay carga útil << 1) | hay descendientes` y, a continuación, solo si el indicador correspondiente es 1, escribe el número no nulo de bytes de carga útil y el número no nulo de bytes de metadatos de descendientes. El número de campos excluye `skip` e incluye los campos de cero bytes; la longitud de descendientes no incluye el nodo actual.

Sea `w` el número de campos escritos, `r` el número de campos leídos y `p` la longitud del prefijo obligatorio.

- Si `w < p`, se rechaza la decodificación.
- En caso contrario, se leen las primeras `min(w, r)` columnas. Cada nodo anidado aplica esta regla de forma independiente.
- Si `w <= r`, la carga útil y los metadatos de descendientes dentro de este nodo deben agotarse exactamente; los `r - w` campos restantes se completan con valores predeterminados.
- Si `w > r`, se omiten las partes finales desconocidas según los límites del nodo, sin analizar el contenido interno de las columnas desconocidas.

Esta regla puede verificarse según la altura del árbol. Los nodos hoja determinan el prefijo común a partir del número de campos; incluso si una columna ocupa cero bytes, es posible determinar su existencia. Tras leer el encabezado del subnodo, el nodo padre primero extrae el subárbol según los dos largos y luego decodifica recursivamente dentro del fragmento. Así, independientemente de cuántas columnas finales complete o omita el subnodo, el nodo padre lee la siguiente columna hermana desde el final del subárbol. Cada nodo visitado se lee una sola vez, y el tiempo empleado en omitir subárboles desconocidos es independiente de su tamaño.

Esta garantía exige que la trama de entrada sea válida y que ambas partes hayan acordado un prefijo común. La trama no transporta nombres de campos ni tipos, por lo que no puede detectar automáticamente el reordenamiento de campos del mismo ancho ni verificar la semántica interna de las columnas finales desconocidas.

## Validación de columnas

- Cada incremento de una columna empaquetada por bits debe cumplir `base + delta <= 255`, y los bits superiores no utilizados del byte final deben ser cero. El decodificador puede demostrar primero, mediante el ancho de bits, que la columna entera no desbordará; en caso contrario, debe comprobarlo elemento a elemento.
- `PFOR` utiliza una ventana circular. Sea `d = (value - base) mod 256`. Cuando `d < 15`, el nibble debe escribirse directamente como `d`. Los valores restantes se marcan con `15`, y los bytes originales se almacenan en la tabla de escape siguiendo el orden de las marcas. Las marcas y los elementos de la tabla deben corresponderse biyectivamente.
- Las columnas de longitud almacenan en columnas auxiliares las longitudes marcadas con `255`. Primero se comprueba que cada valor auxiliar sea al menos `255` y, a continuación, que la longitud total no supere el límite.
- El diccionario de cadenas primero valida la codificación UTF-8 de cada entrada y luego comprueba duplicados. Las entradas candidatas con el mismo hash se comparan byte a byte. Los nuevos identificadores comienzan en `0` y aumentan según el orden de su primera aparición; los identificadores ya vistos pueden repetirse. Durante la decodificación, se examina línea por línea primero el identificador, luego se acumula el número de bytes de esa línea y se verifica el límite, y finalmente se confirma que todas las entradas han sido utilizadas.
- El codificador puede elegir el método de compresión según el muestreo. El decodificador solo determina la validez basándose en los datos completos o en límites que puedan demostrarse.

## Límites de decodificación

`decode` y `Buffer::decode` limitan por defecto la longitud expandida por columna, con un valor predeterminado de `DEFAULT_LIMIT` (`2^24`). Para las colecciones, el cálculo se basa en el número total de elementos de todas las filas de la misma columna; para los arreglos de longitud fija, en el número de elementos tras la expansión; y para las cadenas, en el número total de bytes UTF-8 tras la expansión. La tasa de compresión no afecta al límite.

`decode_with_limit(raw, max_len)` y `Buffer::decode_with_limit(raw, max_len)` solo ajustan la llamada actual. En plataformas de 64 bits se puede especificar `0..=2^30-1`; en plataformas de 32 bits, el máximo es `2^27-1`. Los valores fuera de ese rango devuelven `Error::Len`. Durante la codificación no se aplica el límite de decodificación predeterminado. Al procesar grandes volúmenes de datos, es necesario establecer un límite suficiente en el lado de lectura o codificar por lotes. El límite solo restringe las columnas efectivamente decodificadas en la trama. Los valores predeterminados de los campos ausentes los construye el código local; el llamador debe controlar por separado su coste y la ocupación total de memoria del resultado.

## Diseño principal

- Little-endian determinista: todos los enteros y flotantes se codifican siguiendo un orden little-endian fijo y un ancho de bits definido, de modo que el flujo de bytes resultante es independiente del orden de bytes y del ancho de puntero de la plataforma.
- Almacenamiento columnar y división en planos de bytes: los campos con el mismo nombre se agrupan de forma contigua; los enteros (tras aplicar la resta respecto al valor de referencia del frame) y los flotantes se dividen en planos de bytes significativos, lo que mejora la localidad para `zlib` y `zstd`.
- Codificación columnar adaptativa: los planos de bytes seleccionan, según la distribución de los valores, entre constantes, empaquetado por ancho de bits, parches de excepción `PFOR` o el canal sin procesar; las columnas de cadenas alternan, según la cardinalidad, entre constantes, diccionarios por rangos y el canal de fragmentos sin procesar.
- Aislamiento de las primitivas vectoriales: las implementaciones vectoriales dependientes de la arquitectura se concentran en un trait interno unificado; las arquitecturas little-endian se dirigen a las rutas SIMD, mientras que el resto de arquitecturas y las longitudes residuales recurren a implementaciones escalares.
- Validación de completitud de la decodificación: se comprueban, siguiendo reglas deterministas, el final de la trama, la normalización de LEB128, la biyección de los indicadores no nulos de nodo, los límites de columna, los bits de relleno no utilizados al final de las columnas comprimidas, los valores discriminadores de enumeración y la validez UTF-8.

## Detalles de la evaluación de rendimiento

${ ./bench/detail.md }
