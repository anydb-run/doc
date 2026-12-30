# mcut

Zero-copy, baixa memória, alto throughput, biblioteca de segmentação de palavras com suporte a mistura multilíngue (chinês simplificado, chinês tradicional, japonês, tailandês, etc.), voltada para busca em texto integral, posicionamento de destaque e cenários com recursos limitados.

Novas palavras e termos quentes das redes sociais contemporâneas são segmentadas naturalmente, sem regras manuais (ex.: `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Para termos técnicos interalfabéticos como `C++`, `Rust语言`, `GPT-4o模型`, dicionários `.mdict` pré-construídos permitem fixar o token inteiro diretamente.

Expõe apenas uma interface unificada de reconhecimento multilíngue automático: a instância global `MCUT` pronta para uso e o configurável `Cutter::builder()` implementam ambos o trait de despacho estático com custo zero `Cut`. O crate de lógica central `mcut` está totalmente desacoplado dos pacotes de modelos opcionais divididos por idioma (por padrão incorpora o vocabulário de grande porte; também é possível optar pelo vocabulário reduzido ou removê-los completamente com montagem externa); todos os modelos são mapeados sob demanda via fatias somente leitura `&'static [u8]` com paginação sob falta, com zero alocação na pilha na inicialização a frio; a inferência emprega um caminho rápido em pilha para ideogramas puros + detecção vetorial de fronteiras via `fearless_simd`, `cut_each` em estado estacionário com zero alocação na pilha, e a biblioteca inteira declara `#![forbid(unsafe_code)]`.

## Avaliação de desempenho

${ ./bench.md }

## Uso e modos de segmentação

O exemplo a seguir é logicamente consistente com [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. A instância global MCUT pronta para uso demonstra os modos preciso, segmentação completa e de pesquisa
  let text = "Ponte do Rio Yangtze em Nanjing";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Reconhecimento automático de idiomas misturados, chinês tradicional e identificadores em inglês/números/versiones
  let mixed = "Teste unitário no código do Qdrant, Rust 1.85 suporta UTF-8 e GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Motor de pesquisa híbrida em chinês tradicional, japonês e Rust 1.85";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Saída em streaming sem alocação na pilha, preservando deslocamentos de bytes de espaços e pontuação
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, mundo 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Pré-construção de .mdict com zero-copy para sobreposição de dicionário do usuário (suporta termos especializados inter-script, como Rust / GPT-4o, etc.)
  let owned = OwnedUserDict::from_word_li(["Rust语言", "GPT-4o模型"]).expect("dicionário de usuário válido");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Gosto de usar a linguagem Rust para chamar o modelo GPT-4o", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Adicionar novos idiomas via LangCut, mantendo a roteação multilíngue mista integrada
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດ� Nanjing!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Visualizar estatísticas do modelo vazio com cópia zero
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Modos de segmentação

- `CutMode::Precise`: segmentação ótima em uma única passada com base nas pontuações de fronteiras pontuais, protegendo simultaneamente clusters de sílabas TCC em tailandês e fronteiras rígidas do dicionário de usuário.
- `CutMode::Search`: sobre os termos precisos, adiciona subpalavras de 2/3 caracteres com acerto no dicionário para palavras com mais de 2 caracteres; termos desconhecidos longos sem correspondência a subpalavras do dicionário são divididos em fronteiras fracas pelo limiar negativo e a palavra original é emitida, aumentando a recuperação do índice invertido do mecanismo de busca.
- `CutMode::Full`: enumera todos os correspondentes de prefixo no dicionário (incluindo dicionário de usuário cross-script), ideal para análise de acertos de dicionário; ideogramas sem acerto caem para caracteres individuais, japonês para segmentos de script fino e tailandês para clusters TCC.

Famílias de escrita não separadas por espaço (coreano, inglês, russo, árabe, grego, hebraico, devanágari etc.) preservam automaticamente apóstrofos, hífens, sublinhados e conectores de milhar/decimal dentro de palavras nos modos preciso e de pesquisa (ex.: `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`); números são uniformemente marcados como `TokenKind::Number`.

### Divisão em camadas do vocabulário e poda de recursos

Os pesos dos modelos são divididos por "idioma × escala" em 6 crates de dados `#![no_std]` sem dependências, obtidos sob demanda mediante controle rigoroso por `dep:`; futuramente, ao atualizar apenas o crate de algoritmos, não é necessário redirecionar os dados de dicionário. Quando os recursos de vocabulário grande/pequeno do mesmo idioma estão simultaneamente ativados (ex.: `--all-features` ou mistura de múltiplas dependências), o vocabulário grande tem prioridade por aditividade e o vocabulário pequeno é eliminado pelo dead-code elimination do linker:

| Recurso / pacote de vocabulário | Vocabulário / escala de slots | Tamanho original | Download comprimido (`gz`) | `word_F1` de avaliação retido |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`, padrão） | 158.000 palavras / 328.032 slots | 4,15 MiB | 2,12 MiB | chinês simplificado `0.9804` (limite `0.9930`) · chinês tradicional `0.9591` |
| `mcut_ja`（`ja`, padrão） | 60.000 palavras / 161.960 slots | 2,09 MiB | 1,03 MiB | japonês `0.9843` (limite `0.9943`) |
| `mcut_th`（`th`, padrão） | 35.000 palavras / 158.360 slots | 1,99 MiB | 1,00 MiB | tailandês `0.9214` (limite `0.9703`) |
| `mcut_zh_sm`（`zh-sm`） | 48.000 palavras / 101.360 slots | 1,35 MiB | 0,68 MiB | chinês simplificado `0.9162` (limite `0.9695`) · chinês tradicional `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25.000 palavras / 60.328 slots | 0,82 MiB | 0,39 MiB | japonês `0.9816` (limite `0.9933`) |
| `mcut_th_sm`（`th-sm`） | 24.000 palavras / 108.576 slots | 1,37 MiB | 0,68 MiB | tailandês `0.9015` (limite `0.9629`) |

- Recurso padrão: `default = ["global", "lg"]` (habilita o `MCUT` global e os vocabulários grandes `zh`/`ja`/`th`, totalizando `8.23 MiB` brutos / `4.15 MiB` de download `gz` para os três idiomas).
- Build leve de edge: `default-features = false, features = ["global", "sm"]` (dicionários pequenos de três línguas totalizam `3.54 MiB` bruto / `1.76 MiB` download `gz`).
- Poda por idioma e combinação: suporta ativar apenas `zh` ou misturar como `["global", "zh", "ja-sm"]`.
- Incorporação externa zero: `default-features = false` não incorpora modelos nem `MCUT`; em conjunto com `Model::from_slice` / `UserDict::from_slice`, mapeia diretamente fatias de `mmap` em tempo de execução com cópia zero; ao sobrescrever um idioma via `Cutter::builder().with_model(model)`, as páginas `.rodata` integradas correspondentes não são acessadas.

## Efeito de segmentação em frases comuns em chinês

A seguir, a saída real do `MCUT` em frases ambíguas comuns em chinês, frases em chinês tradicional e frases com múltiplos idiomas misturados, via `mcut_bench -- --sample`:

| Original | Modo Precise | Modo Search |
|---|---|---|
| Ponte do Rio Yangtze em Nanjing | Nanjing / Ponte do Yangtze | Nanjing / Nanjing / Yangtze / ponte / Ponte do Yangtze |
| Os / casados / e / os / ainda não / casados | Os / casados / e / os / ainda não / casados | Os / casados / e / os / ainda não / casados |
| Estudo da origem da vida | estudo / vida / da / origem | estudo / vida / da / origem |
| O leilão de tênis de mesa terminou | tênis de mesa / leilão / terminou | tênis / tênis de mesa / leilão / terminou |
| Dia de chuva, reter ou não reter o visitante | dia de chuva / reter / visitante / dia / reter visitante / não reter | chuva / dia de chuva / dia de chuva / reter / visitante / dia / reter visitante / não reter |
| A funcionária do Ministério da Indústria e Tecnologia da Informação, ao passar mensalmente pelos departamentos subordinados, deve instruir pessoalmente a instalação de 24 comutadores e outros dispositivos técnicos | minis / indús / tria / funcio / nária / mensal / mente / passa / por / departa / mento / todos / deve / pessoal / mente / instru / ir / 24 / unid / comutador / etc / técnico / dispositivo / da / instala / ção / tarefa | minis / indús / tria / funcio / nária / mensal / mente / passa / por / departa / mento / todos / deve / pessoal / mente / instru / ir / 24 / unid / troca / comutador / etc / técnica / técnico / dispositivo / da / instala / ção / tarefa |
| O Banco Popular da China anuncia o corte da taxa de depósitos compulsórios | Banco Popular da China / anuncia / corte / depósito / reserva / taxa | China / povo / banco / Banco Popular da China / anuncia / corte / depósito / preparação / reserva / taxa |
| Rust 1.85 suporta busca em texto integral de alto desempenho com UTF-8, GPT-4o e v1.20.3 | Rust / 1.85 / suporta / UTF-8 / GPT-4o / e / v1.20.3 / alto desempenho / texto integral / busca | Rust / 1.85 / suporta / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / e / v1.20.3 / v1 / 20 / 3 / desempenho / alto desempenho / texto integral / busca |
| Eu desenvolvo mecanismos de pesquisa em C++ e Rust | eu / uso / C / e / Rust / linguagem / desenvolvo / mecanismo de pesquisa | eu / uso / C / e / Rust / linguagem / desenvolvo / pesquisa / índice / mecanismo / mecanismo de pesquisa |
| Hoje vou à Ponte do Rio Yangtze em Nanjing. Amanhã testarei em Tóquio. | hoje / ir / Nanjing / Ponte do Yangtze / amanhã / (tema) / Tóquio / em / teste / fazer / (aux) | hoje / ir / Nanjing / Nanjing / Yangtze / ponte / Ponte do Yangtze / amanhã / (tema) / Tóquio / em / te / ste / teste / fazer / (aux) |
| Motor de pesquisa em chinês tradicional e sistema de base de dados de inteligência artificial | chinês / tradicional / pesquisa / motor / e / inteligência artificial / base de dados / sistema | chinês / tradicional / pesquisa / motor / e / inteligência / artificial / inteligência artificial / dados / base de dados / sistema |
| O governo de Taipei promove a ferrovia de alta velocidade e a tecnologia de processamento de linguagem natural | Taipei / governo / promover / ferrovia de alta velocidade / e / linguagem natural / processamento / tecnologia | Taipei / Taipei / governo / promover / alta / ferrovia / ferrovia de alta velocidade / e / linguagem / natural / linguagem natural / processamento / tecnologia |
| Mecanismo de pesquisa misto de chinês tradicional, japonês テスト e Rust 1.85 | Tradicional / Chinês / e / Japão / língua / テスト / e / Rust / 1.85 / Misto / Pesquisa / Mecanismo | Tradicional / Chinês / e / Japão / língua / テス / スト / テスト / e / Rust / 1.85 / Misto / Pesquisa / Mecanismo |

Palavras novas e termos em alta das redes sociais contemporâneas também não exigem regras manuais para uma segmentação natural (por exemplo, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Para termos de domínio específico que atravessam diferentes sistemas de escrita, como `C++`, `Rust语言` e `GPT-4o模型`, é possível fixar a palavra inteira diretamente por meio de um dicionário de usuário `.mdict` pré-construído (ver passo 4 da seção anterior).

## Algoritmo e projeto

- Classificação Linear Ponto a Ponto Vetorizada por Blocos (PLC): Inspirado no [Vaporetto](https://arxiv.org/abs/2406.17185), modela a segmentação como pontuação linear em cada lacuna entre caracteres, eliminando de vez a treliça de Viterbi e os arrays dinâmicos em heap. O caminho regular emprega um buffer contíguo de pilha fixo de 128 slots em conjunto com o [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` para determinação em lote de fronteiras com poda de prefixo; frases curtas de ideogramas chineses puros em BMP caem ainda num caminho rápido minimalista de pilha, decodificando diretamente com passo de 3 bytes, pré-dobrando o viés de tipo `HAN4` e usando acumulação por instrução única `wrapping_add` sob a premissa matematicamente comprovada de ausência de estouro de `i16`, com memória de trabalho adicional constante $O(1)$. O modo `Search` reutiliza os resultados de acerto de dicionário de 2/3 caracteres registrados em máscaras de bits `u64`/`u128` durante a fase de pontuação, dispensando a segunda consulta para palavras longas.
- Trie Fundido de Tabela Suíça SWAR com 8 slots (`FusedTrie`): Funde pesos de caracteres individuais, pesos de 2/3-gramas e correspondência de prefixos de dicionário em dois níveis na mesma estrutura estática sem cópia, validando por fatias de grupos de slots fixos no período de carga, evitando segmentação e sobrecarga de divisão no caminho quente. Ideogramas chineses em zona quente de BMP são mapeados num único passo via array de indexação direta para IDs de caracteres compactos de 14 bits; a tabela de pesos de caracteres individuais de 4 bytes reside permanentemente na cache L1; slots de transição em profundidade ≥ 2 empregam comparação paralela de rótulos SWAR de 7 bits sem carry em `u64` por grupo de 8 slots, com cerca de 95% das consultas sem acerto terminando após a carga do byte de controle de caractere individual sem tocar na tabela principal de slots; nós internos carregam adicionalmente um filtro de Bloom de filhos de 20 bits e 2 bits de nível forte/fraco do léxico, combinados com pré-busca por software 4 caracteres à frente para mascarar a latência de acesso à memória.
- Varredura de fronteiras de sentença por SIMD e roteamento cross-script: documentos sem kana passam por julgamento rápido de segmento inteiro via `u8x16` do `fearless_simd`, pulando diretamente a segmentação por sentença; pontuação CJK e símbolos de largura total passam por caminho rápido de intervalos, evitando consultas à tabela lenta de Unicode; documentos com kana combinam kana e 515 ideogramas mutuamente exclusivos entre chinês e japonês (`O(1)` em tempo de compilação, tabela de bitmaps `[u64; 328]`) para determinar automaticamente o roteamento de segmentação por chinês, japonês ou mistura intra-sentença.
- Abstração unificada de trait com custo zero: `Cut` unifica as entradas `MCUT`, `Cutter` e `PlcSegmenter`; `LangCut` e `LangPack` estendem novos idiomas por meio da cadeia genérica em tempo de compilação `LangChain<L, E>` (ou fatia/`Vec`); o placeholder de tamanho zero `NoLang::IS_EMPTY` elimina ramos desnecessários em tempo de compilação.
- Formatos binários `.mcut` e `.mdict`: `.mcut` (cabeçalho de 80 bytes contendo pesos de 30 bytes de dicionário de duas camadas + tabela de tipos + `FusedTrie`) e `.mdict` (cabeçalho de 32 bytes + marcação de script misto + FST acíclico mínimo de Daciuk) incluem ambos mágico, verificação de estouro em tempo de carregamento e soma de verificação `ihash::hash32`; após validação, a referência é feita com cópia zero.

## Treinamento offline e dicionários pré-construídos

Os dicionários pré-construídos passam por iteração contínua, e o corpus é atualizado de forma mais oportuna do que os léxicos estáticos tradicionais: além dos corpora básicos `Ultra-FineWeb-zh`, `FineWeb-2` e Universal Dependencies, também se conecta aos termos em alta em tempo real da rede social real [Bluesky](https://bsky.network/), fazendo com que termos contemporâneos como `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包` e `青鳥` sejam segmentados com precisão desde o primeiro uso.

Corpus completos, crawlers e ferramentas de treinamento estão hospedados de forma independente em [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Coleta de corpus social baseada em PageRank (`mcut_train crawl`): combina streams ao vivo e sementes de tópicos para construir um grafo multilíngue de relações de seguidores, filtra contas ativas por meio de Personalized PageRank sensível ao tópico (padrão `min_follower = 10`; para chinês simplificado e tradicional não há limite máximo, coletando todas as disponíveis) e, após filtrar contas com poucas postagens e contas com seguidores inflados, armazena em diretórios por idioma em `data/{zh,zh-TW,ja,th}`, com um arquivo [NestedText](https://nestedtext.org/) (`.nt`) por pessoa; antes da gravação, executa automaticamente deduplicação de postagens originais dentro do mesmo autor e via SimHash, além de oferecer suporte a atualização incremental por checkpoint com `last_rkey`.
- Duplicação por hash semântico (`mcut_train dedup`): usa SimHash Charikar de 64 bits e LSH de 5 bandas (distância de Hamming ≤ 4 para detectar similaridade) para deduplicação entre posts e separação de sentenças independentes, emitindo simultaneamente fluxos de corpus identificados por autor para medir a distribuição entre autores.
- Mineração não supervisionada de novas palavras em fluxo duplo (`mcut_train mine`): funde corpus web multi-shard com fluxos de corpus social multi-autor, combinando informação mútua Min-Split (PMI), entropia de ramificação esquerda/direita ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), número de tipos de adjacência ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) e correção de absorção de subcadeias por C-value para descobrir novas palavras, e filtra fragmentos e ruído via `filter/*.txt` e auditoria manual do léxico.
- Fronteiras de POS do AutoPhrase + auto-destilação EM por MDL a nível de palavra (`mcut_train em-segment`): inspira-se no [AutoPhrase](https://arxiv.org/abs/1702.04457) e no Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), incorporando ao léxico apenas novas palavras de alta coesão que passam nos testes de fronteira de POS e ganho de compressão por MDL a nível de palavra, executando 3 rodadas de resegmentação EM Viterbi e fundindo com novas palavras sociais em chinês tradicional real via OpenCC (`s2twp`/`s2hk`) para gerar léxicos duplo-nível (core/estendido).
- SVM linear L1-L2 e poda por influência (`mcut_train train`): resolução por descida de coordenadas de SVM linear L2-loss regularizada em L1, selecionando n-grams de alto rendimento pela influência ponderada por frequência $\sum |w| \cdot \sqrt{f}$ e quantizando/pacotando em `.mcut`.

Ao precisar buscar periodicamente o corpus social mais recente e retreinar/atualizar os dicionários, execute os passos abaixo:

```bash
# 1. Clonar repositório independente de corpus e treinamento
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Coleta incremental baseada em PageRank dos corpus Bluesky mais recentes para data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Deduplicação por hash semântico, mineração de novas palavras em fluxo duplo, resegmentação EM e retreinamento de 6 níveis de modelos em mcut_dict
./script/train_all.sh

# 4. Auditar novas entradas OOV e comparar segmentação entre modelos antigo e novo (basta adicionar palavras de ruído a filter/zh.txt e reexecutar)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Compilar léxicos em texto para dicionários binários .mdict zero-copy, ou consultar estatísticas de modelo/dicionário
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Detalhes da avaliação de desempenho

${ ./bench/detail.md }
