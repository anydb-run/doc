# tier_codec

Biblioteca de codec de compressão em camadas para mecanismos de armazenamento de núcleo único. Conforme as características da entrada e a camada de armazenamento, escolhe entre armazenamento sem alterações, compressão LZ4 ou Zstd.

## Recursos principais

- `LocalTierCodec` só pode ser usado na thread em que foi criado. Na primeira vez que `with_local_tier_codec` realiza o empréstimo, cria um codec alinhado no heap; nas chamadas seguintes na mesma thread ele é reutilizado e, ao término da thread, é liberado. Empréstimos aninhados retornam `CodecBusy`. A decodificação de quadros brutos não requer a inicialização do codec.
- Magic numbers e triagem rápida de alta entropia: identifica automaticamente magic numbers de dados já comprimidos, como JPEG, PNG, WebP, MP4, HEIC, GZIP e ZSTD, e os contorna diretamente; para grandes blocos de entrada, realiza amostragem com estatísticas do FearlessSIMD e suporta a propagação de inherited_high_entropy para evitar detecções redundantes.
- Benefícios e salvaguardas: se a taxa de compressão for inferior a cerca de 3,125% ou a entrada for muito pequena, reverte automaticamente para Raw; valida rigorosamente os limites de descompressão e a janela de decodificação para prevenir bombas de descompressão.

## Exemplo de uso

```rust
use tier_codec::{LocalTierCodec, TierProfile};

fn main() {
  let mut codec = LocalTierCodec::new().unwrap();
  let input = b"example-structured-object-payload-for-tier-codec-".repeat(16);
  let enc = codec.encode(&input, TierProfile::Hot, false).unwrap();
  let dec = codec
    .decode_ref(enc.codec, &enc.payload, enc.raw_len, None)
    .unwrap();
  assert_eq!(dec, input);
}
```
