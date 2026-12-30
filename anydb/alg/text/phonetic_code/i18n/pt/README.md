# phonetic_code

Biblioteca clássica de codificação fonética `no_std` sem dependências externas, com regras e ordem de saída totalmente alinhadas ao `contrib/fuzzystrmatch` do PostgreSQL, incluindo Soundex, Metaphone de código único, Double Metaphone e o código fonético de seis letras de Daitch-Mokotoff.

- [Recursos](#recursos)
- [Exemplos de uso](#exemplos-de-uso)
- [Descrição da interface](#descrição-da-interface)

## Recursos

- Sem dependências externas nem código `unsafe`, exigindo apenas `core` e `alloc`
- `soundex` retorna uma codificação de quatro bytes; na ausência de letras ASCII, retorna quatro bytes zero, com comportamento idêntico ao PostgreSQL
- `soundex_difference` contabiliza a quantidade de posições idênticas entre duas codificações Soundex (`0..=4`)
- `metaphone` valida rigorosamente o limite máximo de 255 bytes tanto para a entrada quanto para a saída, retornando um erro por meio de `PhoneticErr`
- `double_metaphone` decodifica `Ç`/`ç` e `Ñ`/`ñ` como caracteres UTF-8 e elimina colisões de bytes iniciais não latinos, retornando uma codificação principal de quatro bytes e, opcionalmente, uma codificação alternativa diferente
- `daitch_mokotoff` realiza o particionamento com base nas regras de agrupamento pelo primeiro byte e retorna todos os códigos fonéticos de seis letras na ordem de travessia da árvore do PostgreSQL

## Exemplos de uso

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Calcula a codificação Soundex de quatro bytes e a similaridade bit a bit.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Calcula o Metaphone de código único e valida os limites de 255 bytes e de saída não nula.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Calcula a codificação principal do Double Metaphone, a codificação alternativa opcional e o efeito da normalização UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Retorna os seis códigos fonéticos de Daitch-Mokotoff na ordem do PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Descrição da interface

- `soundex(input: &str) -> [u8; 4]`: gera uma codificação Soundex de quatro bytes (retorna `[0; 4]` quando não há letras ASCII)
- `soundex_difference(left: &str, right: &str) -> u8`: calcula a quantidade de posições idênticas entre duas codificações Soundex (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: gera o Metaphone de código único, limitando a entrada e a saída a no máximo 255 bytes
- `double_metaphone(input: &str) -> (String, Option<String>)`: gera uma codificação principal de quatro bytes e, opcionalmente, uma codificação alternativa diferente
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: gera todos os códigos fonéticos de seis letras de Daitch-Mokotoff na ordem do PostgreSQL
- `PhoneticErr`: enumeração de erros que inclui `InputTooLong`, `OutputTooLong` e `ZeroOutputLen`, implementando `Display` e `core::error::Error`
