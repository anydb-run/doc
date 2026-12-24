# anydb_plpgsql

O compilador, o interpretador e o motor de subtransações de exceção do PL/pgSQL do PostgreSQL 19.

Ele compila `CREATE FUNCTION`, `CREATE PROCEDURE` e blocos anônimos `DO` em uma representação intermediária (IR) indexada, que é executada no reator `hio` a que pertence; os slots de variáveis são numerados em tempo de compilação e, em tempo de execução, são lidos diretamente por índice via `Vec<OwnedDatum>`, sem necessidade de busca por nome.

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

  // Um cache por núcleo; em caso de acerto, o IR já compilado é reutilizado diretamente.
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

## Recursos

- Parâmetros e valores de retorno: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, escalares, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT` e `RETURN QUERY`.
- Fluxo de controle: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinâmico.
- Tratamento de exceções: ao entrar em um bloco com `EXCEPTION`, é registrado um ponto de salvamento implícito; após a captura, apenas as gravações e os novos bloqueios pessimistas executados dentro desse bloco são revertidos, as variáveis locais são mantidas e a transação permanece disponível (sem entrar no estado `25P02`), além de preencher `GET STACKED DIAGNOSTICS`.
- Controle de transação: apenas `CALL procedure()` não atômico no nível superior permite `COMMIT`/`ROLLBACK`; transações explícitas, funções comuns, gatilhos e blocos `EXCEPTION` retornam `2D000`. Um cursor `FOR rec IN SELECT` que atravessa um `COMMIT` é materializado no início do loop.
- Análise inline de `LANGUAGE sql`: o `InlineEligibility` verifica mutabilidade, reavaliação, alinhamento `STRICT`, `SECURITY DEFINER`, `SET` em nível de função e ciclos de chamada recursiva.

## Semântica

- `DECLARE ... CONSTANT` deve ter um valor inicial; a atribuição a constantes é rejeitada em tempo de compilação; escrever `NULL` em uma variável `NOT NULL` aciona `22004`.
- `GET CURRENT DIAGNOSTICS` aceita apenas `ROW_COUNT`; `GET STACKED DIAGNOSTICS` aceita campos de exceção e, quando não houver um manipulador ativo, lança `0Z002`.
- `AND` / `OR` seguem a lógica de três valores do SQL na avaliação de curto-circuito; portanto, `false AND expr` não avalia `expr`.
- Ao entrar em um bloco, os slots de variáveis declarados nele são redefinidos; em blocos `DECLARE` dentro de loops, as variáveis ficam vazias no início de cada iteração.
- A etiqueta `END` deve corresponder à etiqueta do bloco ou do loop em que está contida; blocos aninhados devem terminar com ponto e vírgula.
- Funções `RETURNS SETOF record` com parâmetros `OUT` retornam linhas por meio de `RETURN NEXT;`; funções escalares com parâmetros `OUT` retornam a linha de saída quando a execução chega ao final.

## Design

`PlSqlHost` é um trait `!Send` de custo zero; o chamador o transmite por meio de despacho estático dentro de um único núcleo. O interpretador passa apenas o texto SQL e os parâmetros para o host; chamadas de função e conversões de tipo nas expressões também são realizadas pelo host, de modo que essa camada não depende do catálogo nem de E/S de tipos.

`LoweredRoutine` é um ponto de entrada congelado resultante da redução da saída da compilação para `anydb_sql_vm`: ele armazena o nome da rotina e o bloco de entrada da máquina virtual compartilhada, e `run` é executado no núcleo de chamada com a semântica de expressões do PostgreSQL. A representação compilada pode continuar evoluindo, enquanto o chamador depende apenas dessa assinatura única.

A profundidade dos pontos de salvamento de `EXCEPTION` é exposta por `PlSqlHost::savepoint_depth`; quando a profundidade é maior que zero, o `TableStore` adia o `kv_flush` otimista para evitar que chaves já persistidas não possam ser descartadas localmente.

O cache de funções é indexado por OID ou por hash do texto-fonte e mantém uma lista LRU por meio de uma lista encadeada invasiva; a busca, a promoção e a expulsão são todas `O(1)`.
