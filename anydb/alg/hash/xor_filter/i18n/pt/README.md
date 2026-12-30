# xor_filter

Filtro estático Binary Fuse, para a camada de filtragem de partições SST em LSM.

Na escrita, as chaves são hasheadas para `u64` e a tabela é construída; na leitura, a resposta é apenas "inexiste com certeza" ou "pode existir", sem falsos negativos. Com 8 bits de impressão digital, 1 milhão de chaves resultam em ~9 bits/chave, taxa de falsos positivos ~0,4% e 3 acessos de memória por consulta.

Não depende de `std`, apenas de `alloc`. O filtro não é autod descritivo: o descritor, o número de chaves e o array de impressões digitais constituem todo o conteúdo; mágico, cabeçalho, ordem dos bytes e soma de verificação são responsabilidade do slot de página SST externo. O lado da leitura pode emprestar as impressões digitais diretamente do bloco de cache, sem decodificar o filtro inteiro.

## Desempenho

1 milhão de chaves, 100 mil consultas, Apple M2 Max, build de release. A tabela de velocidade usa throughput, em milhões de operações por segundo, quanto maior, melhor; na tabela de memória, quanto menor, melhor. O caminho de pré-hash recebe o `u64` já calculado pela camada superior; o caminho de chave ihash começa a hash a partir da chave bruta.

<!-- BENCH:BEGIN -->

