# Varredura de limites de registros entre blocos

Localiza registros completos em qualquer fluxo de bytes particionado. O varredor mantém o estado de início de campo, aspas e escape, sem armazenar a entrada nem alocar memória. Adequado para leitura de texto delimitado bloco a bloco ou envio de registros codificados linha por linha.

## Uso

```rust
use record_boundary::Scanner;

fn main() {
  let mut scan = Scanner::csv(b',', b'"', b'"');
  assert_eq!(scan.feed(b"1,\"two\n"), None);
  assert_eq!(scan.feed(b"lines\"\nnext"), Some(7));
  let mut row = scan.split(b"a,b\r\nc,d");
  assert_eq!(row.next(), Some(&b"a,b\r\n"[..]));
  assert_eq!(row.next(), Some(&b"c,d"[..]));
}
```

`Scanner::csv` recebe, em sequência, o delimitador, o caractere de aspa e o caractere de escape. Apenas aspas no início de um campo ativam o modo de aspas. Quando o caractere de aspa e o de escape são iguais, duas aspas consecutivas representam uma aspa literal. Isso é detectado corretamente mesmo que os dois bytes pertençam a blocos de dados diferentes. `Scanner::text` pula o byte que segue um caractere de escape.

`feed` recebe apenas a parte ainda não varrida. O comprimento retornado é calculado a partir do início do fatiamento atual e inclui a quebra de linha final. Ao atingir um limite, o estado é redefinido automaticamente, e o restante do fatiamento pode ser enviado novamente. `None` indica que o bloco atual se esgotou; o estado é mantido para o envio do próximo bloco. Chame `reset` para descartar o registro atual.

`split` utiliza diretamente os registros presentes no buffer completo, preservando o final da linha e o último trecho sem quebra de linha. Ele apenas delimita as fronteiras. Ao final da entrada, cabe ao parser de nível superior decidir se aceita aspas incompletas e como relatar erros de campo.
