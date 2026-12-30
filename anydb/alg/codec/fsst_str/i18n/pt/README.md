# fsst_str

Biblioteca de compressão de strings curtas baseada no algoritmo de tabela de símbolos estáticos FSST, com suporte a descompressão independente de registros individuais e a ambientes sem biblioteca padrão.

Indicada para textos curtos de alta repetição, como URLs, caminhos de arquivo, chaves de tenant e campos de log.

Utiliza o [fearless_simd](https://crates.io/crates/fearless_simd) para escanear bytes de escape, seguindo um caminho de cópia de símbolos sem ramificação em blocos de dados sem escape.

${ ./bench.md }

## Funcionalidades

- Descompressão aleatória de uma única string curta, sem necessidade de descomprimir todo o bloco de dados
- Treinamento iterativo em múltiplas rodadas da tabela de símbolos estática, filtrando strings curtas de alta frequência pelo ganho
- Serialização determinística e compacta da tabela de símbolos com validação estrita de formato; entradas corrompidas retornam erro em vez de causar falha
- A varredura de escape utiliza SIMD portátil e segura, com detecção de conjunto de instruções em tempo de execução habilitada por padrão; após desativar os recursos padrão, pode ser utilizada em ambientes sem biblioteca padrão
- Zero código não seguro, zero dependências extras em tempo de execução

## Demonstração de uso

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // Treinar a tabela de símbolos estática a partir de amostras
  let compressor = Compressor::train(&sample_li);
  // Serializar a tabela de símbolos e validar estritamente a desserialização
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Reutilizar o buffer de saída para executar compressão e descompressão
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## Descrição da interface

### Compressor

- `train`: recebe uma fatia de amostras, executa treinamento iterativo em múltiplas rodadas e constrói o compressor
- `compress`: limpa o buffer de saída antes de gravar o fluxo de bytes comprimido, facilitando a reutilização em ciclo
- `compress_vec`: comprime e retorna uma nova matriz de bytes alocada
- `decompressor`: gera um descompressor independente que compartilha a mesma tabela de símbolos
- `symbol_count`: retorna o número de símbolos na tabela de símbolos atual

### Decompressor

- `to_bytes`: exporta a tabela de símbolos como uma sequência determinística de bytes
- `from_bytes`: valida magic number, versão, comprimento e limites de carga antes de carregar a tabela de símbolos
- `decompress`: limpa o buffer de saída e executa a descompressão independente de um registro
- `decompress_vec`: descomprime e retorna uma nova matriz de bytes alocada
- `symbol_count`: retorna o número de símbolos na tabela de símbolos atual

### Error

- `InvalidFormat`: magic number, versão ou layout dos bytes finais inválido
- `Truncated`: metadados da tabela, carga da tabela ou fluxo de bytes de escape truncado
- `InvalidSymbolCode`: o fluxo comprimido referencia um código fora da faixa da tabela de símbolos atual
- `InvalidTable`: a tabela de símbolos serializada declara um comprimento de símbolo inválido