![Comparação de desempenho](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementação | Construção M keys/s | Acerto M query/s | Falha M query/s |
| --- | ---: | ---: | ---: |
| xor_filter（pré-hash） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（visão em cache） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementação | bits/chave | Taxa de falsos positivos | Memória |
| --- | ---: | ---: | ---: |
| xor_filter（pré-hash） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Comparação de aceleração vetorial multiplataforma

Teste real no Apple M2 Max usando `cargo +nightly bench -p xor_filter --bench simd` (262144 chaves, 100 000 consultas; os resultados de todos os caminhos vetoriais e escalares são idênticos):

- `FastLocalBloom` acerto: escalar 197.35 M consultas/s, vetorial 368.69 M consultas/s, em lote 405.07 M consultas/s
- `FastLocalBloom` falha: escalar 72.76 M consultas/s, vetorial 379.43 M consultas/s, em lote 429.46 M consultas/s
- `Ribbon` 7 bits acerto: escalar 22.09 M consultas/s, vetorial 93.79 M consultas/s, em lote 110.89 M consultas/s
- `Ribbon` 7 bits falha: escalar 22.57 M consultas/s, vetorial 93.92 M consultas/s, em lote 112.53 M consultas/s
- `Ribbon` 8 bits acerto: escalar 26.56 M consultas/s, vetorial 175.78 M consultas/s, em lote 247.82 M consultas/s
- `Ribbon` 8 bits falha: escalar 26.70 M consultas/s, vetorial 175.50 M consultas/s, em lote 253.93 M consultas/s
- `Bf8` sondagem em lote: acerto 1046.87 M consultas/s, falha 982.24 M consultas/s

"Pré-hash" indica que a entrada já é o `u64` do `ihash::hash64`; o filtro faz apenas uma rotação de bits por seed, sem recalcular a hash completa. Ao comparar com `xorf` e `xorfilter-rs`, use esta linha — os três medem apenas o filtro em si. "Chave ihash" inclui o custo de hash de cada chave, representando o tempo de ponta a ponta desde os bytes da chave bruta até o filtro.

O caminho de consulta faz por chave exatamente 3 leituras de impressão digital, 3 XORs e 1 comparação, sem branches. A consulta em lote de 4 vias intercala as 12 leituras; partições pequenas que cabem em L1 são ~10% mais rápidas que a consulta sequencial.

Na construção, o array de impressões digitais é inicializado com zero; slots não alocados permanecem 0, economizando uma passagem de preenchimento do array inteiro. Em caso de falha de construção, há no máximo 1000 tentativas; cada uma redefine apenas o array de contagens, os marcadores de ocupação de slots e o array de impressões digitais, sem realocar.

Na construção de partições, 4K de chaves ≈ 11 bits/chave, 32K ≈ 9,75 bits/chave, 64K ≈ 9,5 bits/chave, 1M ≈ 9,0 bits/chave; o throughput de consulta de 4K a 64K é praticamente constante. Em armazenamento contínuo, use 64K de chaves; em slots de 4 KiB, use 32K — a janela de sondagem de 3 KiB cruza no máximo 2 slots, enquanto 64K cruza sempre 2 slots.

Os comparados são [xorf 0.13](https://crates.io/crates/xorf) e [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 e `xorfilter-rs` usam o mesmo nome de crate; `fusefilter` 0.1.0 não compila no nightly atual; ambos foram excluídos dos benchmarks automáticos.

`./bench.sh` executa o Criterion, lê `target/criterion`, gera SVG e substitui as tabelas e a imagem acima. Em caso de falha de upload, mantém o arquivo local `i18n/zh/bench.svg`.

## Uso

```rust
use xor_filter::{Bf8, Bf8Ref};

fn main() -> Result<(), xor_filter::Error> {
  let keys: [&[u8]; 4] = [b"alpha", b"beta", b"gamma", b"delta"];
  let filter = Bf8::from_keys(&keys)?;

  assert!(filter.contains_key(b"beta"));
  assert!(!filter.contains_key(b"epsilon"));

  // A cached block rebuilds a view from its descriptor and fingerprint bytes.
  let desc = filter.desc();
  let cached = Bf8Ref::from_parts(
    filter.len() as u32,
    desc.seed,
    desc.seg_len,
    desc.seg_count_len,
    filter.fingerprint_li(),
  )?;
  assert!(cached.contains_key(b"beta"));

  // Batch queries amortize the three memory accesses of each lookup.
  let mut present = vec![false; 2];
  let probes: [&[u8]; 2] = [b"alpha", b"epsilon"];
  filter.contains_keys(&probes, &mut present);
  assert_eq!(present, [true, false]);

  println!(
    "filter uses {} bytes for {} hashes",
    filter.bytes(),
    filter.len()
  );
  Ok(())
}
```

A mesma chave deve usar a mesma função de hash na escrita e na consulta. A interface de chaves usa sempre `ihash::hash64`. Se a camada superior já calculou esse hash, use a interface de pré-hash para reutilizá-lo, evitando a segunda hash.

## Interface

### Construção

- `Bf8::from_keys(&keys)`: aceita chaves brutas; internamente aplica `ihash::hash64`, ordena e remove duplicatas.
- `Bf8::try_from_hashes(&hash_li)`: aceita hashes em qualquer ordem, ordena e remove duplicatas internamente; ideal quando a camada superior já calculou os hashes.
- `Bf8::from_sorted_hashes(&hashes)`: requer ordem estritamente crescente, elimina ordenação e cópia; adequado para hashes já ordenados na fase de construção SST.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: reconstrói um filtro owned a partir do descritor e das impressões digitais possuídos pelo chamador. O chamador deve primeiro validar o crc32 externo e o comprimento.
- `Scratch::with_capacity(key_n)` reserva área de trabalho reutilizável. `from_keys_with`, `try_from_hashes_with` e `from_sorted_hashes_with` reutilizam a mesma área, evitando a realocação repetida do array de peeling por partição. A área não é serializada; o array de construção puro é ~26 B/chave, com buffer de hash ~34 B/chave.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (ou `with_key_count_and_bits`): construtor de filtro de Bloom em blocos alinhados a 64 bytes, voltado para construção em passagem única e em fluxo; `push_hash` define os bits diretamente, sem armazenar em cache o array completo de hashes, e `finish()` retorna `None` quando a entrada está vazia. É possível estimar antecipadamente os bytes a alocar com `byte_len_for_keys`.

### Consulta

- `contains(hash)`: consulta um `u64` já hasheado, sem recalcular a hash.
- `contains_key(key)`: consulta uma chave bruta, aplicando `ihash::hash64` internamente.
- `contains_keys(keys, out)`: consulta em lote de chaves brutas; cada chave é hasheada apenas uma vez, com intercalação em 4 vias.
- `contains_batch(hashes, out)`: consulta em lote de valores pré-hasheados, resultados gravados em `out`.
- `contains_batch_vec(hashes)`: consulta em lote de valores pré-hasheados, retorna um `Vec<bool>` recém-alocado.

As interfaces em lote processam apenas o prefixo comum de `keys` e `out`; itens excedentes mantêm seus valores originais.

### Empréstimo e reconstrução

- `as_ref()`: empréstimo do filtro sem cópia.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: reconstrói a visão a partir do descritor e dos slices de impressões digitais no bloco de cache, validando apenas layout e comprimento.
- `Filter::from_parts` recebe um `Vec`; `Ref::from_parts` recebe slices; o primeiro possui as impressões digitais, o segundo as empresta.
- `desc()` retorna `Desc`; `fingerprint_li()` retorna o array de impressões digitais bruto.

`Bf8`, `Bf16`, `Bf32` e `Bf64` são alias para quatro larguras de impressão digital. O padrão é `Bf8`; para menor taxa de falsos positivos, use `Bf16`, ~18 bits/chave, taxa de falsos positivos ~0,0015%.

### Sondação por slot

O array de impressões digitais do SST pode residir em slots brutos de 4 KiB descontínuos. Nesse caso, não se constrói um `Ref`; usa-se `Desc` diretamente para sondar:

- `Desc::probe::<T>(hash)` retorna `Probe { fingerprint, index_li }`; os três índices caem em três segmentos contíguos, com janela de `3 * seg_len`.
- A camada de armazenamento converte `index * size_of::<T>()` em deslocamento de bytes, divide por `slot_bytes` para obter o número do slot e o deslocamento interno; carrega apenas os slots que cobrem a janela (32K: normalmente 1 a 2; 64K: no máximo 3), valida o crc do slot e lê os três fingerprints para XOR.
- `Desc::fingerprint_len()` retorna o total de fingerprints, usado para validar a abrangência dos slots.

Em Bf8, uma partição de 32K de chaves tem `seg_len` = 1024, janela de 3 KiB, cruzando no máximo 2 slots de 4 KiB; uma partição de 64K tem janela de 6 KiB, cruzando sempre 2 slots (em Bf16 a janela é 12 KiB, cruzando 3 slots).

### Metainformação

- `len()`: número de hashes inseridos.
- `is_empty()`: se o filtro está vazio.
- `bits_per_key()`: bits de impressão digital por chave.
- `bytes()`: tamanho em bytes do array de impressões digitais, sem cabeçalho externo nem soma de verificação.

## Formato exposto

O filtro não grava cabeçalho nem mágico. O slot de página SST externo é responsável por kind, número de partição, comprimento e crc32; assim, o mesmo conjunto de impressões digitais pode ser colocado em páginas SST, cache ou mmap, sem necessidade de decodificação adicional.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: número de hashes inseridos
- Array de impressões digitais: `seg_count_len + 2 * seg_len` elementos, largura de 8, 16, 32 ou 64 bits
- Ordem dos bytes e integridade: definidos pela camada externa; escrita e leitura devem ser consistentes

O comprimento do array de impressões digitais é determinado unicamente pelo descritor. `seg_len` é uma potência de 2 ≥ 4, no máximo 1048576; `seg_count_len` é um múltiplo inteiro de `seg_len`.

Filtro vazio: `n` = 0, array de impressões digitais vazio; consultas ainda são possíveis.

## Falha de construção e corrupção

A construção do Binary Fuse pode falhar em entradas extremas, retornando `Error::BuildFailed` sem panic. Se a construção de uma partição falha, a partição é dividida ao meio e reconstruída; se ainda assim falhar, essa partição não recebe filtro e o caminho de leitura consulta diretamente as páginas de dados. Não há fallback para Bloom.

Corrupção no conteúdo das impressões digitais não é detectável pela validação de layout. O lado da leitura deve primeiro validar o crc32 externo antes de chamar `Ref::from_parts`; pular a validação pode levar a falsos negativos (chaves existentes julgadas inexistentes). Inconsistência de layout retorna `Error::InvalidLayout` ou `Error::LengthMismatch`.

A implementação depende de [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) e [ihash](https://crates.io/crates/ihash), todos compatíveis com `no_std`. Quando a feature `std` é ativada, `FastLocalBloom`, `FastBloom` e `Ribbon` habilitam automaticamente a aceleração vetorial multiplataforma por meio do `fearless_simd`; caso contrário, revertem para a implementação escalar.
