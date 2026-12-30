# Correspondência de curingas de bytes

Corresponde diretamente a qualquer sequência de bytes, incluindo zero bytes e UTF-8 inválido, sem necessidade de decodificação de caracteres. Adequado para filtragem de chaves, regras de host e verificações `LIKE` em SQL. A correspondência abrange toda a entrada, sem alocar memória durante todo o processo.

## Curingas de bytes

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` diferencia maiúsculas de minúsculas. `*` corresponde a qualquer comprimento, e `?` corresponde a um byte. `[a-z]` e `[z-a]` representam o mesmo intervalo; o `^` inicial inverte o conjunto. A barra invertida escapa o byte seguinte; um colchete esquerdo sem fechamento é correspondido literalmente.

## LIKE em SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % corresponde a qualquer número de caracteres, enquanto _ corresponde a um caractere, e não a um byte.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // A dobra de maiúsculas/minúsculas só se aplica às letras do alfabeto inglês.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' converte o sinal de porcentagem que o segue em um caractere literal.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // O padrão não pode terminar com um caractere de escape.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: diferencia maiúsculas de minúsculas; usa a barra invertida como caractere de escape por padrão.
- `like_match_ci`: não diferencia maiúsculas de minúsculas para letras do alfabeto inglês; usa a barra invertida como caractere de escape por padrão.
- `like_match_with`: permite personalizar o caractere de escape; passe `None` para desativar o escape ou use `Fold::Ascii` para a dobra de maiúsculas/minúsculas de letras do alfabeto inglês.

`_` conta por pontos de código Unicode: um caractere chinês ou um emoji ocupam um `_` cada. A verificação de escape precede a dos curingas, de modo que `ESCAPE '%'` pode corresponder a um sinal de porcentagem literal. Para uma dobra completa de maiúsculas/minúsculas em Unicode, converta ambos os lados para minúsculas primeiro e, em seguida, use `like_match`.

## Compromissos

`LIKE` mantém apenas a posição de retrocesso do último `%`; o retrocesso avança apenas para a direita. Com o padrão fixo, o tempo de execução cresce linearmente com o comprimento do texto, não excedendo no pior caso o produto do comprimento do texto pelo comprimento do padrão. O literal inicial é comparado com uma única operação de fatiamento; após o `%`, sequências literais com diferenciação de maiúsculas e minúsculas são localizadas com uma única busca de caracteres.

Os curingas de bytes também registram apenas a posição do último curinga de comprimento variável, mas o retrocesso pode levar a comparações repetidas do sufixo do padrão, aumentando o tempo de execução com padrões longos e entradas repetidas.

Ambos são voltados para padrões e textos curtos. Se o mesmo padrão precisar ser aplicado repetidamente a um texto muito longo, deve-se usar um índice invertido ou expressões regulares pré-compiladas.
