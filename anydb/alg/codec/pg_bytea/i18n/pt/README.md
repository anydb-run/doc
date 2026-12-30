# Codificação e decodificação de texto para campos binários

Lê o texto hexadecimal e o texto com escape de estilo antigo de campos binários do PostgreSQL. Para entradas comuns, utiliza-se diretamente o slice original; para entradas com escape, reutiliza-se o buffer do chamador. Ao enviar valores do protocolo binário, os bytes originais podem ser passados diretamente.

## Uso

```rust
use pg_bytea::{decode, encode};

fn main() {
  let mut scratch = Vec::new();
  let text = encode(&[0, 92, 255]);
  assert_eq!(text, r"\x005cff");
  assert_eq!(decode(text.as_bytes(), &mut scratch).unwrap(), [0, 92, 255]);
  assert_eq!(decode(br"cat\000", &mut scratch).unwrap(), b"cat\0");
}
```

`write` adiciona ao buffer existente um texto hexadecimal em minúsculas com o prefixo `\x`. `encode` retorna uma nova string. Quando não for necessário o prefixo, podem ser usados `write_hex` ou `encode_hex`. Para adicionar números sem prefixo a uma string existente, use `append_hex`.

`decode` aceita os prefixos `\x` ou `\X` e exige que cada byte corresponda a dois dígitos hexadecimais consecutivos, sem ignorar espaços em branco. Na ausência de prefixo, duas barras invertidas representam uma única barra invertida, e os escapes octais de três dígitos devem estar entre `\000` e `\377`. Em caso de erro, o conteúdo temporário é limpo, mas a capacidade do buffer é mantida.

Para obter um resultado com propriedade independente, use `decode_owned`. Para processar separadamente números hexadecimais sem prefixo, use `decode_hex`. Arrays e arquivos importados podem já ter o escape de nível externo aplicado; o chamador deve primeiro determinar a camada de codificação em que o campo se encontra.

Ao gerar texto hexadecimal sem prefixo para um arquivo ou terminal, `write_hex_to` realiza a codificação em lotes na pilha, escrevendo no máximo 512 bytes por vez; qualquer erro de escrita faz com que a função retorne imediatamente. Para analisar escapes que permitem apenas um ou dois dígitos hexadecimais, use `hex_digit` para ler um único caractere, aceitando tanto maiúsculas quanto minúsculas.
