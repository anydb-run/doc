# crc32c_simd

Biblioteca de verificação Castagnoli com aceleração por hardware, que suporta cálculo incremental em fluxo sem alocação e fallback seguro baseado em tabela em ambientes sem biblioteca padrão.

## Recursos principais

- Caminho rápido por instruções de hardware: em aarch64, utiliza três instruções CRC paralelas e tabelas de deslocamento compactadas em tempo de compilação; em x86_64, utiliza três instruções SSE4.2 e realiza despacho automático com base na detecção de recursos em tempo de execução.
- Fallback seguro em tempo de compilação: em alvos que não suportam aceleração por hardware ou em que a funcionalidade std está desativada, faz fallback automaticamente para uma implementação de consulta a tabela de oito fatias gerada em tempo de compilação.
- Interface de fluxo sem alocação: fornece verificação única via crc32c, cálculo incremental contínuo via crc32c_append e a máquina de estados reutilizável Crc32cHasher.

## Exemplo de uso

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Cálculo único do vetor de teste padrão
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // O resultado da continuação por segmentos e o do hashador em fluxo são consistentes
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
