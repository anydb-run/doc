# Codificação e decodificação binária de números decimais

Converte entre o formato numérico binário do PostgreSQL e os coeficientes decimais. Apenas os campos de leitura e escrita são processados; o prefixo de comprimento é tratado pelo chamador. Coeficientes inteiros comuns são agrupados diretamente na pilha; a decodificação reutiliza a entrada e só constrói uma string decimal quando o valor excede o intervalo de inteiros.

Este pacote lida com `NUMERIC`. Datas, horas e intervalos são processados por [pg_temporal_wire](../../../pg_temporal_wire) na mesma área de trabalho. A conversão de tipos de banco de dados e o mapeamento de erros de protocolo permanecem em `db/pg/proto`.

## Uso

```rust
use pg_numeric_wire::Numeric;

fn main() {
  let mut buf = Vec::new();
  Numeric::write_i128(&mut buf, -12345, 2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(-12345, 2));
  buf.clear();
  Numeric::write_coefficient(&mut buf, "123", -2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(12300, 0));
}
```

Multiplicando o coeficiente por dez elevado à potência negativa da escala, obtém-se o valor real. `write_i128` aceita uma escala não negativa; `write_coefficient` aceita uma string de inteiro decimal com sinal opcional e também suporta escalas negativas. `Special::write` escreve valores não numéricos ou infinito positivo/negativo. As escritas são adicionadas ao buffer existente; em caso de parâmetros inválidos, o conteúdo original é mantido.

`Numeric::decode` valida todos os dados e retorna o coeficiente inteiro e a escala, o texto decimal exato ou um valor especial. A escala exibida é no máximo 16383, o peso é um inteiro curto com sinal e a quantidade de grupos é um inteiro curto sem sinal. Bytes extras, grupos inválidos e dígitos não nulos que excedam a precisão exibida geram erros.
