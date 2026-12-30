# icode

Biblioteca de serialização binária colunar para Rust e JavaScript.

No lado Rust, não é necessário depender de `serde`; a implementação de codificação e decodificação é feita por meio da derivação de `icode::Encode` e `icode::Decode`. No lado JavaScript, a codificação, a decodificação e a geração de código estático são fornecidas por [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), com interoperabilidade de formato de linha com o lado Rust.

O produto utiliza um formato de codificação determinístico little-endian, produzindo o mesmo fluxo de bytes em máquinas com arquiteturas e ordens de byte diferentes.

No mesmo formato de quadro, após adicionar campos com valores padrão ao final da struct, as structs antiga e nova podem ler-se mutuamente. O Rust permite emprestar strings da entrada usando `&str`.

Ao atualizar de um formato de quadro antigo, primeiro leia os dados existentes com o decodificador antigo e, em seguida, reencode-os com o codificador novo. Atualize simultaneamente os lados Rust e JavaScript. Quando os formatos antigo e novo coexistirem, use um identificador de versão externo para selecionar o decodificador; não é possível determinar o formato apenas pelo último byte.

## Avaliação de desempenho

${ ./bench.md }

## Uso

### Rust

O código completo e executável está em [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Para tipos que não implementam Default, a ausência durante a decodificação é tratada com `#[icode(default = ...)]`.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Mantenha a ordem e os tipos dos campos originais inalterados, adicionando novos campos apenas ao final da struct.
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

// Em nível de contêiner, `#[icode(default)]` faz com que campos não especificados individualmente usem Default::default() por padrão.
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
  // 1. Codificação e decodificação básicas de structs e enums, derivando `icode::Encode` e `icode::Decode`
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

  // 2. Reutilização do Buffer para reduzir alocações de heap entre chamadas
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Decodificação por empréstimo sem cópia de campos `&'a str`
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Evolução bidirecionalmente compatível de campos ao final de structs (incluindo structs aninhadas)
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

Descrição das interfaces e características derivadas:

- `encode` / `decode`: pontos de entrada únicos para serialização e desserialização.
- `Buffer`: reutiliza internamente o buffer colunar e o estado do codificador entre chamadas, evitando alocações de memória repetidas.
- `Encode` / `Decode<'a>` / `DecodeOwned`: traits de codificação e decodificação gerados por macros de derivação; ao desativar a característica `derive` padrão, apenas as interfaces principais e as implementações manuais são compiladas.
- `#[derive(icode::Encode, icode::Decode)]`: suporta structs nomeadas, structs de tupla, structs unitárias e enums, além de parâmetros de ciclo de vida por empréstimo.

### JavaScript

O lado JavaScript fornece codificação e decodificação por meio de [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); o exemplo completo está em [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Uso direto de combinadores para codificação e decodificação colunares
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

// 2. Evolução bidirecionalmente compatível de campos ao final de structs
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Enum de array esparso (representa variantes sem carga útil como lacunas)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Geração de módulos JS de codificação e decodificação importados sob demanda, com base em descrições numéricas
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

Descrição dos módulos JavaScript:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: a codificação e a decodificação são separadas em combinadores independentes; structs, tuplas e cargas úteis de enums são mapeadas para arrays posicionais, com otimização por tree-shaking sob demanda do empacotador.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: geram módulos estáticos de codificação e decodificação JS a partir de descrições de tipos numéricos, com saída em lote pelo comando `icode2js`.
- A lista completa de tipos, códigos de erro e instruções de geração de código estão na [documentação do icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Evolução e compatibilidade de estruturas

Os campos da struct são correspondidos por posição. Mantendo inalterada a ordem, o tipo e o método de codificação dos campos já codificados, basta adicionar campos com valores padrão ao final para permitir a leitura entre versões. Esta regra também se aplica a structs aninhadas e a structs contidas em coleções.

- Quando uma struct nova lê dados antigos, preenche apenas as colunas finais ausentes com os valores padrão. Se uma coluna declarada como existente for truncada, retorna um erro.
- Uma struct antiga que lê dados novos ignora as colunas finais desconhecidas; ao reencode, essas colunas são descartadas. Se for necessário preservar os campos de extensão, devem ser reescritos por um programa que conheça a estrutura completa.
- Inverter a ordem de campos do mesmo tipo pode alterar silenciosamente o significado. Tuplos comuns e payloads de enum não possuem fronteiras de struct independentes; quando for necessário expandi-los, pode-se envolvê-los numa struct. Para enums de múltiplas variantes, ao adicionar no final uma variante que contém uma struct e definir a contagem de novas variantes como zero, as versões antiga e nova podem ler-se mutuamente; no entanto, a expansão de um enum de variante única para um enum de múltiplas variantes altera o layout da coluna de rótulos e não se enquadra nesta regra.
- Mantenha a unicidade das chaves da coleção. Se, após a leitura, chaves diferentes forem fundidas no mesmo valor, `BTreeMap` e `BTreeSet` retornam `Error::DuplicateKey`.

Descrição dos atributos de configuração:

- `#[icode(default)]` (campo): marca um campo adicionado ao final da struct; em caso de ausência, chama `Default::default()`. Campos que não sejam de salto após este atributo também devem ser marcados com `default` ou `skip`.
- `#[icode(default)]` (struct): habilita uniformemente `Default::default()` para os campos não configurados individualmente e que não sejam de salto na struct atual; os tipos dos campos devem implementar `Default`.
- `#[icode(default = expressão)]`: especifica uma expressão de inicialização para campos ausentes, aplicável a tipos que não implementam `Default` ou a cenários que exigem um valor padrão diferente de zero. Dentro da expressão, `Self` refere-se à struct ou enum original, e `return` retorna apenas o valor inicial desse campo.
- `#[icode(skip)]`: ignora a codificação e a decodificação deste campo; durante a decodificação, ele é preenchido com `Default::default()` ou, combinado com `#[icode(skip, default = expressão)]`, recebe um valor inicial especificado.
- `#[icode(crate = caminho)]`: especifica o caminho de expansão da macro ao reexportar `icode` por meio de um crate envolvente.

Quando todo o campo aninhado está ausente, o objeto é construído de acordo com as regras de inicialização do campo externo. Tomando como exemplo o `EndpointV2` do exemplo, ao ler um endpoint antigo existente, a ausência de `port` resulta em `8080`. Se todo o endpoint estiver ausente e o campo externo usar `#[icode(default)]`, o `EndpointV2::default()` derivado definirá a porta como `0`.

## Formato de quadro

Cada valor raiz é codificado como um quadro, que armazena sequencialmente os dados das colunas, os metadados da struct dispostos em ordem prévia e o comprimento total dos metadados escrito em ordem de bytes inversa. Tanto os inteiros dos metadados quanto a contagem de anomalias das colunas compactadas usam o formato LEB128 sem sinal mais curto.

Quando não há nós de struct, um `0` ainda é escrito no final do quadro. Por exemplo, `()` é codificado como `[0]`, e `7u8` como `[7, 0]`. Mesmo que uma nova variante de enum introduza pela primeira vez uma struct, se esse quadro não a utilizar, o layout do quadro da variante original permanece inalterado.

Um grupo de colunas de struct só emite um nó quando a contagem de elementos é maior que zero; coleções vazias, `Option::None` e variantes de enum com contagem zero não geram payload nem escrevem um nó. O nó começa com um cabeçalho compactado `(número_de_campos << 2) | (tem_payload << 1) | tem_descendentes`, seguido, apenas se os respectivos flags forem 1, pelos bytes não nulos do payload e dos metadados dos descendentes. O número de campos exclui `skip`, mas inclui campos de zero bytes; o comprimento dos descendentes não inclui o nó atual.

Seja `w` o número de campos escritos, `r` o número de campos lidos e `p` o comprimento do prefixo obrigatório.

- Se `w < p`, a decodificação é recusada.
- Caso contrário, leem-se as primeiras `min(w, r)` colunas. Cada nó aninhado aplica esta regra de forma independente.
- Se `w <= r`, o payload e os metadados dos descendentes deste nó devem ser consumidos exatamente; os `r - w` campos restantes recebem os valores padrão.
- Se `w > r`, as partes finais desconhecidas são ignoradas de acordo com as fronteiras do nó, sem analisar o conteúdo interno das colunas desconhecidas.

Esta regra pode ser verificada pela altura da árvore. Os nós folha determinam o prefixo comum a partir do número de campos; mesmo que uma coluna ocupe zero bytes, é possível determinar a sua existência. Após ler o cabeçalho do nó filho, o nó pai primeiro recorta a subárvore com base nos dois comprimentos e, em seguida, decodifica recursivamente dentro desse recorte. Assim, independentemente de quantas colunas finais o nó filho complete ou ignore, o nó pai lê a próxima coluna irmã a partir do final da subárvore. Cada nó visitado é lido apenas uma vez, e o tempo para ignorar subárvores desconhecidas é independente do seu tamanho.

Esta garantia exige que o quadro de entrada seja válido e que ambas as partes concordem com um prefixo comum. O quadro não transporta nomes de campos nem tipos, pelo que não é possível identificar automaticamente a troca de ordem de campos com a mesma largura, nem validar a semântica interna de colunas finais desconhecidas.

## Verificação de colunas

- Cada incremento numa coluna compactada por bits deve satisfazer `base + delta <= 255`, e os bits superiores não utilizados do último byte devem ser zero. O decodificador pode primeiro provar, com base na largura de bits, que a coluna inteira não transbordará; caso contrário, verifica cada item individualmente.
- O `PFOR` utiliza uma janela circular. Seja `d = (value - base) mod 256`. Quando `d < 15`, o nibble deve ser escrito diretamente como `d`. Os valores restantes são escritos com o marcador `15`, e os bytes originais são armazenados na tabela de escape na ordem dos marcadores. Os marcadores e os itens da tabela devem corresponder-se um a um.
- As colunas de comprimento usam o valor `255` para marcar o comprimento armazenado numa coluna auxiliar. Primeiro, verifica-se que cada valor auxiliar é pelo menos `255`; depois, verifica-se o limite superior do comprimento total.
- O dicionário de strings primeiro valida a codificação UTF-8 de cada entrada e, em seguida, verifica a duplicidade. As entradas candidatas com o mesmo hash são comparadas byte a byte. Os novos números começam em `0` e incrementam-se pela ordem da primeira aparição; números já vistos podem ser reutilizados. Durante a decodificação, verifica-se linha por linha primeiro o número, depois acumula-se o número de bytes dessa linha e verifica-se o limite, e finalmente confirma-se que todas as entradas foram utilizadas.
- O codificador pode escolher o método de compressão com base na amostragem. O decodificador julga a validade apenas com base nos dados completos ou em limites que possam ser provados.

## Limite de decodificação

`decode` e `Buffer::decode` expandem o comprimento por coluna por padrão, com um valor padrão de `DEFAULT_LIMIT` (`2^24`). Para coleções, o cálculo baseia-se no número total de elementos em todas as linhas da mesma coluna; para arrays de comprimento fixo, baseia-se no número de elementos após a expansão; para strings, baseia-se no número total de bytes UTF-8 após a expansão. A taxa de compressão não afeta o limite.

`decode_with_limit(raw, max_len)` e `Buffer::decode_with_limit(raw, max_len)` ajustam apenas esta chamada. Em plataformas de 64 bits, pode-se especificar `0..=2^30-1`; em plataformas de 32 bits, o máximo é `2^27-1`. Valores fora deste intervalo retornam `Error::Len`. A codificação não aplica o limite de decodificação padrão. Ao processar grandes volumes de dados, é necessário definir um limite suficiente no lado da leitura ou codificar em lotes. O limite restringe apenas as colunas efetivamente decodificadas no quadro. Os valores padrão para campos ausentes são construídos pelo código local; o chamador deve controlar separadamente o seu custo e o uso total de memória do resultado.

## Design principal

- Little-endian determinístico: todos os inteiros e números de ponto flutuante são codificados com ordem little-endian e largura de bits fixas, produzindo um fluxo de bytes independente da ordem de byte e da largura de ponteiro da plataforma.
- Armazenamento colunar e divisão em planos de bytes: campos com o mesmo nome são agrupados de forma contígua; inteiros (após subtração da referência do frame) e números de ponto flutuante são divididos em planos de bytes efetivos, melhorando a correlação local para `zlib` e `zstd`.
- Codificação colunar adaptativa: os planos de bytes selecionam, conforme a distribuição dos valores, entre constantes, compactação por largura de bits, correções de exceção `PFOR` ou canais brutos; as colunas de strings alternam entre constantes, dicionários por faixas e fatias brutas com base na cardinalidade.
- Isolamento de primitivas vetoriais: as implementações vetoriais dependentes da arquitetura são concentradas em um trait nuclear unificado internamente; arquiteturas little-endian são direcionadas para caminhos SIMD, enquanto as demais arquiteturas e comprimentos residuais recorrem a implementações escalares.
- Verificação de completude da decodificação: verifica-se, de acordo com regras determinísticas, o final do quadro, a normalização do LEB128, a bijeção dos flags de nó não nulos, as fronteiras das colunas, os bits de preenchimento zero não utilizados no final das colunas compactadas, o valor discriminador do enum e a validade UTF-8.

## Detalhes da avaliação de desempenho

${ ./bench/detail.md }
