# anydb_frame

Quadros de compressão adaptativa, que fornecem codificação LZ4 com verificações de integridade CRC32 para registros, páginas e arquivos de spill.

Carregamentos úteis curtos e incompressíveis são armazenados como estão; um quadro é adicionado apenas quando a compressão realmente gera um benefício. O cabeçalho do quadro registra o comprimento original e o CRC-32 da IEEE. Na descompactação, o número mágico, a versão, o comprimento e a soma de verificação são todos verificados, detectando truncamento e corrupção. O valor máximo padrão para a saída descompactada é de 64 MiB.

## Uso

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pack");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("compressible payloads are framed"),
}
```

Para chamadas de alta frequência, reutilize o mesmo buffer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Interface

- `Frame::pack_adaptive`: Carregamentos úteis curtos e incompressíveis são retornados como estão; carregamentos úteis brutos que começam com o número mágico do quadro são sempre enquadrados, garantindo que as duas formas possam ser distinguidas.
- `Frame::pack_adaptive_into`: Escreve no buffer do chamador e reutiliza o buffer de compressão por meio de um `scratch` separado; ao comprimir repetidamente o mesmo tamanho, ele não redefine mais o buffer para zero.
- `Frame::unpack`: A entrada não enquadrada é emprestada diretamente; a entrada enquadrada é descompactada e retornada como bytes próprios.
