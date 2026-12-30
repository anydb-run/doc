# blob_pack

Biblioteca de volumes compactados imutáveis para armazenamento de objetos de pequenos arquivos em massa e logs chave-valor, implementada em Rust totalmente seguro com suporte a `no_std`. Combina [ptr_mph](https://crates.io/crates/ptr_mph) e [eliasfano](https://crates.io/crates/eliasfano) para construir índices de cauda compactos, garantindo integridade e zero falsos positivos em leituras de intervalo únicas por meio de dupla verificação CRC32C.

Funde dezenas de milhares de pequenos arquivos em volumes compactados somente leitura nas fronteiras de alinhamento, eliminando a sobrecarga de massivos inodes no sistema de arquivos subjacente e fornecendo um planejador de seleção de volumes para recompactação com amplificação de espaço, puramente estado-independente.

## Funcionalidades

- Escrita de acréscimo alinhada: `PackBuilder` suporta alinhamento em potências de 64 bytes a 64 KiB, encapsulando sequencialmente identificador, comprimento e cabeçalho de verificação CRC32C
- Índice de cauda compacto: reutiliza a hash mínima perfeitamente uniforme (MPH) do [ptr_mph](https://crates.io/crates/ptr_mph) e a codificação de deslocamentos monótonos do [eliasfano](https://crates.io/crates/eliasfano), combinada com dupla verificação slicing-by-8 CRC32C em `PackTrailer` de 48 bytes
- Leitura de intervalo única com zero falsos positivos: `PackIndexRef::locate` e a interface lotérica vetorializada `locate_batch` fornecem em tempo constante os intervalos candidatos para leitura de intervalo; `decode_needle_record` valida rigorosamente identificador, comprimento e CRC32C, e chaves inexistentes não retornam falsos positivos
- Visão de volume inteiro sem cópia: `PackView` fornece leitura por identificador e iterador de verificação sequencial
- Planejamento determinístico de recompactação: `CompactionPicker` seleciona volumes dentro do orçamento de E/S por taxa de sobrevivência crescente, bytes recuperáveis decrescente e número de volume crescente
- Implementação com zero `unsafe`, compatível com `no_std` e `alloc`

## Demonstração de uso

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Empacota pequenos objetos alinhados a 64 bytes.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Consulta por visão de volume inteiro sem cópia em memória.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simula leitura remota única de intervalo com base no trailer e no índice.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Seleção determinística de volumes compactados para recompactação.
  let stat_li = [
    PackStat {
      pack_id: 1,
      total_bytes: 1000,
      live_bytes: 900,
    },
    PackStat {
      pack_id: 2,
      total_bytes: 1000,
      live_bytes: 200,
    },
    PackStat {
      pack_id: 3,
      total_bytes: 1000,
      live_bytes: 400,
    },
  ];
  let pick_li = CompactionPicker::pick(
    &stat_li,
    CompactionPolicy {
      min_live_ratio_bps: 5_000,
      min_reclaim_bytes: 500,
      max_batch_bytes: 2_000,
    },
  );
  assert_eq!(pick_li, vec![2, 3]);
  println!("pack_bytes={} entries={} pick_li={pick_li:?}", raw.len(), view.index().len());
}
```

## Descrição da API

- `PackBuilder`: acréscimo de pequenos objetos e geração de sequência de bytes imutável contendo corpo, índice de cauda e bloco de cauda
- `PackTrailer`: codificação e decodificação do bloco de cauda fixo de 48 bytes, validando mágico, versão, bits reservados, alinhamento e CRC32C
- `PackIndexRef`: visão sem cópia que apenas empresta o bloco de cauda e o índice de cauda, fornecendo `locate` e `span_at_phys`
- `PackView` e `PackIter`: visão sem cópia de volume compactado completo e iterador de verificação sequencial
- `decode_needle_record`: valida identificador, comprimento e CRC32C retornados por uma leitura remota de intervalo individual
- `CompactionPicker`, `CompactionPolicy` e `PackStat`: planejador de seleção de volumes para recompactação, puramente estado-independente
- `Error`: enumeração de erros de construção, análise e validação, implementando `Display` e `core::error::Error`
