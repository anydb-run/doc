# anydb_plpgsql

O compilador, o interpretador e o mecanismo de subtransações de exceção do PL/pgSQL do PostgreSQL 19.

Ele compila `CREATE FUNCTION`, `CREATE PROCEDURE` e blocos anônimos `DO` em IR indexado, executando-os no reator `hio` correspondente; os slots de variáveis são numerados em tempo de compilação e, em tempo de execução, são lidos diretamente por índice via `Vec<OwnedDatum>`, sem busca por nome.

## Uso

```rust
use std::rc::Rc;

use anydb_base::OwnedDatum;
use anydb_plpgsql::{
  CallCfg, FnCache, PlSqlHost, Result, RetKind, SqlOutcome, compile_create, invoke, key_for_oid,
};

fn main() -> Result<()> {
  let src = r#"
    CREATE FUNCTION add(a int, b int) RETURNS int LANGUAGE plpgsql AS $$
    BEGIN
      RETURN a + b;
    END;
    $$;
  "#;
  let func = compile_create(src)?;
  assert_eq!(func.ret, RetKind::Scalar);

  // Um cache por núcleo; após acerto, o IR já compilado é reutilizado diretamente.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// O executor real conecta prepare/execute às transações e ao catálogo do TiKV.
struct MyHost;

impl PlSqlHost for MyHost {
  type Plan = u32;

  fn prepare(&mut self, _sql: &str) -> Result<u32> { Ok(0) }
  fn execute(&mut self, _plan: u32, _param_li: &[OwnedDatum]) -> Result<SqlOutcome> {
    Ok(SqlOutcome::tagged("OK"))
  }
  fn eval_expr(&mut self, _sql: &str, _param_li: &[OwnedDatum]) -> Result<OwnedDatum> {
    Ok(OwnedDatum::Null)
  }
  fn push_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn release_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn rollback_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn savepoint_depth(&self) -> u32 { 0 }
  fn commit(&mut self) -> Result<()> { Ok(()) }
  fn rollback_txn(&mut self) -> Result<()> { Ok(()) }
}
```

## Capacidades

- Parâmetros e retornos: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, escalares, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Fluxo de controle: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE` e `EXECUTE ... USING` dinâmico.
- Exceções: ao entrar em um bloco com `EXCEPTION`, um ponto de salvamento implícito é empilhado; após a captura, apenas as escritas e os novos bloqueios pessimistas desse bloco são revertidos, as variáveis locais são mantidas, a transação volta a ficar disponível (sem entrar em `25P02`) e `GET STACKED DIAGNOSTICS` é preenchido.
- Controle de transação: apenas `CALL procedure()` não atômico no nível superior permite `COMMIT`/`ROLLBACK`; transações explícitas, funções comuns, gatilhos e blocos `EXCEPTION` retornam `2D000`. Um cursor `FOR rec IN SELECT` que atravessa um `COMMIT` já é materializado ao entrar no loop.
- Análise inline de `LANGUAGE sql`: `InlineEligibility` verifica mutabilidade, reavaliação, alinhamento `STRICT`, `SECURITY DEFINER`, `SET` em nível de função e ciclos de chamada recursiva.

## Semântica

- `DECLARE ... CONSTANT` deve ter um valor inicial; atribuições a constantes são rejeitadas em tempo de compilação; escrever `NULL` em uma variável `NOT NULL` gera `22004`.
- `GET CURRENT DIAGNOSTICS` aceita apenas `ROW_COUNT`; `GET STACKED DIAGNOSTICS` aceita campos de exceção e, na ausência de um manipulador ativo, gera `0Z002`.
- `AND` / `OR` realizam curto-circuito conforme a lógica de três valores do SQL; portanto, `false AND expr` não avalia `expr`.
- Ao entrar em um bloco, os slots declarados nesse bloco são redefinidos; blocos `DECLARE` dentro de loops começam com variáveis vazias a cada iteração.
- O rótulo `END` deve corresponder ao rótulo do bloco ou do loop, e blocos aninhados devem terminar com ponto e vírgula.
- Funções `RETURNS SETOF record` com parâmetros `OUT` retornam linhas usando `RETURN NEXT;`; funções escalares com parâmetros `OUT` retornam a linha de saída ao chegar ao final da execução.

## Projeto

`PlSqlHost` é um trait `!Send` de custo zero, passado pelo chamador por meio de despacho estático dentro do mesmo núcleo. O interpretador apenas entrega o texto SQL e os parâmetros ao host; chamadas de função e conversões de tipo nas expressões também passam pelo host, de modo que aqui não há dependência do catálogo nem de E/S de tipos.

`LoweredRoutine` é a entrada congelada do produto da compilação, reduzida para o `anydb_sql_vm`: ela armazena o nome da rotina e o bloco de entrada da máquina virtual compartilhada, e `run` a executa no núcleo de chamada com a semântica de expressão do PostgreSQL. A representação compilada pode continuar evoluindo, e o chamador depende apenas dessa assinatura.

A profundidade dos pontos de salvamento de `EXCEPTION` é exposta por `PlSqlHost::savepoint_depth`; quando a profundidade é maior que zero, o `TableStore` adia o `kv_flush` otimista, evitando que chaves já gravadas em disco não possam ser removidas localmente.

O cache de funções é indexado por OID ou pelo hash do texto-fonte e usa uma lista encadeada intrusiva para manter o LRU; busca, promoção e remoção são todas `O(1)`.
