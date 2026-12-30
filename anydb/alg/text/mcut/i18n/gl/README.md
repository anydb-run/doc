# mcut

Sen copia, baixa memoria, alto throughput; base de datos de segmentación que soporta a mestura de varios idiomas (chinés simplificado, chinés tradicional, xaponés, tailandés, etc.), dirixida a busca de texto completo, localización de resaltados e escenarios con recursos limitados.

As palabras novas e os termos de moda nas redes sociais actuais poden segmentarse naturalmente sen regras manuais (p. ex. `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Para termos especializados que atravesan sistemas de escritura como `C++`, `Rust语言`, `GPT-4o模型`, pódese bloquear a palabra completa directamente mediante un dicionario de usuario `.mdict` preconstruído.

Só expón unha interfaz unificada de recollida automática multilingüe: a instancia global lista para usar `MCUT` e o configurábel `Cutter::builder()` implementan ambos o trait `Cut` de despacho estático sen custo adicional. O crate de lóxica central `mcut` está completamente desacoplado dos paquetes de modelo opcionais divididos por idioma (por defecto incorpora vocabularios amplos; tamén se poden usar vocabularios reducidos ou eliminar por completo e montar por vía externa); todos os modelos cháense mediante fatións sós lectura `&'static [u8]` con mapeo de páxina sob demanda, sen asignacións en montón ao arrancar en frío; a inferencia emprega un camiño rápido puramente en pila para caracteres kanji + determinación vectorial de fronteiras con `fearless_simd`, e o estado estacionario de `cut_each` sen asignacións en montón; en toda a biblioteca `#![forbid(unsafe_code)]`.

## Avaliación de rendemento

${ ./bench.md }

## Uso e modos de segmentación

O seguinte exemplo segue a mesma lóxica que [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. A instancia global MCUT lista para usar demostra os modos preciso, de segmentación completa e de busca
  let text = "a ponte do Yangtzé en Nanquín";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Recollida automática de idiomas mesturados, chinés tradicional e identificadores en inglés / dixitales / versión
  let mixed = "Probas unitarias no código de Qdrant, Rust 1.85 admite UTF-8 e GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Motor de busca mixto en chinés tradicional, xaponés e Rust 1.85";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Saída en fluxo sen asignacións en montón, conservando simultaneamente os offsets en bytes de espazos e puntuación
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, mundo 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Sobrescritura mediante cobertura cero copias do dicionario de usuario .mdict precompilado (compatible con termos específicos de múltiples linguaxes, como Rust e o modelo GPT-4o)
  let owned = OwnedUserDict::from_word_li(["linguaxe Rust", "modelo GPT-4o"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Gústame usar a linguaxe Rust para chamar o modelo GPT-4o", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Incorporar un novo idioma a través de LangCut, conservando a roteamento interna de mestura multilingüe
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Nanquín!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Ver os datos estatísticos do modelo baleiro sen copia
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Modos de segmentación

- `CutMode::Precise`: segmentación óptima en un único paso segundo a puntuación de fronteiras puntuais, coidando a protección de clusters silábicos TCC en tailandés e as fronteiras duras do dicionario de usuario.
- `CutMode::Search`: sobre a base das palabras precisas, engade subpalabras de 2/3 caracteres correspondentes ao dicionario para palabras de máis de 2 caracteres; as longas palabras non lexemadas que non corresponden a subpalabras do dicionario divídense en fronteiras débiles segundo un limiar negativo e despois emítese a palabra orixinal, mellorando a recuperación do índice inverso do motor de busca.
- `CutMode::Full`: enumera todas as coincidencias de prefixo no dicionario (incluíndo dicionarios de usuario que atravesan sistemas de escritura), ideal para análise de coincidencias no dicionario; os kanji sen coincidencia recórrense como caracteres individuais, o xaponés por segmentos finos de escritura e o tailandés por clusters TCC.

As familias de lingua non separadas por espazos (coreano, inglés, ruso, árabe, grego, hebreo, devanagari, etc.) conservan automaticamente nos modos preciso e de busca a apóstrofo, o guion, o guión baixo e os separadores de miles / o punto decimal no interior das palabras (p. ex. `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), e os números marícanse uniformemente como `TokenKind::Number`.

### Desagregación por capas do vocabulario e recorte de características

Os pesos do modelo divídense en 6 crates de datos con cero dependencias `#![no_std]` segundo «idioma × escala», acedidos baixo un control estrito mediante `dep:` para baixar só o necesario; ao actualizar só o crate de algoritmo non é preciso volver a descargar os datos do dicionario. Cando as características de vocabulario amplo e reducido do mesmo idioma están activas ao mesmo tempo (p. ex. `--all-features` ou mestura de varias dependencias), selecciónase prioritariamente o vocabulario amplo de forma aditiva e o eliminalo o ligador de código morto:

| Característica / paquete de vocabulario | Vocabulario / tamaño de slots | Tamaño orixinal | Descarga comprimida (`gz`) | `word_F1` de avaliación retido |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`, predeterminado） | 158.000 palabras / 328.032 ranuras | 4.15 MiB | 2.12 MiB | chinés simplificado `0.9804`（fronteira `0.9930`）· chinés tradicional `0.9591` |
| `mcut_ja`（`ja`, predeterminado） | 60.000 palabras / 161.960 ranuras | 2.09 MiB | 1.03 MiB | xaponés `0.9843`（fronteira `0.9943`） |
| `mcut_th`（`th`, predeterminado） | 35.000 palabras / 158.360 ranuras | 1.99 MiB | 1.00 MiB | tailandés `0.9214`（fronteira `0.9703`） |
| `mcut_zh_sm`（`zh-sm`） | 48.000 palabras / 101.360 ranuras | 1.35 MiB | 0.68 MiB | chinés simplificado `0.9162`（fronteira `0.9695`）· chinés tradicional `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25.000 palabras / 60.328 ranuras | 0.82 MiB | 0.39 MiB |
| `mcut_th_sm`（`th-sm`） | 24.000 palabras / 108.576 ranuras | 1.37 MiB | 0.68 MiB | tailandés `0.9015`（fronteira `0.9629`） |

- Características predeterminadas: `default = ["global", "lg"]`（activa o `MCUT` global e os glosarios extensos de `zh`/`ja`/`th`; suma das tres linguas: `8.23 MiB` orixinal / `4.15 MiB` en descarga `gz`）.
- Construción lixeira para bordo: `default-features = false, features = ["global", "sm"]` (vocabularios reducidos de tres idiomas, total `3,54 MiB` orixinal / `1,76 MiB` de descarga `gz`).
- Recorte e mestura por idioma: permítese activar só `zh` ou mesturas como `["global", "zh", "ja-sm"]`.
- Incorporación externa cero: `default-features = false` non incorpora de todo o modelo nin `MCUT`; combinado con `Model::from_slice` / `UserDict::from_slice` mapea directamente sen copia fatións `mmap` en tempo de execución; cando se sobrescribe un idioma mediante `Cutter::builder().with_model(model)`, as páxinas `.rodata` integradas correspondentes non se acceden de todo.

## Resultado da segmentación en frases comúns en chinés

A continuación, a saída real de `MCUT` midida con `mcut_bench -- --sample` en frases ambíguas comúns en chinés, frases en chinés tradicional e frases con mestura multilingüe:

| Orixinal | Modo Precise | Modo Search |
|---|---|---|
| a ponte do Yangtzé en Nanquín | Nanquín / ponte do Yangtzé | Nanquín / Nanquín / Yangtzé / ponte / ponte do Yangtzé |
| os casados e os non casados aínda | casados / os / e / non / casados / os | casados / os / e / non / casados / os |
| estudar a orixe da vida | estudar / vida / da / orixe | estudar / vida / da / orixe |
| rematou a subasta de pelota de ping-pong | pelota de ping-pong / subasta / rematou | ping / pelota de ping-pong / subasta / rematou |
| día de choiva, o hóspede queda; día, queda ou non queda | día de choiva / quedar / hóspede / día / quedar / non quedar | choiva / día de choiva / día de choiva / quedar / hóspede / día / quedar / non quedar |
| A xefa de TIC percorre cada mes os servizos subordinados e debe dicirlles en persoa a instalación de 24 conmutadores e outros dispositivos técnicos | xefe / TIC / percorre / cada mes / servizos / subordinados / sempre / debe / en persoa / dicirlles / 24 / conmutadores / etc. / técnicos / dispositivos / de / instalación / traballo | xefe / TIC / percorre / cada mes / servizos / subordinados / sempre / debe / en persoa / dicirlles / 24 / conmutación / conmutadores / etc. / técnico / técnicos / dispositivos / de / instalación / traballo |
| O Banco do Pobo da China anunciou a baixa da taxa de provisións de depósitos | Banco do Pobo da China / anunciou / baixar / depósitos / provisións / taxa | China / pobo / Pobo / banco / Pobo da China / Banco do Pobo da China / anunciou / baixar / depósitos / provisión / provisións / taxa |
| Rust 1.85 admite UTF-8, GPT-4o e busca de texto completo de alto rendemento en v1.20.3 | Rust / 1.85 / admite / UTF-8 / GPT-4o / e / v1.20.3 / alto rendemento / texto / busca | Rust / 1.85 / admite / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / e / v1.20.3 / v1 / 20 / 3 / rendemento / alto rendemento / texto / busca |
| desenvolvo motores de busca en C++ e Rust | eu / desenvolvo / C++ / e / Rust / linguaxe / desenvolver / motor de busca | eu / desenvolvo / C++ / e / Rust / linguaxe / desenvolver / buscar / índice / motor / motor de busca |
| Hoxe vou á ponte do Yangtzé en Nanquín. Mañá probarei en Tokio. | hoxe / ir / Nanquín / ponte do Yangtzé / mañá / - / Tokio / - / probar / - / - | hoxe / ir / Nanquín / Nanquín / Yangtzé / ponte / ponte do Yangtzé / mañá / - / Tokio / - / proba / probar / probar / - / - |
| Motor de busca en chinés tradicional e sistema de base de datos de intelixencia artificial | chinés tradicional / busca / motor / e / intelixencia artificial / base de datos / sistema | chinés tradicional / busca / motor / e / intelixencia / artificial / intelixencia artificial / datos / base de datos / sistema |
| O goberno municipal de Taipé impulsa a tecnoloxía do ferrocarril de alta velocidade e do processamento de linguaxe natural | Taipé / goberno municipal / impulsar / ferrocarril de alta velocidade / e / linguaxe natural / processamento / tecnoloxía / Taipé / goberno municipal / impulsar / alta / ferrocarril / ferrocarril de alta velocidade / e / natural / linguaxe / linguaxe natural / processamento / tecnoloxía |
| Motor de busca mixto en chinés tradicional, xaponés (テスト) e Rust 1.85 | chinés tradicional / chinés / e / Xapón / idioma / test / e / Rust / 1.85 / mixto / busca / motor | chinés tradicional / chinés / e / Xapón / idioma / tes / to / test / e / Rust / 1.85 / mixto / busca / motor |

As novas palabras e os termos sociais contemporáneos tamén se segmentan naturalmente sen necesidade de regras manuais (ex.: `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). No caso de termos específicos interalfabéticos como `C++`, `Rust语言`, `GPT-4o模型`, pódese bloquear a palabra completa directamente mediante o diccionario de usuario `.mdict` preconstruído (ver paso 4 da sección anterior).

## Algoritmo e deseño

- Clasificación lineal por puntos vectorizada en bloques (PLC): inspirado en [Vaporetto](https://arxiv.org/abs/2406.17185), modela a segmentación de palabras como unha puntuación lineal en cada espazo entre caracteres, eliminando por completo a parrilla de Viterbi e os arrays dinámicos de montón. A vía regular emprega un buffer contiguo de pilha de 128 slots fixos xunto cun recorte por prefixos mediante [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` para a determinación de fronteiras por lotes; as frases curtas puras en caracteres chineses BMP caen ademais nunha vía rápida de pilha mínima, decodificando directamente en pasos de 3 bytes, aplicando de antemán o sesgo de tipo `HAN4` e, baixo a premisa matematicamente probada de ausencia de desbordamento en `i16`, usando acumulación por `wrapping_add` dunha única instrución, cunha memoria de traballo adicional constante $O(1)$. O modo `Search` reutiliza os resultados de acertos de diccionario de 2/3 caracteres rexistrados na máscara de bits `u64`/`u128` durante a fase de puntuación, evitando a consulta secundaria para palabras longas.
- Árbore de prefixos fusionada SWAR SwissTable de 8 slots (`FusedTrie`): fusiona os pesos de caracteres únicos, os pesos de 2/3-gramas e a coincidencia de prefixos en diccionarios de dous niveis nunha mesma estrutura estática sen copia, validando mediante fendas de grupos de slots fixos durante a carga e evitando a segmentación e a sobrecarga de división na vía quente. Os caracteres chineses BMP da zona quente mapean, nun só paso mediante un array de acceso directo, a un ID de carácter compacto de 14 bits; a táboa de pesos de 4 bytes para caracteres únicos permanece residente na caché L1; os slots de transición de profundidade ≥ 2 usan unha comparación concurrente de etiquetas de 7 bits SWAR sen acarreo en `u64` con 8 slots por grupo, polo que aproximadamente o 95 % das consultas sen acerto rematan despois de cargar o byte de control do carácter único, sen tocar a táboa principal de slots; os nós internos levan ademais un filtro de Bloom de 20 bits para os nós fillos e bits de nivel forte/débil da lista de palabras de 2 bits, xunto cunha carga anticipada por software 4 palabras por adiante para encubrir a latencia de acceso á memoria.
- Escaneo vectorial de SIMD de fronteiras de frase e roteamento entre sistemas de escritura: os documentos sen hiragana usan `fearless_simd` `u8x16` para un xuízo rápido de todo o segmento e omiten directamente a división por frases; a puntuación CJK e os símbolos a ancho completo evitan as buscas lentas na táboa Unicode mediante camiños rápidos por intervalos; os documentos con hiragana combinan hiragana co 515 kanji mutuamente excluídos entre chinés e xaponés (busca de mapa de bits `[u64; 328]` en tempo de compilación `O(1)`) para determinar automaticamente o roteamento de segmentación chinés, xaponés ou mestura intrasentencial.
- Abstracción unificada de trait sen custo: `Cut` unifica as entradas de `MCUT`, `Cutter` e `PlcSegmenter`; `LangCut` e `LangPack` amplían novos idiomas a través da cadea xenerica en tempo de compilación `LangChain<L, E>` (ou fatión / `Vec`), e o marcador de tamaño cero `NoLang::IS_EMPTY` elimina ramificacións superfluas en tempo de compilación.
- Formato binario `.mcut` e `.mdict`: `.mcut` (cabeza de ficheiro de 80 bytes que inclúe 30 bytes de pesos do dicionario de dous niveis + táboa de tipos + `FusedTrie`) e `.mdict` (cabeza de ficheiro de 32 bytes + marcadores de mestura de sistemas de escritura + FST acíclico mínimo de Daciuk) inclúen ambos un magic number, comprobación de límites en tempo de carga e suma de control `ihash::hash32`; superada a validación, pódese referenciar sen copia.

## Entrenamento sen conexión e dicionarios preconstruídos

O diccionario preconstruído mantén unha iteración continua e o corpus actúalise máis ao día que nas listas de palabras estáticas tradicionais: ademais dos corporios básicos de `Ultra-FineWeb-zh`, `FineWeb-2` e Universal Dependencies, incorpóranse termos en tempo real da rede social [Bluesky](https://bsky.network/), de forma que novas palabras contemporáneas como `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` segmentanse con precisión desde o primeiro uso.

O corpus completo, o rastreador e as ferramentas de entrenamento están aloxadas independentemente en [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Recollida de corpus social baseada en PageRank (`mcut_train crawl`): combínase fluxos en directo e semillas temáticas para construir un grafo de relacións de seguimento multilingüe; mediante Personalized PageRank sensible ao tema, filtranse contas activas (predeterminado `min_follower = 10`; para o chinés simplificado e tradicional non hai límite, recóllense todas as dispoñibles). Tras filtrar contas con pouca actividade de publicación e de seguimento inflado, o resultado guárdase en directorios por lingua (`data/{zh,zh-TW,ja,th}`) cun ficheiro [NestedText](https://nestedtext.org/) (`.nt`) por autor; antes da escrita, realízase automaticamente unha deduplicación de publicacións orixinais dentro dun mesmo autor mediante SimHash, e dispónse de actualización incremental desde `last_rkey`.
- Desduplicación por hash semántico (`mcut_train dedup`): uso do SimHash de Charikar de 64 bits cun LSH de 5 bandas (distancia de Hamming non superior a 4 para determinar similaridade) para desduplicar entre publicacións e segmentar orazóns independentes, coa saída sincronizada dun fluxo de corpus con marca de autor para medir a distribución entre autores.
- Minería de palabras novas sen supervisión en dous fluxos (`mcut_train mine`): combínase o corpus web multishard co fluxo de corpus social multiautor, aplicando de forma integrada a información mutua Min-Split (PMI), a entropía de ramas esquerda/dereita ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), o número de tipos de adxacentes ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) e a corrección de absorción de subcadeas por C-value para descubrir palabras novas, filtrando fragmentos e ruxe mediante `filter/*.txt` e auditoría manual do vocabulario.
- Fronteiras de categoría gramatical de AutoPhrase + autodestilación EM-MDL a nivel de palabra (`mcut_train em-segment`): inspirado en [AutoPhrase](https://arxiv.org/abs/1702.04457) e no LM de unigrama ([Kudo 2018](https://arxiv.org/abs/1804.10959)), só se incorporan ao vocabulario as palabras novas de alta coherencia que superan as probas de fronteiras de categoría gramatical e de ganancia de compresión MDL a nivel de palabra; execútanse 3 roteos de resegmentación Viterbi EM e fusiónanse coas novas palabras sociais en chinés tradicional reais mediante OpenCC (`s2twp`/`s2hk`) para xerar vocabularios de dous niveis: núcleo / extensión.
- SVM lineal L1-L2 e recorte por grao de influencia (`mcut_train train`): resólvese cun descenso de coordenadas a SVM lineal L2-loss regularizado en L1, e selecciónanse os n-gramas de maior retorno segundo a influencia ponderada por frecuencia $\sum |w| \cdot \sqrt{f}$, cuantifícanse e empaquétanse como `.mcut`.

Cando sexa preciso recoller periodicamente o corpus social máis recente e reentrenar para actualizar o dicionario, execútense os seguintes pasos:

```bash
# 1. Clonar o repositorio independente de corpus e entrenamento
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Recollida incremental baseada en PageRank do corpus máis recente de Bluesky en data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Desduplicación por hash semántico, minería de novas palabras en dous fluxos, resegmentación EM e reentrenamento dos 6 modelos en mcut_dict
./script/train_all.sh

# 4. Auditar a lista OOV de novas palabras e comparar a segmentación entre modelos novo e antigo (engádense as palabras de ruxe a filter/zh.txt e reláncese)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Compilar o dicionario de texto a un dicionario binario .mdict sen copia, ou ver os estatísticos do modelo / dicionario
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Detalle da avaliación de rendemento

${ ./bench/detail.md }
