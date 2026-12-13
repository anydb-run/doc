# anydb_sysview

Catálogo de sistema virtual do PostgreSQL 19: síntese em tempo real de `pg_catalog` e `information_schema`, sem gravação em disco, sem cópia, sem espera de sincronização.

Resolve o problema de inchaço das tabelas de sistema em cenários multilocatários: um milhão de tabelas não produz um milhão de linhas no catálogo físico, e os objetos vistos pelo cliente são sempre consistentes com o catálogo atual.

## Varredura

`VirtualSysTableScan` emite linhas em fluxo, bloco a bloco. A memória permanece constante durante a enumeração; os predicados `oid = X`, `attrelid = X` ou `(relnamespace, relname)` são resolvidos como uma única consulta pontual a `SYS_META_OID`, sem varrer o namespace inteiro.

```rust
use anydb_base::{DatabaseId, RoleId, TenantId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    TenantId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "tenant_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

`RoleScope` de `SessionAuth` determina o escopo de visibilidade física: funções de nível de banco de dados leem apenas o banco atual, administradores de locatário leem o locatário inteiro e superusuários de cluster atuam entre locatários. O isolamento entre locatários não depende de `WHERE` em SQL.

Dicionários estáticos são gerados em tempo de compilação: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` etc.; as consultas não alocam memória no heap.

## Cobertura do catálogo

- O catálogo principal inclui a evolução de colunas do PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (reflete a opção de segurança de linha da tabela), `pg_attribute.attgenerated`, além dos implícitos `tableoid` e `xmin`.
- Os OIDs de sequências, restrições, valores padrão, políticas e gatilhos são gerados pela mesma tabela de alocação em nível de snapshot, em ordem fixa: semente FNV-1a com sondagem linear, preservando primeiro os OIDs já armazenados; múltiplos objetos nunca recebem número duplicado.
- `pg_roles`, `pg_user`, `pg_authid` e `pg_db_role_setting` são sintetizados a partir do catálogo de funções do locatário: limites de conexão, períodos de validade e flags de permissão extraídos dos metadados da função; os limites de tempo de expiração do banco de dados e da função são projetados como linhas de configuração; quando a origem não fornece metadados da função, recorre à função da própria sessão.
- `pg_database.datconnlimit` reflete o limite de conexões do banco de dados; `0` (herdado/ilimitado) é mapeado para `-1`.
- As visões de monitoramento cobrem o painel e a árvore de objetos do pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` etc. `rolbypassrls` reflete o atributo real `BYPASSRLS` da função; superusuários retornam verdadeiro como fallback.
- Conjunto completo do `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` etc.
- `pg_trigger` gera linhas de gatilho internos a partir de chaves estrangeiras; `pg_policy`/`pg_policies` projetam comandos de política, modo relaxado ou restritivo e listas de funções; `pg_policies.schemaname` é resolvido a partir do esquema ao qual a tabela pertence; `information_schema.triggers` e `information_schema.sequences` são sintetizados em tempo real a partir dos catálogos de tabelas e sequências.

## Visões de faturamento

De `pg_stat_tenant_usage` (9001) a `pg_billing_current` (9005), trata-se de visões virtuais somente leitura, com armazenamento nulo por locatário.

`storage_byte_sec` usa `u128` e transferência adiada: bancos de dados ociosos não escrevem blocos vazios; na leitura, o tamanho lógico atual é multiplicado pelos segundos decorridos. `pg_stat_tenant_usage` agrega todos os bancos visíveis do mesmo locatário em uma única linha; `storage_gb_month` e `storage_gib_month` de `pg_billing_current` são igualmente calculados com base nos bytes-segundos após a transferência.

## Funções de sistema

`SysFuncEval` avalia `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` e funções de permissão e descrição. Descritores de gatilhos, regras e partições são consultados por OID por meio de métodos opcionais de `MetaSource`; a busca por índices e restrições abrange o escopo visível da sessão (administradores de locatário e superusuários de cluster podem acessar entre bancos) e, em caso de ausência, retorna erro de não encontrado. `pg_get_viewdef` também aceita o OID da visão; `pg_database_size` busca no banco atualmente visível e inclui os bytes dos índices. As alterações de `set_config` são visíveis na mesma sessão.
