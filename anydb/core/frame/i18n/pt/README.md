# anydb_frame

Quadros de compressão adaptativa que fornecem codificação LZ4 com verificação de integridade CRC32 para registros, páginas e arquivos de overflow.

Cargas curtas e não compressíveis são preservadas como estão; um quadro só é adicionado quando a compressão efetivamente traz ganhos. O cabeçalho do quadro registra o comprimento original e o IEEE CRC-32; durante a descompactação, o número mágico, a versão, o comprimento e a soma de verificação são verificados de forma unificada, permitindo detectar truncamentos e danos. O limite padrão para o resultado da descompactação é de 64 MiB.

## Uso

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("empacotamento");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("desempacotamento") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("cargas compressíveis adicionam um quadro"),
}
```

Chamadas frequentes podem reutilizar o mesmo bloco de buffer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("empacotamento");
```

## Interfaces

- `Frame::pack_adaptive`: retorna cargas curtas e não compressíveis como estão; cargas originais que começam com o número mágico do quadro sempre recebem um quadro, garantindo que as duas formas possam ser distinguidas.
- `Frame::pack_adaptive_into`: grava no buffer do chamador e reutiliza o buffer de compressão por meio de um `scratch` separado; ao comprimir repetidamente dados do mesmo tamanho, o buffer não é mais zerado.
- `Frame::unpack`: entradas sem quadro são emprestadas diretamente; entradas com quadro retornam bytes próprios após a descompactação.
