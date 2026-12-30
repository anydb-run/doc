# Codificación e descodificación de texto para campos binarios

Leitura do texto hexadecimal e do texto con escapes de estilo antigo dos campos binarios de PostgreSQL. Para entradas normais, empréstase directamente a fatía orixinal; para entradas con escapes, reutilízase o búfer do chamador. Ao enviar valores mediante o protocolo binario, pódense transmitir directamente os bytes orixinais.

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

`write` engade a un búfer xa existente texto hexadecimal en minúsculas precedido por `\x`. `encode` devolve unha cadea nova. Cando non se requiren prefijos, pódense usar `write_hex` ou `encode_hex`. Para engadir a unha cadea xa existente números sen prefixo, úsase `append_hex`.

`decode` acepta prefijos `\x` ou `\X` e esixe que cada byte corresponda a dous díxitos hexadecimais consecutivos, sen omitir espazos en branco. Sen prefixo, dúas barras invertidas representan unha soa barra invertida, e os escapes octais de tres díxitos deben estar comprendidos entre `\000` e `\377`. En caso de erro, limpase o contido provisional e mantense a capacidade.

Se se necesita posuír o resultado de forma independente, úsase `decode_owned`. Para procesar por separado números hexadecimais sen prefixo, úsase `decode_hex`. As matrices e os ficheiros importados poden xa ter procesado os escapes externos; o chamador debe determinar primeiro a capa de codificación na que se atopa o campo.

Para xerar texto hexadecimal sen prefixo nun ficheiro ou terminal, `write_hex_to` codifica por lotes na pila, escribindo como máximo 512 bytes cada vez; se se produce un erro de escritura, devolve inmediatamente. Cando a análise só permite escapes dun ou dous díxitos hexadecimais, úsase `hex_digit` para ler un único carácter, tanto en maiúsculas como en minúsculas.
