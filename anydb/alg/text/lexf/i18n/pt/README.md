# lexf

Em busca full-text, o usuário que procura `cut` espera encontrar `cutting`, que procura `数据库` espera encontrar `數據庫`, que procura `1000.5` espera encontrar `1,000.50`.

O `lexf` expande cada palavra tokenizada em diversas formas de busca: primeiro a forma original normalizada, depois a raiz e as variantes.

A construção do índice e a consulta usam o mesmo conjunto de regras de expansão; as duas pontas se alinham naturalmente, e a recuperação é possível ao cruzar flexão, tradicional/simplificado e formatos de escrita.

Todos os recursos são baseados em algoritmos e tabelas de código embutidas, sem carregar dicionários ou modelos, sem dependências externas, sem `unsafe`.

Projetado para ser usado em conjunto com os resultados de segmentação de texto do [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) no modo `CutMode::Search`, a saída pode ser gravada diretamente em um índice de texto completo compatível com PostgreSQL.

## Uso

```rust
//! Expande o termo de busca em formas normalizadas e radicais

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Lado do índice: cada palavra fornece a forma original, além de raiz e variantes
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("base de dados", cfg), ["base de dados", "base de dados"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Lado da consulta: buscas por prefixo e frases exatas não extraem radical
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Em conjunto com o mcut: detecta o idioma do trecho completo uma única vez, e todas as palavras reutilizam o mesmo conjunto de buffers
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

Saída:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Regras de expansão

Todas as palavras passam primeiro por normalização geral: converter para minúsculas, converter caracteres full-width para half-width, converter dígitos decimais de cada escrita para dígitos ASCII, unificar aspas curvas, diversos tipos de hífens e espaços, remover símbolos combinantes.

Em seguida, o processamento é direcionado de acordo com a escrita presente na palavra:

| Escrita | Normalização | Radical |
|---|---|---|
| Letras latinas | Remover diacríticos (`café` → `cafe`); dígrafos alemães (`häuser` → `haeuser`); unir palavras com hífen em dois segmentos (`e-mail` → `email`) | Inglês usa Snowball Porter2 com lematização (`studies` → `study`); alemão, francês, espanhol, português, italiano, holandês, sueco e turco usam regras Snowball simplificadas |
| Han | Tradicional para simplificado (tabela OpenCC) | Nenhum |
| Kana japonês | Katakana half-width para full-width, katakana para hiragana | Remover formas de cortesia e finais flexionais (`ます`, `ました`, etc.) |
| Coreano | Nenhum | Remover partículas e finais (`를`, `에서`, etc.) |
| Círilico | `ё` → `е` | Snowball russo |
| Árabe | Remover diacríticos vocálicos, unificar variantes como alef, taa marbuta | Strip prefixos/sufixos Light10 |
| Grego | Remover acentos, `ς` → `σ` | Sufixos flexionais comuns |

Palavras puramente numéricas e alfanuméricas são tratadas separadamente:

- Numéricas puras: remover vírgulas de separação de milhar (somente quando seguidas de grupos de três dígitos, `3,14` não é afetado), remover zeros no final da parte decimal.
- Alfanuméricas (`gpt-4o`, `v1.2.0`): apenas normalização, sem extração de radical.

Palavras latinas com hífen não têm radical extraído.

## Interface

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Expande uma palavra, chamando `emit` a cada forma obtida.

A ordem de saída é fixa: forma normalizada original primeiro, depois variantes normalizadas, por último o radical.

A saída já é deduplicada; formas vazias não são emitidas; no máximo `cfg.max_form` formas.

Espaços em branco nas extremidades são ignorados; palavras vazias não produzem nenhuma forma.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Versão conveniente de `expand_each`, com resultado coletado em `Vec<String>`.

Cada chamada aloca um novo buffer; para processamento em lote, use `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: dica de idioma, padrão `LangHint::Auto`. Han, kana, coreano, etc., têm o tratamento determinado pela própria escrita; este campo afeta principalmente qual conjunto de regras de radical é aplicado a palavras latinas.
- `max_form`: número máximo de formas por palavra, padrão `DEFAULT_MAX_FORM` (6). Se for 0, nada é emitido.
- `mode`: profundidade de expansão, padrão `Mode::NormAndStem`.

Quando `lang` é `Auto`, palavras latinas têm o idioma determinado pelos diacríticos de cada palavra; sem diacríticos, são tratadas como inglês.

Quando `lang` é especificado como chinês, japonês ou outro idioma não latino, as palavras latinas contidas são tratadas como inglês.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: apenas normalização. Usado em buscas por prefixo (ex.: `'cutin':*`) e frases exatas, para evitar que o radical altere o prefixo.
- `NormAndStem`: normalização + radical, usado na construção do índice e em consultas comuns.

### Scratch

```rust
pub struct Scratch
```

Buffer de trabalho reutilizável.

Passar o mesmo `Scratch` repetidamente em loops; ao processar cada palavra, não há mais alocação em heap.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Dica de idioma.

`LangHint::from_code` aceita códigos ISO ou nomes de configuração de busca full-text do PostgreSQL, sem distinção de maiúsculas/minúsculas, ex.: `"de"`, `"German"`; retorna `None` quando não é reconhecido.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Detecta o idioma principal de um trecho de texto; adequado para detectar uma vez por documento inteiro e inserir o resultado em `LexConfig::lang`.

Escritas não latinas são contadas por bloco Unicode dos caracteres; prevalece o de maior contagem. Quando a proporção de kana for suficiente, os han no mesmo trecho são contados como japonês.

Escritas latinas: pontuação combinando diacríticos específicos do idioma e palavras funcionais exclusivas de cada idioma na tabela de stop-words do Snowball.

Se não contiver letras das escritas suportadas, retorna `LangHint::Other`; se a escrita latina não puder ser distinguida, retorna `LangHint::En`.
