# lexf

En la búsqueda de texto completo, si el usuario busca `cut` debe coincidir con `cutting`; si busca `数据库` debe coincidir con `數據庫`; si busca `1000.5` debe coincidir con `1,000.50`.

`lexf` expande cada palabra tokenizada en varias formas de búsqueda: primero la forma base normalizada y luego el stem y las variantes.

La indexación y la consulta usan el mismo conjunto de reglas de expansión, de modo que ambos extremos quedan alineados de forma natural, permitiendo recuperar resultados a través de flexión, variantes tradicional/simplificado y distintos formatos de escritura.

Todas las reglas se basan en algoritmos y tablas de códigos integradas; no se cargan diccionarios ni modelos, no hay dependencias externas y no contiene `unsafe`.

Está diseñado para usarse en conjunto con los resultados de tokenización de `CutMode::Search` de [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md); la salida puede escribirse directamente en un índice de texto completo compatible con PostgreSQL.

## Uso

```rust
//! Expande un término de búsqueda en formas normalizadas y stems

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Lado de índice: cada palabra produce su forma base, stem y variantes
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("base de datos", cfg), ["base de datos", "base de datos"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Lado de consulta: las búsquedas por prefijo y las frases exactas no extraen stems
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Con mcut: se detecta el idioma una sola vez para el texto completo y todas las palabras reutilizan el mismo conjunto de búferes
  let doc = "Die Häuser und der Wald";
  let cfg = LexConfig {
    lang: detect_lang(doc),
    ..cfg
  };
  assert_eq!(cfg.lang, LangHint::De);
  let mut scratch = Scratch::new();
  for tok in MCUT.cut(doc, CutMode::Search) {
    let mut form_li = Vec::new();
    expand_each(tok.text, cfg, &mut scratch, |form| form_li.push(form.to_owned()));
    println!("{} -> {form_li:?}", tok.text);
  }
}
```

```bash
cargo run -p lexf --example basic
```

Salida:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Reglas de expansión

Todos los términos se someten primero a una normalización común: pasar a minúsculas, convertir caracteres de ancho completo a ancho mitad, convertir los dígitos decimales de cada escritura a dígitos ASCII, unificar comillas curvas, distintos tipos de guion y espacios, y eliminar marcas diacríticas combinadas.

Luego, el procesamiento se ramifica según la escritura presente en la palabra:

| Escritura | Normalización | Stem |
|---|---|---|
| Latinas | Eliminar diacríticos (`café` → `cafe`); dobles letras del alemán (`häuser` → `haeuser`); fusionar palabras de dos partes con guion (`e-mail` → `email`) | Inglés: Snowball Porter2 con lematización (`studies` → `study`); alemán, francés, español, portugués, italiano, neerlandés, sueco y turco: reglas Snowball simplificadas |
| Han | Tradicional a simplificado (tablas OpenCC) | Ninguno |
| Kana japonés | Katacana de ancho mitad a ancho completo; katacana a hiragana | Eliminar terminaciones de cortesía y flexión (`ます`, `ました`, etc.) |
| Coreano | Ninguna | Eliminar partículas y terminaciones (`를`, `에서`, etc.) |
| Cirílico | `ё` → `е` | Snowball en ruso |
| Árabe | Eliminar diacríticos vocálicos; unificar variantes como alef, taa marbuta, etc. | Light10: eliminación de prefijos y sufijos |
| Griego | Eliminar acentos; `ς` → `σ` | Sufijos flexivos comunes |

Los términos numéricos y alfanuméricos se tratan por separado:

- Puros numéricos: eliminar comas de separación de miles (solo cuando los dígitos posteriores formen grupos de tres; `3,14` no se ve afectado) y recortar ceros decimales finales.
- Alfanuméricos (`gpt-4o`, `v1.2.0`): solo normalización, sin extracción de stem.

Las palabras latinas con guion no se reducen a stem.

## Interface

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Expande una palabra; se invoca `emit` una vez por cada forma obtenida.

El orden de salida es fijo: primero la forma base normalizada, luego las variantes normalizadas y finalmente los stems.

La salida está deduplicada; las formas vacías no se emiten; se emiten como máximo `cfg.max_form` formas.

Los espacios al inicio y final se ignoran; un término compuesto solo de espacios no produce ninguna forma.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Versión práctica de `expand_each` que recopila los resultados en un `Vec<String>`.

Cada llamada crea un nuevo búfer; para procesamiento por lotes, usar `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: pista de idioma, valor por defecto `LangHint::Auto`. Las escrituras como Han, kana y coreano determinan el procesamiento por sí mismas; este campo afecta principalmente qué reglas de stem se aplican a las palabras en escritura latina.
- `max_form`: número máximo de formas de salida por palabra, valor por defecto `DEFAULT_MAX_FORM` (6). Si es 0, no se emite nada.
- `mode`: profundidad de expansión, valor por defecto `Mode::NormAndStem`.

Cuando `lang` es `Auto`, las palabras en escritura latina se clasifican por diacríticos palabra por palabra; si no hay diacríticos, se tratan como inglés.

Cuando `lang` se especifica como un idioma no latino (chino, japonés, etc.), las palabras en escritura latina dentro de él se tratan como inglés.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: solo normalización. Se usa en búsquedas por prefijo (p. ej., `'cutin':*`) y frases exactas, para evitar que el stem altere el prefijo.
- `NormAndStem`: normalización más stem; se usa para indexar y consultas ordinarias.

### Scratch

```rust
pub struct Scratch
```

Búfer de trabajo reutilizable.

Pasar el mismo `Scratch` repetidamente en un bucle evita la asignación en memoria dinámica al procesar cada palabra.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Pista de idioma.

`LangHint::from_code` acepta un código ISO o un nombre de configuración de texto completo de PostgreSQL, sin distinguir mayúsculas de minúsculas, p. ej. `"de"`, `"German"`; si no se reconoce, devuelve `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Detecta el idioma predominante de un fragmento de texto; es adecuado detectarlo una vez por documento completo y luego almacenar el resultado en `LexConfig::lang`.

Las escrituras no latinas se recuentan según el bloque Unicode al que pertenece cada carácter y se toma el de mayor conteo. Cuando la proporción de kana es suficiente, los caracteres Han del mismo pasaje se cuentan como japonés.

Las escrituras latinas puntúan combinando diacríticos propios de cada idioma y palabras funcionales exclusivas de cada lengua en las listas de términos de parada de Snowball.

Si no contiene letras de ninguna escritura soportada, devuelve `LangHint::Other`; si no se puede distinguir la escritura latina, devuelve `LangHint::En`.
