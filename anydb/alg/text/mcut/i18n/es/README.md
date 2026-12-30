# mcut

Cero copias, bajo consumo de memoria y alto rendimiento. Admite diccionarios de segmentación multilingües mixtos (chino simplificado, chino tradicional, japonés, tailandés, etc.), orientados a búsqueda full-text, resaltado con localización y escenarios con recursos limitados.

Los términos nuevos y la jerga contemporánea de redes sociales se segmentan de forma natural sin necesidad de reglas manuales (p. ej. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Para términos técnicos de ámbitos trans-scripto como `C++`, `Rust语言`, `GPT-4o模型`, se puede fijar el término completo mediante diccionarios de usuario `.mdict` precompilados.

Solo expone una interfaz unificada de reconocimiento automático multilingüe: la instancia global lista para usar `MCUT` y el configurable `Cutter::builder()` implementan ambos el trait de despacho estático sin costo `Cut`. El crate de lógica central `mcut` y los paquetes de modelos opcionales divididos por idioma están completamente desacoplados (por defecto incorpora el diccionario grande; también puede seleccionarse el diccionario pequeño o eliminarse todo y montar externamente); todos los modelos se mapean mediante relleno de páginas bajo demanda a través de rebanadas de solo lectura `&'static [u8]`, el arranque en frío tiene cero asignaciones en montículo, la inferencia usa una ruta rápida en pila para puros caracteres chinos + determinación vectorizada de fronteras con `fearless_simd`, el estado estacionario de `cut_each` tiene cero asignaciones en montículo y toda la biblioteca declara `#![forbid(unsafe_code)]`.

## Evaluación de rendimiento

${ ./bench.md }

## Uso y modos de tokenización

El siguiente ejemplo es lógicamente coherente con [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

```rust
use mcut::{
  Cut, CutMode, CutOption, Cutter, Lang, LangCut, MCUT, Model, OwnedUserDict, Token, UserDict,
};

struct LaoCut;

impl LangCut for LaoCut {
  fn matches(&self, ch: char) -> bool {
    matches!(ch as u32, 0x0E80..=0x0EFF)
  }

  fn cut_run<'a, F: FnMut(Token<'a>)>(&self, run: &'a str, _mode: CutMode, mut emit: F) {
    emit(Token::word(run, 0, run.len()));
  }
}

fn main() {
  // 1. La instancia global lista para usar MCUT demuestra los modos de precisión, segmentación completa y búsqueda
  let text = "El alcalde de Nanjing, Puente del Yangtsé";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Reconocimiento automático de idiomas mixtos, chino tradicional e identificadores en inglés/números/versiones
  let mixed = "Código de Qdrant con prueba unitaria, Rust 1.85 admite UTF-8 y GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Motor de búsqueda híbrido en chino tradicional, japonés y Rust 1.85";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Salida en flujo sin asignaciones en montículo, preservando simultáneamente los desplazamientos de bytes de espacios y puntuación
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hola, mundo 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Sobrescritura del diccionario de usuario .mdict precompilado sin copia (compatible con términos específicos de múltiples scripts, como el lenguaje Rust / el modelo GPT-4o)
  let owned = OwnedUserDict::from_word_li(["Rust语言", "GPT-4o模型"]).expect("diccionario de usuario válido");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Me gusta usar Rust para invocar el modelo GPT-4o", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Incorporar nuevos idiomas mediante LangCut, manteniendo la enrutación de mezcla multilingüe integrada
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("¡Hola, bienvenido, Nanjing!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Ver estadísticas del modelo vacío de copia cero
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Modos de tokenización

- `CutMode::Precise`: segmentación óptima de un solo paso basada en puntuación de fronteras puntuales, con protección de clústeres silábicos TCC en tailandés y bordes duros del diccionario de usuario.
- `CutMode::Search`: sobre la base de las palabras exactas, complementa con subpalabras de 2/3 caracteres con coincidencia en diccionario para palabras de longitud mayor a 2 caracteres; las palabras largas no presentes en el diccionario que no tienen subpalabras coincidentes se dividen en fronteras débiles según un umbral negativo y se emite la palabra original, mejorando la recuperación de la índice invertida del motor de búsqueda.
- `CutMode::Full`: enumera todas las coincidencias de prefijo del diccionario (incluyendo diccionarios de usuario cruzados de script), adecuado para el análisis de coincidencias en diccionario; los caracteres chinos sin coincidencia en diccionario se devuelven por carácter individual, el japonés por segmentos de script fino y el tailandés por clústeres TCC.

Los lenguajes no separados por espacios (coreano, inglés, ruso, árabe, griego, hebreo, devanagari, etc.) conservan automáticamente apóstrofos, guiones, guiones bajos y conectores de miles/decimales intra-palabra en los modos de precisión y búsqueda (p. ej. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`); los números se marcan uniformemente como `TokenKind::Number`.

### Empaquetado jerárquico de diccionarios y recorte de características

Los pesos del modelo se dividen por «idioma × escala» en 6 crate de datos `#![no_std]` sin dependencias, controlados estrictamente mediante `dep:` para su descarga bajo demanda; al actualizar solo el crate de algoritmo en el futuro, no es necesario volver a descargar los datos del diccionario. Cuando se activan simultáneamente las características grande/pequeño del mismo idioma (p. ej. `--all-features` o mezcla de múltiples dependencias), se prioriza de forma aditiva el diccionario grande y el enlazador elimina por código muerto el diccionario pequeño:

| Característica / paquete de diccionario | Tamaño de diccionario / slots | Tamaño original | Descarga comprimida (`gz`) | `word_F1` de evaluación conservado |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`, por defecto） | 158.000 palabras / 328.032 slots | 4,15 MiB | 2,12 MiB | Simplificado `0,9804`（límite `0,9930`）· Tradicional `0,9591` |
| `mcut_ja`（`ja`, por defecto） | 60.000 palabras / 161.960 slots | 2,09 MiB | 1,03 MiB | Japonés `0,9843`（límite `0,9943`） |
| `mcut_th`（`th`, por defecto） | 35.000 palabras / 158.360 slots | 1,99 MiB | 1,00 MiB | Tailandés `0,9214`（límite `0,9703`） |
| `mcut_zh_sm`（`zh-sm`） | 48.000 palabras / 101.360 slots | 1,35 MiB | 0,68 MiB | Simplificado `0,9162`（límite `0,9695`）· Tradicional `0,8863` |
| `mcut_ja_sm`（`ja-sm`） | 25.000 palabras / 60.328 slots | 0,82 MiB | 0,39 MiB | Japonés `0,9816`（límite `0,9933`） |
| `mcut_th_sm`（`th-sm`） | 24.000 palabras / 108.576 slots | 1,37 MiB | 0,68 MiB | Tailandés `0,9015`（límite `0,9629`） |

- Características por defecto: `default = ["global", "lg"]`（habilita el `MCUT` global y los diccionarios extensos de `zh`/`ja`/`th`; las tres lenguas suman `8,23 MiB` en bruto / `4,15 MiB` en descarga `gz`）.
- Compilación ligera para edge: `default-features = false, features = ["global", "sm"]` (diccionarios pequeños de los tres idiomas, `3.54 MiB` en bruto / `1.76 MiB` con descarga `gz`).
- Recorte y mezcla por idioma: admite activar solo `zh` o mezclar como `["global", "zh", "ja-sm"]`.
- Incorporación externa cero: `default-features = false` no incorpora en absoluto el modelo ni `MCUT`; junto con `Model::from_slice` / `UserDict::from_slice` se mapean directamente rebanadas `mmap` de tiempo de ejecución sin copia; al sobrescribir un idioma mediante `Cutter::builder().with_model(model)`, las páginas de `.rodata` integradas correspondientes no se acceden en absoluto.

## Efecto de tokenización de frases comunes en chino

A continuación se muestra la salida medida de `MCUT` en frases ambigüas comunes en chino, frases en chino tradicional y frases mixtas multilingües, obtenida mediante `mcut_bench -- --sample`:

| Original | Modo Precise | Modo Search |
|---|---|---|
| El alcalde de Nanjing, Puente del Yangtsé | Nanjing / Puente del Yangtsé | Nanjing / Nanjing / Yangtsé / Puente / Puente del Yangtsé |
Casados y no casados | Casado / s / y / no / casado / s | Casado / s / y / no / casado / s |
| Estudio del origen de la vida | Estudio / vida / de / origen | Estudio / vida / de / origen |
| El remate de pelotas de ping-pong terminó | Ping-pong / remate / terminado | Ping / ping-pong / remate / terminado |
| Día de lluvia, ¿se queda el invitado o no? | Día de lluvia / se queda / invitado / día / se queda / no se queda | Lluvia / día de lluvia / Día de lluvia / se queda / invitado / día / se queda / no se queda |
| La funcionaria virgen del Ministerio de Industria e Informática explica cada mes de viva voz a cada división subordinada la instalación de 24 conmutadores y otros dispositivos técnicos | Industria / Informática / Virgen / Funcionaria / Cada mes / Por / Subordinada / División / Todas / Debe / De viva voz / Explicar / 24 / Unidades / Conmutadores / Y otros / Técnicos / Dispositivos / De / Instalación / Trabajo | Industria / Informática / Virgen / Funcionaria / Cada mes / Por / Subordinada / División / Todas / Debe / De viva voz / Explicar / 24 / Unidades / Cambio / Conmutadores / Y otros / Tecnología / Técnicos / Dispositivos / De / Instalación / Trabajo |
El Banco Popular de China anuncia un recorte en el coeficiente de reservas obligatorias
Rust 1.85 es compatible con UTF-8, GPT-4o y v1.20.3 para una búsqueda de texto completo de alto rendimiento
| Uso C++ y Rust para desarrollar un motor de búsqueda | Yo / Uso / C / Y / Rust / Lenguaje / Desarrollar / Motor de búsqueda | Yo / Uso / C / Y / Rust / Lenguaje / Desarrollar / Búsqueda / Índice / Motor / Motor de búsqueda |
| Hoy voy al Puente del Yangtsé en Nanjing. Mañana probaré en Tokio. | Hoy / Voy / Nanjing / Puente del Yangtsé / Mañana / (partícula) / Tokio / En / Prueba / Hacer / (aux.) | Hoy / Voy / Nanjing / Nanjing / Yangtsé / Puente / Puente del Yangtsé / Mañana / (partícula) / Tokio / En / Pru / Eba / Prueba / Hacer / (aux.) |
| Sistema de motor de búsqueda en chino tradicional y base de datos de inteligencia artificial | Tradicional / Chino / Búsqueda / Motor / Y / Inteligencia artificial / Base de datos / Sistema | Tradicional / Chino / Búsqueda / Motor / Y / Inteligencia / Artificial / Inteligencia artificial / Datos / Base de datos / Sistema |
| El gobierno de Taipéi impulsa el tren de alta velocidad y la tecnología de procesamiento de lenguaje natural | Taipéi / Gobierno / Impulsa / Tren de alta velocidad / Y / Lenguaje natural / Procesamiento / Tecnología | Taipei / Taipéi / Gobierno / Impulsa / Alta / Velocidad / Tren de alta velocidad / Y / Natural / Lenguaje / Lenguaje natural / Procesamiento / Tecnología |
Motor de búsqueda híbrido con chino tradicional, japonés (テスト) y Rust 1.85

Las palabras nuevas y los términos virales de las redes sociales contemporáneas también se segmentan de forma natural sin necesidad de reglas manuales（por ejemplo, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`）. Para términos técnicos que combinan sistemas de escritura, como `C++`, `Rust语言` o `GPT-4o模型`, es posible fijar el término completo mediante el diccionario de usuario `.mdict` precompilado（véase paso 4 de la sección anterior）.

## Algoritmo y diseño

- Clasificación lineal por producto escalar vectorizado por bloques (PLC): tomando como referencia [Vaporetto](https://arxiv.org/abs/2406.17185), modela la segmentación como puntuación lineal en cada hueco entre caracteres, eliminando por completo la malla de Viterbi y los arrays dinámicos en memoria dinámica. La ruta regular emplea un buffer de pila contiguo de 128 slots fijos junto con el recorte por prefijo mediante `i16x8` de [fearless_simd](https://crates.io/crates/fearless_simd) para la determinación por lotes de límites de frontera; las frases cortas en caracteres CJK BMP puros caen aún en una ruta rápida de pila mínima, decodificando directamente con paso de 3 bytes, preplegando el sesgo de tipo `HAN4` y acumulando con `wrapping_add` de instrucción única bajo la demostración matemática de ausencia de desbordamiento de `i16`, con memoria de trabajo adicional constante $O(1)$. El modo `Search` reutiliza los aciertos de diccionario de 2/3 caracteres registrados como máscaras de bits en `u64`/`u128` durante la fase de puntuación, eliminando la doble consulta para palabras largas.
- Árbol de prefijos fusionado SwissTable SWAR de 8 slots (`FusedTrie`): fusiona los pesos de carácter individual, los pesos de 2/3-gramas y la correspondencia por prefijo de diccionarios de doble nivel en una misma estructura estática de copia cero, validando en tiempo de carga por rebanadas de grupos de slots fijos y evitando la segmentación y el sobrecosto de división en la ruta caliente. Los caracteres CJK BMP de la zona caliente se mapean en un solo paso mediante un array de acceso directo a un ID de carácter compacto de 14 bits; la tabla de pesos de carácter individual de 4 bytes reside permanentemente en la caché L1; los slots de transición de profundidad ≥ 2 emplean comparación concurrente de etiquetas SWAR de 7 bits sin acarreo en `u64` con 8 slots por grupo, de modo que aproximadamente el 95 % de las consultas sin coincidencia se terminan tras cargar el byte de control del carácter individual sin acceder a la tabla principal de slots; los nodos internos incluyen además un filtro de Bloom de 20 bits para subnodos y 2 bits de nivel fuerte/débil de la lista de vocabulario, combinados con un prefetch de software anticipado 4 palabras para enmascarar la latencia de acceso a memoria.
- Escaneo de fronteras de oración por SIMD y enrutamiento cruzado de script: los documentos sin kana se determinan rápidamente por segmento completo mediante `fearless_simd` `u8x16` y omiten directamente la segmentación por oración; la puntuación CJK y los símbolos de ancho completo se enmiten por rutas rápidas de intervalo que evitan la consulta lenta de tablas Unicode; los documentos con kana combinan kana con 515 caracteres CJK mutuamente excluyentes chino-japoneses (consulta de mapa de bits `[u64; 328]` en tiempo de compilación `O(1)`) para determinar automáticamente la enrutación de segmentos de chino, japonés o mixto intraoracional.
- Abstracción unificada de trait sin costo: `Cut` unifica las entradas de `MCUT`, `Cutter` y `PlcSegmenter`; `LangCut` y `LangPack` extienden nuevos idiomas mediante la cadena genérica de tiempo de compilación `LangChain<L, E>` (o rebanada/`Vec`); el marcador de tamaño cero `NoLang::IS_EMPTY` elimina ramas innecesarias en tiempo de compilación.
- Formatos binarios `.mcut` y `.mdict`: `.mcut` (cabecera de archivo de 80 bytes con 30 bytes de pesos de diccionario de doble nivel + tabla de tipos + `FusedTrie`) y `.mdict` (cabecera de archivo de 32 bytes + marcadores de script mixto + FST acíclico mínimo de Daciuk) ambos incluyen número mágico, validación de desbordamiento en tiempo de carga y suma de verificación `ihash::hash32`; al pasar la validación, se puede hacer referencia sin copia.

## Entrenamiento offline y diccionarios precompilados

Los diccionarios precompilados se iteran de forma continua; su corpus se actualiza con mayor celeridad que los diccionarios estáticos tradicionales: además del corpus base de `Ultra-FineWeb-zh`, `FineWeb-2` y Universal Dependencies, también se integran términos virales en tiempo real de la red social [Bluesky](https://bsky.network/), lo que permite segmentar de forma precisa desde el primer momento palabras nuevas y contemporáneas como `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥`.

El corpus completo, el crawler y las herramientas de entrenamiento se alojan de forma independiente en [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Recopilación de corpus sociales basada en PageRank（`mcut_train crawl`）: combina flujos de streaming en directo y semillas temáticas para construir un grafo multilingüe de relaciones de seguimiento; mediante un Personalized PageRank sensible al tema, se filtran las cuentas activas（por defecto `min_follower = 10`; para chino simplificado y tradicional no hay límite superior: se captura todo lo disponible）. Tras excluir cuentas con poca actividad de publicación y cuentas de interacciones falsas, los datos se almacenan en directorios por idioma `data/{zh,zh-TW,ja,th}`, con un archivo [NestedText](https://nestedtext.org/)（`.nt`）por autor; antes de escribir se realiza automáticamente la deduplicación de publicaciones originales y por SimHash dentro de cada autor, y se admite actualización incremental por punto de control mediante `last_rkey`.
- Eliminación de duplicados por hash semántico (`mcut_train dedup`): utiliza SimHash de Charikar de 64 bits y 5 segmentos LSH (se considera similar si la distancia de Hamming no supera 4) para eliminar duplicados entre publicaciones y separar oraciones independientes; simultáneamente se emite un flujo de corpus con identificación de autores para medir la distribución inter-autor.
- Minería no supervisada de nuevos términos en doble flujo (`mcut_train mine`): fusiona corpus web de varios shards con flujos sociales de múltiples autores; descubre nuevos términos combinando información mutua Min-Split (PMI), entropía de ramas izquierda/derecha ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), número de tipos adyacentes ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) y corrección de absorción de subcadenas por C-value; luego se filtran fragmentos y ruido mediante `filter/*.txt` y auditoría de listas léxicas manuales.
- AutoPhrase: límites de categoría gramatical + autodistilación EM MDL a nivel de palabra (`mcut_train em-segment`): inspirado en [AutoPhrase](https://arxiv.org/abs/1702.04457) y LM Unigram ([Kudo 2018](https://arxiv.org/abs/1804.10959)), solo se incorporan al diccionario los nuevos términos altamente cohesivos que superan la prueba de compresión MDL a nivel de palabra y los límites de categoría gramatical; se ejecutan 3 rondas de resegmentación EM Viterbi y se fusionan con nuevas palabras sociales en chino tradicional real a través de OpenCC (`s2twp`/`s2hk`) para generar diccionarios nucleares/extensos de doble nivel.
- SVM lineal L1-L2 y recorte por influencia (`mcut_train train`): resuelve una SVM lineal L2-loss con regularización L1 mediante descenso de coordenadas; filtra n-gramas de alto rendimiento según influencia ponderada por frecuencia $\sum |w| \cdot \sqrt{f}$ y los cuantifica empaquetando en `.mcut`.

Cuando sea necesario recopilar el corpus social más reciente y reentrenar/actualizar el diccionario, ejecútese los siguientes pasos:

```bash
# 1. Clonar el repositorio independiente de corpus y entrenamiento
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Recopilar incrementalmente el corpus de Bluesky más reciente con PageRank en data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Deduplicación por hash semántico, minería de nuevos términos en doble flujo, resegmentación EM y reentrenamiento de 6 modelos en mcut_dict
./script/train_all.sh

# 4. Auditar la lista de términos OOV nuevos y comparar la segmentación de los modelos antiguo y nuevo (añadir términos de ruido a filter/zh.txt y volver a ejecutar)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Compilar el diccionario de texto como diccionario binario .mdict sin copias, o consultar la información estadística del modelo/diccionario
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Detalle de evaluación de rendimiento

${ ./bench/detail.md }
