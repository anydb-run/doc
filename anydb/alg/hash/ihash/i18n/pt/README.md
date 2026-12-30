# ihash

Biblioteca de hash não criptográfica multiplataforma baseada na função de rodada do AES, com suporte a saída expandida e cifras de fluxo endereçáveis.

Nas 6 máquinas `x86_64` e `aarch64` testadas, o throughput de fatias de comprimento total ocupa o primeiro lugar entre os 16 algoritmos avaliados, o `HashMap` lidera entre os algoritmos que passaram na inspeção de qualidade, e os modos de 32 / 64 / 128 / 256 bits passam todos com zero falhas nas 20 verificações estatísticas de qualidade do [smhasher3](https://crates.io/crates/smhasher3) (uso não criptográfico; não oferece garantia de resistência a colisões em sentido criptográfico).

Hashes não criptográficos de uso geral frequentemente enfrentam dois tipos de trade-offs de engenharia:

- Implementações que priorizam apenas a velocidade da hash table não garantem consistência de resultados entre arquiteturas.
- Implementações voltadas apenas a conjuntos de instruções de hardware não compilam em WebAssembly ou em ambientes sem a extensão AES.

`ihash` oferece resumos com prefixo consistente de 32 / 64 / 128 / 256 bits, fluxo de chaves em streaming de comprimento arbitrário e estado de tabela hash de 8 bytes.

A saída é igual bit a bit entre `x86_64`, `x86`, `aarch64`, o fallback escalar T-table integrado ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) e o vetor de software puro da CPU ([fearless_simd](https://docs.rs/fearless_simd)), com suporte a `#![no_std]` e exportação via ABI C.

${ ./bench/overview.md }

## Utilização

O código de exemplo completo está em [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs), comando de execução:

```bash
cargo run -p ihash --example basic --all-features
```

```rust
use std::hash::Hasher;

#\[cfg(feature = "cpu")]
use ihash::cpu;
use ihash::{
  HashMap, HashMapExt, HashSet, HashSetExt, IHasher, Stream, hash_xof, hash32, hash64, hash128,
  hash256, seed,
};

fn main() {
  let msg = b"Hello World";

  // Seedless default API (deterministic & bit-exact across x86_64, aarch64, and pure CPU).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Extendable-output hash (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // A API de semente explícita está em `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Seekable stream cipher (default unseeded key or seeded keystream).
  let mut buf_li = *b"fast non-cryptographic stream cipher";
  let mut enc = seed::keystream(12345);
  enc.xor_keystream(&mut buf_li);
  let mut dec = seed::keystream(12345);
  dec.xor_keystream(&mut buf_li);
  println!("stream  = {}", String::from_utf8_lossy(&buf_li));
  let mut key_stream = Stream::new(msg);
  key_stream.xor_keystream(&mut buf_li[..8]);

  // Hasher com estado e HashMap / HashSet no estilo padrão.
  let mut hasher = IHasher::new();
  hasher.write(msg);
  hasher.write_u64(12345);
  println!("hasher  = 0x{:016x}", hasher.finish());

  let mut map: HashMap<&str, usize> = HashMap::new();
  map.insert("ihash", 1);
  let mut set: HashSet<&str> = HashSet::new();
  set.insert("ihash");
  println!(
    "map/set = {:?} / {}",
    map.get("ihash"),
    set.contains("ihash")
  );

  // Fallback SIMD opcional em CPU pura (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### Configuração de compilação

Recomenda-se ativar os recursos de AES de hardware e SIMD básico no `.cargo/config.toml` na raiz do projeto ou workspace:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Por que é necessário ativar?

- O Rust compila por padrão apenas com a base de instruções mínima em comum; sem `+aes` ativado, o AES de hardware exige despacho via tabela de ponteiros de função em tempo de execução, e o compilador não consegue inliná-lo no loop de sondagem do `HashMap` nem nos pontos de chamada de chaves curtas de `<= 128 B`.
- Com a ativação, `0..=128 B` pode ser inlineado diretamente entre crates como instruções AES nativas; com `std` habilitado, o `x86_64` para `> 128 B` ainda faz upgrade automático via detecção em tempo de execução para `AVX + AES`, `AVX2 + VAES` ou `AVX-512F + VAES`.
- Disponibilidade de hardware: `x86_64` desde Intel Westmere (2010) e AMD Bulldozer (2011), bem como os processadores `aarch64` de servidores e dispositivos desktop/móveis mais comuns, já vêm com AES de hardware nativo.
- Ambientes sem AES de hardware: basta omitir `rustflags` para usar automaticamente o fallback de T-table escalar embutido; `RISC-V` e `WebAssembly` não exigem configuração adicional; para aceleração via vetores de software CPU puros, ative o recurso `cpu` e chame `ihash::cpu`.

## Interface

### Interface padrão sem semente

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; com `std` habilitado, implementa `std::io::Read`
- `IHasher`: `new()`, `finish_u128()`, implementa `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (em `std`, semente aleatória e independente por thread; em `no_std`, semente de fallback `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (com `std` habilitado, fornecidos com base em `hashbrown`, compatíveis com `new()` e `with_capacity(cap)`)

### Módulo de semente explícita

Ao passar uma semente `u64` fixa, chame as funções correspondentes em `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (derivado de `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (os dois últimos requerem `std`)

### Fallback em software puro e interface C

- `ihash::cpu` (requer o recurso `cpu`): espelha todas as funções do módulo raiz, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (requer `std`, compartilha `HashMapExt` / `HashSetExt` do módulo raiz) e o submódulo `cpu::seed`, e fornece entradas `*_with_level`, `with_level` e `from_root_with_level` com `fearless_simd::Level` especificado para funções livres, `Stream`, `IHasher`, `IBuildHasher` e construção de conjuntos com semente.
- `ihash::c` (requer a feature `c`): exporta símbolos ABI C compatíveis com o cabeçalho [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` e as respectivas entradas `*_seed`); para construir a biblioteca estática, execute `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Bandeiras de recurso

- `std` (habilitado por padrão): ativa `HashMap` / `HashSet`, despacho de conjunto de instruções em tempo de execução, `std::io::Read` e semente aleatória por thread para tabelas de hash. Ao desativar, o ambiente passa a `#![no_std]`.
- `cpu`: ativa a implementação de fallback de AES de software puro + SIMD em `ihash::cpu`
- `c`: exporta os símbolos C ABI estáveis de `ihash::c`

## Saída estendida e stream endereçável

### Consistência de prefixo e localização em tempo constante

Hashes tradicionais retornam apenas inteiros de comprimento fixo; para obter mais bytes pseudo-aleatórios, costuma-se recalcular com sal. O `ihash` estende a saída para um fluxo de bytes de comprimento arbitrário:

- Prefixos bit a bit idênticos: `hash32`, `hash64`, `hash128` e `hash256` são respectivamente idênticos aos primeiros 4, 8, 16 e 32 bytes da saída de `hash_xof` e `Stream`; resumos de múltiplas larguras para a mesma entrada podem ser extraídos de uma vez, sem recálculo.
- Localização em tempo constante: `Stream::seek(pos)` calcula diretamente o fluxo de chave para qualquer deslocamento de byte pelo número de bloco, ou realiza descriptografia XOR in-place, sem necessidade de gerar sequencialmente os bytes precedentes.

### Casos de uso

- Derivação de múltiplos grupos de parâmetros a partir de um único resumo: um único cálculo de `hash256` ou leitura de `hash_xof` gera múltiplos grupos de índices de filtro de Bloom, tabelas de pesos ou vetores de inicialização.
- Ofuscação em fluxo por fatias e leitura concorrente: múltiplas threads detêm o mesmo nó raiz de 256 bits, executam `seek` para seus próprios deslocamentos e realizam `xor_keystream` em paralelo.
- Estresse determinístico e geração de corpus: geração em fluxo de cargas pseudo-aleatórias reproduzíveis em escala de GB via `Stream`, eliminando a pré-alocação de blocos inteiros de memória.

O `Stream` é voltado para cenários de ofuscação de fluxo não criptográfica de alta velocidade; quando for necessária confidencialidade criptográfica e garantias de resistência a ataques, utilize suítes criptográficas padrão.

## Comparação para seleção

Na seleção, além da vazão, também é preciso avaliar a largura de bits da saída, a consistência entre plataformas e o tamanho da estrutura.

### Largura de bits da saída e expansão em streaming

| Algoritmo | Largura de saída    | Saída estendida | Posicionamento aleatório em fluxo de saída |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256 | Suportado       | Suportado                                  |
| gxhash    | 32 / 64 / 128       | Não suportado   | Não suportado                              |
| lanehash  | 64 / 128            | Não suportado   | Não suportado                              |
| xxh3      | 64 / 128            | Não suportado   | Não suportado                              |
| foldhash  | 64                  | Não suportado   | Não suportado                              |
| ahash     | 64                  | Não suportado   | Não suportado                              |
| fxhash    | 32 / 64             | Não suportado   | Não suportado                              |

32 / 64 bits são adequados para tabelas de hash em memória e módulo por fatias; para endereçamento de conteúdo persistente, deduplicação por blocos de conteúdo ou caches de objetos em escala bilionária, recomenda-se 128 / 256 bits.

O `ihash` faz o corte das rodadas da metade superior via genéricos de constantes em tempo de compilação, com zero overhead de rodadas extras para chamadas de resumos curtos.

### Consistência entre plataformas e ambiente de execução

| Algoritmo | Consistência entre plataformas                       | Fallback sem hardware AES | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Hardware / Software / Escalar                        | Suportado                 | Suportado    |
| gxhash    | Consistente entre hardware da mesma versão principal | Falha de compilação       | Suportado    |
| lanehash  | Consistente entre plataformas                        | Suportado                 | Suportado    |
| xxh3      | Consistente entre plataformas                        | Suportado                 | Suportado    |
| foldhash  | Não garantido                                        | Suportado                 | Suportado    |
| ahash     | Não garantido                                        | Suportado                 | Suportado    |
| fxhash    | Não garantido                                        | Suportado                 | Suportado    |

`foldhash`, `ahash` e `fxhash` são voltados para tabelas de hash em memória de um único processo e não garantem igualdade de resumos entre arquiteturas; verificação de índices persistentes e fragmentação de cache entre endpoints exigem consistência bit a bit multiplataforma.

### Tamanho do estado e overhead da tabela de hash

A seguir, apresentam-se os tamanhos das estruturas dos hashers de fluxo e do estado de semente da tabela de cada biblioteca para alvos de 64 bits (unidade: bytes; o estado de fluxo do `ahash` é de 32 bytes no fallback por software e de 48 bytes com AES de hardware `x86_64` ativado; com semente/chave personalizada no `xxh3`, o construtor e o estado de fluxo aumentam para 216 e 576 bytes, respectivamente):

| Algoritmo | Estado em streaming | Estado de semente da tabela |
| -------- | -------: | ---------: |
| ihash     |                   8 |                           8 |
| gxhash    |                  16 |                          16 |
| lanehash  |                  48 |                          24 |
| xxh3      |                 384 |                           0 |
| foldhash  |                  48 |                           8 |
| ahash     |                  32 |                          32 |
| fxhash    |                   8 |                           0 |
| std       |                  72 |                          16 |

`IBuildHasher` e `IHasher` ocupam apenas 8 bytes cada, reduzindo o consumo de memória de metadados ao manter grande quantidade de tabelas pequenas, e a hot path pode ser mantida diretamente em um único registrador geral de 64 bits.

${ ./bench/quality.md }

## Princípios de design

O `ihash` combina a difusão da função de rodada AES em instrução única do [gxhash](https://docs.rs/gxhash), as faixas paralelas multi-via do [lanehash](https://crates.io/crates/lanehash) e o colapso de estado em registrador único do [foldhash](https://docs.rs/foldhash), garantindo que cada 16 bytes de entrada passem por pelo menos uma transformação de estado AES.

Em tempo de compilação, a semente principal fixa gera via `SplitMix64` todas as constantes de rodada e as 16 chaves iniciais, empacotadas em uma tabela de constantes somente leitura `TBL` alinhada a 64 bytes; para o fast path sem semente, `TBL` pré-expande `sv0 = F(fin_li[6])` e as chaves pré-XOR `lane_sv0_li[i] = lane_li[i] ^ sv0`, eliminando a expansão de semente a cada chamada.

Abaixo, `F(x) = MixColumns(ShiftRows(SubBytes(x)))` denota uma rodada AES completa sem chave, `FL(x) = ShiftRows(SubBytes(x))` denota a última rodada AES sem mixagem de colunas, `+` denota a adição vetorial com estouro de dois canais de 64 bits `u64x2::wrapping_add`, e a chave de comprimento broadcast em quatro colunas é denotada por `lk = [len32; 4]` (para `> 2048 B`, os 32 bits superiores são colapsados como `(len as u32) ^ ((len >> 32) as u32)`).

### Absorção em estágios

| Faixa de comprimento | Caminhos paralelos | Estrutura de absorção e mistura                                                                                                                                                                                                                                                                                                                                                                      |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`           |                  1 | Carga integral de `16 B`, `8..=15 B` duplo 8B início/fim, `4..=7 B` duplo 4B início/fim, `1..=3 B` amostragem `[0, len >> 1, len - 1]`, `0 B` vetor nulo; com semente, primeiro expandir `sv = F([seed, seed] ^ c)`, calcular `u = F(F(b ^ sv) ^ lk)`, então saída por realimentação `lo = F(u) + u`                                                                                                 |
| `17..=32 B`          |                  2 | Duas vias em paralelo absorvem 16B de início/fim obtendo `a = F(b0 ^ k0)` e `c = F(b1 ^ k1)`; a via 0 mistura `lk` primeiro, após uma rodada de `F` se funde com a via 1: `u = F(F(a ^ lk) ^ c)`, saída por realimentação `lo = F(u) + u`                                                                                                                                                            |
| `33..=64 B`          |                  4 | Quatro vias em paralelo absorvem 32B de início/fim (`[ptr, ptr+16, end-32, end-16]`) obtendo `l_i = F(b_i ^ key_i)`, entrando no finalizador assimétrico de 4 vias                                                                                                                                                                                                                                   |
| `65..=128 B`         |                  4 | Na 1.ª rodada, quatro vias absorvem os 64B iniciais `head[0..4]`; na 2.ª rodada, a via `i` usa como entrada o slot simétrico `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) para absorver uma rodada de `F`, eliminando com zero rodadas AES adicionais o cancelamento de diferenças de chaves esparsas e bytes sobrepostos                                                                         |
| `129..=512 B`        |                  4 | `129..=192 B` usa caminho rápido de 3 faixas; as demais absorvem por faixas de 64B alternando ordem normal e troca de slot de meia-largura `i ^ 2`, processando a cauda em `end - 128` e `end - 64` antes de reunir                                                                                                                                                                                  |
| `513..=2048 B`       |                  8 | Com passo de 128B e absorção em grupos alternados de 64B, a cauda em `end - 128` faz troca de slot de 32B `i ^ 2`, reunindo para 4 vias por `p_i = F(A_i) ^ A_{i+4}` (`A_i` é o estado após absorção de cada via)                                                                                                                                                                                    |
| `> 2048 B`           |                 16 | Por faixas de 256B, alternando absorção intergrupos (troca de grupos `lo`/`hi` de meia-largura) e ordem normal, sempre lendo em ordem de endereços crescentes; `x86` / `x86_64` em `> 32 KiB` fazem prefetch de L1 antecipado de 768..1152 B; a cauda em `end - 256` faz absorção intergrupos seguida de duas etapas de dobra (`m_i = F(A_i) ^ A_{i+8}`, depois `p_i = F(m_i) ^ m_{i+4}`) até 4 vias |

### Finalização assimétrica e derivação da metade superior

O estado de 4 vias `[l0, l1, l2, l3]` entra no finalizador assimétrico para eliminar eliminação linear de colunas isomorfas e discriminadores de truncamento:

1. O canal 0 executa a última rodada sem mixagem de colunas e XOR com o canal 2: `q0 = FL(l0 ^ lk) ^ l2` (em `aarch64`, um único `aese` dispensa `aesmc`; em `x86`, um único `aesenclast`).
2. O canal 1, após uma rodada `F`, realiza adição vetorial de 64 bits com o canal 3 e entrelaça byte a byte as metades superior e inferior: `q1 = zip_u8(F(l1) + l3)`, quebrando alinhamento de colunas e cancelamento por XOR.
3. As duas ramificações são combinadas e, via feed-forward aritmético Davies-Meyer, os 128 bits inferiores são emitidos: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

A metade superior de 256 bits `hi` é ativada sob demanda pelo genérico de constante em tempo de compilação `const HI: bool` (corte de zero overhead em tempo de compilação para `hash32` / `hash64` / `hash128`), derivada de `lo`, do estado misturado `mix` (na finalização de 4 vias, usa `q1`; para `0..=16 B`, usa `sv`; para `17..=32 B`, usa a saída da via 1 `c`), da chave de comprimento `lk` e das constantes de finalização por 3 rodadas AES em série: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Saída expandida e cifra de fluxo

`hash_xof` e `Stream` utilizam os 32 bytes da saída de `hash256` como nó raiz `root`:

- Deslocamentos `0..32` copiam ou XORam diretamente a slice correspondente de `root`, garantindo consistência de prefixo bit a bit com `hash32` / `hash64` / `hash128` / `hash256`.
- A partir do byte 32, executam-se 3 rodadas de AES-CTR simplificado em blocos de 16 bytes: o número do bloco `blk = (pos - 32) / 16` constrói o contador `(blk, blk.wrapping_mul(M_CTR))`; a partir de `root` e das constantes de fluxo derivam-se 3 chaves de rodada: `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`; após 2 rodadas de `F` e 1 rodada de `FL`, a saída finaliza com XOR de `rk0`.
- A via de hardware computa em paralelo com 8 vias de 128 bits (`aarch64` NEON / `x86_64` AES-NI), 4 vias de 128 bits (`x86` de 32 bits) ou 4 vetores largos (`VAES256` processa 8 blocos por vez, `VAES512` processa 16 blocos por vez), suportando diretamente saltos para deslocamentos arbitrários.

### Adaptação de hardware e fallback de software

- Fusão AES de dupla semântica: em tempo de compilação, `AesMode` distingue `PreXor` (fusão macro nativa `aese + aesmc` em `aarch64` e T-table escalar) de `PostXor` (nativo `aesenc` / `aesenclast` em `x86` / `x86_64`) para a ordem de fusão XOR, sem introduzir instruções XOR extras no loop quente.
- Inlining estático e despacho em tempo de execução: com `std`, despacho sob demanda para `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` ou T-table escalar; em `x86` / `x86_64` com `+aes,+sse2` em tempo de compilação, `0..=128 B` é inlineado diretamente, e `> 128 B` ainda faz upgrade automático por detecção em tempo de execução para backends mais largos.
- Vetor de software puro ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` usa T-table escalar de 4×1 KiB com alinhamento de 64 bytes ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); `129..=2048 B` usa divisão em faixas de 4/8 vias; `> 2048 B` processa em lotes de 32 grupos de faixas duplas, rotacionando in-place 16 vias de estado a partir de 4 fatias de estado de 64 B para eliminar estouro de registradores; `>= 64 B` a saída em fluxo usa 3 rodadas SIMD CTR em paralelo com 4 blocos; despacho de compilação condicional sem dependência de plataforma baseado em [fearless_simd](https://docs.rs/fearless_simd), backends de busca de tabela de bytes largos (NEON `TBL4`, AVX-512, WASM) usam S-box de tabela completa, AVX2 / SSE4.2 usam busca em torre de corpo composto `GF((2^4)^2)`, na ausência de permutação de bytes por hardware, reverte automaticamente para T-table escalar, com resultados idênticos bit a bit.

### Estado de tabela de hash e isolamento de semente

O `IHasher` comprime o estado em fluxo para um único `u64` de 8 bytes: escrita de inteiros de tamanho fixo e slices de `0..=64 B` usa o fast path de multiplicação com colapso de 64×64→128 bits; escrita de slices `> 64 B` faz fallback para o caminho AES principal de 64 bits (a saída de 128 bits `finish_u128` aplica mais uma multiplicação com colapso no estado para gerar os 64 bits superiores).

Com `std` habilitado, `IBuildHasher::default()` executa um avanço de proporção áurea sem bloqueio a partir da fenda de semente inicializada pelo `RandomState` por thread e deriva sementes independentes por tabela, protegendo contra inundações de hash entre chaves/tabelas enquanto mantém o estado em 8 bytes (testes comparativos em [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
