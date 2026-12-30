# lexf

Na busca de texto completo, cando o usuario busca `cut` espera que se dispare `cutting`, cando busca `数据库` espera que se dispare `數據庫`, e cando busca `1000.5` espera que se dispare `1,000.50`.

`lexf` expande cada palabra tras a segmentación en varias formas de busca: primeiro presenta a forma orixinal normalizada, e despois a raíz e as variantes.

A construción do índice e a consulta usan as mesmas regras de expansión, polo que ambos os extremos alíñanse naturalmente, permitindo recuperar resultados a través de flexión, entre tradicional e simplificado, e entre distintos formatos de escritura.

Todas as regras están baseadas en algoritmos e codificacións integradas, sen cargar lexiconios nin modelos, sen dependencias externas, e non contén `unsafe`.

Deseñado para traballar en conxunción cos resultados de segmentación de `CutMode::Search` de [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md), a saída pódese escribir directamente nun índice de texto completo compatible con PostgreSQL.

## Uso

```rust
//! Expande a palabra de busca á forma normalizada e á raíz

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Lado do índice: cada palabra fornece a forma orixinal así como a raíz e as variantes
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("base de datos", cfg), ["base de datos", "base de datos"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Lado da consulta: as consultas por prefixo e as frases exactas non extraen a raíz
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Xunto con mcut: o texto completo detecta o idioma unha vez, e todas as palabras reutilizan o mesmo conxunto de búferes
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

## Regras de expansión

Todas as palabras fan primeiro unha normalización xeral: converter en minúsculas, converter caracteres de ancho completo a ancho medio, converter os díxitos decimais de cada escritura a díxitos ASCII, unificar comillas curvas, distintos guions e espazos, e eliminar símbolos de combinación.

A continuación, trátanse por separado segundo a escritura que apareza na palabra:

| Escritura | Normalización | Raíz |
|---|---|---|
| Letra latina | Eliminar diacríticos (`café` → `cafe`); duplas alemás (`häuser` → `haeuser`); unir palabras con guión de dúas partes (`e-mail` → `email`) | Inglés con Snowball Porter2 máis redución lexémica (`studies` → `study`); alemán, francés, español, portugués, italiano, neerlandés, sueco e turco con regras simplificadas de Snowball |
| Caracteres chinos | Tradicional a simplificado (táboas OpenCC) | Ninguna |
| Kana xaponesa | Katakana de ancho medio a ancho completo, katakana a hiragana | Eliminar sufixos de forma respectuosa e de flexión verbal (`ます`, `ました`, etc.) |
| Coreano | Ninguna | Eliminar partículas e sufixos (`를`, `에서`, etc.) |
| Alfabeto cirílico | `ё` → `е` | Snowball en ruso |
| Alfabeto árabe | Eliminar marcas vocálicas, unificar variantes de alef, taa marbuta, etc. | Retirada de prefixos e sufixos Light10 |
| Alfabeto grego | Eliminar acentos tónicos, `ς` → `σ` | Sufixos flexivos comúns |

As palabras compostas só por díxitos e as alfanuméricas trátanse por separado:

- Díxitos puros: eliminar comas de miles (só cando despois da coma sexan grupos de tres; `3,14` non se ve afectado), eliminar os zeros á dereita da coma decimal.
- Alfanuméricas (`gpt-4o`, `v1.2.0`): só se fai normalización, non se extrae a raíz.

As palabras latinas con guión non extraen a raíz.

## Interface

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Expande unha palabra; cada vez que se obtén unha forma, invócase `emit` unha vez.

A orde de saída é fixa: primeiro a forma orixinal normalizada, despois as variantes normalizadas, e por último a raíz.

A saída xa está desduplicada; as formas baleiras non se saen, e o máximo é `cfg.max_form`.

Os espazos nos extremos ignóranse; unha palabra baleira non produce ningunha forma.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Versión cómoda de `expand_each`, cuxo resultado recóllense nun `Vec<String>`.

Cada chamada crea un novo búfer; para procesar en lote, usar `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: pista de idioma, por omisión `LangHint::Auto`. Os caracteres chinos, a kana, o coreano, etc., teñen a súa forma de tratamento determinada pola propia escritura; este campo afecta principalmente a que regras de raíz se aplican ás palabras latinas.
- `max_form`: número máximo de formas por palabra, por omisión `DEFAULT_MAX_FORM` (6). Se é 0, non sae nada.
- `mode`: profundidade de expansión, por omisión `Mode::NormAndStem`.

Cando `lang` é `Auto`, as palabras latinas xulguían o idioma palabra a palabra polos seus propios diacríticos; sen diacríticos, trátanse como inglés.

Cando `lang` se especifica como un idioma non latino (chino, xaponés, etc.), as palabras latinas que conten trátanse como inglés.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: só normalización. Úsase en consultas por prefixo (por exemplo, `'cutin':*`) e frases exactas, para evitar que a raíz modifique o prefixo.
- `NormAndStem`: normalización máis raíz, para construción de índices e consultas normais.

### Scratch

```rust
pub struct Scratch
```

Búfer de traballo reutilizable.

Introducir o mesmo `Scratch` en cada iteración dun bucle para non asignar memoria de montón ao procesar cada palabra.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Pista de idioma.

`LangHint::from_code` acepta códigos ISO ou nomes de configuración de busca de texto completo de PostgreSQL, sen distinguir maiúsculas de minúsculas, por exemplo `"de"`, `"German"`; se non se recoñece, devolve `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Detecta o idioma principal dun texto; convén falo unha vez para un documento completo e introducir o resultado en `LexConfig::lang`.

As escrituras non latinas contanse polo bloque Unicode ao que pertence cada carácter; tómaase o máis abundante. Cando a proporción de kana é suficiente, os kanjis do mesmo treito cómense como xaponés.

Para escrituras latinas, combínanse os diacríticos propios de cada idioma e os lexemas funcionais exclusivos de cada idioma na lista de palabras de parada de Snowball para puntuar.

Se non contén letras das escrituras soportadas, devolve `LangHint::Other`; se non se pode distinguir entre escrituras latinas, devolve `LangHint::En`.
