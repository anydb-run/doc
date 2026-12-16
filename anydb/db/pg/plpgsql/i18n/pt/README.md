# anydb_plpgsql

Compilador, interpretador e mecanismo de subtransação de exceções do PL/pgSQL do PostgreSQL 19.

Compila blocos `CREATE FUNCTION`, `CREATE PROCEDURE` e blocos anônimos `DO` em IR indexado, que é executado no reator `hio` proprietário; os slots de variáveis são numerados em tempo de compilação e lidos diretamente por índice via `Vec<OwnedDatum>` em tempo de execução, sem consulta por nome.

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

  // Uma cache por núcleo; em um acerto, o IR compilado é reutilizado diretamente.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// O executor real conecta prepare/execute às transações do TiKV e ao catálogo.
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
- Fluxo de controle: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` dinâmico.
- Exceções: ao entrar em um bloco com `EXCEPTION`, um savepoint implícito é criado; após a captura, apenas as gravações e novos locks pessimistas feitos naquele bloco são revertidos, as variáveis locais são preservadas, a transação permanece utilizável (sem entrar em `25P02`) e `GET STACKED DIAGNOSTICS` é preenchido.
- Controle de transação: apenas o `CALL procedure()` de primeiro nível não atômico permite `COMMIT`/`ROLLBACK`; transações explícitas, funções comuns, gatilhos e blocos `EXCEPTION` retornam `2D000`. Um cursor `FOR rec IN SELECT` que se estende através de um `COMMIT` é materializado quando o laço inicia.
- Análise inline de `LANGUAGE sql`: `InlineEligibility` verifica volatilidade, avaliação repetida, alinhamento de `STRICT`, `SECURITY DEFINER`, `SET` em nível de função e ciclos de chamadas recursivas.

## Semântica

- `DECLARE ... CONSTANT` deve ter um valor inicial; a atribuição a uma constante é rejeitada em tempo de compilação; escrever `NULL` em uma variável `NOT NULL` gera `22004`.
- `GET CURRENT DIAGNOSTICS` aceita apenas `ROW_COUNT`; `GET STACKED DIAGNOSTICS` aceita campos de exceção e gera `0Z002` quando não existe um manipulador ativo.
- `AND` / `OR` fazem curto-circuito conforme a lógica de três valores do SQL, de modo que `false AND expr` não avalia `expr`.
- Ao entrar em um bloco, os slots por ele declarados são redefinidos; um bloco `DECLARE` dentro de um laço inicia com variáveis vazias a cada iteração.
- Um rótulo `END` deve corresponder ao rótulo do bloco ou laço respectivo; blocos aninhados devem terminar com ponto e vírgula.
- Uma função `RETURNS SETOF record` com parâmetros `OUT` retorna linhas via `RETURN NEXT;`; uma função escalar com parâmetros `OUT` retorna a linha de saída quando a execução atinge o final.

## Design

`PlSqlHost` é um trait `!Send` com sobrecarga zero; os chamadores o passam por despacho estático dentro de um único núcleo. O interpretador entrega apenas texto SQL e parâmetros ao host, e as chamadas de funções e conversões de tipo em expressões também passam pelo host, de modo que esta camada não depende de catálogos nem de E/S de tipos.

`LoweredRoutine` é o ponto de entrada congelado após a redução da saída compilada em `anydb_sql_vm`: ele armazena o nome da rotina e o bloco de entrada da máquina virtual compartilhada, e `run` executa no núcleo chamador com a semântica de expressões do PostgreSQL. A representação de compilação pode continuar a evoluir, enquanto os chamadores dependem apenas desta assinatura.

A profundidade do savepoint para `EXCEPTION` é exposta via `PlSqlHost::savepoint_depth`; quando a profundidade é maior que zero, o `TableStore` adia o `kv_flush` otimista para evitar que as chaves já persistidas se tornem impossíveis de remover localmente.

O cache de funções é indexado por OID ou hash do texto-fonte e mantém uma lista LRU por meio de uma lista ligada intrusiva; as consultas, promoções e evições são todas `O(1)`.
