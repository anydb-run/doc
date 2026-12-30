# ec_simd

Código de correção de erros Reed–Solomon de sistema para armazenamento orientado a objetos. Na gravação, os fragmentos de dados originais são mantidos e fragmentos de paridade são gerados. Se uma solicitação de leitura encontrar um disco offline, é possível restaurar apenas o intervalo de bytes necessário. A reparação em segundo plano pode preencher todos os fragmentos ausentes de uma só vez.

## Uso

Transmita os fragmentos na ordem: fragmentos de dados primeiro, fragmentos de paridade depois. No exemplo, o fragmento de dados `b` e o fragmento de paridade `q` não estão disponíveis.

```rust
use ec_simd::{Codec, Result};

fn main() -> Result<()> {
  let codec = Codec::new(3, 2)?;
  let mut a = [0x11; 4096];
  let b = [0x22; 4096];
  let mut c = [0x44; 4096];
  let mut p = [0; 4096];
  let mut q = [0; 4096];
  codec.encode(&[&a, &b, &c], &mut [&mut p, &mut q])?;

  // A leitura degradada restaura apenas o intervalo solicitado, ignorando fragmentos de paridade ausentes.
  let mut out = [0; 512];
  let present = [true, false, true, true, false];
  codec.reconstruct_data(
    &mut [
      &mut a[512..1024],
      &mut out,
      &mut c[512..1024],
      &mut p[512..1024],
      &mut [],
    ],
    &present,
  )?;
  assert_eq!(out, b[512..1024]);

  // A reparação em segundo plano preenche dois fragmentos.
  let mut data = [0; 4096];
  let mut parity = [0; 4096];
  codec.reconstruct(
    &mut [&mut a, &mut data, &mut c, &mut p, &mut parity],
    &present,
  )?;
  assert_eq!(data, b);
  assert_eq!(parity, q);
  Ok(())
}
```

## Gravação e leitura

- `Codec::new(k, p)` especifica o número de fragmentos de dados e de paridade; ambos devem ser positivos e a soma não pode exceder 255. A instância pode ser reutilizada entre faixas.
- `encode` exige que todos os fragmentos tenham o mesmo comprimento. Se o final não preencher uma faixa inteira, o chamador deve adicionar preenchimento e registrar o comprimento original.
- `reconstruct_data` é usado para leitura degradada. Todos os fragmentos disponíveis e o buffer de destino devem cobrir o mesmo intervalo dentro dos fragmentos. Marque como `false` os fragmentos não lidos ou com verificação falha. Para fragmentos ausentes que não precisam ser restaurados, transmita um fatiamento vazio; os fragmentos de paridade permanecem inalterados.
- `reconstruct` é usado para reparação; para cada fragmento ausente, deve-se fornecer um buffer gravável de comprimento igual. Se o número total de fragmentos ausentes exceder `p`, ambas as interfaces de recuperação retornam `TooManyMissing`.

O código de correção de erros não consegue identificar fragmentos danificados marcados erroneamente como disponíveis. Na leitura, a soma de verificação do fragmento é verificada primeiro; a leitura por intervalo deve cobrir as unidades de paridade correspondentes.

## Formato de armazenamento

Utiliza GF(2⁸), com o polinômio primitivo `0x11d`. A coordenada da coluna de dados `j` é `z = p + j`, e o coeficiente da linha de paridade `i` é `z / (i XOR z)`, com a divisão realizada no corpo finito. Linhas e colunas começam em zero.

O primeiro fragmento de paridade é o XOR de todos os fragmentos de dados. Este formato não é compatível com fragmentos de paridade antigos não normalizados. Os metadados do objeto devem registrar o formato de codificação, o layout dos fragmentos e o tamanho da faixa. Durante a migração, os fragmentos de paridade devem ser regenerados a partir dos dados completos.

## Custo computacional

Não há alocação de heap na construção, codificação ou recuperação. O caminho de recuperação genérico usa um array de pilha de tamanho fixo para armazenar coordenadas e pesos, calculando diretamente os coeficientes de recuperação com base na posição dos fragmentos ausentes.

Cada fragmento processa `L` bytes; `d` fragmentos de dados estão ausentes e `r` fragmentos são gerados como saída.

- O tempo de codificação é O(k + p + kpL).
- O tempo de recuperação é O(k + p + kd + krL). Quando apenas um fragmento de dados está ausente e o primeiro fragmento de paridade está disponível, a recuperação desse fragmento requer apenas um XOR.
- [fearless_simd](https://crates.io/crates/fearless_simd) fornece operações vetoriais. As interfaces de baixo nível `mul_slice`, `mul_add_slice` e `xor_slice` processam apenas o prefixo dentro do comprimento de sobreposição entre entrada e saída.
